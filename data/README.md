# Datos de la Actividad 1

Esta guía explica cómo obtener los datos originales, cómo ejecutar los tres pipelines de limpieza y dónde queda la capa Silver. El análisis, las fichas de fuentes y las decisiones de limpieza están en la [entrega de la Actividad 1](../docs/entregas/01_python.md).

## Estructura

| Carpeta | Contenido | En el repositorio |
| --- | --- | --- |
| `data/raw/` | Originales sin modificar | Solo los dos originales audiovisuales (ver [Versionado](#versionado)) |
| `data/silver/` | Datos limpios por fuente, entrada de SQL | Solo los dos Silver audiovisuales |
| `data/evidencias/audiovisual/` | Cobertura individual por vídeo, de uso interno | No |
| `docs/evidencias/audiovisual/` | Evidencias agregadas que se pueden compartir | Sí |

## Datos originales

Las cinco entradas son cortes puntuales. Los archivos no acreditan por sí mismos la frecuencia de actualización ni la cobertura geográfica; las fichas de la entrega documentan lo verificado y lo pendiente. Las huellas SHA-256 identifican cada original. Volver a guardar un archivo con otra aplicación (por ejemplo, Excel) puede cambiar su huella.

| Archivo en `data/raw/` | Fuente | Una fila es | Dimensiones | SHA-256 |
| --- | --- | --- | ---: | --- |
| `shorts_y_d7.csv` | Metadatos, métricas D7 y anotaciones de contenido de cada Short. YouTube Data API (78 vídeos) y YouTube Data API + YouTube Analytics (22 vídeos), según `data_source`. | Un vídeo | 100 × 93 | `6a3442f7072a291b0ddee96e5bbeea7d8803c8d546f7dd9416ba66cf03655c81` |
| `rendimiento_diario.csv` | Visualizaciones (`views`) y visualizaciones con interacción (`engagedViews`) por día. | Un vídeo en un día | 4772 × 7 | `c741d2e1629f5efbf8fff3ba210fee241220e5e93815779b6eefd41d8b5f9b61` |
| `retencion_d7.csv` | Curva de retención de la ventana D7 (`audienceWatchRatio` y `relativeRetentionPerformance` en cada 1 % del vídeo). | Un vídeo en un punto de la curva | 9676 × 7 | `16837bf994ff21c151a2d19c7508b793c98e97d625159f30aea13c471a93f770` |
| `RecipePredict_Audiovisual_v2_acumulado.csv` | Exportación audiovisual del equipo (CSV UTF-8). La trazabilidad registra una captura de API el 24/11/2026 y el análisis audiovisual del 30/11/2026. | Un vídeo | 71 × 30 | `7a1c8b7abd20a820f6950a84e17085be56041b492d9f3201df4fbf720210da26` |
| `recipepredict_enlaces_pendientes_consolidado.numbers` | Inventario de dos canales. Se lee la tabla `recipepredict_enlaces_pendientes_consolidado` de *Sheet 1*. Incluye canal, enlace y estado por vídeo. | Un vídeo | 102 × 5 | `834a5a8c895176ad33c6555d99f75e99320fc4809dc12676deeb31e95433918b` |

`rendimiento_diario.csv` y `retencion_d7.csv` usan los nombres de métricas de la API de YouTube Analytics; el procedimiento exacto de extracción queda pendiente de documentar.

### Cómo obtenerlos

- Los originales se solicitan al equipo. Los audiovisuales también están en el paquete privado `RecipePredict_datos_locales.zip`: para una prueba desde cero basta con extraer su subcarpeta `data/raw/`. Las autorizaciones comunicadas corresponden a datos de creadores colaboradores, y queda por documentar su alcance para redistribuir transcripciones, identificadores y enlaces.
- La vía de acceso del profesorado a los originales que no están en el repositorio debe acordarse antes de la entrega.
- La reproducción comienza en los archivos ya extraídos y no requiere credenciales de YouTube.
- `shorts_y_d7.csv` empieza con una marca BOM de UTF-8 que forma parte de su huella. Algunas herramientas la eliminan al copiar o adjuntar el archivo; en ese caso el contenido es el mismo pero la huella cambia.

## Entorno

Con Python 3.12, desde la raíz del repositorio:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

En Linux y macOS: `python3.12 -m venv .venv` y `.venv/bin/python -m pip install -r requirements.txt`. Si Python 3.12 proviene de Astral, localizarlo con `py -0p` y crear el entorno con `& 'RUTA_COMPLETA_AL_PYTHON_3.12.exe' -m venv .venv`. La carpeta `.venv/` está excluida de Git.

## Ejecución

En VS Code, abrir cada notebook de `notebooks/` con el kernel del entorno, reiniciarlo y pulsar **Ejecutar todo**. El orden importa porque el notebook de rendimiento diario y retención lee `data/raw/shorts_y_d7.csv`:

| Orden | Notebook | Entradas | Salidas |
| ---: | --- | --- | --- |
| 1 | [`01_limpieza_shorts.ipynb`](../notebooks/01_limpieza_shorts.ipynb) | `shorts_y_d7.csv` | `shorts_y_d7_silver.csv` |
| 2 | [`01_limpieza_diario_retencion.ipynb`](../notebooks/01_limpieza_diario_retencion.ipynb) | `rendimiento_diario.csv`, `retencion_d7.csv`, `shorts_y_d7.csv` | `daily_performance_silver.csv`, `retention_d7_silver.csv`, `video_quality.csv` |
| 3 | [`01_limpieza_audiovisual.ipynb`](../notebooks/01_limpieza_audiovisual.ipynb) | Los dos originales audiovisuales | `audiovisual.csv`, `inventario.csv` y las evidencias |

Los notebooks deben ejecutarse con la carpeta `notebooks/` como directorio de trabajo, que es la opción por defecto de VS Code. Cada ejecución completa sobrescribe sus salidas y nunca modifica `data/raw/`.

Comprobaciones esperadas al terminar:

- Shorts: Silver de 100 × 86, 108 celdas nulas y 25 controles superados.
- Rendimiento diario: 4943 filas (4772 originales y 171 días rellenados con cero) y totales D7 coincidentes con el oficial en los vídeos con la semana cerrada.
- Retención: 9676 puntos de 97 vídeos, sin filas añadidas ni eliminadas.
- Audiovisual: 71 coincidencias, 31 vídeos del inventario sin fila audiovisual y ninguno ausente en el inventario.

## Capa Silver

| Archivo en `data/silver/` | Una fila es | Clave única | Dimensiones |
| --- | --- | --- | ---: |
| `shorts_y_d7_silver.csv` | Un vídeo | `video_id` | 100 × 86 |
| `daily_performance_silver.csv` | Un vídeo en un día | `video_id`, `date` | 4943 × 8 |
| `retention_d7_silver.csv` | Un vídeo en un punto de la curva | `video_id`, `elapsed_ratio` | 9676 × 6 |
| `video_quality.csv` | Un vídeo, con el estado de sus datos diarios y de retención | `video_id` | 100 × 7 |
| `audiovisual.csv` | Un vídeo con anotaciones audiovisuales | `video_id` | 71 × 30 |
| `inventario.csv` | Un vídeo del inventario del equipo | `video_id` | 102 × 5 |

Variables principales:

- **Shorts:** `view_count_d7` y `engaged_views_d7` (rendimiento en los siete primeros días), `duration_seconds`, título, descripción y anotaciones de contenido, y los campos de cobertura `status_d7`, `days_observed` y `verification_status_d7`.
- **Rendimiento diario:** `views` y `engaged_views` por día, `days_since_publish`, `in_d7_window` (el día cae en los días 0 a 6 desde el inicio de D7) e `is_filled` (día sin fila en el original, rellenado con cero).
- **Retención:** `elapsed_ratio` (fracción del vídeo), `video_second`, `audience_watch_ratio` (puede superar 1 por las repeticiones en bucle) y `relative_retention`.
- **Calidad por vídeo:** `d7_window_closed`, `d7_days_original`, `d7_days_filled`, `retention_points` y `retention_curve_complete`, para filtrar los vídeos aptos en cada análisis.
- **Audiovisual:** brillo y saturación en escala de 0 a 255, eventos en segundos, sonoridad en LUFS, indicadores 0/1 y recuentos enteros. La transcripción disponible se conserva como lista JSON y la trazabilidad como objeto JSON.
- **Inventario:** canal, enlace y estado de análisis por vídeo; el estado original se conserva para contrastarlo con la cobertura real.

Todos los CSV usan UTF-8, coma como separador, punto decimal y celdas vacías para nulos. `video_id` debe importarse como texto respetando mayúsculas y minúsculas. Los nombres de las columnas siguen el formato snake_case en inglés; algunos valores categóricos siguen en español (por ejemplo, `faltan_filas`).

`data/evidencias/audiovisual/cobertura_por_video.csv` permite localizar los casos discrepantes en el entorno privado. Los resultados agregados se regeneran en `docs/evidencias/audiovisual/`.

## Versionado

`.gitignore` excluye `data/raw/` y `data/silver/`. Los cuatro archivos audiovisuales (dos originales y dos Silver) se subieron antes de esa regla y siguen versionados. Que se mantengan en el repositorio, con la justificación correspondiente en la ficha de la fuente, o se retiren del seguimiento es una decisión pendiente del equipo. `.gitattributes` conserva `data/raw/` byte a byte para que las huellas SHA-256 no cambien.
