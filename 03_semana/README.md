# Fundamentos de Python

## Objetivos de aprendizaje

Al finalizar el módulo de Fundamentos de Python, serás capaz de:

* Diferenciar y utilizar tipos de datos escalares, colecciones y operadores en Python para representar información estructurada.
* Implementar algoritmos básicos mediante estructuras de control de flujo condicional y ciclos para resolver reglas de negocio.
* Diseñar funciones personalizadas formales (`def`) y expresiones anónimas (`lambda`) orientadas a la limpieza y transformación de datos.
* Cargar, inspeccionar y diagnosticar la calidad estructural y los valores faltantes de un dataset utilizando la librería Pandas.

## Conceptos clave

### Tipos escalares, colecciones y operadores

* **Definición:** Los tipos escalares representan valores individuales básicos (cadenas de texto `str`, números enteros `int`, decimales `float` y valores lógicos `bool`), mientras que las colecciones agrupan múltiples elementos (como listas `[]` y diccionarios `{}`). Los operadores permiten realizar cálculos aritméticos, comparaciones y evaluaciones lógicas sobre estos datos.
* **Por qué importa:** Constituyen los bloques fundamentales para que el entorno de programación distinga la naturaleza de cada variable y pueda operar sobre registros reales sin ambigüedades.
* **Ejemplo mínimo:**

```python
paciente = "Ana Torres"
edad = 34
tiene_seguro = True
glucosa_actual = 112.5
glucosa_anterior = 98.0

alerta_glucosa = glucosa_actual > glucosa_anterior
historial_glucosa = [glucosa_anterior, glucosa_actual]
registro_paciente = {"nombre": paciente, "edad": edad, "alerta": alerta_glucosa}

```

### Estructuras de control de flujo y ciclos

* **Definición:** Las estructuras condicionales (`if`, `elif`, `else`) bifurcan la ejecución de un programa según el cumplimiento de condiciones lógicas, mientras que los ciclos (`for`, `while`) permiten repetir operaciones sobre secuencias o colecciones de datos.
* **Por qué importa:** Permiten automatizar reglas de decisión del negocio y recorrer conjuntos de registros para validar, clasificar o depurar información de manera sistemática.
* **Ejemplo mínimo:**

```python
def evaluar_riesgo(glucosa):
    if glucosa >= 126:
        return "Alto"
    elif glucosa >= 100:
        return "Moderado"
    else:
        return "Normal"

```

### Funciones personalizadas y expresiones lambda

* **Definición:** Una función formal definida con `def` encapsula un bloque de código reutilizable que recibe parámetros, ejecuta lógica (como condicionales) y devuelve un resultado con `return`. Una expresión `lambda` es una función anónima de una sola línea pensada para operaciones rápidas y concisas.
* **Por qué importa:** Evitan la repetición de código, modularizan las reglas de transformación de variables y facilitan su aplicación directa sobre columnas completas de un dataset mediante métodos como `.apply()`.
* **Ejemplo mínimo:**

```python
# Función formal para categorización
def categorizar_monto(monto):
    if monto >= 1000:
        return "Premium"
    else:
        return "Estándar"

# Función express para transformación aritmética
aplicar_iva = lambda precio: round(precio * 1.21, 2)

```

### Ingesta y radiografía inicial de datos con Pandas

* **Definición:** Pandas es una librería de código abierto diseñada para la manipulación y análisis eficiente de datos tabulares mediante estructuras como los DataFrames. Permite importar archivos externos (`.csv`, `.xlsx`) y obtener un diagnóstico técnico de su estructura, tipos de datos y valores nulos.
* **Por qué importa:** Cuando se trabaja con miles o millones de filas, las colecciones nativas de Python resultan insuficientes; Pandas ofrece herramientas profesionales para realizar un chequeo inicial de la salud del dataset antes de cualquier análisis o modelado.
* **Ejemplo mínimo:**

```python
import pandas as pd

df = pd.read_csv("datos_clientes.csv")
print(df.shape)
df.info()
nulos_porcentaje = (df.isnull().mean() * 100).sort_values(ascending=False)

```

## Relación entre los conceptos

Los tipos de datos, operadores y colecciones conforman la base sintáctica necesaria para manipular valores individuales y agrupados. Sobre esa base se construyen las estructuras de control (`if`/`elif`/`else`) y las funciones (`def` y `lambda`), que encapsulan la lógica de negocio. Finalmente, Pandas actúa como el contenedor tabular (`DataFrame`) sobre el cual se ingesta el dataset real del proyecto y se aplican dichas funciones a escala mediante el método `.apply()`.

## Errores y confusiones frecuentes

* **Confundir tipos de datos numéricos con texto:** Cargar columnas numéricas que contienen símbolos o caracteres especiales provoca que Pandas las interprete como texto (`object`), impidiendo operaciones matemáticas posteriores.
* **Omitir el retorno en funciones `def`:** Escribir un `print()` dentro de una función personalizada en lugar de `return` provoca que, al aplicarla sobre un DataFrame con `.apply()`, la columna resultante quede llena de valores `None`.
* **No ordenar ni relativizar los datos faltantes:** Revisar únicamente el conteo absoluto de nulos sin calcular su porcentaje respecto al total de filas dificulta dimensionar la gravedad real de la pérdida de información en cada variable.

## Glosario breve

* **DataFrame:** Estructura de datos tabular bidimensional de Pandas organizada en filas y columnas etiquetadas.
* **Tipo escalar:** Dato atómico e indivisible en Python, como `int`, `float`, `str` o `bool`.
* **Función lambda:** Función anónima de una sola expresión utilizada para transformaciones puntuales.
* **Radiografía técnica:** Inspección estructural inicial de un dataset que abarca dimensiones, tipos de variables, estadísticas descriptivas y presencia de valores nulos.

