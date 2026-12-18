# Pre-entrega: Estructura inicial del dataset del proyecto

## 1. Objetivo

Cargar el dataset del proyecto, diagnosticar su estructura y calidad inicial con Pandas, aplicar un saneamiento preliminar con filtros booleanos y selección de columnas, y documentar los hallazgos.

> No evaluamos solo el código. Evaluamos tu capacidad de **leer** lo que los datos te están diciendo: cada salida importante tiene que ir acompañada de un comentario que la interprete.

## 2. Qué tenés que entregar

| Ítem | Detalle |
|---|---|
| Formato | Un único archivo **PDF** exportado desde el Jupyter Notebook |
| Nombre | `Apellido_Nombre_Checkpoint1.pdf` |
| Contenido obligatorio | Código ejecutado, salidas visibles (tablas y resúmenes) y celdas Markdown con tus comentarios |

El PDF tiene que mostrar como mínimo:

- [ ] Carga del archivo con `pd.read_csv()` (o `pd.read_excel()`)
- [ ] `.head()`
- [ ] `.shape`
- [ ] `.info()` (tipos de datos)
- [ ] Conteo de nulos por columna (`.isna().sum()`)
- [ ] `.describe()`
- [ ] Al menos **tres filtros booleanos** combinados y guardados en una variable
- [ ] Eliminación de **al menos una columna** innecesaria
- [ ] Celda Markdown final con la **reflexión**: problemas encontrados y variables clave

## 3. Dataset de referencia

**Airbnb — Publicaciones de Buenos Aires (CABA)**

- Enlace: https://raw.githubusercontent.com/Andru-1987/csv_files_ds/refs/heads/main/buenos_aires.csv
- Cada fila es una publicación (alojamiento) con su barrio, ubicación, tipo de alojamiento, precio por noche, noches mínimas, reseñas y disponibilidad anual.

| Columna | Descripción |
|---|---|
| `id`, `name` | Identificador y título de la publicación |
| `host_id`, `host_profile_id`, `host_name` | Datos del anfitrión |
| `neighbourhood_group`, `neighbourhood` | Agrupación de barrios y barrio |
| `latitude`, `longitude` | Ubicación geográfica |
| `room_type` | Tipo de alojamiento (depto entero, habitación privada, etc.) |
| `price` | Precio por noche |
| `minimum_nights` | Noches mínimas de estadía |
| `number_of_reviews`, `last_review`, `reviews_per_month` | Actividad de reseñas |
| `calculated_host_listings_count` | Cantidad de publicaciones del anfitrión |
| `availability_365` | Días disponibles en el próximo año |
| `number_of_reviews_ltm` | Reseñas en los últimos 12 meses |
| `license` | Número de habilitación |

**Pregunta de investigación sugerida:**
¿Cómo varía el precio por noche de los departamentos enteros en Airbnb según el barrio y la actividad de la publicación (reseñas, disponibilidad, noches mínimas)?

Si trabajás con tu propio dataset, reemplazá la pregunta y las columnas por las tuyas: la estructura de la entrega es la misma.

## 4. Paso a paso

### Paso 1: Preparación

1. Creá una carpeta para la entrega.
2. Descargá el CSV en esa carpeta (o dejá que el notebook lo lea desde la URL).
3. Abrí Jupyter (Notebook, Lab, VS Code o Google Colab) y creá un notebook nuevo en esa carpeta.
4. En la primera celda, en Markdown, escribí el título, tu nombre y la pregunta de investigación.

### Paso 2: Carga e inspección

```python
import pandas as pd

df = pd.read_csv("buenos_aires.csv")
df.head()
```

```python
print(f"Dimensiones (filas, columnas): {df.shape}")
df.info()
```

**Qué mirar en `.info()`:**

- Columnas con muchos menos valores no nulos que el total de filas.
- Columnas numéricas leídas como texto (`object` / `str`).
- Fechas guardadas como texto.

### Paso 3: Perfilado inicial

```python
nulos = df.isna().sum()
porcentaje = (nulos / len(df) * 100).round(2)
pd.DataFrame({"nulos": nulos, "%": porcentaje}).sort_values("%", ascending=False)
```

```python
df.describe()
```

**Qué mirar en `.describe()`:**

- `min` / `max` inverosímiles (precios absurdos, valores negativos, 730 noches mínimas).
- Media muy distinta de la mediana (`50%`): indica valores extremos.
- Columnas con `count` = 0 (vacías por completo).

### Paso 4: Saneamiento y selección

Combiná condiciones con `&`, **cada condición entre paréntesis**, y **asigná el resultado a una variable**:

```python
df_saneado = df[
    (df["price"].notna()) &
    (df["price"].between(10_000, 1_000_000)) &
    (df["room_type"] == "Entire home/apt") &
    (df["number_of_reviews"] > 0) &
    (df["minimum_nights"] <= 30)
].copy()

df_saneado = df_saneado.drop(columns=["neighbourhood_group", "license", "host_profile_id"])
print(df_saneado.shape)
```

Cada filtro tiene que tener una **justificación** (comentario en el código o celda Markdown): por qué ese umbral y qué relación tiene con tu pregunta.

### Paso 5: Reflexión

Celda Markdown final que responda:

1. **¿Qué problemas encontraste en los datos?** Nulos, tipos incorrectos, outliers, columnas vacías, etc. Usá números concretos.
2. **¿Qué columnas serán tus variables clave?** La variable a explicar y las variables explicativas, con una línea de por qué cada una.

### Paso 6: Exportación a PDF

1. **Reiniciá y ejecutá todo:** `Kernel -> Restart & Run All`. Verificá que no haya errores y que se vean todas las salidas.
2. **Exportá:**
   - **Jupyter Notebook:** `File -> Download as -> PDF via HTML`
   - **JupyterLab:** `File -> Save and Export Notebook As -> WebPDF`
   - **Google Colab o cualquier entorno:** `Archivo -> Imprimir -> Guardar como PDF`
   - **Terminal:** `jupyter nbconvert --to webpdf Apellido_Nombre_Checkpoint1.ipynb`
3. **Renombrá** el archivo a `Apellido_Nombre_Checkpoint1.pdf`.
4. **Abrí el PDF** y revisá que las tablas no queden cortadas y que se lean los comentarios.

## 5. Errores comunes

| Error | Cómo evitarlo |
|---|---|
| Filtrar sin guardar (`df[df["x"] > 0]` sin asignar) | Asignar siempre: `df_saneado = df[...]` |
| Usar `and` / `or` en lugar de `&` / `|` | Pandas necesita `&`, `|` y paréntesis en cada condición |
| `SettingWithCopyWarning` al modificar el subconjunto | Agregar `.copy()` al final del filtro |
| PDF sin salidas | Ejecutar todas las celdas antes de exportar |
| Reflexión genérica | Citar números concretos que salieron de `.info()`, `.isna()` y `.describe()` |

## 6. Criterio de aceptación

El PDF muestra la carga del archivo, `.shape`, `.info()`, el conteo de nulos, `.describe()`, al menos tres filtros booleanos persistidos en una variable, la eliminación de al menos una columna y la celda final en Markdown con los problemas detectados y las variables clave.
