# Riesgos conocidos y Roadmap

Sección honesta: el sistema es robusto pero tiene riesgos técnicos documentados en
`docs/entendimiento.md`. Se listan con su estado y la mejora propuesta.

## 1. Riesgos técnicos

| # | Riesgo | Estado | Detalle | Mitigación propuesta |
|---|---|---|---|---|
| 1 | **Fuga de memoria en exports** | Parcial | El acumulador `df_full` en exportaciones SAP → Google Sheets/Drive concatena todos los chunks antes de exportar; canarios con datasets grandes pueden dar OOM | Escribir en streaming por chunks o particionar la exportación |
| 2 | **Timeout de API sin retry** | Parcial | `etl_siomal.py` y `etl_depc.py` tienen timeout configurable pero no retry/circuit breaker; un fallo de red corta el tablero | Reintentos con backoff exponencial + circuit breaker |
| 3 | **`DROP CASCADE` sin confirmación** | Vigente (operativo) | `sync_database_tables()` elimina tablas que desaparecen de `config.json` con `CASCADE`; un error de edición borra datos definitivamente | Dry-run obligatorio + backup antes de DROP + tabla swap transaccional |
| 4 | **Incremental inseguro** | Parcial | En modo incremental la tabla vacía se crea fuera de la transacción; queda una ventana donde existe pero está vacía | Crear tabla staging y renombrar atómicamente |
| 5 | **Lock zombie** | Mitigado | Si un proceso muere sin limpiar, el lock persiste hasta 15 min | Ya mitigado por expiración; opcional: validar PID de forma más estricta |
| 6 | **Drift de documentación** | Parcial | Algunos docs (`pipeline-monitor.md`, tabla del scheduler en `diagramas.md`) quedaron atrás respecto del código | Esta wiki + revisión periódica; los docs del repo se regeneran |
| 7 | **Riesgo de secretos** | Controlado | Credenciales fuera de git (`.env`/`conf/`), `.gitignore` | Mantener la regla; rotar credenciales ante cualquier exposición |

## 2. Decisiones que ya reducen riesgo

- Timeout por pipeline y presupuesto de tick: un proceso colgado no bloquea al resto.
- Transacciones por bloque y por tabla: nada queda a medias.
- Locks por PID: sin corridas paralelas sobre la misma fuente/tablero.
- Validador con exit code: la calidad de datos se puede exigir de forma automática.

## 3. Roadmap sugerido

1. **Retry + circuit breaker** en APIs y en SAP.
2. **Staging + swap atómico** de tablas (elimina el riesgo 3 y 4).
3. **Monitoreo de frescura** expuesto en Metabase (`freshness_check` ya existe).
4. **Backups automáticos** de PostgreSQL con retención.
5. **Alerta proactiva** (mail/chat) ante fallos o demoras usando el monitor.
6. **Tests** de transformadores locales por tablero.
7. **Métricas de impacto reales** para reemplazar las estimaciones de [Ahorro de Tiempo](Ahorro-de-Tiempo).
8. **Rotación periódica de credenciales** y auditoría de permisos.

## 4. Calidad del desarrollo

El repo define reglas operativas para humanos y agentes (`AGENTS.md`) con checklists:
- revisión de código (`code-guardian`) contra las reglas de oro (COPY, `CompanyDB`, locks, incremental, sin secretos),
- revisión de configuraciones (`config-guardian`) y del scheduler (`scheduler-auditor`),
- diagnóstico de logs y validación de datos bajo demanda.

Ese marco de trabajo es parte del activo: permite que el sistema evolucione rápido **sin perder
control ni calidad**.
