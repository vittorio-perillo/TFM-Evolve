# RecipePredict AI · Actividad 1 · Análisis audiovisual

[Notebook ejecutado](../../notebooks/01_recipepredict_actividad1.ipynb) · [Fuentes y reproducción](../datos_audiovisual.md) · [Resultados de validación](../evidencias/audiovisual/resumen.json)

## Pregunta y alcance

¿Qué parte del inventario de Shorts de cocina dispone de anotaciones audiovisuales para evaluar posibles predictores del rendimiento? Comparamos la presencia de cada vídeo en dos fuentes y preparamos una tabla por fuente para SQL. Esta contribución cubre la información audiovisual y el inventario del equipo.

## Calidad y cobertura

| Fuente | Filas × columnas originales | Filas × columnas Silver | Claves repetidas | Filas eliminadas |
| --- | ---: | ---: | ---: | ---: |
| Audiovisual | 71 × 30 | 71 × 30 | 0 | 0 |
| Inventario | 102 × 5 | 102 × 5 | 0 | 0 |

El inventario marca los 102 vídeos como analizados. El cruce por `video_id` confirma una fila audiovisual en 71 casos (69,6 %). El canal 1 aporta 49 de sus 80 vídeos y el canal 2, 22 de 22. Los 31 casos pendientes se concentran en el primer canal. Antes de repetir extracciones conviene comprobar si esos registros figuran en otra versión. Todos los vídeos del CSV tienen correspondencia en el inventario. [Cobertura por canal](../evidencias/audiovisual/cobertura_por_canal.csv)

Los valores vacíos y el marcador `NA` se normalizan como ausencias. El cero tiene significado propio en campos como el recuento de palabras. El gancho textual tiene 27 ausencias, la transcripción 24 y el ingrediente principal 20. Imputar texto introduciría contenido sin observar. El proceso conserva las ausencias y controla el tipo y el dominio de los valores disponibles. Comprueba los indicadores binarios, los recuentos, los límites temporales de los eventos, los campos JSON y la relación entre URL e identificador. Los dos perfiles documentan los cambios de tipo y los nulos antes y después. [Perfil audiovisual](../evidencias/audiovisual/perfil_audiovisual.csv) · [Perfil del inventario](../evidencias/audiovisual/perfil_inventario.csv)

## Exploración y viabilidad

![Frecuencia de tipos de plato y distribución de sonoridad](../evidencias/audiovisual/eda_audiovisual.png)

Hay 27 platos principales y 14 sándwiches o hamburguesas. Cuatro vídeos carecen de categoría. La sonoridad medida va de −32,3 a −7,2 LUFS. Se conserva ese intervalo porque el diagnóstico no aporta evidencia de error en los extremos. [Frecuencias](../evidencias/audiovisual/tipos_de_plato.csv) · [Estadísticos](../evidencias/audiovisual/resumen_numerico.csv)

La muestra permite cargar las dos tablas en SQL con una clave común. La cobertura desigual, el uso de copias comprimidas y las ausencias limitan la generalización. Para evaluar el rendimiento habrá que contrastar cada vídeo con las métricas de los primeros siete días y revisar la comparabilidad de sus ventanas de medición.
