# Actividad 1 de EVOLVE — Fuentes de datos, EDA y limpieza con Python

**Proyecto** · RecipePredict AI  
**Fecha de revisión de la muestra local y de las referencias** · 4 de diciembre de 2026  
**Evidencia principal** · [Notebook de exploración, limpieza y validación](../../notebooks/01_limpieza_shorts.ipynb) · Enunciado oficial de EVOLVE, págs. 6–9 (material del curso)

## 1. Idea candidata y continuidad con la Actividad 0

RecipePredict AI busca ayudar a creadores de contenido gastronómico a decidir qué características de un vídeo revisar antes de publicarlo. La propuesta relaciona características del contenido con su rendimiento histórico. La Actividad 1 se centra en los primeros siete días de los Shorts de YouTube, que es el alcance de la muestra disponible. El resultado de esta fase es una tabla Silver por vídeo para continuar en SQL. [Propuesta de la Actividad 0](00_ideas.md)

## 2. Datos necesarios y función de las variables

La muestra contiene **100 vídeos de dos canales**, con una fila por vídeo. `video_id` es la clave y `channel_id` aporta el contexto del canal. La ventana D7 abarca siete fechas de calendario, incluidos `start_d7` y `end_d7`.

| Función | Variables principales | Disponibilidad y uso |
|---|---|---|
| Características candidatas | `duration_seconds` en segundos, `title` y `description` como texto, `explanation_style` y `hook_category` como etiquetas | Son candidatas para la fase predictiva si pueden reproducirse con la información disponible antes de publicar. Los textos registrados en la extracción pueden haber cambiado desde la publicación. |
| Rendimiento | `view_count_d7` y `engaged_views_d7` como recuentos registrados para D7 | Se conocen después de publicar. Sirven para evaluar el resultado. Queda por comprobar cómo se obtuvo cada métrica en ambos grupos. |
| Cobertura y trazabilidad | `days_observed` en días, `days_missing_rows`, `status_d7`, `verification_status_d7`, `data_source` y `snapshot_extracted_at` | Permiten auditar la ventana, la procedencia declarada y el momento de extracción. Se excluyen de las entradas de una predicción previa a la publicación. |

El diccionario de datos (referencia interna del proyecto) cubre por nombre 31 de las 86 columnas de Silver. Es una referencia parcial. Queda por documentar, entre otros campos, `engaged_views_d7`, `days_observed` y `days_missing_rows`, y confirmar el método de etiquetado de los dos canales.

## 3. Fichas de fuentes, condiciones de uso y privacidad

**Acceso verificado.** Se dispone de la copia local en formato CSV `data/raw/shorts_y_d7.csv`. El campo `snapshot_extracted_at` contiene dos fechas de extracción registradas, el 24 y el 25 de noviembre de 2026 en UTC. La fecha y el método de entrega de esa copia al equipo, así como la identidad de quien la preparó, están pendientes de confirmación.

