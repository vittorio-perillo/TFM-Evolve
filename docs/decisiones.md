# Registro de decisiones

Este registro recoge los cambios relevantes del proyecto respecto a lo planteado en la [Actividad 0](entregas/00_ideas.md) y su motivo, como piden las reglas comunes del proyecto transversal. Cada decisión indica la evidencia en la que se apoya y si su motivo está confirmado por el equipo o pendiente de confirmar.

| ID | Decisión | Actividad | Estado |
|---|---|---|---|
| [D-01](#d-01-proyecto-elegido-recipepredict-ai) | Proyecto elegido: RecipePredict AI | 1 | Confirmada |
| [D-02](#d-02-alcance-limitado-a-youtube-shorts) | Alcance limitado a YouTube Shorts | 1 | Motivo a confirmar |
| [D-03](#d-03-dos-canales-en-lugar-del-historial-de-un-solo-creador) | Dos canales en lugar del historial de un solo creador | 1 | Motivo a confirmar |
| [D-04](#d-04-ventana-d7-como-medida-del-rendimiento) | Ventana D7 como medida del rendimiento | 1 | Confirmada |
| [D-05](#d-05-muestra-de-100-shorts) | Muestra de 100 Shorts | 1 | Confirmada |
| [D-06](#d-06-incorporación-de-características-audiovisuales) | Incorporación de características audiovisuales | 1 | Confirmada, con criterio pendiente |
| [D-07](#d-07-organización-e-integración-de-la-actividad-1) | Organización e integración de la Actividad 1 | 1 | Confirmada |
| [D-08](#d-08-repositorio-público) | Repositorio público | 1 | Motivo a confirmar |

## D-01. Proyecto elegido: RecipePredict AI

- **Antes.** La Actividad 0 presentó tres propuestas: LuzSmart, Tourism Insight y RecipePredict AI.
- **Decisión.** El proyecto definitivo es RecipePredict AI.
- **Motivo.** Es la propuesta con una muestra real y acceso confirmado: 100 Shorts de cocina con metadatos, métricas de los primeros siete días, rendimiento diario, retención y anotaciones de contenido. La Actividad 1 ha comprobado su viabilidad para preparar la capa Silver.
- **Evidencia.** [Entrega de la Actividad 1](entregas/01_python.md), apartados 3 y 9.
- **Impacto.** La Actividad 2 (SQL) parte de las seis tablas Silver de la [guía de datos](../data/README.md).

## D-02. Alcance limitado a YouTube Shorts

- **Antes.** La propuesta contemplaba vídeos de TikTok, YouTube e Instagram y un MVP que diferenciaba plataformas cuando correspondiera.
- **Decisión.** La Actividad 1 trabaja únicamente con Shorts de YouTube.
- **Motivo según la evidencia disponible.** Las únicas fuentes con datos obtenidos son la YouTube Data API y YouTube Analytics. En la Actividad 0, la TikTok Research API quedaba condicionada a requisitos de elegibilidad y la Instagram Graph API a los permisos de la cuenta, sin acceso verificado. La propia propuesta preveía priorizar las exportaciones autorizadas del creador para que el MVP no dependiera de todas las plataformas. Centrarse en un único formato también hace comparables las métricas entre vídeos. **El equipo debe confirmar este motivo.**
- **Impacto.** La comparación entre plataformas queda fuera del alcance actual y pasa a ser una posible ampliación.

## D-03. Dos canales en lugar del historial de un solo creador

- **Antes.** La propuesta partía del historial de un canal propio y el MVP analizaba el historial de un creador.
- **Decisión.** La muestra combina dos canales: el canal 1, con 78 Shorts publicados entre enero de 2025 y noviembre de 2026 (YouTube Data API), y el canal 2, con 22 Shorts publicados entre abril de 2022 y diciembre de 2024 (YouTube Data API y YouTube Analytics).
- **Motivo.** **A confirmar por el equipo.** La evidencia muestra que la incorporación del segundo canal permite reunir 100 vídeos.
- **Impacto.** Los periodos no se solapan y las métricas tienen procedencias distintas, lo que limita la comparabilidad. Los indicadores de rendimiento deberán calcularse respecto al historial de cada canal, como preveía el MVP. [Conclusión de viabilidad](entregas/01_python.md#9-conclusión-de-viabilidad)

## D-04. Ventana D7 como medida del rendimiento

- **Antes.** La propuesta hablaba de visualizaciones e interacciones sin fijar un periodo, y señalaba la antigüedad de cada publicación como factor externo del rendimiento.
- **Decisión.** El rendimiento se mide en los siete primeros días desde la publicación (D7), con `view_count_d7` y `engaged_views_d7`.
- **Motivo.** Una ventana fija hace comparables vídeos con distinta antigüedad. El análisis del rendimiento diario muestra además que casi todas las visualizaciones con interacción llegan los días 0 y 1, por lo que siete días bastan para medir el rendimiento de un Short.
- **Evidencia.** [Notebook de rendimiento diario y retención](../notebooks/01_limpieza_diario_retencion.ipynb) y [entrega de la Actividad 1](entregas/01_python.md), apartado 4.2.
- **Pendiente.** La definición final de la variable objetivo se cerrará en las actividades de Estadística y Machine Learning.

## D-05. Muestra de 100 Shorts

- **Decisión.** La unidad de análisis son los 100 Shorts de `shorts_y_d7.csv`, identificados por `video_id`.
- **Motivo.** Son los vídeos que tienen a la vez metadatos y métricas D7, y los mismos 100 aparecen en el rendimiento diario. El inventario del equipo tiene 102 vídeos: los dos restantes (`RUkAP-yjR3E` y `SjaI8j2EDLE`) no forman parte de la muestra, y uno de ellos tiene fila audiovisual.
- **Impacto.** En SQL, las tablas del inventario y del análisis audiovisual deberán filtrarse a estos 100 vídeos o justificar la inclusión de los otros dos.

## D-06. Incorporación de características audiovisuales

- **Antes.** El análisis audiovisual automatizado completo quedaba fuera del MVP; las características extraídas del contenido figuraban como fuente candidata.
- **Decisión.** Se incorpora una exportación de anotaciones audiovisuales (brillo, saturación, sonoridad, tiempos de los primeros eventos, transcripción y otras etiquetas) para 71 de los 102 vídeos del inventario.
- **Motivo.** Aporta posibles predictores disponibles antes de publicar, que es el objetivo del producto.
- **Pendiente.** Shorts y audiovisual comparten 24 nombres de columna con valores distintos, porque proceden de dos anotaciones independientes. En la Actividad 2 hay que decidir qué fuente prevalece en cada variable o conservar ambas con un prefijo. [Relación entre las fuentes](entregas/01_python.md#7-relación-entre-las-fuentes)

## D-07. Organización e integración de la Actividad 1

- **Fecha.** 11 de diciembre de 2026, en la rama `feature/tfm-actividad-1-merge`.
- **Decisión.**
  - La limpieza se hace por fuente, en tres notebooks: shorts (Adriana Ruiz), rendimiento diario y retención (Pablo Roldán) y análisis audiovisual (Jorge Artiles). La integración de las fuentes corresponde a SQL.
  - La versión válida de la limpieza de shorts es la de `feature/actividad-1-recipepredict`. La rama `feature/limpieza-shorts` contiene una versión anterior del mismo notebook y no se integra; se conserva en GitHub.
  - Se unifican la entrega en un único [`01_python.md`](entregas/01_python.md), la guía de datos en [`data/README.md`](../data/README.md) y las dependencias en un único [`requirements.txt`](../requirements.txt). El notebook audiovisual pasa a llamarse `01_limpieza_audiovisual.ipynb`.
  - El notebook de shorts guarda su Silver al ejecutarse, sin el paso manual anterior.
- **Motivo.** El enunciado pide un único documento central, un `data/README.md`, las dependencias declaradas y código que se ejecute de principio a fin sin pasos manuales, sin duplicar el mismo proceso.
- **Trazabilidad.** Cada rama se integró con un commit de merge propio, y cada cambio posterior tiene su commit.

## D-08. Repositorio público

- **Antes.** Las reglas comunes indican que el trabajo se conserva en un repositorio privado de GitHub.
- **Decisión.** El repositorio se mantiene público.
- **Motivo.** **A confirmar y documentar por el equipo.**
- **Impacto.** Todo lo versionado es visible. Los originales y los Silver de shorts, rendimiento diario y retención quedan fuera de Git. Los cuatro archivos audiovisuales siguen versionados y su permanencia está pendiente de decisión. [Versionado de los datos](../data/README.md#versionado)
