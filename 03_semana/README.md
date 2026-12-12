**Módulo 3 · Fundamentos de Python** (Semana 3 · 10 unidades) [Fuente: Guía de lectura / Documento Semana 3]

### Bloque A: Estructuras y Lógica Base en Python
* **Tipos escalares, colecciones y operadores:** [Fuente: Guía de lectura, p. 49 / Documento Semana 3]
  * *Definición breve:* Son los bloques constructivos básicos de Python (números, texto, booleanos) y estructuras nativas para agrupar datos (`list` con `[]`, `dict` con `{}`). [Fuente: Módulo 1 - Hoja de Ruta Analítica / Documento Semana 3]
  * *Para qué sirve:* Permiten representar entidades del mundo real (ej. nombre de un paciente, edad, seguro médico, valores de análisis clínicos) y evaluar condiciones mediante operadores de comparación. [Fuente: Documento Semana 3]
  * *Relación con el módulo:* Constituyen la base antes de escalar a estructuras tabulares profesionales cuando el volumen crece a miles o millones de filas. [Fuente: Documento Semana 3]
* **Colecciones a Fondo:** [Fuente: Guía de lectura, p. 54]
  * *Definición breve:* Profundización en estructuras nativas como diccionarios y listas aplicados a registros de datos. [Fuente: Documento Semana 3 - Temas clave clase en vivo]
  * *Detalle técnico:* No consta en las fuentes el desarrollo textual de las páginas 54-55.
* **Control de Flujo (Decisiones y Bucles en Datos):** [Fuente: Guía de lectura, p. 56]
  * *Definición breve:* Estructuras condicionales (`if`, `elif`, `else`) y ciclos repetitivos aplicados al procesamiento de registros. [Fuente: Documento Semana 3 - Pre-entrega / Clase en vivo]
  * *Para qué sirve:* Permite ejecutar reglas de negocio condicionales sobre los datos (ej. categorizar clientes o productos) y recorrer colecciones. [Fuente: Documento Semana 3 - Pre-entrega]
  * *Cómo funciona (lógica aplicada en fuentes):*
    1. Evalúa una condición booleana sobre un parámetro o fila.
    2. Si se cumple (`if`), ejecuta la transformación correspondiente.
    3. Evalúa condiciones alternativas (`elif`) o un caso por defecto (`else`). [Fuente: Documento Semana 3 - Pre-entrega]

### Bloque B: Modularización y Funciones de Transformación
* **Funciones reutilizables para limpiar y transformar datos:** [Fuente: Guía de lectura, p. 59]
  * *Definición breve:* Bloques de código encapsulados mediante la palabra clave `def` que reciben parámetros, aplican lógica de control de flujo y retornan un valor transformado. [Fuente: Documento Semana 3 - Pre-entrega]
  * *Para qué sirve:* Estandariza reglas de limpieza y categorización para aplicarlas de forma consistente sobre columnas completas de un dataset mediante `.apply()`. [Fuente: Documento Semana 3 - Pre-entrega]
* **Funciones Avanzadas (Expresiones `lambda`):** [Fuente: Guía de lectura, p. 64 / Documento Semana 3]
  * *Definición breve:* Funciones anónimas ("express") de una sola línea diseñadas para realizar transformaciones matemáticas o de texto atómicas y rápidas. [Fuente: Documento Semana 3 - Pre-entrega]
  * *Ejemplo mínimo:* Normalizar un texto a minúsculas o redondear una cifra sobre una columna usando `.apply()`. [Fuente: Documento Semana 3 - Pre-entrega]

