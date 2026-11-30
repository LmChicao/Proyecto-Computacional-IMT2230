# Proyecto-Computacional-IMT2230

## Integrantes:
Lucas Chicao, Catalina Diaz y Carlos Rico

## Descripción del proyecto
El proyecto computacional para el ramo Algebra Avanzada y Modelamiento para Ciencia de Datos (IMT2230) consiste en aplicar **Análisis Semántico Latente (LSA)** mediante la **descomposición en valores singulares (SVD)** sobre una matriz término–documento TF-IDF construida a partir de noticias únicas de la BBC en cinco categorías (*business*, *entertainment*, *politics*, *sport* y *tech*). El objetivo es explorar la estructura semántica del corpus, identificar agrupamientos temáticos y evaluar el compromiso entre dimensión y energía en las representaciones de rango reducido.

## Descripción del Repositorio
El repositorio contiene los siguientes archivos y carpetas:
- `data/`: Carpeta que contiene los datos utilizados en el proyecto, incluyendo el archivo `bbc-data.csv` con las noticias de la BBC.

- `jupyters/`: Carpeta que contiene el notebook `Desarrollo.ipynb` donde se realiza todo el procesamiento de los datos, la construcción de la matriz TF-IDF, la aplicación de SVD y la visualización de los resultados.

- `documentos/`: Carpeta que contiene el archivo `proyecto.pdf` con el enunciado del proyecto y la descripción de los pasos a realizar. Ademas de el archivo `Informe.pdf` con el informe final del proyecto, incluyendo los resultados obtenidos y las conclusiones.

- `README.md`: Archivo que contiene la descripción del proyecto, los integrantes y la estructura del repositorio.

## Instrucciones para ejecutar el proyecto
1. Clonar el repositorio en su máquina local.
2. Asegurarse de tener instaladas las dependencias necesarias, incluyendo `numpy`, `pandas`, `scikit-learn` y `matplotlib`.
3. Abrir el notebook `Desarrollo.ipynb` en Jupyter Notebook o Jupyter Lab.
4. Ejecutar las celdas del notebook en orden para reproducir el análisis y las visualizaciones presentadas en el informe final.
5. Consultar el archivo `Informe.pdf` para obtener un resumen de los resultados y las conclusiones del proyecto.

