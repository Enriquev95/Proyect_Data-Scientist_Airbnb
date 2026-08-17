🏠 Análisis y Predicción de Precios de Alojamientos en Airbnb – Bogotá

<img width="1536" height="900" alt="Airbnb" src="https://github.com/user-attachments/assets/d642cc1c-911a-4072-912d-9ce42daf722e" />

📌 Introducción

¿Qué determina realmente el precio de un alojamiento en Airbnb?

En un mercado donde la ubicación, las características del inmueble, el tipo de alojamiento, la disponibilidad y la experiencia de los huéspedes pueden generar diferencias importantes en el precio, el análisis de datos se convierte en una herramienta para comprender el comportamiento del mercado y apoyar mejores decisiones de pricing.

Este proyecto desarrolla un proceso completo de Data Analytics y Machine Learning aplicado a alojamientos de Airbnb en Bogotá. A partir de la información disponible, se realizó la exploración, limpieza y transformación de los datos para posteriormente construir y comparar diferentes modelos predictivos.

El objetivo principal es identificar los factores asociados al precio de los alojamientos y desarrollar un modelo capaz de estimar log_price, generando además conclusiones que puedan ser útiles desde una perspectiva de negocio.

¿Qué encontramos?

📍 La ubicación importa: barrios como Chapinero y Usaquén presentan diferencias importantes en el nivel de precios.

🏠 El tipo y las características del alojamiento son determinantes: capacidad, habitaciones, baños y tipo de propiedad ayudan a explicar las diferencias de precio.

🤖 Machine Learning mejora la predicción: se compararon modelos de regresión lineal, LASSO, Random Forest y Boosting.

🏆 Boosting fue el mejor modelo, alcanzando un RMSE de 0,4741 y un MAE de 0,3121 sobre datos que no habían sido utilizados durante el entrenamiento.

💡 El reto continúa en los alojamientos de mayor precio: el modelo presenta mayores errores en este segmento y tiende a subestimar algunos alojamientos de alto valor.

DEL DATO A LA DECISIÓN 💼 Insights de negocio

1. La ubicación y las características del alojamiento importan

Los resultados muestran diferencias importantes según barrio, tipo de alojamiento, capacidad y características físicas. Por ello, una estrategia de pricing debería considerar propiedades comparables dentro de la misma zona y categoría, en lugar de utilizar únicamente un precio promedio general.

2. Machine Learning puede apoyar las decisiones de pricing

El modelo Boosting demostró que es posible utilizar las características disponibles para generar una estimación de precio de referencia. Esto puede servir como herramienta de apoyo para identificar alojamientos cuyo precio se encuentre por encima o por debajo de lo esperado.

3. Los alojamientos de alto valor requieren mayor análisis

El modelo presenta mayores errores en el segmento de precios altos y tiende a subestimar algunos alojamientos. Por ello, para propiedades premium sería recomendable complementar la predicción con información adicional como calidad del inmueble, fotografías, ubicación específica, servicios, reputación del anfitrión y demanda temporal.


👤 By Enrique Vallejo Peñáfiel
Proyecto de Inteligencia de Negocios
Data Analytics · Machine Learning · Pricing · Airbnb Bogotá


Nota sobre la selección geográfica
El proyecto se desarrolla desde Ecuador. Inicialmente se consideró Quito; sin embargo, la disponibilidad de los datos no permitían realizar un análisis comparable al de Bogotá. Por ello, se seleccionó Bogotá como caso de estudio, donde se contó con información suficiente para desarrollar el proceso completo de Data Analytics y Machine Learning.
La elección de Bogotá responde a los datos disponibles, no a una menor relevancia del mercado ecuatoriano.


Quito, Ecuador · Julio 2026
