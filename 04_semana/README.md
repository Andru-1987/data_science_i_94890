## Módulo: NumPy y Pandas

## 1. Resumen Temático del Módulo: NumPy y Pandas

### Tema 1: Arrays multidimensionales y vectorización en NumPy
- **Definición breve:** El `ndarray` es la estructura central de NumPy: un arreglo multidimensional y homogéneo (todos sus elementos comparten un único `dtype`) con `shape` y `ndim` definidos. La vectorización consiste en aplicar operaciones sobre todo el arreglo sin escribir bucles en Python; el bucle ocurre dentro de código compilado en C.
- **Refuerzo:** Como el `dtype` es único, si mezclas enteros y decimales en la creación, NumPy convierte todo al tipo más general (`float64`). Además, `reshape` devuelve una *vista* siempre que es posible, es decir, no copia los datos. Por eso modificar la vista puede modificar el original.
- **Para qué sirve:** Procesar millones de registros numéricos con rapidez y poca memoria, delegando el cálculo a rutinas optimizadas (C, Fortran, BLAS/LAPACK).
- **Cómo funciona en pasos numerados:**
  1. Importar la librería con su alias estándar (`import numpy as np`).
  2. Convertir una lista de Python en un `ndarray` con `np.array`.
  3. Inspeccionar o reorganizar con `shape`, `ndim`, `dtype` o `reshape`.
  4. Aplicar operadores directamente sobre el arreglo completo.
- **Ejemplo mínimo:** Multiplicar un `ndarray` de precios por `1.21` en una sola operación, sin bucle `for`.
- **Relación con otros conceptos:** Es la base del *broadcasting*, del álgebra lineal y del motor interno de Pandas.

