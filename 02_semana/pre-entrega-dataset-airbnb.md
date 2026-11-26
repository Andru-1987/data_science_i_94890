# Pre-entrega 1: Selección y Validación del Dataset
## Mercado de Alojamientos Temporarios en Buenos Aires (Airbnb)

* **Actividad:** Pre-entrega 1: Selección y Validación del Dataset
* **Materia:** Data Science I — Proyecto Final
* **Estudiante:** [Nombre y Apellido]
* **Comisión:** [N° de Comisión]
* **Fecha de Entrega:** [DD/MM/AAAA]

---

## 1. Contexto de Negocio y Motivación

El mercado de alquileres temporarios mediados por plataformas digitales ha transformado profundamente la industria de la hospitalidad y el sector inmobiliario urbano en la Ciudad Autónoma de Buenos Aires (CABA). Como uno de los principales destinos turísticos, académicos y corporativos de América Latina, Buenos Aires presenta una alta heterogeneidad en su oferta habitacional, marcada por diferencias significativas entre barrios tradicionales (como Palermo, Recoleta o San Telmo) y zonas residenciales periféricas, así como por la estacionalidad turística y la dinámica cambiaria local.

Para propietarios individuales, administradores de propiedades (*property managers*) e inversores inmobiliarios, fijar la tarifa diaria adecuada constituye una decisión crítica de negocio. Una subvaloración del inmueble reduce directamente la rentabilidad del activo, mientras que una sobrevaloración provoca caídas en la tasa de ocupación y pérdida de competitividad frente a alojamientos similares en la misma zona.

La solución analítica propuesta busca aportar valor mediante el desarrollo de un modelo predictivo de precios basado en atributos objetivos de la propiedad, ubicación geográfica, capacidad y métricas de reputación del anfitrión. Esta herramienta permitirá estandarizar criterios de tasación diaria, detectar oportunidades de inversión subvaluadas y optimizar la estrategia comercial de nuevos anfitriones que ingresan al mercado porteño.

---

## 2. Definición del Problema de Data Science

> **Enfoque del Problema: Aprendizaje Supervisado — Regresión**  
> El problema se define explícitamente como una tarea de **Regresión**, dado que la variable objetivo (`price`) representa el precio diario del alojamiento expresado como un **valor numérico continuo**, el cual se busca estimar en función de múltiples variables predictoras estructurales, geográficas y comerciales.

### Pregunta de Investigación
¿En qué medida es posible predecir con precisión el precio diario (`price`) de un alojamiento publicado en Airbnb en la Ciudad Autónoma de Buenos Aires a partir de sus características físicas (tipo de propiedad, habitaciones, capacidad), su localización barrial y el historial de actividad y reseñas del anfitrión?

### Hipótesis Preliminares de Trabajo
* **Hipótesis Geográfica:** La ubicación por barrio (`neighbourhood_cleansed`) y las coordenadas geográficas (`latitude`, `longitude`) ejercen el mayor peso explicativo sobre la varianza del precio diario, concentrándose las tarifas más elevadas en el corredor norte (Palermo, Recoleta, Belgrano y Puerto Madero).
* **Hipótesis de Capacidad y Tipología:** El alquiler de propiedades completas (*Entire home/apt*) y una mayor capacidad de huéspedes (`accommodates`) y dormitorios (`bedrooms`) incrementan de forma no lineal el precio por noche respecto de habitaciones privadas o compartidas.
* **Hipótesis de Reputación:** Los anfitriones con distintivo de excelencia (`host_is_superhost`) y altas puntuaciones en reseñas (`review_scores_rating`) sostienen tarifas superiores en comparación con perfiles sin historial validado en condiciones equivalentes de ubicación y tamaño.

---

## 3. Ficha Técnica y Validación de Factibilidad del Dataset

El conjunto de datos seleccionado proviene del repositorio público de datos abiertos de Inside Airbnb correspondiente al relevamiento de alojamientos activos en la Ciudad Autónoma de Buenos Aires, alojado en formato CSV estructurado para análisis directo.

| Atributo Técnico | Detalle y Validación |
| :--- | :--- |
| **Nombre del Dataset** | Airbnb Listings — Ciudad Autónoma de Buenos Aires (`buenos_aires.csv`) |
| **Enlace Directo y Público** | [https://raw.githubusercontent.com/Andru-1987/csv_files_ds/refs/heads/main/buenos_aires.csv](https://raw.githubusercontent.com/Andru-1987/csv_files_ds/refs/heads/main/buenos_aires.csv) |
| **Origen de los Datos** | Inside Airbnb (datos públicos relevados de la plataforma Airbnb para CABA, Argentina) |
| **Formato y Codificación** | Archivo de valores separados por comas (CSV), codificación UTF-8 |
| **Volumen de Registros** | Supera ampliamente el umbral mínimo exigido de 5.000 a 10.000 filas (relevamiento urbano con más de 20.000 publicaciones activas en CABA, a confirmar conteo exacto en fase de ingesta). |
| **Dimensionalidad** | Supera el requisito mínimo de 12 columnas (estructura estándar de Inside Airbnb con más de 70 atributos descriptivos, geográficos, de disponibilidad y reseñas). |
| **Factibilidad Técnica** | **Alta.** Permite aplicar técnicas completas de limpieza de datos (conversión de cadenas monetarias a punto flotante, imputación de valores nulos en reseñas y dormitorios, codificación de variables categóricas de alta cardinalidad como barrios y detección de valores atípicos extremos). |

---

## 4. Diccionario de Datos Preliminar

A continuación se detallan 8 variables clave seleccionadas del conjunto de datos por su relevancia directa para el modelado predictivo de precios, indicando su identificador exacto, tipo de dato técnico (considerando su parseo para modelado) y significado en el dominio del negocio:

| Nombre de Variable | Tipo de Dato | Significado en el Mundo Real y Rol Analítico |
| :--- | :--- | :--- |
| `price` | Numérico continuo (`float`)* | **Variable Objetivo (Target).** Tarifa base publicada por noche de alojamiento. *\*En origen requiere limpieza de símbolos monetarios y separadores de miles para su conversión numérica.* |
| `neighbourhood_cleansed` | Categórico nominal (`string`) | Barrio oficial de la Ciudad Autónoma de Buenos Aires donde se ubica el inmueble (ej. Palermo, Recoleta, Belgrano, San Telmo), homologado según límites administrativos. |
| `room_type` | Categórico nominal (`string`) | Modalidad de alojamiento ofrecida al huésped: propiedad entera (*Entire home/apt*), habitación privada (*Private room*), habitación compartida o habitación de hotel. |
| `accommodates` | Numérico discreto (`int`) | Capacidad máxima de huéspedes permitidos en la propiedad. Es un indicador directo de la escala física del inmueble. |
| `bedrooms` | Numérico discreto (`int`) | Cantidad de dormitorios independientes disponibles en el alojamiento. Permite diferenciar monoambientes de unidades multifamiliares. |
| `latitude` / `longitude` | Numérico continuo (`float`) | Coordenadas geográficas exactas (sistema WGS84) del anuncio. Permiten calcular distancias a puntos de interés turístico, centros financieros y redes de transporte. |
| `host_is_superhost` | Booleano / Binario (`bool`) | Indica si el anfitrión posee la insignia de *Superhost* (`t`/`f`), otorgada por la plataforma a quienes cumplen altos estándares de tasa de respuesta, calificación y baja cancelación. |
| `review_scores_rating` | Numérico continuo (`float`) | Puntaje promedio general otorgado por los huéspedes tras su estadía (escala 0 a 5), reflejando la calidad percibida y satisfacción con el servicio. |