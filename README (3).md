# RecipePredict AI · TFM Evolve

Proyecto transversal del Máster en Data Science e Inteligencia Artificial de Evolve, curso 2026–2027.

RecipePredict AI estudia cómo ayudar a creadores de cocina a estimar el rendimiento de sus YouTube Shorts antes de publicarlos. La Actividad 1 explora una muestra real, documenta sus limitaciones y prepara datos limpios para la siguiente actividad de SQL.

## Entregas

| Actividad | Contenido |
|---|---|
| 0 · Ideas de producto | [Propuestas del equipo](docs/entregas/00_ideas.md) |
| 1 · Fuentes, EDA y limpieza con Python | [Memoria de la Actividad 1](docs/entregas/01_python.md) |

## Reproducir la Actividad 1

1. Clona o descarga la rama `main`. Los cinco archivos originales están incluidos en [`data/raw/`](data/raw/).
2. Prepara un entorno con Python 3.12 e instala las [dependencias](requirements.txt) con `python -m pip install -r requirements.txt`.
3. Abre los notebooks en Jupyter o VS Code, selecciona el kernel del entorno y ejecuta todas las celdas desde `notebooks/`. Consulta la [guía de datos y ejecución](data/README.md) para ver los comandos y las entradas de cada notebook.

| Notebook | Archivos generados en `data/silver/` |
|---|---|
| [Audiovisual e inventario](notebooks/01_recipepredict_actividad1.ipynb) | `audiovisual.csv`, `inventario.csv` |
| [Rendimiento diario y retención D7](notebooks/01_limpieza_diario_retencion.ipynb) | `daily_performance_silver.csv`, `retention_d7_silver.csv`, `video_quality.csv` |
| [Shorts y totales D7](notebooks/01_limpieza_shorts.ipynb) | `shorts_y_d7_silver.csv` |

La ejecución desde una copia limpia con Python 3.12 generó los seis CSV. Para repetir el notebook de Shorts en la misma carpeta, mueve o renombra primero su CSV de salida.

## Equipo

| Integrante | Usuario de GitHub |
|---|---|
| Jorge Artiles | [@jorgeartsan-lgtm](https://github.com/jorgeartsan-lgtm) |
| Vittorio Perillo | [@vittorio-perillo](https://github.com/vittorio-perillo) |
| Pablo Roldan Gomez |[@proldang97](https://github.com/proldang97)|
| David Suarez Martin |[@davidsm0](https://github.com/davidsm0)|
| Adriana Ruiz González |[@adrianaruizgonzalez-lab](https://github.com/adrianaruizgonzalez-lab)|
