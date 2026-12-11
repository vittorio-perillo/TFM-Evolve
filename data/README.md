# Datos de la Actividad 1

## Acceso a los originales

Solicitar al equipo las copias autorizadas de la muestra, conservar los archivos sin modificar y colocarlos en `data/raw/`. Los dos originales audiovisuales se identifican en la documentación del equipo como parte de `RecipePredict_datos_locales.zip`. Para Shorts, rendimiento diario y retención, solicitar los CSV de las ejecuciones documentadas. La reproducción comienza con esos archivos y no requiere credenciales de YouTube. El acceso de revisión del profesorado queda por acordar.

| Archivo en `data/raw/` | Contenido y campos principales |
|---|---|
| `RecipePredict_Audiovisual_v2_acumulado.csv` | Una fila por vídeo, con sonoridad en LUFS, brillo y saturación de 0 a 255, indicadores, anotaciones y tiempos de eventos en segundos. |
| `recipepredict_enlaces_pendientes_consolidado.numbers` | Inventario con una fila por vídeo, su enlace, canal y estado de análisis. El notebook lee la tabla homónima de `Sheet 1`. |
| `rendimiento_diario.csv` | Una fila por vídeo y día, con recuentos `views` y `engagedViews`. |
| `retencion_d7.csv` | Una fila por vídeo y posición relativa, con `elapsedVideoTimeRatio`, `audienceWatchRatio` y `relativeRetentionPerformance`. |
| `shorts_y_d7.csv` | Una fila por vídeo, con duración en segundos, metadatos, fechas D7, recuentos `view_count_d7` y `engaged_views_d7` y campos de cobertura. Es también una entrada de diario y retención. |

El notebook audiovisual comprueba las huellas SHA-256 de sus dos entradas. La huella documentada de `shorts_y_d7.csv` es `6a3442f7072a291b0ddee96e5bbeea7d8803c8d546f7dd9416ba66cf03655c81`. Conservar `video_id` como texto al importar las tablas en SQL.

## Entorno y ejecución

Desde la raíz del repositorio, crear y activar un entorno virtual con `python -m venv .venv` e instalar las librerías con `python -m pip install -r requirements.txt`. Seleccionar ese entorno como kernel de Jupyter. Las versiones de Python registradas en origen son 3.12 para audiovisual, 3.15.2 para diario y retención y 3.15.0 para Shorts. Las versiones fijadas en el archivo de dependencias proceden de la rama audiovisual. La memoria de Shorts registra pandas 3.0.6 y Matplotlib 3.11.2 en su entorno de origen. [Dependencias](../requirements.txt)

| Notebook | Directorio de trabajo | Salidas locales en `data/silver/` |
|---|---|---|
| [Audiovisual e inventario](../notebooks/01_recipepredict_actividad1.ipynb) | Raíz del repositorio o `notebooks/` | `audiovisual.csv` e `inventario.csv` |
| [Rendimiento diario y retención D7](../notebooks/01_limpieza_diario_retencion.ipynb) | `notebooks/` | `daily_performance_silver.csv`, `retention_d7_silver.csv` y `video_quality.csv` |
| [Shorts y totales D7](../notebooks/01_limpieza_shorts.ipynb) | Raíz del repositorio o `notebooks/` | `shorts_y_d7_silver.csv`, con el paso de guardado de abajo |

Ejecutar cada notebook desde el principio y en orden. Los notebooks de audiovisual y de diario/retención guardan sus salidas. En Shorts, después de la validación del CSV en memoria, guardar `silver_csv` en la misma sesión de Python. El modo `xb` protege un archivo existente frente a sobrescrituras.

```python
from pathlib import Path

silver_path = Path(raw_path).resolve().parent.parent / "silver" / "shorts_y_d7_silver.csv"
silver_path.parent.mkdir(exist_ok=True)
with silver_path.open("xb") as silver_file:
    silver_file.write(silver_csv.encode("utf-8"))
```

El notebook audiovisual genera los resúmenes agregados en `docs/evidencias/audiovisual/` y el detalle privado de cobertura por vídeo en `data/evidencias/audiovisual/`. Los originales, las salidas Silver y ese detalle privado se excluyen del control de versiones. [Memoria de la Actividad 1](../docs/entregas/01_python.md) · [Reglas de exclusión](../.gitignore)