### Tema 2: Broadcasting y operaciones matemáticas sobre matrices
- **Definición breve:** El *broadcasting* describe cómo NumPy trata arrays de distinta forma en operaciones aritméticas. Se distingue de la multiplicación matricial (`@` o `np.dot`), que sigue la regla del álgebra lineal (columnas de la primera = filas de la segunda).
- **Refuerzo:** La documentación oficial indica que NumPy compara los `shape` empezando por la dimensión final (la más a la derecha) y avanzando hacia la izquierda. Dos dimensiones son compatibles si son iguales o si una de ellas es 1. Los arrays no necesitan tener el mismo *número* de dimensiones. El resultado tiene tantas dimensiones como el array de mayor dimensión, y en cada eje toma el tamaño mayor. Si no se cumple la regla, NumPy lanza `ValueError: operands could not be broadcast together`. [numpy](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- **Para qué sirve:** Escalar por una constante, centrar respecto a la media o normalizar (Z-score) en una línea y sin duplicar arreglos.
- **Cómo funciona en pasos numerados:**
  1. NumPy compara los `shape` de derecha a izquierda.
  2. Verifica que cada par de dimensiones sea igual o que una sea `1`.
  3. "Estira" virtualmente el array menor y ejecuta la operación elemento a elemento.
- **Ejemplo mínimo:** `datos_centrados = matriz_datos - medias`, con `matriz_datos` de forma `(3, 2)` y `medias` de forma `(2,)`.
- **Relación con otros conceptos:** Extiende la vectorización a arrays de distinto tamaño y sirve de puente hacia las transformaciones lineales.

### Tema 3: Álgebra lineal con NumPy
- **Definición breve:** Operaciones matriciales (`.T`, `@`) y herramientas de `np.linalg` para resolver sistemas (`solve`) y diagnosticar propiedades (`det`, `norm`, `eig`).
- **Refuerzo:** `np.linalg.solve(a, b)` lanza `LinAlgError` si `a` es singular o no es cuadrada. En la práctica, un determinante cercano a cero indica una matriz casi singular y resultados numéricamente inestables. Por eso conviene revisar `np.linalg.det(A)` antes de resolver. [numpy](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve)
- **Para qué sirve:** Transformar *features* (escalado, rotación), calcular modelos como OLS, medir similitud entre *embeddings* y reducir dimensionalidad (PCA).
- **Cómo funciona en pasos numerados:**
  1. Armar la matriz de coeficientes `A` y el vector `b`.
  2. Verificar que `A` sea cuadrada y no singular.
  3. Ejecutar la operación con `np.linalg`.
- **Ejemplo mínimo:** `x = np.linalg.solve(A, b)`.
- **Relación con otros conceptos:** Usa el `ndarray` y la multiplicación matricial como soporte de los algoritmos de Machine Learning.

### Tema 4: Sinergia entre NumPy y Pandas, Series, DataFrames e Inspección Inicial
- **Definición breve:** NumPy aporta el motor numérico homogéneo; Pandas es la interfaz tabular para datos heterogéneos y etiquetados mediante `Series` (1D) y `DataFrame` (2D, con `Index`).
- **Refuerzo:** Pandas usa distintos valores centinela para representar datos faltantes según el tipo de dato, por ejemplo `numpy.nan` para los tipos de NumPy. Los valores faltantes se propagan en las operaciones aritméticas entre objetos de pandas. `dropna()` elimina filas o columnas con datos faltantes, y `fillna()` los reemplaza por otros valores, ya sea un escalar o un valor por columna. Imputar con la media conserva el promedio pero reduce la varianza. [pandas.pydata](https://pandas.pydata.org/docs/user_guide/missing_data)
- **Para qué sirve:** Cargar archivos (`.csv`, `.xlsx`), alinear operaciones por índice, manejar `NaN`, diagnosticar el dataset (`head`, `shape`, `info`, `describe`) y hacer un saneamiento inicial.
- **Cómo funciona en pasos numerados:**
  1. Cargar el archivo con `pd.read_csv()`.
  2. Inspeccionar con `.head()`, `.shape`, `.info()` y `.describe()`.
  3. Cuantificar los `NaN` (`df.isna().sum()`) y decidir: eliminar o imputar.
  4. Filtrar con condiciones booleanas y descartar columnas irrelevantes.
- **Ejemplo mínimo:** `df = df[df['edad'] > 18]` tras detectar con `df.info()` columnas mal leídas como `object`.
- **Relación con otros conceptos:** Deja el dataset saneado para las visualizaciones y modelos de los módulos siguientes.

## 2. Ejercicios y Ejemplos Resueltos

### Ejercicio 1: Vectorización de precios (Tema 1)
**Enunciado:** Dada la lista `[100, 250, 80.5]`, calcula el precio con IVA de 21% sin usar `for`. Muestra además `shape`, `ndim` y `dtype`.

```python
import numpy as np

precios = np.array([100, 250, 80.5])
con_iva = precios * 1.21

print(con_iva)
print(precios.shape, precios.ndim, precios.dtype)
# [121.   302.5   97.405]
# (3,) 1 float64
```

### Ejercicio 2: Reshape y vistas (Tema 1)
**Enunciado:** Convierte `0..5` en una matriz `(2, 3)` y comprueba que modificar la vista altera el original.

```python
import numpy as np

a = np.arange(6)
m = a.reshape(2, 3)
m[0, 0] = 99
print(a)  # [99  1  2  3  4  5]
```

### Ejercicio 3: Centrar datos con broadcasting (Tema 2)
**Enunciado:** Resta a cada columna su media y luego aplica Z-score.

```python
import numpy as np

datos = np.array([[1., 10.],
                  [2., 20.],
                  [3., 30.]])        # (3, 2)

medias = datos.mean(axis=0)          # (2,)
centrados = datos - medias           # (3, 2) - (2,)

desv = datos.std(axis=0)
z = centrados / desv
print(centrados)
print(z)
```

### Ejercicio 4: Broadcasting incompatible (Tema 2)
**Enunciado:** Provoca y captura el error al sumar formas `(3, 2)` y `(3,)`. Luego corrígelo.

```python
import numpy as np

m = np.ones((3, 2))
v = np.array([1, 2, 3])

try:
    m + v
except ValueError as e:
    print("Error:", e)

print(m + v.reshape(3, 1))  # (3,2) + (3,1) es compatible
```

### Ejercicio 5: Sistema de ecuaciones (Tema 3)
**Enunciado:** Resuelve `2x + y = 5` y `x - y = 1`. Luego verifica la solución y prueba una matriz singular.

```python
import numpy as np

A = np.array([[2., 1.],
              [1., -1.]])
b = np.array([5., 1.])

print(np.linalg.det(A))      # -3.0 (distinto de cero)
x = np.linalg.solve(A, b)
print(x)                     # [2. 1.]
print(np.allclose(A @ x, b)) # True

S = np.array([[1., 2.],
              [2., 4.]])     # filas proporcionales: singular
try:
    np.linalg.solve(S, b)
except np.linalg.LinAlgError as e:
    print("Error:", e)
```

### Ejercicio 6: Producto matricial vs elemento a elemento (Tema 3)
**Enunciado:** Compara `*` y `@` con dos matrices 2x2.

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[0, 1], [1, 0]])

