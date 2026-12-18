# Arquitectura

![Blueprint de arquitectura ETL](https://raw.githubusercontent.com/wiki/AAbeijon1/ETL/images/blueprint-arquitectura.png)

## 1. Vista de capas

```text
┌──────────────────┐   ┌───────────────────────┐   ┌───────────────────┐   ┌──────────────┐
│   DISPARADORES   │   │    ORQUESTACIÓN       │   │   EXTRACCIÓN      │   │  DESTINO BI  │
│                  │   │                       │   │                   │   │              │
│ cron (* * * * *) │──▶│ scheduler.py (70      │──▶│ lib/etl_sap.py    │──▶│ PostgreSQL   │
│ CLI main.py      │──▶│  tareas, prioridades, │   │ lib/etl_sheets.py │   │ + Metabase   │
│ start_etl.py     │   │  lock, timeout)       │   │ lib/etl_siomal.py │   │              │
│                  │   │ lib/etl_cli.py        │   │ lib/etl_depc.py   │   │              │
└──────────────────┘   └───────────────────────┘   │ lib/etl_sqlserver │   └──────────────┘
                                                   │ lib/etl_sqlite.py │
                                                   │ lib/etl_cifs.py   │
                                                   └─────────┬─────────┘
                                                             ▼
                                                   ┌───────────────────┐
                                                   │ TRANSFORMACIÓN    │
                                                   │ lib/transformer   │
                                                   │ + tablero/        │
                                                   │   transformer.py  │
                                                   └─────────┬─────────┘
                                                             ▼
                                                   ┌───────────────────┐
                                                   │ CARGA MASIVA      │
                                                   │ lib/etl_pg.py     │
                                                   │ COPY FROM STDIN   │
                                                   │ (StringIO/CSV)    │
                                                   └───────────────────┘
```

## 2. Componentes del repositorio

| Componente | Rol |
|---|---|
| `main.py` | Entry point mínimo: delega en `lib/etl_cli.run()`. |
| `scheduler.py` | Orquestador periódico. 70 tareas con `interval`, `priority`, ventana y timeout. Cron lo invoca cada 60 s. |
| `lib/etl_cli.py` | Resuelve argumentos (tablero / fuente / `incremental`), toma locks y despacha pipelines. |
| `lib/etl_config.py` | Descubre `tableros/*/config.json` y normaliza las fuentes de cada tablero. |
| `lib/etl_*.py` | Un módulo por fuente: SAP, Sheets, Siomaa, DEPC, SQL Server, SQLite, CIFS, AD/LDAP, exports Drive. |
| `lib/transformer.py` | Transformación global: agrega `CompanyDB` (multisociedad) y normaliza fechas a `YYYY-MM-DD`. |
| `lib/etl_pg.py` | Motor de carga: `sync_database_tables()`, `psql_insert_copy()` (COPY), transacciones. |
| `lib/*_conn.py` | Conectores: `sap_conn`, `pg_conn`, `siomaa_conn`, `depc_conn`, `sqlserver_conn`, `gsheet_conn`, `ad_conn`. |
| `lib/etl_logger.py`, `notify.py` | Logging por pipeline y notificaciones. |
| `tableros/<nombre>/` | `config.json` (fuentes y queries) + `transformer.py` opcional (lógica de negocio, 24 tableros). |
| `main_validador.py` | Auditoría de integridad origen vs. PostgreSQL (ver [Validación](Validacion)). |
| `monitor/` | Backend FastAPI + watchers por fuente y por tablero; sincronización de metadatos a Metabase. |
| `start_etl.py` / `stop_etl.py` | Arranque/parada ordenada: habilita cron, resetea estado, limpia locks huérfanos, detiene procesos. |
| `logrotate.conf` | Rotación de logs de la operación. |
| `scripts/` | 50+ utilidades de diagnóstico, migración y backfill usadas durante el desarrollo. |
| `docs/` | 40 documentos de arquitectura, pipelines y tableros (fuente de esta wiki). |

## 3. Flujo end-to-end de una ejecución

1. **Disparo** — cron invoca `scheduler.py` cada 60 s (o un humano corre `python main.py …`).
2. **Lock** — se verifica `.locks/etl_<fuente>.lock` (PID + timestamp): si hay proceso activo se
   hace `SKIP`; si el lock supera la expiración (15 min) se considera zombie y se libera.
3. **Descubrimiento** — `etl_config.py` lee `config.json` del tablero (o de todos).
4. **Extracción por fuente**, en orden fijo cuando el tablero es híbrido:
   Google Sheets → Siomaa → DEPC → SQL Server → SQLite → SAP.
5. **Transformación** — global (`CompanyDB`, fechas) y luego local (`tableros/<x>/transformer.py`).
6. **Limpieza de esquema** — `sync_database_tables()` elimina tablas obsoletas del tablero.
7. **Carga** — `COPY FROM STDIN` vía `psql_insert_copy()` dentro de `engine.begin()`;
   bloque de ~5.000 filas por transacción.
8. **Release** — se libera el lock; quedan logs y estado para el monitor.

## 4. Rasgos arquitectónicos clave

- **Multisociedad:** las 4 empresas comparten esquema; cada fila lleva `CompanyDB` para
  consolidar en una sola tabla (por eso el full load hace DROP + `append` por empresa).
- **Transaccionalidad por unidad:** si falla un chunk o una empresa, rollback de esa unidad.
- **Tolerancia a fallos del orquestador:** `DEFAULT_TASK_TIMEOUT = 3600 s` mata pipelines
  colgados; el tick presupuesta `TICK_BUDGET_SECONDS = 300 s` para encadenar varias tareas
  por invocación sin sobre-solapar (el lock del scheduler lo impide).
- **Configuración viva:** agregar un tablero o una query SAP es editar JSON, sin tocar código.

## 5. Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Lenguaje / entorno | Python 3.x · virtualenv · `.env` (`python-dotenv`) |
| Datos / transformación | pandas (DataFrames) · `StringIO` (CSV en memoria) · JSON |
| Bases | PostgreSQL (SQLAlchemy · psycopg2) · SAP HANA (`hdbcli`) · SQL Server (`pyodbc`) · SQLite |
| Integraciones | gspread · Google Auth/OAuth2 · `requests`/`aiohttp` · REST · `ldap3` · CIFS |
| Servicios | cron · Supervisor · FastAPI (monitor) · Metabase (consumo BI) |

![Stack y capacidades](https://raw.githubusercontent.com/wiki/AAbeijon1/ETL/images/stack-y-capacidades.png)
