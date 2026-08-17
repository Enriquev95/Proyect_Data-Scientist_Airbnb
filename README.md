## Data Scientist - Airbnb

<img width="1536" height="1024" alt="Airbnb" src="https://github.com/user-attachments/assets/d642cc1c-911a-4072-912d-9ce42daf722e" />

El presente proyecto tuvo como objetivo analizar y modelar los factores asociados al precio de los alojamientos ofrecidos en la plataforma, utilizando técnicas de análisis exploratorio de datos, preparación de información, modelamiento estadístico y aprendizaje automático. A partir de la información disponible sobre las características de los alojamientos, su ubicación, capacidad, tipo de habitación, disponibilidad y comportamiento de las reseñas, se buscó construir modelos capaces de explicar y predecir el precio de los alojamientos.

El proceso comenzó con la exploración y depuración de la base de datos, identificando valores faltantes, posibles inconsistencias y valores extremos. Posteriormente, se analizaron las relaciones entre las variables mediante estadísticas descriptivas, visualizaciones y matrices de correlación. Debido a la fuerte asimetría de la variable price, se incorporó log_price como variable objetivo para mejorar el comportamiento de los modelos.

A continuación, se trataron los valores atípicos, se separaron las variables explicativas de la variable objetivo y se dividieron los datos en conjuntos de entrenamiento y prueba. Las variables numéricas fueron estandarizadas y las categóricas, como barrio y tipo de habitación, fueron transformadas mediante One-Hot Encoding, evitando fuga de información entre entrenamiento y prueba.

Finalmente, se desarrollaron y compararon modelos de regresión lineal, LASSO, Random Forest y Boosting. Además, se incorporó un análisis sencillo de procesamiento de lenguaje natural utilizando información textual de los alojamientos para generar nuevas variables relacionadas con las características descritas en sus publicaciones.
