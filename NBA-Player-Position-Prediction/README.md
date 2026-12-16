# 🏀 NBA Player Position Prediction | Machine Learning with R

Análisis predictivo de la posición de los jugadores de la NBA durante la temporada 2022-2023 mediante técnicas de clasificación supervisada.

## 📌 Descripción del proyecto

Este proyecto tiene como objetivo analizar si las características físicas y las estadísticas de rendimiento de los jugadores permiten identificar a aquellos registrados como pívots en la NBA.

Se desarrolla un problema de clasificación binaria utilizando regresión logística, comparando un modelo de referencia con otro que incorpora un conjunto ampliado de variables predictoras.

El proyecto abarca las distintas fases de un análisis de datos: limpieza, exploración, preparación, modelización, evaluación e interpretación de resultados.

## 🎯 Objetivos

- Analizar las características físicas y estadísticas de los jugadores.
- Estudiar las diferencias entre pívots y jugadores de otras posiciones.
- Desarrollar modelos de clasificación mediante regresión logística.
- Comparar el rendimiento de diferentes especificaciones.
- Evaluar la capacidad de detección de la categoría minoritaria.
- Interpretar los resultados y las limitaciones de los modelos.

## 🛠️ Tecnologías y herramientas

- **R:** lenguaje de programación utilizado para el análisis.
- **RStudio:** entorno de desarrollo.
- **dplyr:** manipulación y preparación de datos.
- **ggplot2:** visualización de datos.
- **caret:** partición de datos y evaluación de modelos.
- **pROC:** análisis de curvas ROC y cálculo del AUC.
- **brglm2:** estimación logística con corrección de sesgo.
- **knitr:** generación de informes reproducibles mediante R Markdown.

## 📊 Datos y metodología

El análisis utiliza un conjunto de datos de 248 observaciones y 17 variables correspondientes a la temporada 2022-2023.

Tras el proceso de limpieza, se obtuvieron 239 observaciones válidas para el modelado.

La variable objetivo se define de forma binaria:

- **Pivot:** jugadores registrados como pívots.
- **No pivot:** jugadores registrados en cualquier otra posición.

La metodología se estructura en las siguientes fases:

1. Limpieza y preparación de los datos.
2. Análisis exploratorio y estadística descriptiva.
3. Identificación del desequilibrio entre clases.
4. División estratificada en entrenamiento (60 %) y prueba (40 %).
5. Entrenamiento de dos modelos de regresión logística.
6. Evaluación mediante métricas de clasificación y curvas ROC.
7. Interpretación de resultados y conclusiones.

### Modelos desarrollados

**Modelo 1. Regresión logística de referencia**

Utiliza dos variables predictoras:
- Puntos anotados (PTS).
- Faltas personales (PF).

**Modelo 2. Regresión logística ampliada**

Incorpora características físicas y estadísticas de rendimiento:
- Edad, altura y peso.
- Porcentajes de tiro.
- Rebotes, asistencias, robos y tapones.
- Pérdidas de balón, faltas personales y puntos.

Para el segundo modelo se utiliza el procedimiento de corrección de sesgo de `brglm2`.

## 📈 Resultados principales

Los modelos se evalúan sobre un conjunto de prueba independiente de 95 observaciones.

| Métrica | Modelo base | Modelo ampliado |
|---|---:|---:|
| Accuracy | 85,26 % | 94,74 % |
| Precision | 66,67 % | 91,67 % |
| Recall | 13,33 % | 73,33 % |
| F1-score | 0,222 | 0,815 |
| AUC | 0,791 | 0,977 |

### Principales conclusiones

El modelo ampliado obtiene un rendimiento superior al modelo de referencia en las principales métricas de evaluación.

Destaca especialmente la mejora en la identificación de jugadores pívots: el modelo inicial detecta correctamente 2 de los 15 casos reales, mientras que el modelo ampliado identifica 11.

Además, alcanza una especificidad del 98,75 %, manteniendo una tasa reducida de falsos positivos.

Los resultados muestran que incorporar características físicas y estadísticas de rendimiento aporta información predictiva relevante para identificar la posición registrada de los jugadores.

## 📉 Visualizaciones

El proyecto incluye:

- Distribución de jugadores según su posición.
- Estadística descriptiva por categoría.
- Comparación de probabilidades estimadas.
- Matrices de confusión.
- Curvas ROC de ambos modelos.

## 📁 Estructura del repositorio

```text
NBA-Player-Position-Prediction/
│
├── README.md
├── Proyecto_NBA_Analisis_Predictivo.Rmd
├── Proyecto_NBA_Analisis_Predictivo.pdf
├── NBA_2223.csv
└── .gitignore
```

## 🚀 Reproducibilidad

Para ejecutar el proyecto:

1. Clonar o descargar este repositorio.
2. Abrir el archivo `.Rmd` desde RStudio.
3. Comprobar que el archivo `NBA_2223.csv` se encuentra en el directorio de trabajo.
4. Instalar las dependencias necesarias.
5. Ejecutar el documento mediante la opción **Knit**.

Instalación de paquetes:

```r
install.packages(c(
  "caret",
  "pROC",
  "dplyr",
  "ggplot2",
  "knitr",
  "brglm2"
))
```

El informe genera un documento reproducible con el código, las tablas, las visualizaciones y la interpretación de los resultados.

## ⚠️ Limitaciones

- Tamaño de muestra reducido.
- Análisis limitado a una única temporada.
- Desequilibrio entre las categorías.
- Eliminación de observaciones con valores ausentes.
- Evaluación basada en una única partición de prueba.

Los resultados deben interpretarse como una evaluación inicial y no como una garantía de generalización a otras temporadas.

## 🔮 Posibles mejoras futuras

- Incorporar datos de temporadas adicionales.
- Comparar con Random Forest y XGBoost.
- Explorar técnicas de regularización Lasso y Ridge.
- Evaluar estrategias de tratamiento del desequilibrio de clases.
- Realizar validación cruzada y validación externa.

## 👨‍💻 Autor

Proyecto personal de análisis de datos y Machine Learning aplicado al baloncesto.

**Rafael Molero Navarro**

Interés en Data Science, análisis estadístico y modelización predictiva.

---

*Análisis de datos y modelización predictiva | NBA 2022-2023*
