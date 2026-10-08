# Proyecto_Impagos

# 📊 Credit Scoring: Predicción de Riesgo de Crédito

**Autor:** Luis Alberto Varela Arcos

## 📝 Descripción del Proyecto
Este proyecto aborda uno de los problemas más críticos en el sector bancario: la clasificación de riesgo de crédito (*Credit Scoring*). 

El objetivo principal es construir un modelo predictivo de Machine Learning capaz de identificar si un cliente es de "Alto Riesgo" (1 - probable moroso) o "Bajo Riesgo" (0 - cliente cumplidor). La solución busca equilibrar el alto costo financiero que sufre la institución al aprobar tarjetas a clientes morosos, frente al riesgo comercial de perder negocio por rechazar a clientes con buen perfil crediticio.

## 🛠️ Tecnologías y Herramientas Utilizadas
* **Lenguaje:** Python
* **Análisis y Manipulación de Datos:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Pipelines, ColumnTransformer, Logistic Regression, Random Forest)
* **Entorno:** Jupyter Notebook / Visual Studio Code

## 🧹 Limpieza e Ingeniería de Datos
Para preparar los datos antes del modelado, se realizó un Análisis Exploratorio (EDA) y un preprocesamiento exhaustivo:
* **Manejo de Valores Nulos:** Imputación estratégica (ej. cruce de nulos con días de empleo para deducir el estado 'Unemployed', e imputación mediante cuartiles y medianas para variables continuas).
* **Tratamiento del Desbalanceo:** Identificación de un fuerte desbalance de clases, donde los morosos representan aproximadamente solo el 11% de la muestra.
* **Transformación:** Normalización y escalado de características para los modelos paramétricos.

## ⚙️ Modelado y Resultados
Se entrenaron y evaluaron múltiples algoritmos. A continuación, se presentan los resultados de los dos modelos finales seleccionados para la toma de decisiones:

### 1. Regresión Logística
* **Accuracy (Exactitud):** 60.32%
* **Recall (Sensibilidad):** 66.67%
* **Precision (Precisión):** 15.04%
* **ROC AUC:** 61.04%

### 2. Random Forest
* **Accuracy (Exactitud):** 93.55%
* **Recall (Sensibilidad):** 36.67%
* **Precision (Precisión):** 91.67%
* **ROC AUC:** 81.43%

## 🧠 Conclusiones y Selección del Modelo
Para este proyecto **se proponen ambos modelos**, ya que la elección final depende estrictamente de los objetivos estratégicos y el apetito de riesgo de la institución financiera. 

**¿Por qué el Accuracy puede ser engañoso en este contexto?**
En problemas con clases muy desbalanceadas (como este, donde el 89% de los clientes paga a tiempo), la métrica de *Accuracy* (Exactitud) no cuenta toda la historia. Un modelo podría obtener un 89% de Accuracy simplemente prediciendo que *todos* los clientes son buenos, pero fracasaría por completo en su verdadero trabajo: encontrar a los morosos.

* **El enfoque conservador (Ganador: Regresión Logística):**
  Aunque su *Accuracy* general es bajo (60.32%), su **Recall** es el más alto (66.67%). Esto significa que este modelo es mucho más agresivo y logra atrapar a la mayoría de los verdaderos morosos. La desventaja es su baja precisión (15.04%), lo que indica que genera "falsas alarmas" y rechazará a varios clientes buenos. Es el modelo ideal si el banco quiere **minimizar las pérdidas financieras a toda costa**.

* **El enfoque de expansión comercial (Ganador: Random Forest):**
  Este modelo logra un *Accuracy* sobresaliente del 93.55% y una Precisión altísima. Sin embargo, su **Recall** (36.67%) nos dice que deja escapar a casi dos tercios de los morosos reales. Es el modelo ideal si el objetivo de la empresa es **aprobar la mayor cantidad de tarjetas posible y evitar la fricción con los buenos clientes**, asumiendo que el departamento de cobranza podrá manejar la morosidad que el modelo dejó pasar.
