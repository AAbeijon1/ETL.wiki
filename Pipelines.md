# Pipelines de extracción

Cada fuente vive en `lib/etl_<fuente>.py` y comparte el mismo contrato: extraer → transformar →
cargar en PostgreSQL con `COPY`. Detrás de cada diseño hay decisiones de **performance,
resiliencia y costo**.

## Resumen

| Pipeline | Módulo | Técnica clave | Batching | Destino |
|---|---|---|---|---|
| **SAP HANA** | `etl_sap.py` | Query Manager (`OUQR`), unión de columnas entre 4 empresas | 5.000 filas / chunk | PostgreSQL |
| **Google Sheets/Drive** | `etl_sheets.py` | `gspread`, cache por `modifiedTime`, exports a Drive | por hoja | PostgreSQL / Drive |
| **Siomaa API** | `etl_siomal.py` | REST por rango de fechas; triggers a `siomaavs` y `tiers` | bloques de 30 días | PostgreSQL |
| **DEPC API** | `etl_depc.py` | REST con `X-API-KEY`; desanida `detalles` a vista `_Detalle` | 1.000 reg. / request · 30 días | PostgreSQL |
| **SQL Server** | `etl_sqlserver.py` | `pyodbc` | por query | PostgreSQL |
| **SQLite** | `etl_sqlite.py` | archivo local | por query | PostgreSQL |
| **CIFS / Samba** | `etl_cifs.py` | montaje de share + export TXT pipe-delimited | incremental/full | archivo en red |
| **AD / LDAP** | `etl_ad_activity.py` | consultas `ldap3` para actividad de usuarios | — | PostgreSQL |

---

## 1. SAP HANA (la fuente principal: 150 queries)

1. **Descubrimiento:** consulta el Query Manager (`OUQR`) de cada una de las 4 sociedades.
2. **Esquema:** unión de columnas posibles entre las 4 fuentes (evita errores por planes distintos).
3. **Preparación:** si la tabla existe → `DROP`; se crea tabla vacía (`replace`).
4. **Extracción:** ejecuta cada query con parámetros de fecha (`[%0]`/`[%1]`) en bloques de
   **5.000 filas** por empresa.
5. **Transformación:** global (`CompanyDB` + fechas ISO) y local si el tablero define `transformer.py`.
6. **Carga:** `COPY FROM STDIN` por chunks con `append` por empresa, dentro de `engine.begin()`.

**Modo incremental:** las queries con `"incremental": {"lookback_days": N}` en `config.json`
recalculan solo los últimos N días. Hoy hay **21 queries incrementales en 10 tableros**.

**Exportaciones:** SAP también puede volcar resultados a Google Sheets/Drive (`drive_exports`,
`gsheet_exports`) parametrizado por tablero.

## 2. Google Sheets / Drive

- Descubre hojas con `gspread` (OAuth2 / service account).
- **Cache inteligente de Excel:** los archivos se guardan en `cache/excel/` y se compara el
  `modifiedTime` remoto contra la copia local; si el remoto es más nuevo se descarga de nuevo.
- Limpieza de headers, normalización de hojas vacías/sin columnas (se saltan sin romper).
- Tableros 100 % Sheets (sin SAP) y tableros híbridos usan el mismo pipeline.
- Soporta **Excel adjunto** a una query SAP: se descarga desde Drive y se procesa como hoja adicional.

## 3. Siomaa REST API

- Descarga por **bloques de 30 días** desde 2023-01-01; evita timeouts de la API externa.
- Normaliza columnas a `UPPER` y fechas a `YYYY-MM-DD`.
- Fuente de `Patentamientos`: **~1.990.331 registros** replicados en 4 tableros
  (`siomaa`, `contables`, `tiers`, `siomaavs`).
- **Enriquecimiento cross-database:** en `siomaavs`, cruza VIN de patentamientos con la tabla
  de VINNES entregados (`enrich_with_vinnes_sql`) y agrega columna `coincide`.
- Incremental con `lookback_days: 1` para no reprocesar toda la historia.

## 4. DEPC API (pedidos)

- Autenticación por header `X-API-KEY`, timeout 60 s por request.
- **Bloques de 30 días** × **1.000 registros por request**.
- El campo `detalles` (JSON array) se transforma a texto y se genera una **vista `_Detalle`**
  que desanida producto, código SAP, cantidad y subtotal.
- Cada bloque de fechas tiene su propia transacción: si falla, rollback solo de ese rango.
- Normalización Unicode (`\xa0`) y filtro opcional por estado.

## 5. SQL Server

- Conexión directa con `pyodbc` (`sqlserver_conn.py`).
- 3 tableros lo usan (`ameller`, `imrp`, `transportes`) para tablas que no viven en HANA.

## 6. SQLite

- Archivo local consultado directo (`etl_sqlite.py`); `transportes` define 9 queries.

## 7. CIFS / Samba (exportación a red)

- Monta un share de red con credenciales de `conf/cifs.env` (fuera de git).
- Extrae de SAP y exporta **TXT pipe-delimited** con las columnas configuradas (sin header),
  pensado para sistemas externos (`javi_*`).
- Desmontaje garantizado al finalizar; lock propio `.locks/etl_cifs.lock` (expiración 15 min).

## 8. AD / LDAP

- `ldap3` para consultar actividad de usuarios (`ad_conn.py` → `etl_ad_activity.py`).

---

## Motor de carga común (`lib/etl_pg.py`)

| Pieza | Qué hace |
|---|---|
| `sync_database_tables()` | Detecta tablas del tablero que ya no están en `config.json` y las elimina (con `CASCADE`, ver riesgos). |
| `psql_insert_copy()` | Inserción masiva con `COPY FROM STDIN` vía buffer CSV en memoria; **documentado como 10–50× más rápido** que INSERT fila a fila. |
| `engine.begin()` | Toda la carga de una tabla/bloque dentro de una transacción. |
| Transforms | `lib/transformer.py` (global) + `tableros/<nombre>/transformer.py` (local, 24 tableros). |
