# Skills y Competencias

![Stack y capacidades](https://raw.githubusercontent.com/wiki/AAbeijon1/ETL/images/stack-y-capacidades.png)

Esta página resume las **habilidades técnicas demostradas** en el repositorio y da la
evidencia concreta (archivos, patrones, números) para que sea verificable.

## Matriz de competencias

| Competencia | Nivel demostrado | Evidencia en el repo |
|---|---|---|
| **Data Engineering / ETL** | Diseño end-to-end de pipelines multi-fuente | 7 fuentes → PostgreSQL; `lib/etl_*.py`, `lib/etl_cli.py`, `scheduler.py`; 150 queries SAP productivas |
| **Python avanzado** | Modular, orientado a datos y a operación | 154 archivos / ~18.500 líneas; 29 módulos en `lib/`; `pandas`, `SQLAlchemy`, `psycopg2`, `hdbcli`, `pyodbc`; entry point mínimo + CLI |
| **SQL y modelado** | Modelado relacional, views, tuning, transacciones | 150 queries SAP, vistas `_Detalle` que desanidan JSON, `sync_database_tables()`, migraciones/DDL en `scripts/` |
| **Integración empresarial** | Conectores a sistemas cerrados y modernos | SAP HANA (`hdbcli`, Query Manager `OUQR`), SQL Server (`pyodbc`), SQLite, LDAP/AD (`ldap3`), CIFS/Samba, Google API (OAuth2/service account), APIs REST (Siomaa, DEPC) |
| **Performance / optimización** | Carga masiva y reducción de volumen | `COPY FROM STDIN` con `StringIO` (10–50× vs INSERT), chunking 5.000 filas, batching 30 días / 1.000 reg., cache por `modifiedTime`, incremental `lookback_days` |
| **Procesamiento de datos** | Transformaciones reproducibles | `lib/transformer.py` global + 24 transformers locales; normalización de fechas, `CompanyDB` multiempresa, limpieza Unicode y estructuras anidadas |
| **Fiabilidad / operación** | Concurrencia, transacciones, recuperación | Locks por PID + expiración (15 min), transacciones por bloque con rollback, timeout por pipeline (1 h), presupuesto de tick (300 s), `start_etl.py` / `stop_etl.py` |
| **Observabilidad** | Monitoreo en tiempo real y forense de datos | Monitor FastAPI + WebSocket (`monitor/backend`), 27 watchers por tablero + 8 por fuente, logger por pipeline, validador `main_validador.py` (886 líneas) |
| **DevOps / SRE** | Automatización de la operación | cron, Supervisor, `logrotate.conf`, virtualenv, arranque/parada controlada, estado persistido en `scheduler_state.json` |
| **Seguridad** | Gestión de secretos y mínimo privilegio | Credenciales solo en `.env`/`conf/` fuera de git; `.gitignore`; separación de secretos por fuente (`depc.env`, `cifs.env`, `siomaa.env`) |
| **Documentación y calidad** | Documentación operativa y control de calidad | 40 documentos en `docs/`, `AGENTS.md` con reglas de oro, subagentes de control (`code-guardian`, `config-guardian`, `scheduler-auditor`) |
| **IA aplicada al desarrollo** | Orquestación de agentes para mantener el sistema | Convenciones para agentes en `AGENTS.md`; subagentes de auditoría, diagnóstico de logs y validación; guías de entendimiento para onboarding |

---

## Cómo se traduce cada skill en valor

### Ingeniería de datos
- **Extraer de cualquier fuente** sin importar tecnología: ERP cerrado, planillas, APIs, bases
  heterogéneas, shares de red.
- **Un modelo único** en PostgreSQL que alimenta BI (Metabase) sin duplicar lógica de negocio.
- **Multisociedad** (4 empresas) consolidada mediante `CompanyDB` sin 4 copias del pipeline.

### Python y diseño de software
- CLI con modos (`tablero`, `fuente`, `incremental`) sobre un núcleo modular reutilizable.
- Configuración declarativa en JSON que **desacopla negocio de código**: alta de un tablero = JSON.
- Convenciones de logging, errores y estado consistentes en todos los pipelines.

### Bases de datos
- Uso intensivo de `COPY` y transacciones para cargas rápidas y seguras.
- Vistas que desanidan estructuras JSON (DEPC) para consumo analítico directo.
- Enriquecimiento cross-database (Siomaa ↔ VINNES) resuelto en SQL.

### Performance medible
- Chunking de SAP (5.000) y de APIs (30 días / 1.000 reg.) evita OOM y timeouts.
- Cache de Excel evita descargas repetidas; incremental evita reprocesar ~2 M de registros.

### Confiabilidad
- Ningún pipeline puede solaparse consigo mismo (lock con PID) ni quedar colgado (timeout).
- Si falla un bloque, solo se revierte ese bloque; el resto del tablero ya cargado queda íntegro.

### Observabilidad y datos confiables
- **Monitor web** con estado de cada pipeline en tiempo real (WebSocket) y watchers por tablero.
- **Validador forense**: compara `COUNT` y `SUM` origen vs. destino con tolerancia **< 0,01 %**
  y devuelve exit code 1 si hay discrepancia (se puede usar en cron/CI).

### Documentación y trabajo con agentes
- **40 documentos** de arquitectura, pipelines y tableros que permiten a cualquier persona
  (o agente) entender el sistema sin leer todo el código.
- Reglas operativas explícitas para agentes: no commitear secretos, validar con el validador,
  revisar configuraciones con checklists.
- Base ideal para **onboarding rápido** de nuevos desarrolladores.

---

## Stack en una tabla

| Categoría | Tecnologías |
|---|---|
| Lenguaje | Python 3.x, virtualenv, `.env` |
| Datos | pandas, StringIO, JSON, DataFrames |
| Bases | PostgreSQL, SAP HANA, SQL Server, SQLite |
| Librerías DB | SQLAlchemy, psycopg2, hdbcli, pyodbc |
| Integraciones | REST APIs, requests, aiohttp, gspread, Google Auth/OAuth2, ldap3 |
| Infra | cron, Supervisor, logrotate, CIFS/Samba |
| Monitoreo | FastAPI, WebSocket, Metabase |
