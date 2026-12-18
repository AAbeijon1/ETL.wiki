# Operación y Monitoreo

## 1. Scheduler (`scheduler.py`)

Cron ejecuta `scheduler.py` **cada 60 s**. En cada tick el scheduler evalúa qué tareas están
vencidas, las ordena por prioridad y las ejecuta encadenadas dentro de un presupuesto de tiempo.

| Parámetro | Valor | Para qué |
|---|---|---|
| `TICK_BUDGET_SECONDS` | 300 s | Encadenar varias tareas por tick sin esperar al próximo cron (evita ~40 % de capacidad ociosa) |
| `DEFAULT_TASK_TIMEOUT` | 3.600 s | Mata el grupo de procesos de un pipeline colgado (1 h) |
| `REST_SECONDS` | 30 s | Pausa entre tareas |
| Lock del scheduler | `etl_scheduler.lock` (expira 60 min) | Evita que dos invocaciones de cron se solapen |
| Estado | `.locks/scheduler_state.json` | Última ejecución por tarea, para el próximo cálculo y el monitor |

### Agenda actual (70 tareas, ≈ 2.134 ejecuciones/día)

| Frecuencia | Tareas | Ejemplos |
|---:|---:|---|
| cada 5 min | 1 | `contables_inc` (prioridad 1) |
| cada 10 min | 4 | `contables_siomaa`, `stockmotos`, `asignaciones_magny`, `programa_produccion` |
| cada 30 min | 4 | `sheets`, `carros`, `contables_depc`, `calidad_series` |
| cada 1 h | 43 | `ventas_inc`, `comex_inc`, `transportes_inc`, `tiers_inc`, `auditoria`, `freshness_check`, … |
| cada 3 h | 1 | `compras_inc` |
| cada 4 h | 4 | `dario_gomez_*` |
| cada 8 h | 1 | `sap_full` |
| cada 24 h | 11 | `siomaa`, `calidad_full`, `bicicletas_inc`, `javi_*` |
| semanal | 1 | `siomaa_full` |

```bash
python scheduler.py               # ejecuta el ciclo del scheduler
python scheduler.py --dry-run     # muestra el plan sin ejecutar nada
```

## 2. Locks

- Archivo por fuente/tablero en `.locks/` con **PID + timestamp**.
- Si el proceso está vivo → `[SKIP] Ejecución en curso`.
- Si el lock tiene más de **15 min** se considera zombie y se libera automáticamente.
- El lock del scheduler tiene expiración de **60 min**.

## 3. Arranque y parada

| Script | Qué hace |
|---|---|
| `start_etl.py` | Habilita el cron del scheduler, resetea `scheduler_state.json` a vacío (fuerza ejecución completa), limpia locks huérfanos |
| `stop_etl.py` | Detiene scheduler y procesos hijos de forma ordenada |
| `logrotate.conf` | Rotación y compresión de logs de la operación |

## 4. Logs

- Un log por pipeline/tarea (`cron_inc.log`, `cron_sheets.log`, `cron_sap.log`, …).
- El scheduler escribe el estado en `.locks/scheduler_state.json`.
- `lib/etl_logger.py` centraliza el formato; `lib/notify.py` envía notificaciones ante fallos.

## 5. Monitor web (`monitor/`)

| Componente | Detalle |
|---|---|
| `monitor/backend/main.py` | **FastAPI** con `StaticFiles`, endpoints REST y **WebSocket** para estado en tiempo real |
| `monitor/backend/database.py` | Persistencia del estado/historial de ejecuciones |
| `monitor/backend/metabase_sync.py` | Sincroniza metadatos/estado hacia Metabase |
| `monitor/backend/watchers/` | **8 watchers por fuente** (`sap`, `sheets`, `siomaa`, `depc`, `sqlserver`, `sqlite`, `imrp`, `base`) |
| `monitor/watchers/` | **27 watchers por tablero** (ventas, contables, comex, carros, tiers, javi, etc.) |
| `monitor/backend/run_watcher.py` | Lanzador de watchers |
| `monitor/start_watchers.bat` | Arranque en Windows (entorno de desarrollo) |

Los watchers leen logs/estado, normalizan eventos y los empujan al backend, que los expone
en la UI y por WebSocket.

## 6. Cheatsheet de comandos

| Comando | Efecto |
|---|---|
| `python main.py` | Todos los tableros, todas las fuentes |
| `python main.py <tablero>` | Un tablero |
| `python main.py <tablero> <fuente>` | Un tablero filtrado por fuente (`sap`, `sheets`, `siomaa`, `depc`, `sqlserver`, `sqlite`) |
| `python main.py <tablero> sap incremental` | Solo queries con `incremental.lookback_days` |
| `python main.py <fuente>` | Pipeline completo de una fuente |
| `python main_validador.py <tablero>` | Valida integridad origen vs. PostgreSQL |
| `python scheduler.py [--dry-run]` | Ciclo del scheduler / simulación |
| `python start_etl.py` / `stop_etl.py` | Arranque / parada operativa |

## 7. Nota de vigencia de la documentación

El `docs/pipeline-monitor.md` describe una versión anterior (Flask/puerto 5000) y la tabla de
`docs/diagramas.md` listaba 7 tareas; **el código actual** tiene el backend FastAPI en
`monitor/backend/` y **70 tareas** en `scheduler.py`. Esta wiki refleja el estado del código al
2026-12-18.
