# RecipePredict AI · Actividad 1 de EVOLVE

## 1. Proyecto y objetivo

RecipePredict AI es la propuesta de la Actividad 0 para ayudar a creadores de contenido gastronómico a estimar el rendimiento de un vídeo antes de publicarlo. Esta actividad explora una muestra real de YouTube Shorts, diagnostica su calidad y prepara tablas Silver por fuente para SQL. D7 designa los siete días naturales incluidos entre el inicio y el fin de la ventana registrada para cada vídeo. [Propuesta de producto](00_ideas.md)

La duración, el título, el tipo de plato y las características de imagen, audio y contenido son posibles variables de entrada si están disponibles antes de publicar. Las visualizaciones, las visualizaciones con interacción, la retención y los indicadores de cobertura se conocen después y sirven para medir o auditar el rendimiento. Para estudiar una predicción D7 comparable hacen falta más vídeos, un criterio de captura verificable y una definición uniforme de la métrica objetivo.

## 2. Fuentes, acceso y condiciones de uso

El análisis parte de ficheros locales ya obtenidos. La fecha de entrega de las copias al equipo y el procedimiento completo de extracción quedan pendientes de documentar cuando no constan en la tabla. La cobertura geográfica de la audiencia y el retraso de disponibilidad de las métricas tampoco están acreditados para la muestra. [Acceso y archivos exactos](../../data/README.md)

