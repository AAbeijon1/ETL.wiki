# Tableros

Catálogo de los **36 tableros** definidos en `tableros/<nombre>/config.json`.

Cada tablero declara sus fuentes y queries; si necesita lógica de negocio propia agrega un `transformer.py` local que se aplica después de la transformación global.

Leyenda: **SAP** = queries en el Query Manager de HANA · **Sheets** = hojas de Google · **Siomaa** = API de patentamientos · **DEPC** = API de pedidos · **SQLSrv** = SQL Server · **SQLite** = archivo local · **Inc** = queries con `lookback_days` · **Transf** = transformer local.

| Tablero | SAP | Sheets | Siomaa | DEPC | SQLSrv | SQLite | Inc | Transf |
|---|--:|--:|--:|--:|--:|--:|--:|:--:|
| `ameller` | 5 | — | — | — | 1 | — | — | ✔ |
| `asignaciones` | 1 | — | — | — | — | — | — | ✔ |
| `asignaciones_magny` | — | — | — | — | — | — | — | ✔ |
| `asignaciones_repuestos` | — | — | — | — | — | — | — | — |
| `auditoria` | 21 | — | — | — | — | — | — | ✔ |
| `bicicletas` | 10 | — | — | — | — | — | 1 | ✔ |
| `bicicletas_datos` | 10 | — | — | — | — | — | — | — |
| `biciscargapedidos` | 1 | — | — | — | — | — | — | ✔ |
| `calidad` | 4 | — | — | — | — | — | 1 | — |
| `carros` | — | — | — | 1 | — | — | — | ✔ |
| `comex` | 5 | — | — | — | — | — | 4 | ✔ |
| `compras` | 3 | — | — | — | — | — | — | ✔ |
| `contables` | 24 | 1 | 3 | 1 | — | — | 5 | ✔ |
| `control_stock` | 1 | — | — | — | — | — | — | — |
| `crediticios` | 4 | — | — | — | — | — | — | ✔ |
| `dario_gomez` | 6 | — | 1 | — | — | — | 2 | — |
| `gestion_ventas_repuestos` | — | — | — | — | — | — | — | — |
| `gestioncompras` | 3 | — | — | — | — | — | — | ✔ |
| `imrp` | — | — | — | — | 1 | — | — | — |
| `javi` | — | — | — | — | — | — | — | ✔ |
| `lys` | 4 | — | — | — | — | — | 2 | ✔ |
| `maestros` | 13 | — | — | — | — | — | — | — |
| `pendientes_entrega_motos_jt` | — | — | — | — | — | — | — | — |
| `pendientes_repuestos` | — | — | — | — | — | — | — | — |
| `repuestos` | 5 | — | — | — | — | — | — | ✔ |
| `series_retenidas_y_en_proceso` | 1 | — | — | — | — | — | — | ✔ |
| `siomaa` | — | — | 1 | — | — | — | 1 | ✔ |
| `siomaavs` | — | — | 1 | — | — | — | 1 | ✔ |
| `stockmotos` | — | — | — | — | — | — | — | ✔ |
| `tiers` | 2 | — | 1 | — | — | — | 2 | ✔ |
| `transporteplanta` | 1 | — | — | — | — | — | — | ✔ |
| `transportes` | 12 | 1 | — | — | 2 | 9 | 3 | — |
| `unificacion` | 1 | — | — | — | — | — | — | ✔ |
| `vendedores` | 5 | — | — | — | — | — | — | ✔ |
| `ventas` | 7 | — | — | — | — | — | 1 | ✔ |
| `vinnes` | 1 | — | — | — | — | — | 1 | — |
| **Total (36)** | **150** | **2** | **7** | **2** | **4** | **9** | **24** | **24 tableros** |

## Cobertura por fuente

| Fuente | Tableros que la usan | Operaciones configuradas |
|---|---:|---:|
| SAP HANA | 25 | 150 |
| Google Sheets | 2 | 2 |
| Siomaa API | 5 | 7 |
| DEPC API | 2 | 2 |
| SQL Server | 3 | 4 |
| SQLite | 1 | 9 |
| Transformer local | 24 tableros | — |

## Formato de un `config.json`

```json
{
  "use_checkpoint": true,
  "queries": [
    {
      "query": "Reporte de Gestión Ventas",
      "table_name": "reporte_gestion_ventas",
      "incremental": {"lookback_days": 2}
    }
  ],
  "google_sheets": [{"document_id": "ID_DEL_SPREADSHEET"}],
  "siomaa_queries": [{"name": "Patentamientos", "endpoint": "Patentamientos", "incremental": true, "lookback_days": 1}]
}
```

Más detalle por tablero en `docs/tablero-*.md` del repositorio.
