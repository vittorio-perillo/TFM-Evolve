# Actividad 1 de EVOLVE — Fuentes de datos, EDA y limpieza con Python

**Proyecto** · RecipePredict AI  
**Fecha de revisión de la muestra local y de las referencias** · 4 de diciembre de 2026  
**Evidencias** · [Notebook de shorts](../../notebooks/01_limpieza_shorts.ipynb) · [Notebook de rendimiento diario y retención](../../notebooks/01_limpieza_diario_retencion.ipynb) · [Notebook audiovisual](../../notebooks/01_limpieza_audiovisual.ipynb) · [Guía de datos y ejecución](../../data/README.md) · Enunciado oficial de EVOLVE, págs. 6–9 (material del curso)

| Fuente | Pipeline | Responsable |
|---|---|---|
| Shorts y métricas D7 | [01_limpieza_shorts.ipynb](../../notebooks/01_limpieza_shorts.ipynb) | Adriana Ruiz González |
| Rendimiento diario y retención D7 | [01_limpieza_diario_retencion.ipynb](../../notebooks/01_limpieza_diario_retencion.ipynb) | Pablo Roldán Gómez |
| Análisis audiovisual e inventario | [01_limpieza_audiovisual.ipynb](../../notebooks/01_limpieza_audiovisual.ipynb) | Jorge Artiles Sánchez |

## 1. Idea candidata y continuidad con la Actividad 0

RecipePredict AI busca ayudar a creadores de contenido gastronómico a decidir qué características de un vídeo revisar antes de publicarlo. La propuesta relaciona características del contenido con su rendimiento histórico. La Actividad 1 se centra en los primeros siete días de los Shorts de YouTube, que es el alcance de la muestra disponible. El resultado de esta fase es una capa Silver por fuente para continuar en SQL. [Propuesta de la Actividad 0](00_ideas.md)

Respecto a la propuesta, el alcance se ha concretado en Shorts de YouTube en lugar de TikTok, YouTube e Instagram, en dos canales en lugar del historial de un solo creador y en la ventana D7 como medida del rendimiento. Estos cambios y su motivo están en el [registro de decisiones](../decisiones.md).

## 2. Datos necesarios y función de las variables

La muestra contiene **100 vídeos de dos canales**. `video_id` es la clave común de todas las fuentes y `channel_id` aporta el contexto del canal. La ventana D7 abarca siete fechas de calendario, incluidos `start_d7` y `end_d7`.

| Función | Variables principales | Disponibilidad y uso |
|---|---|---|
| Características candidatas | `duration_seconds` en segundos, `title` y `description` como texto, `explanation_style` y `hook_category` como etiquetas | Son candidatas para la fase predictiva si pueden reproducirse con la información disponible antes de publicar. Los textos registrados en la extracción pueden haber cambiado desde la publicación. |
| Características audiovisuales | Brillo y saturación, sonoridad en LUFS, tiempos de los primeros eventos, transcripción y anotaciones del contenido | Medidas sobre el propio vídeo, disponibles antes de publicar si se analiza el material. Cubren 71 de los 102 vídeos del inventario. |
| Rendimiento | `view_count_d7` y `engaged_views_d7` como recuentos registrados para D7 | Se conocen después de publicar. Sirven para evaluar el resultado. Queda por comprobar cómo se obtuvo cada métrica en ambos grupos. |
| Evolución del rendimiento | `views` y `engaged_views` por día; `audience_watch_ratio` en cada 1 % del vídeo | Permiten comprobar los totales D7 y estudiar cuándo se concentran las visualizaciones y en qué momento se abandona el vídeo. Se conocen después de publicar. |
| Cobertura y trazabilidad | `days_observed` en días, `days_missing_rows`, `status_d7`, `verification_status_d7`, `data_source`, `snapshot_extracted_at` y la tabla `video_quality` | Permiten auditar la ventana, la procedencia declarada y el momento de extracción. Se excluyen de las entradas de una predicción previa a la publicación. |

