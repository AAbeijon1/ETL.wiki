# Ahorro de Tiempo y Procesos

Esta página estima el **impacto operativo** del ecosistema ETL. Los números del inventario
(tableros, queries, tareas, frecuencia) salen del repositorio; los **ahorros son estimaciones**
con supuestos explícitos, porque no existe una medición formal de horas antes del ETL.
Se pueden recalcular cambiando los supuestos.

> **Base factual (verificada en el repo):**
> 36 tableros · 150 queries SAP · 4 sociedades · 70 tareas programadas · ≈ 2.134 ejecuciones/día
> · 12 tableros incrementales · 7 fuentes integradas · validador con tolerancia < 0,01 %.

---

## 1. Antes vs. después (procesos)

| Proceso | Sin el ETL (manual) | Con el ETL |
|---|---|---|
| Consolidar ventas/stock/compras de 4 sociedades SAP | Exportar de SAP cada query y pegar en planillas; 1 persona, varias horas/día | Automático, actualizado hasta cada 5 min |
| Actualizar 36 tableros de negocio | Cada responsable arma su reporte a mano | 36 tableros servidos desde PostgreSQL |
| Patentamientos (Siomaa, ~2 M registros) | Descarga/limpieza manual impracticable a esa escala | Batching API + carga incremental diaria |
| Pedidos DEPC con detalle | Copiar de la web / Excel y desanidar a mano | API por lotes + vista `_Detalle` lista para BI |
| Planillas de Google compartidas | Fuente de verdad frágil, versiones duplicadas | Ingesta automática con cache; PostgreSQL es la fuente |
| Validar que los números cerraron | Revisión visual, errores de copia frecuentes | Validador automático (COUNT/SUM, tolerancia 0,01 %) |
| Detectar si un proceso falló | Se descubre cuando el reporte está viejo | Scheduler + logs + monitor en tiempo real |

---

## 2. Estimación de tiempo ahorrado

**Supuestos (conservadores y editables):**
- S1: un tablero actualizado a mano lleva entre **15 y 30 min** de trabajo (buscar fuentes, exportar, pegar, revisar).
- S2: una query SAP manual (exportar, formatear, cargar) lleva **5–10 min**.
- S3: el sistema automatiza el **ciclo diario**; no cuento ganancias por mejor calidad ni por
  decisiones más rápidas (serían adicionales).

| Actividad automatizada | Cálculo | Horas/día evitadas (estimado) |
|---|---|---:|
| Update diario de los 36 tableros | 36 × 15–30 min | **9 – 18 h/día-persona** |
| Corrida completa de 150 queries × 4 sociedades (600 extracciones) | 600 × 5–10 min | **50 – 100 h** por ciclo (antes se hacía esporádicamente) |
| Patentamientos (2 M registros) | Inviable a mano; se hacía por muestreo | **No cuantificable** |
| Validación de cierres | 36 controles × 10 min | **6 h/día** |
| **Total conservador (update diario + validación)** | | **~15 – 24 h/día-persona** |

> Con una jornada laboral de 8 h, el orden de magnitud es **2–3 personas** dedicadas a tareas
> repetitivas que hoy se liberan para análisis. Es una estimación, no una medición de nómina.

---

## 3. Ahorro por latencia (frescura de datos)

| Proceso | Antes | Ahora |
|---|---|---|
| Contables (incremental) | Reporte del día anterior / semanal | **cada 5 min** (≈ 288 veces/día) |
| Sheets / stock / producción | Dependía de que alguien actualice | **cada 10–30 min** |
| Ventas, compras, comex, transportes, etc. | Manual | **cada 1 h** (43 tareas) |
| SAP full (histórico completo) | Puntual | **cada 8 h** |
| Siomaa full | Puntual | semanal + incremental diario |
| Total ejecuciones programadas | — | **≈ 2.134 por día** sin intervención |

El negocio deja de esperar a que "alguien pase el reporte": los tableros se refrescan solos.

---

## 4. Ahorro de procesos y riesgo operativo

| Vector | Impacto |
|---|---|
| **Eliminación de copiar/pegar** | Menos errores de transcripción; una sola fuente de verdad en PostgreSQL. |
| **Detección automática de faltantes** | El validador compara `SUM`/`COUNT` y corta con error si la diferencia ≥ 0,01 %. |
| **Sin solapamientos** | Locks por PID: una corrida no pisa a otra; si un proceso muere, el lock expira (15 min). |
| **Sin procesos colgados** | Timeout de 1 h por pipeline; el scheduler recupera al siguiente tick. |
| **Recuperación ordenada** | `start_etl.py` limpia locks huérfanos y resetea estado; `stop_etl.py` detiene todo. |
| **Escalabilidad del conocimiento** | 40 documentos + `AGENTS.md`: onboarding de devs/agentes en horas, no semanas. |
| **Costo de licencias** | Stack 100 % open-source (Python, PostgreSQL, cron, FastAPI) sobre un servidor. |
| **Menos planillas descentralizadas** | Google Sheets pasa de "base de datos improvisada" a insumo controlado. |

---

## 5. Cómo medirlo formalmente (próximos pasos sugeridos)

1. **Baseline de horas** con los responsables de cada tablero (cuánto tardaban antes).
2. **Panel de frescura**: `freshness_check` ya existe en el scheduler; exponerlo en Metabase.
3. **Tasa de éxito** por tarea desde los logs (`cron_*.log`) y el monitor.
4. **Costo evitado** = horas estimadas × costo hora + errores evitados.

> Regla de honestidad: mientras no exista (1) y (2), los valores de esta página son
> **estimaciones con supuestos**, no métricas medidas.
