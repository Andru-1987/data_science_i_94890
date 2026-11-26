# Data Science I — Temario y Herramientas del Curso

**Fuente:** Material de Lectura y Guías de Clase — CoderHouse (*Data Science I: Fundamentos para la Ciencia de Datos*).

---

##  Herramientas y Ecosistema Recomendado (Fuente)

* **Entornos de Desarrollo y Ejecución:** Anaconda / Conda (gestión de entornos virtuales aislados), Jupyter Notebook, Google Colab y Visual Studio Code (VS Code).
* **Control de Versiones:** Git y GitHub para alojamiento de repositorios, scripts y notebooks.
* **Lenguaje Principal:** Python 3.x.
* **Librerías Core:**
  * `NumPy`: Cálculo científico, arrays multidimensionales (`ndarray`), vectorización, broadcasting y álgebra lineal.
  * `Pandas`: Manipulación y análisis de datos tabulares (`Series` y `DataFrames`), ingesta (`.csv`, `.xlsx`), limpieza y agregaciones.
  * `Matplotlib` y `Seaborn`: Visualización estadística de datos, personalización de gráficos (`Figure`, `Axes`) y storytelling.
  * `Scikit-Learn`: Preprocesamiento (`StandardScaler`, `MinMaxScaler`), pipelines, modelos supervisados, no supervisados y métricas de evaluación.
  * `Joblib`: Serialización y persistencia de modelos entrenados.
* **Fuentes de Datasets:** Kaggle Datasets, Google Dataset Search, UCI Machine Learning Repository, Portal de Datos Abiertos de Argentina y Buenos Aires Data.

---

## Temario Semana a Semana

### Semana 1: Módulo 1 · Nivelación (Fuente)
* **Temas:** Definición de Data Science, roles en equipos de datos y ciclo de vida de un proyecto. Configuración del entorno reproducible con Conda y Jupyter/Colab. Lógica de programación, descomposición de problemas e introducción a Python (listas, diccionarios) y primer contacto con Pandas.
* **Entregable:** No consta pre-entrega evaluable en las fuentes.

### Semana 2: Módulo 2 · La Transformación Digital en la Industria 4.0 (Fuente)
* **Temas:** Impacto de los datos en procesos productivos y toma de decisiones empresariales. Ciclo de vida del dato, ética, privacidad y uso responsable. Estructura y anatomía de los datasets en Ciencia de Datos.
* **Pre-entrega 1:** Selección y validación del dataset del proyecto final (documento PDF/DOCX con contexto de negocio, definición del problema supervisado, ficha técnica con enlace funcional y diccionario de al menos 5 variables).

### Semana 3: Módulo 3 · Fundamentos de Python (Fuente)
* **Temas:** Tipos escalares, colecciones a fondo y operadores en Python. Estructuras de control de flujo (`if/elif/else`, bucles `for` y `while`). Creación de funciones reutilizables (`def`), funciones expresivas (`lambda`) e ingesta/radiografía inicial de datos con Pandas.
* **Segunda Pre-Entrega:** Notebook (`.ipynb` o Colab) con ingesta del dataset, radiografía técnica (`.shape`, `.info()`, `.describe()`), ranking de porcentajes de valores nulos y aplicación de funciones `def` y `lambda`.

### Semana 4: Módulo 4 · NumPy y Pandas (Fuente)
* **Temas:** Arrays multidimensionales (`ndarray`), vectorización, broadcasting y álgebra lineal con NumPy. Sinergia entre NumPy y Pandas (`Series` y `DataFrames`), preprocesamiento, integración e inspección inicial con `head`, `info` y `describe`.
* **Pre-entrega:** Checkpoint en Notebook exportado a PDF con carga, perfilado de nulos, resumen numérico y saneamiento inicial mediante filtros booleanos y selección de columnas.

### Semana 5: Módulo 5 · Manipulación de Datos: Pandas (Fuente)
* **Temas:** Gestión de valores faltantes (imputación/eliminación) y registros duplicados. Transformaciones con `map` y `apply` para creación de columnas. Agrupaciones y resúmenes con `groupby`, tablas dinámicas (`pivot_table`), fusión de tablas (`merge`/`join`) y manejo de fechas/series temporales (`resampling`).
* **Pre-entrega:** Limpieza rigurosa y análisis exploratorio sobre un dataset real con al menos 3 agrupaciones de negocio y documentación en `README.md` en GitHub.

