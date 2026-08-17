## 📊 Data

El proyecto utiliza una base de datos de alojamientos de **Airbnb en Bogotá**, que contiene información relacionada con las características de los alojamientos, su ubicación, capacidad, disponibilidad, reseñas y tipo de habitación.

Link: https://insideairbnb.com/get-the-data/

La base permite analizar los principales factores asociados al precio de los alojamientos y desarrollar modelos de aprendizaje automático capaces de estimar su valor.

### Contenido de la base
  
Entre las principales variables utilizadas se encuentran:

- `price`: precio del alojamiento, utilizada como variable objetivo.
- `log_price`: transformación logarítmica de `price`, utilizada para reducir la asimetría de la distribución del precio y mejorar el comportamiento de los modelos.
- `accommodates`: número de huéspedes que puede alojar la propiedad.
- `bedrooms`: número de habitaciones.
- `beds`: número de camas.
- `bathrooms`: número de baños.
- `minimum_nights`: número mínimo de noches requeridas para reservar.
- `maximum_nights`: número máximo de noches permitidas.
- `availability_365`: cantidad de días disponibles durante el año.
- `number_of_reviews`: número de reseñas recibidas.
- `neighbourhood_cleansed`: localidad o barrio donde se encuentra el alojamiento.
- `room_type`: tipo de alojamiento, por ejemplo, vivienda completa, habitación privada o habitación compartida.

### Datos utilizados para NLP

Además de las variables estructuradas, se utilizaron variables de texto disponibles en las publicaciones, principalmente `name` y `description`.

A partir de estos campos se generaron nuevas variables relacionadas con:

- Longitud del nombre.
- Número de palabras del nombre.
- Longitud de la descripción.
- Número de palabras de la descripción.
- Presencia y frecuencia de palabras clave asociadas a características del alojamiento, como cocina, WiFi, parking, piscina, terraza, gimnasio, balcón y lavadora.
