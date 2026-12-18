# Validación e Integridad de Datos

`main_validador.py` (886 líneas) es el **validador forense** del sistema: responde a la pregunta
"¿los datos que hay en PostgreSQL son exactamente los que están en el origen?".

## Qué hace

```text
   Origen (SAP HANA / Google Sheets / API)          Destino (PostgreSQL)
   ────────────────────────────────────────          ────────────────────
   SELECT COUNT(*)  ──────────── compara ─────────── SELECT COUNT(*)
   SELECT SUM(columna numérica) ─ compara ────────── SELECT SUM(columna)
                                   │
                                   ▼
                     ¿Diferencia < 0,01 % ?
                       ├─ Sí → OK
                       └─ No → reporta detalle y EXIT 1
```

1. Obtiene datos frescos desde la fuente real (no confía en la copia intermedia).
2. Calcula **conteos** y **sumas de columnas numéricas**.
3. Compara contra PostgreSQL con una **tolerancia de 0,01 %**.
4. Reporta discrepancias con detalle de columna y empresa/fuente.
5. Devuelve **exit code 1** si la diferencia supera la tolerancia (apto para cron/CI).

## Uso

```bash
python main_validador.py ventas      # SAP vs PostgreSQL (por empresa)
python main_validador.py finanzas    # Google Sheets vs PostgreSQL
python main_validador.py <tablero>   # validación general del tablero
```

## Por qué importa

| Sin validación | Con validación |
|---|---|
| Un error de mapeo o un corte de red deja datos incompletos y nadie lo nota | El cierre falla ruidosamente (exit 1) y se investiga |
| Cambios en queries SAP o columnas rompen los tableros en silencio | La regresión se detecta en la corrida siguiente |
| La confianza en los números depende de la persona | La confianza se automatiza |

## Garantías transaccionales complementarias

- **La carga** se hace con `COPY FROM STDIN` dentro de `engine.begin()`: o entra todo el bloque,
  o no entra nada (rollback).
- **Cada bloque** de API (DEPC/Siomaa) tiene su propia transacción: un fallo revierte solo ese rango.
- **`sync_database_tables()`** elimina tablas que ya no están en `config.json` para que no queden
  datos huérfanos (ver precauciones en [Riesgos](Riesgos-y-Roadmap)).
- **Locks** impiden que dos ejecuciones escriban a la vez.

## Alcance de la validación

- Cubre **SAP** (por empresa) y **Google Sheets**; los pipelines de API/SQL también reportan
  sus propios controles.
- Es comparación de magnitudes (COUNT/SUM) con tolerancia — no reemplaza un test byte a byte,
  pero detecta la gran mayoría de pérdidas o duplicaciones.