print(A * B)   # elemento a elemento
print(A @ B)   # producto matricial
print(A.T)     # transpuesta
```

### Ejercicio 7: Inspección y saneamiento con Pandas (Tema 4)
**Enunciado:** Crea un `DataFrame` con nulos, inspecciónalo, imputa la edad con la media, filtra mayores de 18 y descarta una columna irrelevante.

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "nombre": ["Ana", "Luis", "Eva", "Raúl"],
    "edad": [25, np.nan, 17, 40],
    "ciudad": ["BA", "CBA", None, "BA"],
    "id_interno": [1, 2, 3, 4],
})

print(df.head())
print(df.shape)
df.info()
print(df.describe())
print(df.isna().sum())

df["edad"] = df["edad"].fillna(df["edad"].mean())
df["ciudad"] = df["ciudad"].fillna("Desconocida")

df = df[df["edad"] > 18]
df = df.drop(columns=["id_interno"])
print(df)
```

### Ejercicio 8: Eliminar vs imputar (Tema 4)
**Enunciado:** Compara la varianza de una columna antes y después de imputar con la media.

```python
import pandas as pd
import numpy as np

s = pd.Series([10, 20, np.nan, 40, np.nan, 60])
print(s.var())                   # varianza original (ignora NaN)
print(s.fillna(s.mean()).var())  # menor tras imputar
print(s.dropna().var())          # igual a la original
```

## Bibliografia
- NumPy Manual, "Broadcasting": [https://numpy.org/doc/stable/user/basics.broadcasting.html](https://numpy.org/doc/stable/user/basics.broadcasting.html) [numpy](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- NumPy Manual, "numpy.linalg.solve": [https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve) [numpy](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve)
- pandas Documentation, "Working with missing data": [https://pandas.pydata.org/docs/user_guide/missing_data](https://pandas.pydata.org/docs/user_guide/missing_data) [pandas.pydata](https://pandas.pydata.org/docs/user_guide/missing_data)
---

## Algunos Analisis a tener en cuenta

### Error 1: Incompatibilidad de dimensiones en `reshape`
- **Síntoma:** NumPy lanza un error al intentar reorganizar un `ndarray` (por ejemplo, `arr.reshape(4, 3)` sobre un arreglo de 10 elementos).
- **Causa:** El producto de las nuevas dimensiones solicitadas no coincide exactamente con la cantidad total de elementos del array original.
- **Corrección:** Verificar previamente `arr.size` y elegir dimensiones cuyo producto sea idéntico al total de elementos (por ejemplo, `(5, 2)` para 10 elementos).

### Error 2: Confundir la multiplicación elemento a elemento (`*`) con la matricial (`@`) o fallar en *broadcasting*
- **Síntoma:** Excepciones `ValueError: operands could not be broadcast together with shapes...` o `ValueError: frames are not aligned / shapes not aligned`, o resultados numéricos inesperados al multiplicar matrices.
- **Causa:** Usar `*` esperando un producto de álgebra lineal, o usar `@` / `np.dot` sin alinear las dimensiones internas (por ejemplo, multiplicar dos matrices `3x2` sin transponer la segunda).
- **Corrección:** Reservar `*` para operaciones elemento a elemento compatibles por *broadcasting* (dimensiones iguales o `1` de derecha a izquierda) y `@` para multiplicación matricial, transponiendo con `.T` cuando sea necesario (`A @ B.T`).

### Error 3: Ignorar los tipos de datos (`dtypes`) en Pandas
- **Síntoma:** Falla al intentar calcular promedios, sumas o comparaciones numéricas sobre una columna que aparentemente contiene números.
- **Causa:** Pandas leyó la columna como tipo `object` (texto), habitualmente por la presencia de caracteres no numéricos encubiertos (como `'?'` o símbolos).
- **Corrección:** Revisar siempre `df.info()` antes de operar; limpiar o reemplazar caracteres inválidos por `np.nan` y convertir la columna con `pd.to_numeric()`.

### Error 4: Filtrar un `DataFrame` sin guardar los cambios
- **Síntoma:** Tras ejecutar `df[df['edad'] > 18]`, las filas inválidas siguen apareciendo en cálculos posteriores o en el `.describe()`.
- **Causa:** El filtrado booleano en Pandas devuelve un nuevo subconjunto sin modificar el `DataFrame` original in-place.
- **Corrección:** Asignar explícitamente el resultado del filtro a una nueva variable o sobrescribir la original (`df = df[df['edad'] > 18]`).

### Error 5: Imputar por la media sin evaluar su impacto estadístico ni el *Data Leakage*
- **Síntoma:** Disminución artificial de la dispersión de la variable y alteración de sus correlaciones tras rellenar los `NaN` con el promedio.
- **Causa:** La imputación estadística por la media concentra valores faltantes en un único punto, subestimando la varianza original; además, calcular esa media sobre todo el dataset antes de separar entrenamiento y prueba introduce fuga de datos (*Data Leakage*).
- **Corrección:** Documentar la contracción de varianza al imputar por la media, evaluar la mediana si hay *outliers*, y calcular cualquier estadística de imputación únicamente sobre el conjunto de entrenamiento una vez realizada la partición.