---

# Contenido o Material de Clase

| Bloque | Tema y dinámica |
| --- | --- |
| 1. Apertura y conexión conceptual | Repaso de tipos de datos, colecciones y su transición hacia estructuras tabulares en Ciencia de Datos. |
| 2. Control de flujo y funciones en Python | Demostración en vivo de estructuras condicionales (`if`/`elif`/`else`), ciclos y diseño de funciones `def` y `lambda`. |
| 3. Ingesta y diagnóstico con Pandas | Carga de archivos `.csv`, inspección con `.head()`, `.shape`, `.info()`, `.describe()` y cálculo de nulos. |
| 4. Taller práctico y depuración | Resolución guiada de un flujo de limpieza sobre un dataset realista, identificación y corrección de errores de sintaxis y lógica. |
| 5. Cierre y repaso de Pre-entrega | Revisión de los 4 bloques obligatorios del entregable semanal y resolución de consultas. |

## Demostraciones paso a paso

### Paso 1: Carga y exploración estructural del dataset

```python
import pandas as pd

# Carga del archivo CSV en un DataFrame
df = pd.read_csv("ecommerce_customer_data.csv")

# Visualización de las primeras 5 filas
display(df.head())

# Dimensiones (filas, columnas), tipos de datos y resumen estadístico
print(f"Dimensiones del dataset: {df.shape}")
df.info()
display(df.describe())

```

### Paso 2: Cálculo ordenado del porcentaje de datos faltantes

```python
# Cálculo del porcentaje de valores nulos por columna ordenado de mayor a menor
porcentaje_nulos = (df.isnull().sum() / len(df)) * 100
porcentaje_nulos_ordenado = porcentaje_nulos.sort_values(ascending=False)

print(porcentaje_nulos_ordenado)

```

### Paso 3: Creación y aplicación de funciones personalizadas sobre el DataFrame

```python
# Función formal con regla de negocio condicional
def clasificar_ingresos(ingreso):
    if pd.isnull(ingreso):
        return "Sin dato"
    elif ingreso >= 50000:
        return "Alto"
    elif ingreso >= 20000:
        return "Medio"
    else:
        return "Bajo"

# Aplicación de la función formal con .apply()
df["segmento_ingreso"] = df["ingresos_anuales"].apply(clasificar_ingresos)

# Función lambda para transformación rápida sobre otra columna
df["ingresos_mensuales_est"] = df["ingresos_anuales"].apply(lambda x: round(x / 12, 2) if pd.notnull(x) else 0)

```

## Ejercicios guiados con resolución

### Ejercicio 1: Diagnóstico de salud de un registro clínico

* **Enunciado:** Dado un listado de diccionarios con registros de pacientes (`nombre`, `edad`, `glucosa`), escribe una función que clasifique cada medición de glucosa (`"Normal"` si es menor a 100, `"Precaución"` si está entre 100 y 125, y `"Alerta"` si es 126 o superior) y genere una nueva lista con los resultados.
* **Resolución:**

```python
pacientes = [
    {"nombre": "Lucía", "edad": 29, "glucosa": 92},
    {"nombre": "Carlos", "edad": 54, "glucosa": 118},
    {"nombre": "Marta", "edad": 61, "glucosa": 140}
]

def diagnosticar_glucosa(valor):
    if valor < 100:
        return "Normal"
    elif valor <= 125:
        return "Precaución"
    else:
        return "Alerta"

resultados = []
for p in pacientes:
    estado = diagnosticar_glucosa(p["glucosa"])
    resultados.append({"nombre": p["nombre"], "estado": estado})

print(resultados)

```

### Ejercicio 2: Transformación tabular con Pandas

* **Enunciado:** A partir de un DataFrame `df` con una columna numérica `precio_unitario` y una columna de texto `categoria`, crea una columna `precio_con_descuento` aplicando un 15 % de descuento mediante una función `lambda`, y normaliza el texto de `categoria` a mayúsculas sin espacios laterales.
* **Resolución:**

```python
df["precio_con_descuento"] = df["precio_unitario"].apply(lambda x: round(x * 0.85, 2))
df["categoria_limpia"] = df["categoria"].apply(lambda texto: texto.strip().upper())

```

## Preguntas para la audiencia y puntos de verificación

* ¿Qué diferencia práctica existe entre inspeccionar un dataset con `df.info()` frente a `df.describe()`?
* Si una columna numérica aparece como tipo `object` en `df.info()`, ¿qué ocurre si intentamos aplicarle una función `lambda` que multiplique sus valores por 2?
* ¿En qué escenarios conviene definir una función formal con `def` en lugar de utilizar una expresión `lambda`?

## Recursos de apoyo

* Entorno de ejecución: Jupyter Notebook o Google Colab.
* Dataset de proyecto seleccionado por cada estudiante en la Pre-entrega 1 (formato `.csv` o `.xlsx`).
* Librería de análisis de datos: Pandas.

---

## Bibliografia

* CoderHouse. *Data Science I: Fundamentos para la Ciencia de Datos · Guía de lectura* (Módulo 3: Fundamentos de Python, Unidad: Tipos escalares, colecciones y operadores en Python; Unidad: Ingesta y Radiografía Inicial de Datos con Pandas; Consigna y Criterios de Aceptación: Segunda Pre-Entrega — Ingesta, Radiografía y Funciones de Transformación).
* CoderHouse. *Programa del curso Data Science I* (Semana 3 — Módulo 3: Fundamentos de Python; Guión de clase en vivo: Fundamentos de Python: Sesión de Consolidación en Vivo).
