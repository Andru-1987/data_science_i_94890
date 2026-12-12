## 3. Desglose de la Pre-Entrega

- **Nombre de la actividad:** Pre-entrega: Estructura inicial del dataset del proyecto.
- **Objetivo:** Cargar el dataset propio seleccionado en la Pre-entrega 1, diagnosticar su estructura y calidad inicial con Pandas, aplicar un saneamiento preliminar mediante filtros booleanos y selección de columnas, y documentar los hallazgos.
- **Formato y entregable:** Un único archivo PDF resultante de exportar el Jupyter Notebook (`File -> Download as -> PDF via HTML` o impresión a PDF), con nombre sugerido `Apellido_Nombre_Checkpoint1.pdf`, donde se visualicen el código ejecutado, las tablas de salida y las celdas de análisis en Markdown.

### 3.a Resolución Paso a Paso de Ejercicios Prácticos

El flujo de referencia que debe contener el notebook exportado cubre los cinco bloques exigidos por la consigna:

- **Enunciado resumido:** Cargar el dataset del proyecto en Pandas, reportar sus dimensiones, tipos de datos, conteo de nulos y estadísticas descriptivas, aplicar al menos tres filtros booleanos y eliminar al menos una columna innecesaria, cerrando con una reflexión escrita.
- **Objetivo:** Verificar la integridad del dataset y obtener un subconjunto saneado listo para la etapa de visualización.
- **Decisiones de diseño y porqué:**
  - Usar `.info()` y `.describe()` antes de filtrar para detectar columnas numéricas leídas como `object` o rangos inverosímiles (como edades negativas o fuera de rango).
  - Combinar condiciones con `&` entre paréntesis en los filtros booleanos y reasignar explícitamente el resultado (`df_limpio = ...`) para no perder los cambios.
  - Descartar columnas sin valor analítico (por ejemplo, identificadores redundantes o notas libres) con `.drop(columns=[...])`.
- **Solución:**

```python
import pandas as pd

# 1. Carga e inspección inicial (el archivo debe estar en la misma carpeta del notebook)
df = pd.read_csv("dataset_proyecto.csv")
df.head()

# 2. Estructura base y diagnóstico de tipos de datos
print(f"Dimensiones iniciales (filas, columnas): {df.shape}")
df.info()

# 3. Perfilado inicial: conteo de valores nulos por columna y resumen estadístico
nulos_por_columna = df.isna().sum()
print("Valores nulos por columna:\n", nulos_por_columna)
df.describe()

# 4. Saneamiento y selección: aplicación de 3 filtros booleanos y eliminación de columna innecesaria
# Se reasigna a df_saneado para conservar los cambios sin depender de vistas temporales
df_saneado = df[
    (df["edad"] >= 18) &                 # Filtro 1: descartar edades menores o inválidas
    (df["edad"] <= 100) &                # Filtro 2: eliminar valores atípicos inverosímiles
    (df["estado_compra"] == "Completa")  # Filtro 3: acotar al segmento relevante del problema
].copy()

# Eliminación de al menos una columna que no aporta valor al problema de negocio
df_saneado = df_saneado.drop(columns=["codigo_interno_sucursal"])

print(f"Dimensiones tras saneamiento: {df_saneado.shape}")
```

```markdown
### Reflexión Inicial del Dataset
- **Problemas detectados:** La columna `edad` presentaba registros fuera de rango y `ingresos` contenía valores nulos identificados en `df.info()`.
- **Variables clave:** Se conservan `edad`, `ingresos` y `frecuencia_compra` como variables explicativas principales para el análisis posterior.
```

- **Criterio de aceptación:** El PDF exportado muestra la carga del archivo, el reporte de `.shape`, `.info()`, el conteo de nulos, `.describe()`, al menos tres filtros booleanos aplicados y persistidos en una variable, la eliminación de al menos una columna y la celda final en Markdown con los problemas detectados y variables clave.

