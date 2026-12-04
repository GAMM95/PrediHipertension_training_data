# Predicción de hipertensión arterial

Proyecto de aprendizaje automático que explora indicadores de salud y compara clasificadores para estimar la presencia de hipertensión (`Hypertension`). El análisis y el entrenamiento están documentados en un notebook de Jupyter.

> **Aviso:** este proyecto tiene fines educativos y de análisis. El modelo no es una herramienta clínica ni sustituye la evaluación de un profesional de salud.

## Contenido

- [`Model/hypertension_model.ipynb`](Model/hypertension_model.ipynb): limpieza de datos, análisis exploratorio, balanceo con SMOTE, entrenamiento y evaluación.
- [`Model/hypertension_model.pkl`](Model/hypertension_model.pkl): modelo serializado generado por el notebook (Random Forest entrenado con datos balanceados mediante SMOTE).
- [`assets/dataset_hypertension.csv`](assets/dataset_hypertension.csv): conjunto de datos de hipertensión incluido en el proyecto.
- [`assets/hypertension_model.csv`](assets/hypertension_model.csv): datos procesados que el notebook exporta durante el análisis.
- [`assets/Diccionario de datos.docx`](assets/Diccionario%20de%20datos.docx): diccionario de datos.

## Datos

El notebook parte del conjunto **BRFSS 2015**, originalmente atribuido al [Heart Disease Health Indicators Dataset de Kaggle](https://www.kaggle.com/datasets/alexteboul/heart-disease-health-indicators-dataset/data). Describe la preparación de 253.588 registros y 22 columnas, incluida la variable objetivo `Hypertension` (0: sin hipertensión; 1: hipertensión). Entre las variables predictoras se encuentran edad, sexo, IMC, salud general, actividad física, colesterol y diabetes.

El notebook conserva una ruta de lectura local de otra máquina (`/PrediHipertension/dataset/2015.csv`). Para ejecutarlo en este repositorio, actualiza esa celda para que lea el CSV correspondiente dentro de `assets/`. Revisa también las rutas de salida: el notebook guarda algunos archivos en el directorio de trabajo actual.

## Requisitos

Se necesita Python y Jupyter Notebook o JupyterLab. El notebook utiliza estas bibliotecas:

- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn, imbalanced-learn
- XGBoost

Instalación de dependencias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost jupyter
```

## Ejecución

Desde la carpeta raíz del proyecto, abre Jupyter:

```bash
jupyter notebook
```

Luego abre `Model/hypertension_model.ipynb`, corrige la ruta de entrada indicada arriba y ejecuta las celdas en orden. El notebook realiza limpieza y análisis exploratorio, compara Random Forest, K-Nearest Neighbors, Decision Tree, Logistic Regression y XGBoost, y evalúa métricas como exactitud, precisión, recall y F1.

El sobremuestreo SMOTE debe aplicarse únicamente a los datos de entrenamiento para evitar contaminación entre entrenamiento y evaluación. Antes de interpretar resultados del notebook, comprueba que la partición de datos y el orden de ese paso sigan esa práctica.

## Uso del modelo serializado

El archivo `.pkl` se creó con `pickle` y requiere un entorno compatible con las versiones de Python y bibliotecas usadas al entrenarlo. Para cargarlo, usa únicamente modelos que tú mismo hayas generado o cuya procedencia confíes: deserializar archivos pickle de fuentes no confiables puede ejecutar código.

Este repositorio no incluye una API ni un script de predicción. Para inferencia, hace falta proporcionar las mismas variables de entrada y en el mismo orden que durante el entrenamiento; el notebook es la referencia para verificar ese esquema.
