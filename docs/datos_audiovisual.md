# Datos y reproducción de la parte audiovisual

[Entrega audiovisual](entregas/01_python_audiovisual.md) · [Notebook](../notebooks/01_recipepredict_actividad1.ipynb) · [Dependencias](../requirements-audiovisual.txt)

## Fuentes y acceso

El equipo conserva los originales de esta muestra en el paquete privado `RecipePredict_datos_locales.zip`. Para repetir el análisis se necesita acceso a ese paquete a través del equipo. Las autorizaciones comunicadas corresponden a datos de creadores colaboradores. Queda por documentar su alcance para redistribuir transcripciones, identificadores y enlaces. El detalle individual se gestiona fuera del repositorio. La reproducción comienza en los dos ficheros ya extraídos y no requiere credenciales de YouTube.

| Entrada en data/raw/ | Origen y contenido |
| --- | --- |
| `RecipePredict_Audiovisual_v2_acumulado.csv` | CSV UTF-8 del equipo. Una observación por vídeo. La trazabilidad registra una captura de API el 24/11/2026 y el análisis audiovisual del 30/11/2026. |
| `recipepredict_enlaces_pendientes_consolidado.numbers` | Inventario de dos canales. Se lee la tabla recipepredict_enlaces_pendientes_consolidado de Sheet 1. Incluye canal, enlace y estado por vídeo. |

Ambas fuentes son cortes puntuales. Los archivos disponibles no acreditan el periodo de publicación, la frecuencia de actualización ni la cobertura geográfica. Las [huellas SHA-256](evidencias/audiovisual/resumen.json) identifican los originales. Volver a guardar un archivo en otra aplicación puede modificar su huella.

## Ejecución en VS Code

1. Abrir la raíz del repositorio. Colocar los dos originales en `data/raw/` con los nombres indicados. Para una prueba desde cero, basta con extraer esa subcarpeta del ZIP privado.
2. Con Python 3.12 y las extensiones Python y Jupyter, ejecutar en PowerShell desde la raíz:

   ```powershell
   py -3.12 -m venv .venv-actividad1
   .\.venv-actividad1\Scripts\python.exe -m pip install -r requirements-audiovisual.txt
   ```

   Si Python 3.12 proviene de Astral, localizarlo con `py -0p` y crear el entorno con `& 'RUTA_COMPLETA_AL_PYTHON_3.12.exe' -m venv .venv-actividad1`. En Linux y macOS, ejecutar `python3.12 -m venv .venv-actividad1` y `.venv-actividad1/bin/python -m pip install -r requirements-audiovisual.txt`.
3. Abrir el notebook con el kernel del entorno, reiniciarlo y ejecutar todas las celdas en orden.
4. Comprobar que se obtienen las dimensiones de la tabla de resultados y que el resumen muestra 71 coincidencias, 31 casos ausentes en el audiovisual y 0 ausentes en el inventario.

## Datos preparados

- `data/silver/audiovisual.csv` contiene 71 vídeos y 30 campos. Brillo y saturación usan una escala de 0 a 255, los eventos se expresan en segundos, la sonoridad en LUFS, los indicadores en 0/1 y los recuentos en enteros. La transcripción disponible se conserva como lista JSON y la trazabilidad como objeto JSON.
- `data/silver/inventario.csv` contiene 102 vídeos y cinco campos. El estado original queda disponible para contrastarlo con la cobertura real.
- Ambos CSV usan UTF-8, coma como separador, punto decimal y celdas vacías para nulos. Importar `video_id` como texto respetando mayúsculas y minúsculas. Es único en cada tabla.
- `data/evidencias/audiovisual/cobertura_por_video.csv` permite localizar los casos discrepantes en el entorno privado. Los resultados agregados se regeneran en `docs/evidencias/audiovisual/`.
