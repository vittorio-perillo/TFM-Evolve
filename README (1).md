# Datos de la Actividad 1

## Acceso a los originales

Los cinco originales utilizados en la Actividad 1 están versionados en [`data/raw/`](raw/) en `main`. Clona o descarga esa rama para obtenerlos y conserva los archivos sin modificar. El profesorado puede revisarlos con acceso al repositorio.

| Archivo en `data/raw/` | Contenido y campos principales |
|---|---|
| `RecipePredict_Audiovisual_v2_acumulado.csv` | Una fila por vídeo, con sonoridad en LUFS, brillo y saturación de 0 a 255, indicadores, anotaciones y tiempos de eventos en segundos. |
| `recipepredict_enlaces_pendientes_consolidado.numbers` | Inventario con una fila por vídeo, su enlace, canal y estado de análisis. El notebook lee la tabla `recipepredict_enlaces_pendientes_consolidado` de `Sheet 1`. |
| `rendimiento_diario.csv` | Una fila por vídeo y día, con recuentos `views` y `engagedViews`. |
| `retencion_d7.csv` | Una fila por vídeo y posición relativa, con `elapsedVideoTimeRatio`, `audienceWatchRatio` y `relativeRetentionPerformance`. |
| `shorts_y_d7.csv` | Una fila por vídeo, con duración en segundos, metadatos, fechas D7, recuentos `view_count_d7` y `engaged_views_d7` y campos de cobertura. Es también una entrada de diario y retención. |

El notebook audiovisual comprueba las huellas SHA-256 de sus dos entradas. La huella documentada de `shorts_y_d7.csv` es `6a3442f7072a291b0ddee96e5bbeea7d8803c8d546f7dd9416ba66cf03655c81`. Conservar `video_id` como texto al importar las tablas en SQL.

## Entorno y ejecución

Usa `main` y prepara el entorno con Python 3.12. La ejecución de las celdas desde una copia limpia, con IPython y Python 3.12, generó los seis CSV Silver previstos. [Dependencias](../requirements.txt)

Desde la raíz del repositorio, ejecuta estos comandos en PowerShell con Python 3.12 disponible como `python`.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd notebooks
jupyter notebook
```

En macOS o Linux, activa el entorno con `source .venv/bin/activate`. En Jupyter, selecciona el kernel de `.venv` y ejecuta las celdas de cada notebook de principio a fin. Si usas VS Code, selecciona el mismo intérprete como kernel y comprueba el directorio de trabajo según la tabla.

| Notebook | Directorio de trabajo | Salidas locales en `data/silver/` |
|---|---|---|
| [Audiovisual e inventario](../notebooks/01_recipepredict_actividad1.ipynb) | Raíz del repositorio o `notebooks/` | `audiovisual.csv` e `inventario.csv` |
| [Rendimiento diario y retención D7](../notebooks/01_limpieza_diario_retencion.ipynb) | `notebooks/` | `daily_performance_silver.csv`, `retention_d7_silver.csv` y `video_quality.csv` |
| [Shorts y totales D7](../notebooks/01_limpieza_shorts.ipynb) | Raíz del repositorio o `notebooks/` | `shorts_y_d7_silver.csv` |

Cada notebook lee los originales de `data/raw/` y guarda sus salidas localmente. Diario y retención usan `shorts_y_d7.csv` como entrada. Shorts guarda automáticamente el CSV validado en memoria en su última celda. Si `shorts_y_d7_silver.csv` ya existe, mueve o renombra esa copia antes de regenerarla.

El notebook audiovisual genera resúmenes agregados en `docs/evidencias/audiovisual/` y el detalle privado de cobertura por vídeo en `data/evidencias/audiovisual/`. Git incluye los cinco originales y excluye otros archivos en `data/raw/`, además de las salidas en `data/silver/` y `data/evidencias/`. [Memoria de la Actividad 1](../docs/entregas/01_python.md) · [Reglas de exclusión](../.gitignore)