| Fuente | Procedencia, acceso y formato | Cobertura y actualización | Granularidad y variables principales |
|---|---|---|---|
| Anotaciones audiovisuales | CSV UTF-8 del equipo en el paquete privado de la muestra. La trazabilidad registra una captura de API el 24/11/2026 y el análisis audiovisual del 30/11/2026. | Corte puntual de 71 vídeos de dos canales, sin periodo de publicación ni frecuencia de actualización acreditados. | Una fila por `video_id`. Brillo y saturación de 0 a 255, sonoridad en LUFS, eventos en segundos, indicadores 0/1 y anotaciones de texto e imagen. |
| Inventario audiovisual | Fichero Numbers consolidado por el equipo, disponible en el mismo paquete privado. | Corte de 102 vídeos de los mismos dos canales. La frecuencia y el periodo de publicación no constan. | Una fila por `video_id`, con enlace, canal y estado declarado del análisis. |
| Shorts y totales D7 | CSV local que atribuye 78 filas a YouTube Data API `videos.list` y 22 a YouTube Data API junto con YouTube Analytics. Los informes de Analytics requieren autorización mediante OAuth. [YouTube Data API](https://developers.google.com/youtube/data/reference/rest/v3/videos/list) · [YouTube Analytics](https://developers.google.com/youtube/analytics/reference/reports/query) | Dos canales en periodos distintos. El grupo de 78 vídeos se publicó entre el 03/01/2025 y el 16/11/2026, con instantánea del 24/11/2026 UTC. El de 22 se publicó entre el 19/04/2022 y el 08/12/2024, con instantánea del 25/11/2026 UTC. La cadencia de captura y el cálculo de los totales D7 quedan por confirmar. | Una fila por `video_id`. Incluye metadatos, anotaciones, duración en segundos, recuentos D7, fechas y trazabilidad. |
| Rendimiento diario | CSV local de métricas diarias de YouTube con fechas de consulta a la API. El notebook utiliza el CSV de Shorts para recuperar los límites y los totales D7. | 100 vídeos de dos canales, con observaciones diarias dentro y fuera de D7. La frecuencia de extracción y las consultas originales quedan por acreditar. | Una fila por vídeo y fecha, con recuentos de visualizaciones y visualizaciones con interacción. |
| Retención D7 | CSV local de curvas de YouTube. El notebook usa el CSV de Shorts para comprobar las fechas y recuperar la duración. | Curvas para 97 de los 100 vídeos de referencia. Se han comprobado las fechas de la ventana D7 en las filas disponibles. La frecuencia de extracción queda por acreditar. | Una fila por vídeo y posición relativa dentro del vídeo, con ratios de audiencia y de retención relativa. |

El equipo declara acceso autorizado a datos de creadores colaboradores para la parte audiovisual. Está pendiente acreditar el alcance de las autorizaciones y condiciones aplicables al análisis, la transformación, la conservación, la redistribución y la eventual publicación de muestras. Los análisis de Shorts, diario y retención parten de copias locales cuya autorización de origen queda por documentar. [Condiciones de YouTube](https://www.youtube.com/t/terms) · [Condiciones de las API](https://developers.google.com/youtube/terms/api-services-terms-of-service) · [Políticas para desarrolladores](https://developers.google.com/youtube/terms/developer-policies)

Los identificadores, enlaces, textos libres y transcripciones pueden identificar vídeos, canales o personas. Las copias de datos y el detalle por vídeo se gestionan por la vía autorizada del equipo. Si el alcance de uso de la muestra no se acredita, la alternativa prevista es obtener una exportación de un canal cuyo titular autorice y documente el análisis y la revisión, con una ventana D7 comparable.

## 3. EDA, diagnóstico y limpieza

### Audiovisual e inventario

El inventario marca 102 vídeos como analizados. El cruce por `video_id` encuentra 71 en el CSV audiovisual (69,6 %). El canal con más vídeos aporta 49 de 80 y concentra los 31 pendientes. El segundo aporta 22 de 22. Todos los vídeos del CSV están en el inventario.

El gancho textual tiene 27 ausencias, la transcripción 24 y el ingrediente principal 20. El gráfico por tipo de plato muestra 27 platos principales y 14 sándwiches o hamburguesas. Cuatro vídeos carecen de categoría. La sonoridad se sitúa entre −32,3 y −7,2 LUFS y se conserva todo el intervalo observado.

La limpieza recorta espacios, normaliza valores vacíos y `NA`, conserva los ceros y mantiene las ausencias sin imputación. Convierte indicadores, recuentos y mediciones a tipos numéricos y normaliza los campos JSON. Valida claves únicas, correspondencia entre URL e identificador, indicadores 0/1, recuentos no negativos, escala de color y tiempos dentro de la duración registrada. Las dos fuentes conservan sus dimensiones y sus recuentos de nulos por columna tras interpretar los marcadores de ausencia. [Notebook y evidencias audiovisuales](../../notebooks/01_recipepredict_actividad1.ipynb)

### Rendimiento diario

El original contiene 4.772 filas de 100 vídeos. No se hallaron nulos, duplicados por vídeo y día, recuentos negativos ni visualizaciones con interacción superiores a las visualizaciones. Las fechas estaban en texto. Se identificaron 528 filas dentro de D7 y 4.244 fuera mediante la diferencia entre el día observado y `inicio_d7`. Solo 15 vídeos tenían los siete días en el CSV original. En la muestra con D7 cerrado, las medianas de visualizaciones con interacción son más altas en los días 0 y 1 del gráfico por canal.

El notebook convierte las fechas, retira las fechas de consulta redundantes, normaliza nombres y marca la pertenencia a D7 con `in_d7_window`. El contraste con los acumulados coincidió en 98 vídeos con filas observadas y detectó un vídeo sin filas D7 cuyo total era cero. Esta comprobación sustenta el relleno con cero de 171 días ausentes en las ventanas cerradas. Las nuevas filas se identifican con `is_filled`. Se conservan las filas fuera de D7 y queda sin rellenar la ventana sin acumulado oficial.

Silver pasa los controles de clave única por vídeo y fecha, ausencia de nulos y coherencia de recuentos. Los 99 vídeos con cierre tienen siete días y sus sumas coinciden con ambos totales D7 de referencia. [Notebook de rendimiento diario y retención](../../notebooks/01_limpieza_diario_retencion.ipynb)

### Retención D7

El original contiene 9.676 puntos sin nulos ni filas duplicadas. Hay 96 vídeos con 100 puntos, uno con 76 y tres sin curva. Los tres vídeos sin curva tienen 0, 6 y 8 visualizaciones. Que el bajo volumen explique las ausencias es una hipótesis del notebook. La curva media por canal muestra su mayor caída en el primer 20 % del vídeo. Se conservan los 1.090 puntos con ratio de audiencia superior a 1, compatibles con repeticiones.

Se comprueba que las fechas de retención coinciden con la ventana de Shorts antes de retirar las dos columnas redundantes. Se normalizan los nombres, se redondean ratios y se añade `video_second` a partir de la posición relativa y la duración. Las curvas ausentes o incompletas se mantienen y se identifican en `video_quality.csv`, que tiene una fila por cada uno de los 100 vídeos. Silver conserva los 9.676 puntos y pasa los controles de unicidad por vídeo y posición, rangos y ausencia de nulos. [Notebook de rendimiento diario y retención](../../notebooks/01_limpieza_diario_retencion.ipynb)

### Shorts y totales D7

La muestra tiene 100 vídeos de dos canales. La duración mediana es de 76 segundos y la mediana de visualizaciones D7 es de 828 entre los 99 vídeos con ese dato. Los histogramas y frecuencias del notebook muestran el predominio de los vídeos con cuatro a seis días observados y del estilo con voz en off. El máximo de 3.553 visualizaciones supera el umbral intercuartílico y se conserva como plausible.

Se estandarizan 11 nombres y se convierten cuatro columnas de fechas. Se retiran seis variables técnicas o de procedencia visual con un 98–99 % de nulos y `missing_reason`, que explica las ausencias técnicas retiradas. Se conservan las ausencias justificadas, por ejemplo, en descripción, idioma de narración y eventos que no aparecen en el vídeo.

Se comprueban las claves, las categorías, los rangos, las listas JSON y la coherencia de los siete días de cada ventana. De los 85 vídeos con filas diarias ausentes, 84 figuran como verificados por acumulado y uno tiene el cierre sin confirmar y ambas métricas D7 nulas. Se mantienen los ceros de un vídeo sin filas diarias y siete anotaciones de llamadas a la acción con posición `ninguna`, pendientes de aclaración. Hay 14 inicios D7 un día anteriores a la fecha de publicación registrada. Los cortes horarios ensayados son compatibles con los desfases, pero la zona de origen está por confirmar y se conservan las fechas. [Notebook de Shorts y validaciones](../../notebooks/01_limpieza_shorts.ipynb)

## 4. Comparación antes y después

| Tabla | Original (filas × columnas) | Silver (filas × columnas) | Resultado del control |
|---|---:|---:|---|
| Audiovisual | 71 × 30 | 71 × 30 | Claves únicas, sin pérdida de filas y con los mismos nulos por columna. |
| Inventario | 102 × 5 | 102 × 5 | Claves únicas y cero nulos. Se mantienen los 31 vídeos sin fila audiovisual. |
| Rendimiento diario | 4.772 × 7 | 4.943 × 8 | Cero claves duplicadas y cero nulos. Las 171 filas añadidas se marcan. |
| Retención D7 | 9.676 × 7 | 9.676 × 6 | Cero claves duplicadas y cero nulos en los puntos disponibles. Siguen disponibles 97 curvas. |
| Shorts | 100 × 93 | 100 × 86 | Cero claves duplicadas. Los nulos pasan de 722 en 17 columnas a 108 en 10. |

En Shorts, los 614 nulos menos corresponden a las siete columnas retiradas. El notebook comprueba en memoria que la relectura del CSV y la conversión de fechas conservan los valores, los nulos, los tipos y el orden. La última celda guarda ese mismo CSV en `data/silver/shorts_y_d7_silver.csv`. [Comparación de Shorts](../../notebooks/01_limpieza_shorts.ipynb)

## 5. Reproducción y conclusiones de viabilidad

Los tres notebooks leen las copias autorizadas en `data/raw/` y escriben sus tablas Silver en `data/silver/`. El notebook de diario y retención usa el CSV original de Shorts para consultar las ventanas y los totales D7. La guía detalla los archivos de entrada, el entorno común, el directorio de trabajo y las salidas de cada notebook. [Guía de datos](../../data/README.md) · [Dependencias](../../requirements.txt)

Las tablas ofrecen una base para la siguiente actividad de SQL. `video_id` permite enlazar las fuentes después de verificar la cobertura, las fechas y la procedencia. La observación por vídeo, por día y por punto de curva exige conservar las claves de cada tabla. La cobertura audiovisual es desigual entre canales y parte de copias comprimidas. En Shorts, los dos canales corresponden a periodos y procedencias diferentes. El cambio de conteo de visualizaciones de 2025 y la falta de trazabilidad de los acumulados limitan su comparabilidad. [Historial de YouTube Analytics y Reporting](https://developers.google.com/youtube/analytics/revision_history#march_26_2025)

El alcance inicial viable es preparar y estudiar un historial de YouTube con procedencia acreditada y acceso controlado. Para evaluar el rendimiento predictivo quedan por acreditar los permisos de uso, confirmar la extracción y definición de D7, y ampliar la muestra comparable. Para la entrega queda pendiente acordar con el profesorado una vía autorizada de revisión de los datos. El enunciado de EVOLVE (versión 3, páginas 6–9) indica entregar en Classroom el enlace al repositorio completo.