| Fuente o método | Origen, acceso y formato | Frecuencia, cobertura y granularidad | Evidencia pendiente |
|---|---|---|---|
| **YouTube Data API** | El CSV identifica 78 filas con `YouTube Data API videos.list`. YouTube ofrece un recurso en JSON por vídeo. El acceso a propiedades públicas puede usar una clave de API y determinados datos requieren OAuth. La respuesta original y los parámetros de consulta no constan en la evidencia local. [Referencia de videos.list](https://developers.google.com/youtube/data/reference/rest/v3/videos/list) | Un canal con vídeos publicados entre el 3 de enero de 2025 y el 16 de noviembre de 2026. La muestra registra una instantánea el 24 de noviembre de 2026. La clave de enlace es `video_id`. | Confirmar los campos de origen, el criterio de selección, la frecuencia de captura, el retraso y el procedimiento que produjo ambas métricas D7. |
| **YouTube Analytics** | El CSV identifica 22 filas con `YouTube Data API + YouTube Analytics`. Las consultas de informes requieren autorización mediante OAuth y devuelven resultados en JSON según las dimensiones y métricas solicitadas. [Referencia de reports.query](https://developers.google.com/youtube/analytics/reference/reports/query) | Un canal con vídeos publicados entre el 19 de abril de 2022 y el 8 de diciembre de 2024. La muestra registra una instantánea el 25 de noviembre de 2026. Analytics admite informes diarios con corte en la hora del Pacífico y la disponibilidad depende de las métricas consultadas. En el CSV, D7 está consolidado por vídeo. [Dimensiones temporales](https://developers.google.com/youtube/analytics/dimensions#Time_Periods) | Acreditar el acceso concedido, el informe utilizado, las métricas, la zona de corte, el desfase de disponibilidad y el paso de las filas diarias o acumulados al registro final por vídeo. |
| **Anotaciones de contenido y análisis audiovisual candidato** | `labels_source` registra reglas sobre título y descripción en 78 filas y está vacío en las otras 22. El notebook recoge comprobaciones manuales de casos concretos. Watch se contempla como método candidato para recuperar parte de las características técnicas si se dispone de material autorizado. [Justificación en el notebook](../../notebooks/01_limpieza_shorts.ipynb) | Anotaciones por vídeo en la muestra local. La fecha, la frecuencia y el procedimiento completo de anotación están pendientes. | Confirmar autoría, método, criterios de revisión y permisos para analizar el material audiovisual, conservar las anotaciones y compartirlas. [Condiciones de YouTube](https://www.youtube.com/t/terms) |

Las dos procedencias se pueden distinguir en el CSV mediante `data_source`. Cada una corresponde a un canal y un periodo distinto. La compatibilidad de las métricas requiere comprobar su definición, el corte temporal y el procedimiento de cálculo. La cobertura comprobada es de dos canales, con alcance geográfico de la audiencia sin documentar. Para el producto, cada resultado D7 necesita una cobertura suficiente o un acumulado al cierre verificable.

### Alcance de uso y acceso

- **Análisis y transformación.** Se ha comprobado el acceso a la copia local y se ha ejecutado la limpieza. Queda por acreditar el alcance de la autorización para acceder, conservar, analizar y transformar los metadatos, las métricas y las anotaciones. Las condiciones de la API prevén restricciones de almacenamiento, acceso a datos autorizados y uso de datos derivados. Su aplicación a esta muestra depende de confirmar cómo se obtuvo y quién es su titular. [Condiciones de las API](https://developers.google.com/youtube/terms/api-services-terms-of-service) · [Políticas para desarrolladores de YouTube](https://developers.google.com/youtube/terms/developer-policies)
- **Publicación y redistribución.** Se requiere comprobar por separado si la autorización y las condiciones permiten entregar la copia al profesorado, redistribuirla o publicar ejemplos en GitHub. Este documento presenta resultados agregados. Los dos CSV permanecen en local, sin seguimiento en Git, y las reglas actuales los excluyen. [Reglas de exclusión](../../.gitignore)
- **Privacidad y alternativa.** Las filas contienen identificadores, enlaces y texto libre que pueden identificar vídeos, canales o personas. Se limitará el acceso a las personas habilitadas y se mantendrán las credenciales y los registros detallados fuera de las evidencias públicas. Queda por acordar el acceso de revisión del profesorado. Si no puede acreditarse el uso de la copia actual, la alternativa es una exportación de un canal cuyo titular autorice y documente el análisis y la revisión, siempre que permita obtener una ventana D7 comparable.

## 4. EDA y diagnóstico de calidad

La duración mediana es de **76 segundos** y la mediana de las visualizaciones D7 es de **828** entre los 99 vídeos con ese dato. El máximo de **3.553** supera el umbral intercuartílico usado en el notebook y se conserva como valor plausible. Los gráficos y las frecuencias del notebook muestran también el predominio de los vídeos con cuatro a seis días observados y del estilo con voz en off. [EDA, distribuciones y controles](../../notebooks/01_limpieza_shorts.ipynb)

- **Verificado.** Hay 15 vídeos con siete filas diarias. Entre los otros 85, 84 figuran como `verificado_por_acumulado` y uno tiene el cierre sin confirmar y ambas métricas nulas. Las fechas de filas ausentes cuadran con su ventana y con los días observados.
- **Incidencias conservadas.** Un vídeo sin filas diarias registra ambas métricas a cero y siete vídeos declaran una llamada a la acción con posición `ninguna`. Sus valores se mantienen mientras se verifica su significado.
- **Hipótesis temporal.** En 14 vídeos, `start_d7` precede en un día a la fecha registrada de publicación. Los escenarios horarios probados son compatibles con un corte distinto. La zona de `published_at` y el procedimiento de extracción siguen sin confirmar. [Análisis de fechas y cobertura D7](../../notebooks/01_limpieza_shorts.ipynb)

## 5. Pipeline y decisiones de limpieza

El proceso carga el CSV original, estandariza 11 nombres al inglés y convierte las cuatro columnas de fechas. `snapshot_extracted_at` se interpreta en UTC y `published_at` conserva su valor sin zona. Se retiran seis variables técnicas o de procedencia visual con un 98–99 % de nulos y `missing_reason`, que describe ausencias de las variables técnicas retiradas.

Se preservan el detalle por vídeo, las ausencias justificadas y `labels_source` para la trazabilidad. Se comprueban claves, formatos, duplicados, rangos, categorías, longitudes y coherencia de las ventanas D7. La muestra pasa los 25 controles del notebook y la comprobación de los cuatro campos con listas JSON. [Decisiones y validaciones del pipeline](../../notebooks/01_limpieza_shorts.ipynb)

## 6. Resultados antes y después

| Indicador | Original | Silver |
|---|---:|---:|
| Registros | 100 | 100 |
| Columnas | 93 | 86 |
| Celdas nulas | 722 | 108 |
| Columnas con nulos | 17 | 10 |
| Claves duplicadas | 0 | 0 |

La diferencia de **614 celdas nulas** corresponde a las siete columnas retiradas. Se conservan las 100 claves y sus registros. El CSV Silver guardado se releyó con pandas y, tras interpretar las fechas, coincidió en valores, nulos, tipos y orden con Silver en memoria. [Comparación y prueba de relectura](../../notebooks/01_limpieza_shorts.ipynb)

## 7. Reproducción y evidencias

1. Obtener la copia autorizada del CSV original y situarla en `data/raw/shorts_y_d7.csv`. Su SHA-256 es `6a3442f7072a291b0ddee96e5bbeea7d8803c8d546f7dd9416ba66cf03655c81`. Queda pendiente acordar cómo facilitar esa copia al profesorado.
2. Ejecutar el notebook en Jupyter desde la raíz del proyecto o desde `notebooks/`. El notebook requiere NumPy, pandas y Matplotlib en un kernel de Python. La ejecución se verificó con Python 3.15.0, pandas 3.0.6 y Matplotlib 3.11.2. [Notebook aprobado](../../notebooks/01_limpieza_shorts.ipynb)
3. El notebook serializa y valida `silver_csv` en memoria. Para generar una copia local en `data/silver/shorts_y_d7_silver.csv`, guardar ese contenido desde la misma sesión con el siguiente paso. Para comprobar un archivo ya generado, repetir la relectura de la celda final usando la ruta del CSV, incluida la conversión de fechas.

```python
from pathlib import Path

silver_path = Path(raw_path).resolve().parent.parent / 'silver' / 'shorts_y_d7_silver.csv'
silver_path.parent.mkdir(exist_ok=True)
with silver_path.open('xb') as silver_file:
    silver_file.write(silver_csv.encode('utf-8'))
```

Quedan pendientes la guía `data/README.md`, la declaración de dependencias en `requirements.txt` y los enlaces a la Actividad 1 desde el [README principal](../../README.md). EVOLVE solicita entregar en Classroom el enlace al repositorio completo. La vía de revisión de los datos debe quedar acordada antes de la entrega si las restricciones impiden compartirlos directamente.

## 8. Conclusión de viabilidad

La muestra permite reproducir la preparación y validar una tabla Silver por vídeo para SQL. La escasa representación de canales, sus periodos sin solapamiento, la distinta procedencia de las métricas y la cobertura diaria desigual limitan la generalización. El cambio de conteo de visualizaciones de Shorts en 2025 refuerza la necesidad de confirmar qué definición se aplicó a cada grupo. [Historial de YouTube Analytics y Reporting](https://developers.google.com/youtube/analytics/revision_history#march_26_2025)

La viabilidad predictiva queda condicionada a contar con más vídeos comparables, documentar las autorizaciones y definir un objetivo D7 consistente. El alcance inicial más viable es un historial de YouTube de procedencia acreditada, con acceso controlado y características reproducibles antes de la publicación.