### Bloque C: Ingesta y Diagnóstico Inicial con Pandas
* **Ingesta y Radiografía Inicial de Datos con Pandas:** [Fuente: Guía de lectura, p. 67 / Documento Semana 3]
  * *Definición breve:* Pandas es la librería de código abierto estándar para análisis y manipulación de datos estructurados en tablas (`DataFrame` en 2D y `Series` en 1D), apoyada sobre la velocidad de vectorización de NumPy. [Fuente: Documento Semana 3]
  * *Para qué sirve:* Permite importar archivos externos (`.csv` o `.xlsx`) y realizar un "chequeo médico" inicial de su salud estructural antes de limpiar o modelar. [Fuente: Documento Semana 3]
  * *Cómo funciona (pasos de diagnóstico):*
    1. **Carga:** Importar la librería (`import pandas as pd`) y leer el archivo en un DataFrame (`df`).
    2. **Inspección visual:** Ejecutar `.head()` para observar las primeras 5 filas.
    3. **Dimensiones y tipos:** Ejecutar `.shape` (filas, columnas) y `.info()` para auditar tipos de datos (`dtypes`) y detectar columnas numéricas leídas erróneamente como `object` (texto).
    4. **Resumen estadístico:** Ejecutar `.describe()` para obtener conteo, media, desviación estándar, mínimo, cuartiles (25%, 50%, 75%) y máximo.
    5. **Auditoría de nulos:** Calcular el porcentaje exacto de valores ausentes (`NA`/`NaN`) por columna. [Fuente: Documento Semana 3 - Pre-entrega / Inspección inicial]

---
### Clase en Vivo: Sesión de cierre del Módulo 3
* **Duración:** 120 minutos [Fuente: Documento Semana 3]
* **Objetivo:** Transformar la teoría de listas, ciclos y funciones en habilidades prácticas construyendo un flujo real de procesamiento de datos y depuración. [Fuente: Documento Semana 3]
* **Temas clave a cubrir:** [Fuente: Documento Semana 3]
  1. Sintaxis y Lógica: Refuerzo de operadores y estructuras de decisión.
  2. Manipulación de Estructuras: Diccionarios y listas aplicados a registros de datos.
  3. Modularización: Creación de funciones robustas y reutilizables.
  4. Introducción Práctica a Pandas: Ingesta y exploración veloz de datos.
* **Preparación previa solicitada:** [Fuente: Documento Semana 3]
  1. Tener instalado Python 3.x y un editor (VS Code o Jupyter Notebook).
  2. Repasar la unidad de *Funciones Reutilizables*.
  3. Traer dudas de las unidades anteriores para el bloque de resolución.
* **Actividades específicas y horario:** No consta en las fuentes el cronograma minuto a minuto ni la fecha/hora exacta de la sesión en vivo del Módulo 3.

---

## 3. Resolución Paso a Paso de Ejercicios Prácticos

### Ejercicio Único: Segunda Pre-Entrega (Ingesta, Radiografía y Funciones de Transformación)

* **Enunciado resumido:** Cargar el dataset seleccionado en la Pre-entrega 1 en un notebook, ejecutar su radiografía técnica completa, rankear el porcentaje de nulos por columna y aplicar dos funciones personalizadas (`def` y `lambda`) sobre el DataFrame. [Fuente: Documento Semana 3]
* **Objetivo:** Validar la integridad estructural de los datos crudos y demostrar dominio de estructuras condicionales y funciones en Python aplicadas a reglas de negocio reales. [Fuente: Documento Semana 3]
* **Decisiones de diseño:** [Derivado: basado en la estructura obligatoria y ejemplos de Documento Semana 3]
  * Se utiliza `display()` en lugar de `print()` para renderizar DataFrames en Jupyter/Colab con formato tabular legible, tal como indica el ejemplo oficial de la consigna. [Fuente: Documento Semana 3]
  * Para el cálculo de nulos se aplica la fórmula explícita `(df.isnull().sum() / len(df)) * 100` encadenada con `.sort_values(ascending=False)` para cumplir el ordenamiento requerido de mayor a menor. [Fuente: Documento Semana 3 + Derivado]
  * Las funciones personalizadas se diseñan defensivamente contemplando valores nulos (`pd.isna()`) antes de evaluar condiciones numéricas o de texto, evitando errores de ejecución (`TypeError` o `AttributeError`) sobre datos sucios. [Derivado: basado en "Confusión 3: Los datos sucios" del Documento Semana 3]

* **Solución de referencia (Código Python completo para Notebook):** [Derivado: construido a partir de los fragmentos y reglas de Documento Semana 3, usando como referencia el esquema de `ecommerce_customer_data.csv` citado en las fuentes]

