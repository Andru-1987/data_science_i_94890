## 2. Desglose de la Pre-Entrega y Clase en Vivo

### Pre-entrega: Segunda Pre-Entrega: Ingesta, Radiografía y Funciones de Transformación
* **Tipo:** Actividad evaluable · parte del proyecto integrador [Fuente: Guía de lectura, p. 73]
* **Objetivo:** Integrar Pandas con lógica de programación pura en Python para importar el dataset elegido en la Pre-entrega 1, diagnosticar su estructura/calidad y programar funciones personalizadas de limpieza o transformación. [Fuente: Documento Semana 3 - Pre-entrega]
* **Formato de entrega:** Archivo Jupyter Notebook (`.ipynb`) o enlace a Google Colab con acceso público de lectura, ejecutado de principio a fin sin errores de sintaxis y con comentarios explicativos de negocio. [Fuente: Documento Semana 3 - Pre-entrega]
* **Estructura obligatoria (4 bloques):** [Fuente: Documento Semana 3 - Pre-entrega]
  1. **Ingesta de Datos y Primer Vistazo:** Importar `pandas`, cargar el `.csv` o `.xlsx` en `df` y mostrar las primeras 5 filas (`display(df.head())`).
  2. **Radiografía Técnica del Dataset:** Obtener dimensiones (`.shape`), tipos de datos (`.info()`), estadística descriptiva (`.describe()`) y redactar en una celda Markdown al menos **2 hallazgos o anomalías** (ej. ceros que deberían ser nulos, desviaciones estándar altas, *outliers*).
  3. **Diagnóstico de Datos Faltantes:** Calcular y mostrar ordenado de mayor a menor el porcentaje exacto de datos nulos por columna.
  4. **Lógica Algorítmica y Funciones Personalizadas:** Crear e implementar mediante `.apply()` (o estructuras nativas) una función formal (`def` con `if/elif/else`) basada en una regla de negocio y una función express (`lambda`) para una transformación rápida.
* **Criterios de aceptación:** [Fuente: Documento Semana 3 - Pre-entrega]
  * Enlace público y ejecutable sin errores.
  * Análisis en Markdown con al menos 2 hallazgos estadísticos.
  * Uso obligatorio de `def` con `if/else` (o `if/elif/else`) y al menos una función `lambda` aplicada al DataFrame.
  * Porcentaje de nulos calculado y ordenado por columna.
* **Puntaje:** No consta en las fuentes el puntaje específico de la Segunda Pre-Entrega (en otras pre-entregas el estándar es Total: 100 pts | Aprobación: 70 pts).

