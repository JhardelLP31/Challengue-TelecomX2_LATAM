# 🤖 Challenge Telecom X (Parte 2) - Predicción de Evasión con Machine Learning

Este repositorio contiene la segunda parte del desafío de Data Science de **Alura Latam** y el programa **ONE**. Tras haber realizado el proceso ETL en la [Parte 1], el objetivo de este proyecto es construir un modelo predictivo para anticipar el *Churn* (Evasión) de clientes.

## 🎯 Objetivo
Desarrollar un modelo de Machine Learning capaz de identificar qué clientes tienen mayor riesgo de abandonar los servicios de Telecom X, analizando qué variables influyen más en esta decisión para tomar acciones de retención preventivas.

## 🛠️ Tecnologías Utilizadas
* **Python** (Pandas, NumPy)
* **Scikit-Learn (sklearn):** Para el modelado predictivo, escalado de datos y métricas de evaluación.
* **Imbalanced-Learn:** Para el balanceo de clases usando la técnica SMOTE.
* **Seaborn & Matplotlib:** Para el análisis de correlación y visualización de la Matriz de Confusión.
* **Google Colab:** Entorno de desarrollo.

## ⚙️ Metodología Aplicada
1. **Preprocesamiento:** Aplicación de *One-Hot Encoding* para variables categóricas y eliminación de columnas no predictivas (`ID_Cliente`).
2. **Análisis de Correlación:** Identificación temprana de variables con fuerte relación lineal hacia la variable objetivo.
3. **Prevención de Fuga de Datos (Data Leakage):** División estricta de datos (Train/Test Split 80-20) **antes** de aplicar técnicas de balanceo y escalado.
4. **Balanceo de Clases:** Uso de **SMOTE** exclusivamente en el set de entrenamiento para corregir el desbalanceo (74% retención vs 26% evasión) y evitar sesgos en la IA.
5. **Modelado:** Entrenamiento de un algoritmo de clasificación **Random Forest**.
6. **Evaluación:** Uso de `classification_report`, Matriz de Confusión y extracción de `feature_importances_`.

## 📊 Conclusiones del Modelo
El modelo demostró que las variables monetarias (`Cargo_Total`, `Cargo_Mensual`) y la antigüedad (`Meses_Contrato`) son los factores matemáticos más determinantes. 
Sin embargo, a nivel de negocio, **la mayor bandera de riesgo es tener un Contrato Mensual**, seguido por el uso del servicio de internet por Fibra Óptica. Se recomienda a Telecom X enfocar sus estrategias de retención (descuentos o mejoras de servicio) en incentivar la transición de contratos mensuales a contratos anuales.

---
*Desarrollado como parte de la formación en Data Science.*