```python
# ==========================================
# BLOQUE 1: INGESTA DE DATOS Y PRIMER VISTAZO
# ==========================================
import pandas as pd

# Cargamos el archivo CSV en un DataFrame llamado 'df' (requisito obligatorio)
# Nota: Si tu archivo es Excel, reemplaza por pd.read_excel("tu_archivo.xlsx")
df = pd.read_csv("ecommerce_customer_data.csv")

# Mostramos las primeras 5 filas de forma estilizada para verificar que las columnas
# y separadores se hayan interpretado correctamente
display(df.head())
```

```python
# ==========================================
# BLOQUE 2: RADIOGRAFÍA TÉCNICA DEL DATASET
# ==========================================

# 1. Dimensiones exactas (tupla: filas, columnas)
print(f"Dimensiones del dataset (filas, columnas): {df.shape}")

# 2. Tipos de datos (dtypes) y conteo de valores no nulos por columna
# Permite detectar si columnas numéricas fueron leídas como 'object' (texto)
print("\n--- Información estructural ---")
df.info()

# 3. Resumen estadístico de variables numéricas (media, std, min, cuartiles, max)
print("\n--- Estadística descriptiva ---")
display(df.describe())
```

*(Celda Markdown requerida a continuación del Bloque 2)* [Fuente: Documento Semana 3]:
```markdown
### Hallazgos de la Radiografía Técnica
1. **Anomalía en valores mínimos:** En la columna `Tenure` (meses de antigüedad), el valor mínimo es `0`, lo cual requiere validar si corresponde a clientes recién registrados en su primer mes o a valores faltantes codificados como cero.
2. **Dispersión y posibles outliers:** La desviación estándar (`std`) en variables transaccionales supera ampliamente a la mediana (`50%`), indicando asimetría positiva y presencia de valores extremos altos que deberán tratarse en etapas posteriores.
```

```python
# ==========================================
# BLOQUE 3: DIAGNÓSTICO DE DATOS FALTANTES
# ==========================================

# Calculamos el porcentaje exacto de nulos usando la regla de 3 explícita vista en clase:
# (Suma de nulos por columna / Total de filas) * 100
porcentaje_nulos = (df.isnull().sum() / len(df)) * 100

# Ordenamos de mayor a menor (ascending=False) y redondeamos a 2 decimales para legibilidad
ranking_nulos = porcentaje_nulos.sort_values(ascending=False).round(2)

# Estructuramos como DataFrame de diagnóstico para visualizarlo como tabla
tabla_diagnostico = pd.DataFrame({
    "Columna": ranking_nulos.index,
    "Porcentaje de Nulos (%)": ranking_nulos.values
})

display(tabla_diagnostico)
```

```python
# ==========================================
# BLOQUE 4: LÓGICA ALGORÍTMICA Y FUNCIONES PERSONALIZADAS
# ==========================================

# 1. Función Formal (def) con control de flujo condicional (if/elif/else)
# Regla de negocio: Segmentar la antigüedad del cliente ('Tenure') para estrategias de retención
def categorizar_antiguedad(meses):
    # Validamos primero si el dato es nulo para evitar errores de comparación
    if pd.isna(meses):
        return "Sin Dato"
    elif meses <= 6:
        return "Nuevo (Riesgo Alto)"
    elif meses <= 24:
        return "Regular"
    else:
        return "Fidelizado"

# Aplicamos la función formal mediante .apply() para crear una nueva columna analítica
df["Segmento_Antiguedad"] = df["Tenure"].apply(categorizar_antiguedad)


# 2. Función Express (lambda) para transformación atómica rápida
# Regla de negocio: Estandarizar texto a minúsculas y quitar espacios laterales
# (Ejemplo aplicado sobre una columna categórica de texto, ej. 'PreferredLoginDevice')
df["Dispositivo_Normalizado"] = df["PreferredLoginDevice"].apply(
    lambda x: x.strip().lower() if isinstance(x, str) else x
)

# Verificamos las nuevas columnas generadas
display(df[["Tenure", "Segmento_Antiguedad", "PreferredLoginDevice", "Dispositivo_Normalizado"]].head())
```

