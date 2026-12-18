# Ecosistema ETL · Business Intelligence

**Repositorio:** [AAbeijon1/ETL](https://github.com/AAbeijon1/ETL) · **Wiki actualizada:** 2026-12-18

![Arquitectura del ecosistema ETL](https://raw.githubusercontent.com/wiki/AAbeijon1/ETL/images/arquitectura-ecosistema.png)

Sistema de **extracción, transformación y carga (ETL) en Python** que centraliza datos
heterogéneos de la compañía —SAP HANA (4 sociedades), Google Sheets/Drive, APIs REST,
SQL Server, SQLite y shares CIFS— en **PostgreSQL**, con orquestación automática por cron,
control de concurrencia, validación de integridad y monitoreo web.

> **En una frase:** antes los datos vivían dispersos en ERPs, planillas y APIs; hoy 36
> tableros de negocio se actualizan solos cada 5 min – 24 h sobre un único modelo en
> PostgreSQL, sin intervención manual.

---

## El sistema en números

| Métrica | Valor |
|---|---:|
| Tableros / dominios de datos | **36** |
| Queries SAP productivas configuradas | **150** (en 25 tableros) |
| Transformers locales por tablero | **24** |
| Tareas programadas activas en el scheduler | **70** |
| Ejecuciones de pipeline programadas por día | **≈ 2.134** |
| Tableros con carga incremental | **12** (24 queries: 21 SAP + 3 Siomaa) |
| Fuentes integradas | **7** (SAP HANA, Sheets/Drive, Siomaa API, DEPC API, SQL Server, SQLite, CIFS) |
| Código Python | **154 archivos · ~18.500 líneas** |
| Documentación técnica en `docs/` | **40 documentos** |
| Archivos totales versionados | **246** |
| Historial git | **61 commits** (2026-08-14 → 2026-12-18) |

---

## Mapa de la wiki

| Página | Qué encontrás |
|---|---|
| **[Arquitectura](Arquitectura)** | Componentes, blueprint técnico y flujo end-to-end |
| **[Pipelines](Pipelines)** | Las 7 fuentes de extracción en detalle (batching, cache, transformaciones) |
| **[Tableros](Tableros)** | Catálogo de los 36 tableros y las fuentes que alimentan cada uno |
| **[Skills y Competencias](Skills-y-Competencias)** | Habilidades de ingeniería demostradas y dónde están en el código |
| **[Ahorro de Tiempo y Procesos](Ahorro-de-Tiempo)** | Impacto operativo: qué se automatizó y cuánto tiempo/proceso ahorra |
| **[Operación y Monitoreo](Operacion-y-Monitoreo)** | Scheduler, locks, logs, monitor web, comandos |
| **[Validación e Integridad](Validacion)** | Validador forense: origen vs. destino con tolerancia 0,01 % |
| **[Riesgos y Roadmap](Riesgos-y-Roadmap)** | Riesgos conocidos y próximos pasos |

---

## Fuentes → Destino

| Origen | Mecanismo de extracción | Destino |
|---|---|---|
| **SAP HANA** (4 sociedades) | Query Manager (`OUQR`), `hdbcli`, chunks de 5.000 filas | PostgreSQL (`COPY FROM STDIN`) |
| **Google Sheets / Drive** | `gspread` + OAuth2/service account, cache por `modifiedTime` | PostgreSQL |
| **Siomaa REST API** | requests en bloques de 30 días (Patentamientos: 1,99 M registros) | PostgreSQL (4 tableros) |
| **DEPC API** (pedidos) | 1.000 registros/request, bloques de 30 días | PostgreSQL + vista `_Detalle` |
| **SQL Server** | `pyodbc` | PostgreSQL |
| **SQLite** | archivo local (9 queries) | PostgreSQL |
| **CIFS / Samba** | montaje de share de red + TXT pipe-delimited | Archivo en red (integración externa) |

---

## Principios de diseño

1. **Modular y desacoplado** — cada fuente es un `lib/etl_<fuente>.py`; cada tablero es una
   carpeta con su `config.json` y, opcionalmente, su `transformer.py`.
2. **Config-driven** — los tableros se describen en JSON (`queries`, `google_sheets`,
   `siomaa_queries`, `sqlserver_queries`, `sqlite_queries`, `depc_queries`, `cifs_queries`).
3. **Idempotente y transaccional** — DROP + recreación por tabla y carga con `COPY` dentro de
   `engine.begin()`; una falla no deja datos a medias.
4. **Incremental cuando aplica** — `lookback_days` limita el rango extraído; el resto usa full load.
5. **Seguridad por defecto** — credenciales solo en `.env`/`conf/` fuera de git (`.gitignore`).
6. **Observabilidad y validación** — logs por pipeline, monitor web y validador de integridad.

---

## Comandos frecuentes

```bash
python main.py                          # ejecuta todos los tableros
python main.py <tablero>                # un tablero (todas sus fuentes)
python main.py <tablero> sap            # un tablero, solo fuente SAP
python main.py contables sap incremental   # modo incremental (solo queries con lookback_days)
python main_validador.py <tablero>      # valida integridad origen vs. PostgreSQL
python main.py sap|sheets|siomaa|depc|sqlserver   # pipeline completo de una fuente
python scheduler.py --dry-run           # muestra qué correría el scheduler sin ejecutar
python start_etl.py / stop_etl.py       # arranca/detiene la operación (cron + estado + locks)
```

Ver detalle en **[Operación y Monitoreo](Operacion-y-Monitoreo)**.