El diccionario de datos (referencia interna del proyecto) cubre por nombre 31 de las 86 columnas de Silver de shorts. Es una referencia parcial. Queda por documentar, entre otros campos, `engaged_views_d7`, `days_observed` y `days_missing_rows`, y confirmar el método de etiquetado de los dos canales. La [guía de datos](../../data/README.md) describe las variables principales de cada tabla Silver.

## 3. Fichas de fuentes, condiciones de uso y privacidad

**Acceso verificado.** Se dispone de copias locales de los cinco originales, identificadas por su huella SHA-256 en la [guía de datos](../../data/README.md). En `shorts_y_d7.csv`, el campo `snapshot_extracted_at` contiene dos fechas de extracción registradas, el 24 y el 25 de noviembre de 2026 en UTC. La fecha y el método de entrega de esas copias al equipo, así como la identidad de quien las preparó, están pendientes de confirmación.

### 3.1 Shorts y métricas D7

| Fuente o método | Origen, acceso y formato | Frecuencia, cobertura y granularidad | Evidencia pendiente |
|---|---|---|---|
| **YouTube Data API** | El CSV identifica 78 filas con `YouTube Data API videos.list`. YouTube ofrece un recurso en JSON por vídeo. El acceso a propiedades públicas puede usar una clave de API y determinados datos requieren OAuth. La respuesta original y los parámetros de consulta no constan en la evidencia local. [Referencia de videos.list](https://developers.google.com/youtube/data/reference/rest/v3/videos/list) | Un canal con vídeos publicados entre el 3 de enero de 2025 y el 16 de noviembre de 2026. La muestra registra una instantánea el 24 de noviembre de 2026. La clave de enlace es `video_id`. | Confirmar los campos de origen, el criterio de selección, la frecuencia de captura, el retraso y el procedimiento que produjo ambas métricas D7. |
| **YouTube Analytics** | El CSV identifica 22 filas con `YouTube Data API + YouTube Analytics`. Las consultas de informes requieren autorización mediante OAuth y devuelven resultados en JSON según las dimensiones y métricas solicitadas. [Referencia de reports.query](https://developers.google.com/youtube/analytics/reference/reports/query) | Un canal con vídeos publicados entre el 19 de abril de 2022 y el 8 de diciembre de 2024. La muestra registra una instantánea el 25 de noviembre de 2026. Analytics admite informes diarios con corte en la hora del Pacífico y la disponibilidad depende de las métricas consultadas. En el CSV, D7 está consolidado por vídeo. [Dimensiones temporales](https://developers.google.com/youtube/analytics/dimensions#Time_Periods) | Acreditar el acceso concedido, el informe utilizado, las métricas, la zona de corte, el desfase de disponibilidad y el paso de las filas diarias o acumulados al registro final por vídeo. |
| **Anotaciones de contenido y análisis audiovisual candidato** | `labels_source` registra reglas sobre título y descripción en 78 filas y está vacío en las otras 22. El notebook recoge comprobaciones manuales de casos concretos. Watch se contempla como método candidato para recuperar parte de las características técnicas si se dispone de material autorizado. [Justificación en el notebook](../../notebooks/01_limpieza_shorts.ipynb) | Anotaciones por vídeo en la muestra local. La fecha, la frecuencia y el procedimiento completo de anotación están pendientes. | Confirmar autoría, método, criterios de revisión y permisos para analizar el material audiovisual, conservar las anotaciones y compartirlas. [Condiciones de YouTube](https://www.youtube.com/t/terms) |

Las dos procedencias se pueden distinguir en el CSV mediante `data_source`. Cada una corresponde a un canal y un periodo distinto. La compatibilidad de las métricas requiere comprobar su definición, el corte temporal y el procedimiento de cálculo. La cobertura comprobada es de dos canales, con alcance geográfico de la audiencia sin documentar. Para el producto, cada resultado D7 necesita una cobertura suficiente o un acumulado al cierre verificable.

### 3.2 Rendimiento diario y retención D7

| Fuente | Origen, acceso y formato | Frecuencia, cobertura y granularidad | Evidencia pendiente |
|---|---|---|---|
| **Rendimiento diario** (`rendimiento_diario.csv`) | CSV con las métricas `views` y `engagedViews` por día, con los nombres de la API de YouTube Analytics. `start_date` y `end_date` son las fechas de la consulta, no del vídeo. | Una fila por vídeo y día: 4772 filas de los 100 vídeos. Canal 1 desde el 3 de enero de 2025 y canal 2 desde el 18 de abril de 2022; consultas cerradas el 23 y el 24 de noviembre de 2026. Incluye días posteriores a D7. Los días sin actividad pueden no tener fila. | Documentar el informe y las dimensiones consultadas, la zona horaria del corte diario y el criterio con el que YouTube omite filas. |
| **Retención D7** (`retencion_d7.csv`) | CSV con la curva de retención: `audienceWatchRatio` y `relativeRetentionPerformance` para cada valor de `elapsedVideoTimeRatio`, con los nombres de la API de YouTube Analytics. | Una fila por vídeo y punto de la curva, del 1 % al 100 % del vídeo: 9676 filas de 97 vídeos. Cada consulta abarca exactamente la ventana D7 del vídeo. | Confirmar el umbral de visualizaciones por debajo del cual YouTube no devuelve la curva; YouTube no lo publica. |

Ambas fuentes enlazan con la de shorts por `video_id`, proceden de los mismos dos canales y comparten sus condiciones de acceso, cuyo alcance queda por documentar.

### 3.3 Análisis audiovisual e inventario

| Fuente | Origen, acceso y formato | Frecuencia, cobertura y granularidad | Evidencia pendiente |
|---|---|---|---|
| **Exportación audiovisual** (`RecipePredict_Audiovisual_v2_acumulado.csv`) | Exportación facilitada por el equipo en CSV UTF-8. La trazabilidad registra el análisis sobre copias de YouTube el 30/11/2026 y una captura de API el 24/11/2026. | Una fila por vídeo: 71 vídeos y 30 campos. Corte puntual. | Documentar el procedimiento de análisis, el uso de copias comprimidas y el permiso para redistribuir transcripciones. |
| **Inventario de vídeos** (`recipepredict_enlaces_pendientes_consolidado.numbers`) | Hoja consolidada facilitada por el equipo, leída directamente con Python. | Una fila por vídeo: 102 vídeos de los dos canales, con enlace y estado de análisis. Corte puntual. | Explicar los dos vídeos del inventario que no forman parte de la muestra de 100 Shorts. |

Los originales de esta parte se conservan en el paquete privado `RecipePredict_datos_locales.zip`, accesible a través del equipo. Las evidencias agregadas de `docs/evidencias/audiovisual/` anonimizan los canales como *Canal 1* y *Canal 2*. En cambio, `inventario.csv` y `cobertura_por_video.csv` conservan el nombre de cada canal: el segundo se genera en `data/evidencias/audiovisual/` para uso interno.

### 3.4 Frecuencia, disponibilidad y uso en el producto

Todas las fuentes de la muestra son cortes puntuales: no se actualizan solas. La tabla indica, para cada una, cuándo se genera el dato, cuándo puede obtenerse y para qué sirve en un producto que estima el rendimiento **antes de publicar**.

| Fuente | Cuándo se genera el dato | Corte disponible | Cuándo puede obtenerse | Uso en el producto |
|---|---|---|---|---|
| Metadatos del vídeo (YouTube Data API) | Al publicar; título y descripción pueden editarse después | 24 y 25/11/2026 | En el momento: `videos.list` devuelve los valores actuales | **Predictor.** El creador los conoce antes de publicar |
| Métricas D7 (`view_count_d7`, `engaged_views_d7`) | Durante los días 0 a 6 tras la publicación | 24 y 25/11/2026 | Al cerrar la ventana D7 más el retraso de procesamiento de YouTube Analytics, que Google sitúa en 48 a 72 horas: hacia el día 9 o 10 tras la publicación | **Variable objetivo** para entrenar y evaluar. Nunca puede ser dato de entrada, porque se conoce después de publicar |
| Rendimiento diario | Un registro por vídeo y día | Consultas cerradas el 23 y 24/11/2026 | Con el mismo retraso de 48 a 72 horas | Comprobar los totales D7 y estudiar cuándo se concentra el rendimiento |
| Retención D7 | Durante la ventana D7 | Ventanas consultadas hasta el 22/11/2026 | Al cerrar la ventana D7 más el mismo retraso; no se obtiene en vídeos con muy pocas visualizaciones | Análisis del abandono; uso limitado como predictor, porque se conoce después de publicar |
| Análisis audiovisual | Al analizar el archivo del vídeo | Análisis del 30/11/2026 | Antes de publicar, si el creador aporta el vídeo; el tiempo de proceso no está documentado | **Predictor.** Coincide con el uso previsto del producto |
| Inventario | Lo mantiene el equipo a mano | Versión consolidada actual | Inmediato | Control de la cobertura de las demás fuentes |

Los datos de la muestra son coherentes con ese retraso. El rendimiento diario termina dos días antes de la fecha de cierre de cada consulta (el 21/11 en una consulta cerrada el 23/11, y el 22/11 en otra cerrada el 24/11). `ALtNIEko9MY`, cuya ventana D7 terminó el 22/11, no tenía todavía total D7 en la extracción del 24/11. [Latencia de los datos de YouTube Analytics](https://developers.google.com/youtube/analytics/data_model)

**Consecuencias para el producto.** Los predictores (metadatos y características audiovisuales) están disponibles antes de publicar, que es lo que necesita la estimación. La variable objetivo solo existe unos nueve o diez días después de publicar, de modo que un vídeo solo puede incorporarse al entrenamiento pasado ese plazo. Como la muestra es un corte puntual, mantener el producto actualizado exige repetir la extracción periódicamente; esa frecuencia queda por definir.

### Alcance de uso y acceso

- **Análisis y transformación.** Se ha comprobado el acceso a las copias locales y se ha ejecutado la limpieza. Queda por acreditar el alcance de la autorización para acceder, conservar, analizar y transformar los metadatos, las métricas y las anotaciones. Las condiciones de la API prevén restricciones de almacenamiento, acceso a datos autorizados y uso de datos derivados. Su aplicación a esta muestra depende de confirmar cómo se obtuvo y quién es su titular. [Condiciones de las API](https://developers.google.com/youtube/terms/api-services-terms-of-service) · [Políticas para desarrolladores de YouTube](https://developers.google.com/youtube/terms/developer-policies)
- **Publicación y redistribución.** Se requiere comprobar por separado si la autorización y las condiciones permiten entregar las copias al profesorado, redistribuirlas o publicar ejemplos en GitHub. Este documento presenta resultados agregados. Los originales y los Silver de shorts, rendimiento diario y retención permanecen en local, sin seguimiento en Git, y las reglas actuales los excluyen. Los cuatro archivos audiovisuales se subieron antes de esa regla y siguen versionados; mantenerlos o retirarlos es una decisión pendiente del equipo. [Reglas de exclusión](../../.gitignore) · [Versionado de los datos](../../data/README.md#versionado)
- **Privacidad y alternativa.** Las filas contienen identificadores, enlaces y texto libre que pueden identificar vídeos, canales o personas. El inventario incluye además el nombre de los canales. Se limitará el acceso a las personas habilitadas y se mantendrán las credenciales y los registros detallados fuera de las evidencias públicas. Queda por acordar el acceso de revisión del profesorado. Si no puede acreditarse el uso de las copias actuales, la alternativa es una exportación de un canal cuyo titular autorice y documente el análisis y la revisión, siempre que permita obtener una ventana D7 comparable.

## 4. EDA y diagnóstico de calidad

### 4.1 Shorts y métricas D7

La duración mediana es de **76 segundos** y la mediana de las visualizaciones D7 es de **828** entre los 99 vídeos con ese dato. El máximo de **3.553** supera el umbral intercuartílico usado en el notebook y se conserva como valor plausible. Los gráficos y las frecuencias del notebook muestran también el predominio de los vídeos con cuatro a seis días observados y del estilo con voz en off. [EDA, distribuciones y controles](../../notebooks/01_limpieza_shorts.ipynb)

- **Verificado.** Hay 15 vídeos con siete filas diarias. Entre los otros 85, 84 figuran como `verificado_por_acumulado` y uno tiene el cierre sin confirmar y ambas métricas nulas. Las fechas de filas ausentes cuadran con su ventana y con los días observados.
- **Incidencias conservadas.** Un vídeo sin filas diarias registra ambas métricas a cero y siete vídeos declaran una llamada a la acción con posición `ninguna`. Sus valores se mantienen mientras se verifica su significado.
- **Hipótesis temporal.** En 14 vídeos, `start_d7` precede en un día a la fecha registrada de publicación. Los escenarios horarios probados son compatibles con un corte distinto. La zona de `published_at` y el procedimiento de extracción siguen sin confirmar. [Análisis de fechas y cobertura D7](../../notebooks/01_limpieza_shorts.ipynb)

### 4.2 Rendimiento diario y retención D7

**Rendimiento diario.** Las 4772 filas no tienen nulos, duplicados por vídeo y día ni valores imposibles (vistas negativas o más visualizaciones con interacción que vistas). El único problema de formato son las fechas guardadas como texto. Solo **15 de los 100 vídeos** tienen sus siete días de D7. Se contrastaron dos hipótesis [en el notebook](../../notebooks/01_limpieza_diario_retencion.ipynb):

- *Ventana por semana de calendario*: descartada, porque los días ausentes no dependen del día de publicación.
- *YouTube no escribe filas para los días sin vistas*: los días ausentes aumentan con la distancia a la publicación (el día 6 falta en 61 vídeos). La prueba definitiva es que, en los 98 vídeos con la semana cerrada y filas, la suma diaria coincide exactamente con el total D7 oficial. `XiLRVUjWdpw` no tiene filas y su total es 0, lo que también encaja. `ALtNIEko9MY` no tiene total porque su ventana no estaba cerrada al extraer los datos.

Casi todas las visualizaciones con interacción llegan los días 0 y 1; desde el día 2 son prácticamente nulas, lo que respalda que siete días bastan para medir el rendimiento de un Short.

**Retención D7.** Las 9676 filas no tienen nulos ni duplicados. Hay curva para **97 vídeos**: 96 con sus 100 puntos y `d5ve_DRKmfk`, que termina en el 76 %. Los tres vídeos sin curva tienen muy pocas visualizaciones (0, 6 y 8), y la curva cortada corresponde al tramo en el que ya no quedaba audiencia suficiente; la interpretación es que YouTube no devuelve datos por debajo de un umbral que no publica. Hay **1090 puntos** con `audienceWatchRatio` superior a 1: no son errores, sino repeticiones del Short en bucle. Las curvas caen sobre todo en el primer 20 % del vídeo, y el canal 2 retiene más que el canal 1 durante todo el vídeo, por motivos que se estudiarán en fases posteriores.

### 4.3 Análisis audiovisual e inventario

El inventario marca los 102 vídeos como analizados. El cruce por `video_id` confirma una fila audiovisual en 71 casos (69,6 %). El canal 1 aporta 49 de sus 80 vídeos y el canal 2, 22 de 22. Los 31 casos pendientes se concentran en el primer canal. Antes de repetir extracciones conviene comprobar si esos registros figuran en otra versión. Todos los vídeos del CSV tienen correspondencia en el inventario. [Cobertura por canal](../evidencias/audiovisual/cobertura_por_canal.csv)

![Frecuencia de tipos de plato y distribución de sonoridad](../evidencias/audiovisual/eda_audiovisual.png)

Hay 27 platos principales y 14 sándwiches o hamburguesas. Cuatro vídeos carecen de categoría. La sonoridad medida va de −32,3 a −7,2 LUFS. Se conserva ese intervalo porque el diagnóstico no aporta evidencia de error en los extremos. El gancho textual tiene 27 ausencias, la transcripción 24 y el ingrediente principal 20. [Frecuencias](../evidencias/audiovisual/tipos_de_plato.csv) · [Estadísticos](../evidencias/audiovisual/resumen_numerico.csv)

## 5. Pipeline y decisiones de limpieza

Los tres notebooks separan carga, diagnóstico, limpieza, validación y guardado. Se ejecutan de principio a fin sin pasos manuales, no modifican los originales y guardan su Silver en `data/silver/`. El orden de ejecución está en la [guía de datos](../../data/README.md#ejecución).

### 5.1 Shorts y métricas D7

El proceso carga el CSV original, estandariza 11 nombres al inglés y convierte las cuatro columnas de fechas. `snapshot_extracted_at` se interpreta en UTC y `published_at` conserva su valor sin zona. Se retiran seis variables técnicas o de procedencia visual con un 98–99 % de nulos y `missing_reason`, que describe ausencias de las variables técnicas retiradas.

Se preservan el detalle por vídeo, las ausencias justificadas y `labels_source` para la trazabilidad. Se comprueban claves, formatos, duplicados, rangos, categorías, longitudes y coherencia de las ventanas D7. La muestra pasa los 25 controles del notebook y la comprobación de los cuatro campos con listas JSON. [Decisiones y validaciones del pipeline](../../notebooks/01_limpieza_shorts.ipynb)

### 5.2 Rendimiento diario y retención D7

| Problema encontrado | Acción | Efecto |
|---|---|---|
| Fechas guardadas como texto | Convertidas a fecha | — |
| `start_date` y `end_date` son fechas de la consulta | Eliminadas | −2 columnas |
| Días con 0 vistas que YouTube no registra | Rellenados con 0 y marcados con `is_filled` | +171 filas |
| Días posteriores a D7 sin distinguir | Marcados con `in_d7_window` | +1 columna |
| `ALtNIEko9MY` sin total D7 (ventana abierta) | No se rellena | — |
| Fechas de la retención, que repiten la ventana D7 (0 diferencias con shorts) | Eliminadas | −2 columnas |
| Nombres de la retención en formato camelCase | Renombrados a snake_case y añadido `video_second` | +1 columna |
| Curvas ausentes o cortadas | No se rellenan: inventar la retención no es comprobable, a diferencia de los días sin vistas | — |

La tabla `video_quality` resume por vídeo si la ventana D7 está cerrada, los días originales y rellenados, y los puntos de retención. Marca los cinco vídeos que deben usarse con cuidado: los tres sin curva, el de la curva cortada y `ALtNIEko9MY`. Las validaciones del notebook detienen la ejecución si se duplica una clave, aparece un nulo o un total D7 deja de coincidir con el oficial. [Notebook](../../notebooks/01_limpieza_diario_retencion.ipynb)

### 5.3 Análisis audiovisual e inventario

Los valores vacíos y el marcador `NA` se normalizan como ausencias. El cero tiene significado propio en campos como el recuento de palabras. Imputar texto introduciría contenido sin observar, así que el proceso conserva las ausencias y controla el tipo y el dominio de los valores disponibles. Comprueba los indicadores binarios, los recuentos, los límites temporales de los eventos, los campos JSON, la relación entre URL e identificador y las huellas SHA-256 de los originales. Los dos perfiles documentan los cambios de tipo y los nulos antes y después. [Perfil audiovisual](../evidencias/audiovisual/perfil_audiovisual.csv) · [Perfil del inventario](../evidencias/audiovisual/perfil_inventario.csv) · [Resumen de validación](../evidencias/audiovisual/resumen.json)

## 6. Resultados antes y después

**Shorts y métricas D7**

| Indicador | Original | Silver |
|---|---:|---:|
| Registros | 100 | 100 |
| Columnas | 93 | 86 |
| Celdas nulas | 722 | 108 |
| Columnas con nulos | 17 | 10 |
| Claves duplicadas | 0 | 0 |

La diferencia de **614 celdas nulas** corresponde a las siete columnas retiradas. Se conservan las 100 claves y sus registros. El CSV Silver guardado se relee con pandas y, tras interpretar las fechas, coincide en valores, nulos, tipos y orden con Silver en memoria. [Comparación y prueba de relectura](../../notebooks/01_limpieza_shorts.ipynb)

**Rendimiento diario y retención D7**

| Tabla | Original | Silver |
|---|---:|---:|
| Rendimiento diario: filas × columnas | 4772 × 7 | 4943 × 8 |
| Retención: filas × columnas | 9676 × 7 | 9676 × 6 |
| Retención: vídeos con curva | 97 | 97 |
| Calidad por vídeo: filas × columnas | — | 100 × 7 |

**Análisis audiovisual e inventario**

| Fuente | Filas × columnas originales | Filas × columnas Silver | Claves repetidas | Filas eliminadas |
| --- | ---: | ---: | ---: | ---: |
| Audiovisual | 71 × 30 | 71 × 30 | 0 | 0 |
| Inventario | 102 × 5 | 102 × 5 | 0 | 0 |

## 7. Relación entre las fuentes

La limpieza se ha hecho por fuente, como pide la actividad; la integración corresponde a SQL. Estas comprobaciones preparan esa integración:

- **Claves.** Shorts, rendimiento diario y la tabla de calidad cubren los mismos 100 vídeos. La retención cubre 97 de ellos. El inventario tiene 102 vídeos (los 100 Shorts y dos más), y el audiovisual 71 (70 de los Shorts y uno de esos dos).
- **Días ausentes.** Los 171 días rellenados en el rendimiento diario coinciden exactamente con las fechas que `days_missing_rows` lista en shorts. La única fecha listada en shorts que no se rellena es la de `ALtNIEko9MY`, cuya ventana seguía abierta.
- **Columnas con el mismo nombre.** Shorts y audiovisual comparten 24 nombres de columna (por ejemplo, `dish_type`, `steps_count` o `first_action_time_seconds`), pero ninguna de ellas tiene los mismos valores en los 70 vídeos comunes, y las diferencias no se deben al formato (por ejemplo, `sopa_crema` frente a `sopa`, o 5,233 frente a 1 segundo). Proceden de dos anotaciones independientes con criterios distintos. En SQL habrá que decidir qué fuente prevalece en cada variable o conservar ambas con un prefijo.

## 8. Reproducción y evidencias

1. Obtener las copias autorizadas de los originales y situarlas en `data/raw/`, comprobando sus huellas SHA-256. En `shorts_y_d7.csv` la huella es `6a3442f7072a291b0ddee96e5bbeea7d8803c8d546f7dd9416ba66cf03655c81`. Queda pendiente acordar cómo facilitar esas copias al profesorado.
2. Crear el entorno con Python 3.12 e instalar las [dependencias](../../requirements.txt). El notebook de shorts se verificó además con Python 3.15.0, pandas 3.0.6 y Matplotlib 3.11.2.
3. Ejecutar los tres notebooks en el orden de la [guía de datos](../../data/README.md#ejecución). La última celda del notebook de shorts guarda Silver en `data/silver/shorts_y_d7_silver.csv`, lo relee con la misma conversión de fechas y comprueba que coincide con Silver en memoria. Todos los notebooks sobrescriben sus salidas en cada ejecución completa, sin pasos manuales.

EVOLVE solicita entregar en Classroom el enlace al repositorio completo. La vía de revisión de los datos debe quedar acordada antes de la entrega si las restricciones impiden compartirlos directamente.

## 9. Conclusión de viabilidad

Las tres fuentes permiten reproducir la preparación y validar una capa Silver por fuente para SQL, con una clave común. La escasa representación de canales, sus periodos sin solapamiento, la distinta procedencia de las métricas y la cobertura diaria desigual limitan la generalización. El cambio de conteo de visualizaciones de Shorts en 2025 refuerza la necesidad de confirmar qué definición se aplicó a cada grupo. [Historial de YouTube Analytics y Reporting](https://developers.google.com/youtube/analytics/revision_history#march_26_2025)

El rendimiento diario confirma los totales D7 y muestra que el rendimiento de un Short se concentra en sus dos primeros días, lo que respalda D7 como objetivo. La retención aporta información sobre el abandono, pero falta en los vídeos con muy pocas visualizaciones. El análisis audiovisual cubre el 69,6 % del inventario y sus anotaciones difieren de las de shorts, por lo que conviene unificar el criterio antes de usarlas como predictores.

La viabilidad predictiva queda condicionada a contar con más vídeos comparables, documentar las autorizaciones y definir un objetivo D7 consistente. El alcance inicial más viable es un historial de YouTube de procedencia acreditada, con acceso controlado y características reproducibles antes de la publicación.