* **Criterio de aceptación (verificación):** [Fuente: Documento Semana 3]
  1. Reiniciar el kernel y ejecutar todas las celdas (`Run All`) verificando que no existan errores de sintaxis ni excepciones.
  2. Confirmar que `df.shape`, `df.info()`, `df.describe()` y la tabla ordenada de porcentaje de nulos imprimen salidas visibles.
  3. Verificar que existen al menos 2 observaciones analíticas redactadas en Markdown.
  4. Comprobar que las columnas nuevas creadas con `def` y `lambda` aparecen al final del DataFrame con valores coherentes.

---

## 4. Análisis de Casos Límite y Errores Comunes

1. **Asumir que Pandas limpia o tipifica automáticamente columnas mixtas ("Datos sucios"):** [Fuente: Documento Semana 3 - Confusión 3]
   * *Síntoma:* Al intentar operar matemáticamente o aplicar una función `def` con comparaciones numéricas (`>`, `<`) sobre una columna que aparenta ser numérica, Python lanza `TypeError: '<' not supported between instances of 'str' and 'int'`.
   * *Causa:* Si una columna numérica contiene un solo registro de texto (ej. `"Agotado"` o `"N/A"`), Pandas convierte toda la columna al tipo `object` (texto) al importarla.
   * *Corrección:* Auditar siempre el `df.info()` en el Bloque 2 antes de programar funciones numéricas y manejar tipos inesperados dentro de la función.

2. **Fallo de funciones `def` o `lambda` al encontrar valores nulos (`NaN`):** [Derivado: basado en el manejo de `NA`/`NaN` y funciones `.apply()` del Documento Semana 3]
   * *Síntoma:* La expresión `lambda x: x.lower()` arroja `AttributeError: 'float' object has no attribute 'lower'`.
   * *Causa:* En Pandas, los valores faltantes (`NaN`) se representan internamente como tipo flotante (`float`), por lo que no poseen métodos de cadena de texto (`str`).
   * *Corrección:* Incluir una guarda condicional al inicio de la función (`if pd.isna(x): return "Desconocido"`) o verificar el tipo (`if isinstance(x, str)`).

3. **Calcular mal el porcentaje de valores nulos:** [Fuente: Documento Semana 5 - Errores comunes a evitar, aplicable directamente al Bloque 3 del Módulo 3]
   * *Síntoma:* Los porcentajes de nulos por columna superan el `100%` o dan valores desproporcionados.
   * *Causa:* Dividir `df.isnull().sum()` entre la cantidad de columnas (`df.shape[1]`) en lugar del total de filas (`len(df)` o `df.shape[0]`).
   * *Corrección:* Utilizar explícitamente `(df.isnull().sum() / len(df)) * 100`.

4. **No asignar el resultado de `.apply()` a una columna del DataFrame:** [Derivado: basado en errores de persistencia en Pandas documentados en el material]
   * *Síntoma:* El código con `.apply()` se ejecuta y muestra una Serie en pantalla, pero al inspeccionar `df.head()` más adelante, la transformación no existe.
   * *Causa:* `.apply()` retorna una nueva Serie sin modificar el DataFrame original *in-place*.
   * *Corrección:* Asignar explícitamente el retorno a una columna nueva o existente: `df["nueva_columna"] = df["columna_origen"].apply(mi_funcion)`.

5. **Entregar enlace de Google Colab sin permisos de lectura o notebook sin salidas ejecutadas:** [Fuente: Documento Semana 3 - Criterios de aceptación]
   * *Síntoma:* El tutor no puede visualizar el código o las celdas aparecen vacías sin los resultados de `.info()`, `.describe()` o el ranking de nulos.
   * *Causa:* Permisos restringidos en Google Drive o exportación del `.ipynb` sin haber ejecutado previamente las celdas.
   * *Corrección:* Configurar el acceso compartido como *"Cualquier persona con el enlace: Lector"* y ejecutar todas las celdas de arriba hacia abajo antes de guardar/compartir.