### Semana 6: Módulo 6 · Visualizaciones Avanzadas en Data Science (Fuente)
* **Temas:** Arquitectura de `Matplotlib` (`Figure`, `Axes`) y personalización. Análisis univariado (histogramas, KDE) y multivariado/comparativo con `Seaborn` (boxplots, violinplots, scatter plots, heatmaps, pairplots). Storytelling con datos, regla de lectura en "Z" y principios de UI/UX en dashboards.
* **Pre-entrega:** Informe PDF con el EDA visual del proyecto (mínimo 5 visualizaciones estilizadas e interpretadas por escrito).

### Semana 7: Módulo 7 · Estadística y Preprocesamiento (Fuente)
* **Temas:** Estadística descriptiva (tendencia central, dispersión, sesgo, muestra vs. población) y detección de outliers (IQR, Z-Score). Normalización (`MinMaxScaler`) y estandarización (`StandardScaler`). Ingeniería de características (*Feature Engineering*) desde el contexto de negocio.
* **Pre-entrega:** Informe escrito (PDF/Word) de planificación de preprocesamiento sobre el caso práctico *"Tienda TechWorld"* (clasificación de variables, detección de suciedad, técnicas de limpieza y análisis de sesgo).

### Semana 8: Módulo 8 · Aplicaciones Prácticas de ML (Fuente)
* **Temas:** Mapa conceptual de IA, Machine Learning y Deep Learning; paradigmas de aprendizaje (supervisado, no supervisado y por refuerzo). Arquitectura interna de `Scikit-Learn` (*estimators*, *transformers*, *predictors*). Partición `train/test` y prevención del sobreajuste (*overfitting*).
* **Pre-entrega:** Documento (PDF/Word de máx. 1 página) formulando un caso de uso de ML aplicado a un problema real (variables necesarias, predicción esperada y análisis de sesgos).

### Semana 9: Módulo 9 · Aprendizaje Supervisado en Ciencia de Datos (Fuente)
* **Temas:** Fundamentos de regresión y clasificación supervisada. Regresión lineal e interpretación de coeficientes de negocio; Regresión Logística, KNN, Árboles de Decisión y ensambles (Random Forest). Manejo de clases desbalanceadas y validación cruzada.
* **Pre-entrega:** Informe comparativo entre un modelo base y uno complejo/ensamble evaluados en test mediante Matriz de Confusión, Precision, Recall, F1-Score y Curvas ROC-AUC.

### Semana 10: Módulo 10 · Aprendizaje No Supervisado (Fuente)
* **Temas:** Descubrimiento de patrones sin etiquetas mediante clustering y reducción de dimensionalidad. Algoritmo K-Means, selección de $k$ mediante Método del Codo y Coeficiente de Silueta. Agrupamiento por densidad con DBSCAN, reducción con PCA y *Customer Profiling*.
* **Pre-entrega:** Documento analítico (PDF/Markdown) justificando la elección técnica entre K-Means y DBSCAN, uso de PCA, perfiles de negocio para Marketing y mitigación de sesgos.

### Semana 11: Módulo 11 · Aplicaciones Prácticas de ML (Fuente)
* **Temas:** Traducción de problemas de negocio a flujos técnicos de ML de extremo a extremo. Construcción de `Pipelines` de Scikit-Learn frente a scripts manuales para prevenir el *data leakage*. Persistencia de modelos con `Joblib` y comunicación de resultados a *stakeholders*.
* **Pre-entrega:** Propuesta técnica (PDF/Word de máx. 2 páginas) estructurando una solución industrial de ML (escenario, tipo de aprendizaje, features/label, riesgos de datos y métricas de éxito).

### Semana 12: Módulo 12 · Proyecto Final: Data Science I (Fuente)
* **Temas:** Integración completa del flujo de trabajo de Ciencia de Datos: definición del problema, limpieza, EDA visual, ingeniería de características, entrenamiento, evaluación e interpretación estratégica orientada al negocio.
* **Entrega Final:** Link a un Jupyter Notebook integral de Ciencia de Datos reproducible, ejecutado de principio a fin y documentado con conclusiones accionables.
