# Detección de Fraude con Google BigQuery ML

Proyecto de analítica de datos orientado a la detección de fraude en transacciones con tarjeta bancaria mediante **Google BigQuery**, **SQL**, **BigQuery ML** y **Python**.

El trabajo abarca desde la exploración y evaluación de la calidad de los datos hasta el entrenamiento y comparación de modelos de clasificación, la explicabilidad global, el análisis de sensibilidad de umbrales y la generación de probabilidades de riesgo mediante evaluación retrospectiva.

> **Alcance:** Evaluación sobre datos históricos (`ulb_fraud_detection`) con BigQuery ML; no constituye un sistema productivo ni un motor de *scoring* en tiempo real.

## Descripción del proyecto

El análisis utiliza el conjunto de datos público de transacciones europeas con tarjeta de crédito alojado directamente en Google BigQuery (`bigquery-public-data.ml_datasets.ulb_fraud_detection`), compuesto por **284.807 operaciones**, de las cuales **492** (`0,17 %`) están identificadas como fraudulentas.

### Principales etapas del proyecto

- Exploración y calidad del dato: análisis del volumen de transacciones, verificación de valores ausentes, detección de duplicados exactos mediante serialización JSON (`TO_JSON_STRING`) y medición del desbalance de clases.
- Partición temporal y transformación: segmentación cronológica de las operaciones (`data_split`) para evitar fuga de datos (*data leakage*) y transformación logarítmica del importe (`SAFE.LOG(Amount + 1)`) integrada en el modelo mediante cláusulas `TRANSFORM`.
- Modelización predictiva: entrenamiento y comparación directa en base de datos (*in-database*) de modelos `Logistic Regression` y `Boosted Tree Classifier` (XGBoost) mediante BigQuery ML.
- Evaluación y explicabilidad: análisis de `precision`, `recall`, `F1-score`, `ROC-AUC` y matriz de confusión (`ML.CONFUSION_MATRIX`), complementado con la atribución global de variables (`ML.GLOBAL_EXPLAIN`).
- Análisis de umbrales: evaluación exploratoria del equilibrio entre la tasa de detección de fraude (`recall`) y el volumen de falsos positivos ante distintos puntos de corte.
- Generación de predicciones: obtención de probabilidades de clase positiva mediante `ML.PREDICT` y `UNNEST(predicted_Class_probs)` sobre el tramo de prueba.

## Tecnologías utilizadas

- **Google BigQuery** (almacenamiento y procesamiento analítico)
- **SQL** (perfilado de datos, CTEs y consultas de evaluación)
- **BigQuery ML** (entrenamiento, transformación, evaluación y explicabilidad *in-database*)
- **Python** (análisis complementario, visualización de curvas y validación)
- **Google Colab** (entorno de ejecución del notebook)

## Contenido del repositorio

- `01_notebooks/`: notebook ejecutado con el flujo completo de consultas SQL, análisis exploratorio, entrenamiento, evaluación, explicabilidad y análisis de sensibilidad.
- `02_screenshots/`: capturas seleccionadas de las consultas y resultados obtenidos directamente en Google BigQuery.

## Evidencias de ejecución en Google BigQuery

Las capturas disponibles en el repositorio cubren las siguientes fases ejecutadas directamente en BigQuery:

1. **Desbalance de clases:** consulta en BigQuery que muestra la distribución entre **No fraude (0)** (`284.315` operaciones, `99,82 %`) y **Fraude (1)** (`492` operaciones, `0,17 %`).

   ![Desbalance de clases en BigQuery](02_screenshots/01_desbalance_clases.png)

2. **Auditoría de integridad y duplicados exactos:** consulta con CTE y `TO_JSON_STRING` para identificar duplicados exactos por clase (`1.822` registros afectados en operaciones legítimas y `32` en fraude).

   ![Auditoría de duplicados exactos en BigQuery](02_screenshots/02_duplicados_exactos.png)

3. **Evaluación comparativa de modelos:** salida de `ML.EVALUATE` sobre `data_split = FALSE` comparando `Regresión Logística (Baseline)` y `Boosted Trees` (`recall` de `1,0` y `roc_auc` de `0,9999` en esta ejecución).

   ![Comparativa de modelos en BigQuery ML](02_screenshots/03_evaluacion_modelos.png)

4. **Matriz de confusión:** detalle de aciertos y errores del modelo `Boosted Tree Classifier` mediante `ML.CONFUSION_MATRIX` sobre el tramo de prueba (`92.072` verdaderos negativos, `398` falsos positivos, `0` falsos negativos y `115` verdaderos positivos).

   ![Matriz de confusión en BigQuery](02_screenshots/04_matriz_confusion.png)

5. **Generación de predicciones y probabilidades:** consulta con `ML.PREDICT` y `UNNEST(predicted_Class_probs)` mostrando el *scoring* y la probabilidad de fraude por operación.

   ![Predicciones y probabilidades de fraude en BigQuery](02_screenshots/05_predicciones.png)

## Resultados y limitaciones

En la evaluación sobre el conjunto de prueba (`data_split = FALSE`), el modelo `Boosted Tree Classifier` superó al modelo base de regresión logística en las métricas principales (`ROC-AUC` de `0,9999` y `recall` de `1,0` en esa ejecución). No obstante, detectar todos los casos de fraude bajo el umbral por defecto conlleva falsas alarmas, por lo que calibrar el umbral según la capacidad operativa de revisión es clave antes de cualquier uso analítico o de decisión.

Se deben tener en cuenta las siguientes limitaciones:

- Ventana temporal acotada: el conjunto de datos cubre aproximadamente 48 horas de actividad, por lo que no permite evaluar deriva temporal (*data drift*) ni estacionalidad a largo plazo.
- Variables anonimizadas: las variables `V1`–`V28` son componentes transformados mediante PCA, por lo que limita la interpretación directa desde el punto de vista de negocio o comportamiento bancario.
- Análisis de umbrales exploratorio: la sensibilidad de umbrales se evalúa sobre el mismo conjunto de prueba; para fijar un umbral operativo sin sesgo sería necesario utilizar un conjunto de validación independiente.
- Alcance analítico: no se ha implementado un sistema en producción; el proyecto no incluye ingesta en tiempo real, integración con sistemas SIEM, gestión automatizada de alertas ni monitorización en producción.

## Fuente de datos

Conjunto de datos público de transacciones con tarjeta de crédito disponible directamente en Google Cloud Public Datasets:
- **Tabla en BigQuery:** `bigquery-public-data.ml_datasets.ulb_fraud_detection`

El notebook recoge las referencias exactas y los pasos reproducibles para ejecutar el análisis completo en un proyecto de Google Cloud.