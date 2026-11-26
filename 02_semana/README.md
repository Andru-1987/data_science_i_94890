**Semana 2 - Módulo 2: La Transformación Digital en la Industria 4.0**.

## Tema 1: Industria 4.0 y Transformación Digital

La Industria 4.0 es la cuarta revolución industrial: una tendencia hacia la transformación digital de la manufactura mediante la integración de IoT, computación en la nube, IA y machine learning en las operaciones productivas. El contraste clave con la Industria 3.0 está en el mantenimiento: pasa de ser programado o reactivo a **predictivo y basado en condiciones**, informado por datos de activos conectados. [ibm](https://www.ibm.com/mx-es/think/topics/industry-4-0)

Para profundizar:
- **IBM – "¿Qué es la Industria 4.0 y cómo funciona?"**: explica cómo el análisis de datos de sensores en planta da visibilidad en tiempo real y habilita mantenimiento predictivo con algoritmos de ML, reduciendo tiempos de inactividad. [ibm](https://www.ibm.com/es-es/topics/industry-4-0_old)
- **RS Components – "Digital Transformation in Industrial Maintenance"**: describe cómo IA, IIoT y gemelos digitales permiten analítica predictiva para evitar fallas de maquinaria antes de que ocurran. [uk.rs-online](https://uk.rs-online.com/web/content/smart-advanced-technologies/top-tech-trends/digital-transformation/digital-industrial-maintenance)
- **Artículo académico sobre mantenimiento predictivo con ML**: documenta casos reales como el sistema SOPHIA (Calabrese et al., 2020), que escala un framework IoT–ML a cientos de máquinas analizando terabytes de registros, y muestra la convergencia de tecnologías habilitadoras (IoT + Big Data + ML) que cataliza la Industria 4.0. [acijournal](https://acijournal.cl/index.php/ojs/article/download/3/51)
- El ejemplo del "caso integrado" es útil para tu síntesis: mantenimiento predictivo = sensores IoT (captura) + Big Data (patrones históricos) + IA (modelo de fallo) + nube (monitorización) + alertas al técnico. [es.scribd](https://es.scribd.com/document/964765721/4-3-Definicion-y-Principios-de-La-Industria-4-0-2025-10-21-1)

## Tema 2: Ciclo de Vida del Dato y del Proyecto de Data Science

El ciclo de vida más citado en la literatura sigue la metodología CRISP-DM: comprensión del negocio, comprensión de los datos, preparación, modelado, evaluación, despliegue y monitoreo. El **Análisis Exploratorio de Datos (EDA)** es la etapa donde se entienden distribuciones, se detectan valores faltantes y atípicos, y se visualizan relaciones antes de modelar. [institutodatascience](https://institutodatascience.org/guia/ciencia-de-datos/ciclo-de-vida-de-proyecto/)

Fuentes recomendadas:
- **IDSA – "Ciclo de vida de un proyecto de ciencia de datos"**: guía completa en español de las 7 etapas, ideal para contrastar con tu material de cátedra. [institutodatascience](https://institutodatascience.org/guia/ciencia-de-datos/ciclo-de-vida-de-proyecto/)
- **Emanuel Bombina – "Ciclo de vida de un Proyecto de Ciencia de Datos"**: presenta una versión extendida de 9 etapas (preprocesamiento/wrangling, EDA, modelamiento, evaluación, insights, despliegue, toma de decisiones), útil para ver variaciones del mismo marco. [emanuelbombina](https://www.emanuelbombina.com/datos/ciencia-de-datos/ciclo-de-vida-de-un-proyecto-de-ciencia-de-datos)
- Un punto clave que enfatizan ambas fuentes: todo comienza con **entender el problema de negocio y los objetivos** antes de tocar los datos — exactamente el paso 1 de tu módulo. [institutodatascience](https://institutodatascience.org/guia/ciencia-de-datos/ciclo-de-vida-de-proyecto/)

## Tema 3: Ética, Privacidad y Uso Responsable de los Datos

El marco normativo central es el **RGPD europeo**, que fija los principios de licitud, finalidad, minimización, exactitud, seguridad y confidencialidad. Para profundizar cada paso de tu módulo: [derechosdigitales.gob](https://www.derechosdigitales.gob.es/es/novedades/derecho-de-acceso-a-datos-con-fines-cientificos-historicos-estadisticos-o-de-archivo-en-interes-publico)

- **Minimización de datos**: la Comisión Europea aclara que la minimización aplica no solo a la cantidad de datos recogidos, sino también a quién puede accederlos, con qué fines se usan y cuánto tiempo se conservan. Para investigación científica, el RGPD (art. 89.1) exige usar datos anonimizados cuando sea posible; si no, al menos seudonimizados. [commission.europa](https://commission.europa.eu/document/download/4069ba20-4a32-4762-bba9-b6b9d0ba69da_en?filename=5._h2020_ethics_and_data_protection.pdf)
- **Anonimización y privacidad desde el diseño**: datos.gob.es publica una guía completa ("Introducción a la anonimización de datos") basada en el art. 25 del RGPD, con 7 principios de privacidad por diseño y por defecto — incluye eliminar variables no esenciales antes del almacenamiento, tal como describe tu módulo. [datos.gob](https://datos.gob.es/es/etiquetas/anonimizacion)
- **Novedad relevante (2026)**: el Comité Europeo de Protección de Datos (EDPB) publicó las *Guidelines 02/2026 on Anonymisation*, la guía más actualizada sobre cuándo un dato se considera verdaderamente anónimo bajo el RGPD. [edpb.europa](https://www.edpb.europa.eu/system/files_en?file=2026-09/edpb_guidelines_202602_anonymisation_v1_en_0.pdf)
- **Derecho al Olvido / datos sensibles**: el art. 9.2.j) del RGPD permite tratar incluso datos sensibles con fines científicos solo con garantías reforzadas: seudonimización, limitación de acceso y control ético. [derechosdigitales.gob](https://www.derechosdigitales.gob.es/es/novedades/derecho-de-acceso-a-datos-con-fines-cientificos-historicos-estadisticos-o-de-archivo-en-interes-publico)

## Tema 4: Caracterización de Datasets y Repositorios

La clasificación estructural (estructurados / semi-estructurados / no estructurados) te servirá para justificar la factibilidad de tu Pre-entrega 1. Los repositorios verificados en las búsquedas:

| Repositorio | Qué ofrece | Enlace |
|---|---|---|
| Kaggle Datasets | Miles de datasets con código y comunidad |  [kaggle](https://www.kaggle.com/datasets?hl=es) |
| Google Dataset Search | Buscador que indexa ~25 millones de datasets de toda la web |  [cloud.google](https://cloud.google.com/datasets?hl=es-419) |
| UCI Machine Learning Repository | Datasets clásicos pre-procesados para ML |  [kaggle](https://www.kaggle.com/general/199837) |
| Datos Abiertos Argentina | Portal nacional de datos públicos en formatos abiertos (relevante para tu contexto local en Buenos Aires) |  [argentina.gob](https://www.argentina.gob.ar/datos-abiertos) |
| Google Cloud Public Datasets | +200 datasets públicos en Marketplace |  [cloud.google](https://cloud.google.com/datasets?hl=es-419) |

Consejo práctico para la Pre-entrega: al elegir un dataset en Kaggle, verificá que cumpla el criterio de volumen del módulo (5.000–10.000 filas y ≥12 columnas) y elaborá el **diccionario de datos preliminar** clasificando cada variable como numérica, categórica, de texto, etc. — eso conecta directamente con el Tema 2 (ciclo de vida) y el Tema 3 (qué variables son legítimamente incluibles).

## Sugerencia de ruta de estudio

1. Empezá por la fuente de IBM  para consolidar el concepto de Industria 4.0 con ejemplos de mantenimiento predictivo. [ibm](https://www.ibm.com/es-es/topics/industry-4-0_old)
2. Seguí con la guía de IDSA  para mapear tu ciclo de vida de 6 pasos contra CRISP-DM. [institutodatascience](https://institutodatascience.org/guia/ciencia-de-datos/ciclo-de-vida-de-proyecto/)
3. Leé la guía de anonimización de datos.gob.es  — es la más práctica para aplicar ética a tu propio dataset. [datos.gob](https://datos.gob.es/sites/default/files/doc/file/introduccion_a_la_anonimizacion_de_datos-_tecnicas_y_casos_practicos_1.pdf)
4. Cerrá explorando Kaggle y Datos Abiertos Argentina  para elegir el dataset de tu Pre-entrega 1. [kaggle](https://www.kaggle.com/datasets?hl=es)

### Clase en Vivo
- **Nombre de la sesión:** La Transformación Digital en la Industria 4.0 - Sesión de Consolidación en Vivo [Fuente: Data Science I].
- **Temas cubiertos:**
  1. De la Teoría a la Fábrica: Casos reales de éxito y fracaso en digitalización [Fuente: Data Science I].
  2. Estrategia de Datos: Criterios de priorización en la captura de datos según el negocio [Fuente: Data Science I].
  3. Ética en la Práctica: Dilemas de privacidad en entornos industriales monoremonitorizados [Fuente: Data Science I].
  4. Taller de Dataset: Validación colaborativa de los criterios para la Pre-entrega 1 [Fuente: Data Science I].
- **Dinámicas prácticas:**
  - **Simulación "Consultoría Express 4.0" (30 min):** Trabajo grupal (breakout rooms de 4-5 personas) para diagnosticar una fábrica de calzado tradicional. Identificación de datos a capturar primero, tecnología 4.0 a aplicar y problema de negocio resuelto [Fuente: Data Science I].
  - **Análisis Crítico de Datasets (20 min):** Lluvia de ideas guiada sobre la proyección de un dataset "sucio" o sesgado para priorizar errores y deducir las 3 reglas de oro de validación [Fuente: Data Science I].
- **Datos no indicados en las fuentes:** `[No consta en las fuentes]` (El enlace directo de Zoom y la clave de anfitrión específica para cada comisión no constan en las lecturas teóricas).

---

## 3. Resolución Paso a Paso de Ejercicios Prácticos

### Ejercicio 1: Caso de Estudio "FitTrack Analytics" (Ética y Privacidad)
- **Etiqueta:** `[Fuente: "Data Science I", Módulo 2]`
- **Enunciado resumido:** La startup FitTrack proyecta recolectar Nombre, Edad, GPS en tiempo real, Ritmo cardíaco, Horas de sueño, Lista de contactos e Historial de farmacia para construir un "Score de Salud".
- **Objetivo:** Auditar el flujo de datos aplicando los principios del RGPD para pasar de la teoría a un diseño seguro y ético.
- **Decisiones de diseño y fundamentación:**
  - *Eliminación de campos excesivos:* Se descartan "Lista de contactos" e "Historial de farmacia" por no ser indispensables para un Score de Salud, cumpliendo el principio de minimización [Derivado: apoyado en principio de minimización del RGPD].
  - *Pseudonimización de GPS y datos biométricos:* Separar la identidad del usuario de sus datos fisiológicos para reducir riesgos de filtración [Derivado: apoyado en Privacidad desde el Diseño].
- **Solución detallada:**

```markdown
### 1. Clasificación de Datos
- Necesarios: Edad, Ritmo cardíaco, Horas de sueño.
- Sensibles: Ubicación GPS en tiempo real, Datos fisiológicos.
- Excesivos (A eliminar): Lista de contactos, Historial de compras en farmacias.

### 2. Checklist de Privacidad (RGPD)
- Finalidad: Calcular el Score de Salud y evolución física del usuario.
- Minimización: Eliminación de contactos e historial de farmacias.
- Transparencia: Banner informativo previo indicando el uso de GPS solo durante rutinas activas.
- Base Legal: Consentimiento explícito (Opt-in) mediante casilla no premarcada.

### 3. Mecanismo de Derecho al Olvido
- Botón en app: "Eliminar mi cuenta y datos asociados", ejecutando un script de supresión física en la base de datos en menos de 72 horas.

### 4. Privacidad desde el Diseño
- Medida 1: Pseudonimización (reemplazo de ID de usuario por hash aleatorio en tablas analíticas).
- Medida 2: Encriptación de extremo a extremo (AES-256) en la transmisión de datos GPS.

### 5. Matriz de Riesgos Éticos
- Riesgo 1: Discriminación por salud -> Acción: Prohibición explícita de venta de datos a aseguradoras.
- Riesgo 2: Doxxing por GPS -> Acción: Difuminado de coordenadas (agregación a nivel de barrio).
- Riesgo 3: Uso no autorizado de contactos -> Acción: Cancelación de la función de importación de agenda.
```

- **Criterio de aceptación:** Clasificación precisa de las 5 categorías de datos, respuesta fundamentada al checklist de privacidad, definición del mecanismo de supresión y mitigación concreta de 3 riesgos éticos.

---

### Ejercicio 2: Modelo de Referencia - Pre-Entrega 1 (E-Commerce Churn)
- **Etiqueta:** `[Derivado: construido aplicando la consigna oficial de la Pre-entrega 1]`
- **Enunciado resumido:** Confeccionar la documentación oficial para la Pre-entrega 1 utilizando un caso real de predicción de abandono de clientes en comercio electrónico.
- **Objetivo:** Elaborar un documento de referencia que cumpla al 100% con los criterios de evaluación de la rúbrica.
- **Decisiones de diseño y fundamentación:**
  - *Selección de dataset:* Se utiliza un conjunto con 5.500 filas y 12 columnas para superar el umbral mínimo de factibilidad [Fuente: Data Science I].
  - *Formulación:* Enfoque de Clasificación Binaria al predecir la variable discreta `Churn` (0 o 1) [Fuente: Data Science I].
- **Solución detallada:**

```markdown
# Pre-Entrega 1: Selección y Validación del Dataset

## 1. Contexto de Negocio y Motivación
Sector: Comercio Electrónico (E-Commerce).
El costo de adquisición de clientes nuevos es 5 veces mayor que el de retención. Este proyecto busca identificar patrones de comportamiento en clientes activos para anticipar su abandono y permitir al equipo de marketing desplegar campañas de retención personalizadas.

## 2. Definición del Problema de Data Science
Pregunta de investigación: ¿Es posible predecir si un cliente activo abandonará la plataforma en el próximo mes basándonos en su historial transaccional y de reclamos?
Tipo de problema: Aprendizaje Supervisado - Clasificación Binaria (Target: Churn, donde 1 = Abandona, 0 = Permanece).

## 3. Ficha Técnica del Dataset
- Fuente: Kaggle (E-Commerce Customer Behavior & Churn Dataset)
- Enlace funcional: [suspicious link removed]
- Volumen: 5.500 filas (registros) y 12 columnas (variables). Factible según los criterios requeridos (>= 5.000 filas y >= 12 columnas).

## 4. Diccionario de Datos Preliminar
| Variable | Tipo de Dato | Significado / Descripción |
| :--- | :--- | :--- |
| Customer_ID | Categórico / Numérico | Identificador único del cliente en la base de datos. |
| Tenure | Numérico (Discreto) | Cantidad de meses que el cliente lleva registrado en la app. |
| WarehouseToHome | Numérico (Continuo) | Distancia en km desde el almacén hasta el domicilio. |
| OrderAmountHikeFromlastYear | Numérico (Continuo) | Porcentaje de incremento de compras respecto al año anterior. |
| Complain | Binario (0 / 1) | Indica si el cliente realizó un reclamo en el último mes (1=Sí, 0=No). |
| Churn | Binario (Target) | Etiqueta de abandono de la plataforma (1=Abandona, 0=Permanece). |
```

- **Criterio de aceptación:** Documento estructurado en las 4 secciones requeridas, enlace funcional provisto, cumplimiento estricto de volumen (>= 5.000 filas / 12 cols) y diccionario con 5+ variables clave descritas.

---

## 4. Análisis de Casos Límite y Errores Comunes

### Caso Límite / Error 1: Seleccionar Datasets de "Juguete" (Ej. Iris o Titanic)
- **Etiqueta:** `[Fuente: "Data Science I", Módulo 2]`
- **Síntoma:** Pérdida de hasta un 30% del puntaje en el criterio de pertinencia y factibilidad técnica de la rúbrica.
- **Causa:** Elegir datasets clásicos orientados a prácticas iniciales que poseen un volumen muy reducido (< 1.000 filas o < 10 columnas) y que no representan retos reales de curaduría.
- **Corrección:** Filtrar en repositorios como Kaggle o UCI Machine Learning Repository seleccionando explícitamente filtros de tamaño que garanticen un mínimo de 5.000 a 10.000 filas y al menos 12 atributos.

### Caso Límite / Error 2: Inconsistencia entre el Problema Planteado y el Tipo de Aprendizaje
- **Etiqueta:** `[Fuente: "Data Science I", Módulo 2]`
- **Síntoma:** El estudiante declara que resolverá un problema de "Clasificación", pero la variable objetivo identificada es numérica continua (ej. `Monto_Gastado_USD`).
- **Causa:** Confusión entre la predicción de categorías discretas y el pronóstico de valores numéricos continuos.
- **Corrección:** Auditar el tipo de dato de la variable `Target`:
  - Si la variable es categórica o binaria (ej. `Satisfecho` / `No Satisfecho`, `Churn` 0/1), definir como **Clasificación**.
  - Si la variable es numérica continua (ej. `Precio`, `Ingresos`), definir como **Regresión**.

### Caso Límite / Error 3: Violación del Principio de Minimización de Datos en el Entorno Analítico
- **Etiqueta:** `[Fuente: "Data Science I", Módulo 2]`
- **Síntoma:** Inclusión innecesaria de nombres reales, documentos de identidad o agendas de contactos en la ficha y diccionario de datos.
- **Causa:** Asumir que la ingesta de datos debe copiar ciegamente todas las columnas de la fuente original sin aplicar curaduría ética previa.
- **Corrección:** Aplicar un filtro de minimización en la etapa de preparación eliminando variables identitarias o pseudonimizándolas antes de estructurar el diccionario de datos definitivo.

### Caso Límite / Error 4: Enlace Privado o No Funcional a la Fuente de Datos
- **Etiqueta:** `[Fuente: "Data Science I", Módulo 2]`
- **Síntoma:** Calificación de 0 pts en el criterio "Ficha técnica y enlace funcional" de la rúbrica.
- **Causa:** Copiar la dirección URL de la barra de navegación estando autenticado en un almacenamiento privado o subir una ruta local (`C:\MisDocumentos\...`).
- **Corrección:** Probar el enlace ingresando desde una ventana de navegación de incógnito sin sesión iniciada para verificar que redirija directamente a la página pública de Kaggle, UCI o Google Dataset Search.


