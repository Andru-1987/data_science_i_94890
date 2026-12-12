## Consigna y objetivo

El objetivo de la **Segunda Pre-Entrega: Ingesta, Radiografía y Funciones** es aplicar los fundamentos de programación en Python y exploración inicial de datos sobre el dataset elegido en la Pre-entrega 1. Deberás importar tus datos en un cuaderno interactivo, ejecutar un diagnóstico técnico completo de su estructura y programar funciones personalizadas para limpiar o transformar variables relevantes para tu problema de negocio.

## Requisitos funcionales y restricciones técnicas

El código debe ejecutarse de principio a fin sin errores de sintaxis y organizarse en 4 bloques obligatorios:

1. **Bloque 1 — Ingesta de Datos y Primer Vistazo:**
* Importar la librería Pandas (`import pandas as pd`).
* Cargar el dataset en formato `.csv` o `.xlsx` dentro de un DataFrame denominado `df`.
* Mostrar las primeras 5 filas de forma estilizada mediante `display(df.head())`.

2. **Bloque 2 — Radiografía Técnica:**
* Imprimir las dimensiones del dataset con `df.shape`.
* Ejecutar `df.info()` para inspeccionar columnas y tipos de datos (`dtypes`).
* Mostrar el resumen estadístico con `display(df.describe())`.
* Redactar en celdas Markdown al menos dos hallazgos estadísticos relevantes observados en los datos.

3. **Bloque 3 — Diagnóstico de Datos Faltantes:**
* Calcular y mostrar de manera ordenada (de mayor a menor) el porcentaje exacto de valores nulos de cada columna del dataset.

4. **Bloque 4 — Lógica Algorítmica y Funciones Personalizadas:**
* Diseñar e implementar al menos una función formal (`def`) que reciba un parámetro, utilice estructuras condicionales (`if`/`elif`/`else`) basadas en una regla de negocio del proyecto y retorne un nuevo valor.
* Diseñar e implementar al menos una función express (`lambda`) para realizar una transformación matemática o de texto rápida sobre otra columna.
* Aplicar ambas funciones sobre el DataFrame mediante `.apply()` (o estructuras nativas) para crear columnas nuevas o transformar las existentes.

## Entregables y formato de entrega

* **Formato:** Archivo de Jupyter Notebook (`.ipynb`) o enlace público de lectura a un cuaderno de Google Colab (o repositorio).
* **Estructura:** Código limpio, comentado y dividido en los 4 bloques señalados, acompañado de celdas Markdown con la interpretación de los hallazgos.

## Criterios de evaluación

| Criterio | Descripción | Concepto o ejercicio asociado |
| --- | --- | --- |
| Accesibilidad y ejecución del cuaderno | El enlace o archivo es accesible, está organizado en los 4 bloques solicitados y se ejecuta completo sin errores de sintaxis. | Ingesta y radiografía inicial con Pandas |
| Ingesta e inspección estructural (Bloques 1 y 2) | Carga correcta del dataset en `df` y ejecución adecuada de `.head()`, `.shape`, `.info()` y `.describe()`, junto con al menos dos hallazgos en Markdown. | Ingesta y radiografía inicial de datos con Pandas |
| Diagnóstico de datos faltantes (Bloque 3) | Cálculo preciso y ordenado de mayor a menor del porcentaje de valores nulos por columna. | Demostración Paso 2: Cálculo de datos faltantes |
| Función formal `def` con condicionales (Bloque 4) | Implementación de una función propia con `if`/`elif`/`else` alineada a una regla de negocio y aplicada al dataset. | Estructuras de control de flujo y funciones personalizadas |
| Función `lambda` y transformación (Bloque 4) | Implementación y aplicación correcta de una expresión `lambda` sobre una columna del DataFrame. | Funciones personalizadas y expresiones lambda |

## Pasos sugeridos para resolverla

1. Verifica que el archivo `.csv` o `.xlsx` de tu dataset esté accesible desde tu entorno de Jupyter Notebook o Google Colab.
2. Crea las secciones del cuaderno utilizando encabezados en Markdown para delimitar claramente los 4 bloques obligatorios.
3. Ejecuta la carga y la radiografía técnica, revisando con atención si los tipos de datos detectados por `.info()` coinciden con la naturaleza real de cada variable y anotando dos observaciones clave en Markdown.
4. Calcula la proporción de valores nulos multiplicando la media de nulos por 100 y ordénala de forma descendente.
5. Define una regla de negocio sencilla aplicable a una variable de tu proyecto para construir la función `def`, y elige una columna numérica o de texto para transformarla con `lambda`.
6. Reinicia el entorno y ejecuta todas las celdas en orden para confirmar que no existan errores antes de compartir el enlace público o subir el archivo.

## Errores frecuentes que se deben evitar

* **Compartir enlaces privados en Google Colab:** Entregar un enlace sin permisos de lectura impide la corrección del trabajo.
* **Dejar celdas desordenadas o con errores:** Ejecutar celdas fuera de secuencia puede ocultar variables no definidas; siempre verifica la ejecución lineal completa.
* **Omitir el análisis en Markdown:** Presentar únicamente tablas de `.describe()` sin redactar al menos dos hallazgos estadísticos incumple los criterios de aceptación.
* **No utilizar condicionales en la función `def`:** Definir una función que solo realice una operación aritmética simple sin estructura `if`/`else` no cumple el requisito algorítmico del Bloque 4.
