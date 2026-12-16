# 📊 Comparative Analysis of Classification Models | Machine Learning with R

Análisis comparativo del rendimiento de cuatro modelos de clasificación mediante simulaciones estadísticas en R, estudiando cómo influyen las medias, las varianzas y las correlaciones entre variables en la capacidad de clasificación.

## 📌 Descripción del proyecto

Este proyecto tiene como objetivo analizar y comparar el comportamiento de diferentes algoritmos de clasificación ante distintos escenarios de distribución de datos.

Se desarrolla un estudio mediante datos sintéticos generados a partir de distribuciones normales multivariantes, modificando las medias y las matrices de covarianzas de las dos clases para observar cómo afectan estas características al rendimiento de los modelos.

Se comparan cuatro métodos de clasificación: regresión logística, análisis discriminante lineal (LDA), análisis discriminante cuadrático (QDA) y Naive Bayes.

El análisis permite estudiar las ventajas y limitaciones de cada algoritmo según la estructura de los datos, evaluando su capacidad de clasificación mediante simulaciones repetidas y tasas de error sobre conjuntos de prueba.

## 🎯 Objetivos

- Comparar el rendimiento de cuatro algoritmos de clasificación.
- Analizar cómo afectan las diferencias entre medias a la separación de las clases.
- Estudiar la influencia de las matrices de covarianzas en los resultados.
- Evaluar el efecto de la correlación entre variables.
- Comparar las tasas de error de los modelos en diferentes escenarios.
- Identificar las situaciones en las que cada clasificador presenta un mejor comportamiento.
- Comprender la importancia de las características estadísticas de los datos en la selección de modelos.

## 🛠️ Tecnologías y herramientas

- **R:** lenguaje de programación utilizado para las simulaciones y el análisis estadístico.
- **RStudio:** entorno de desarrollo.
- **MASS:** generación de datos mediante distribuciones normales multivariantes y aplicación de LDA y QDA.
- **e1071:** implementación del clasificador Naive Bayes.
- **R Markdown:** generación de informes reproducibles con código, gráficas y resultados.

## 📊 Datos y metodología

El análisis utiliza datos sintéticos generados mediante distribuciones normales multivariantes.

Se consideran dos clases, cada una con 400 observaciones por simulación y dos variables predictoras:

- **X1:** primera variable explicativa.
- **X2:** segunda variable explicativa.
- **Class:** variable objetivo binaria, con valores 0 y 1.

La metodología se estructura en las siguientes fases:

1. Definición de las medias y matrices de covarianzas de cada clase.
2. Generación de datos mediante distribuciones normales multivariantes.
3. División de los datos en conjuntos de entrenamiento (50 %) y prueba (50 %).
4. Entrenamiento de los cuatro modelos de clasificación.
5. Predicción de las clases sobre el conjunto de prueba.
6. Cálculo de las tasas de error de clasificación.
7. Repetición del procedimiento durante 200 simulaciones por escenario.
8. Comparación de resultados mediante boxplots y errores medios.

Se utiliza una semilla aleatoria fija (`set.seed(2600)`) para facilitar la reproducibilidad de las simulaciones.

### Modelos desarrollados

**Modelo 1. Regresión logística**

Utiliza una función logística para estimar la probabilidad de pertenencia a cada clase y realizar la clasificación mediante un umbral de 0,5.

**Modelo 2. Análisis Discriminante Lineal (LDA)**

Asume que las clases comparten una misma matriz de covarianzas, estableciendo una frontera de decisión lineal.

**Modelo 3. Análisis Discriminante Cuadrático (QDA)**

Permite que cada clase tenga su propia matriz de covarianzas, por lo que puede adaptarse a fronteras de decisión cuadráticas.

**Modelo 4. Naive Bayes**

Clasifica las observaciones mediante el teorema de Bayes, utilizando el supuesto de independencia condicional entre las variables predictoras.

## 🔬 Escenarios analizados

Se plantean cinco escenarios con diferentes características estadísticas para estudiar cómo responde cada clasificador ante distintas estructuras de datos.

| Escenario | Características principales |
|---|---|
| 1 | Clases claramente separadas, con medias (0, 0) y (5, 5). |
| 2 | Medias más próximas, con mayor solapamiento entre clases. |
| 3 | Diferentes matrices de covarianzas y correlaciones entre variables. |
| 4 | Mismas medias, pero correlaciones opuestas entre clases. |
| 5 | Diferentes medias y matrices de covarianzas singulares. |

Cada escenario permite observar distintas situaciones en las que los supuestos de los modelos pueden influir directamente en sus resultados.

## 📈 Resultados principales

Los modelos se evalúan mediante la tasa de error media obtenida tras 200 simulaciones en cada escenario.

La siguiente tabla recoge los errores medios de clasificación:

| Escenario | Logística | LDA | QDA | Naive Bayes |
|---|---:|---:|---:|---:|
| 1 | 0,0463 % | 0,0163 % | 0,0213 % | 0,0200 % |
| 2 | 7,8263 % | 7,8388 % | 7,8013 % | 7,8238 % |
| 3 | 48,5975 % | 48,5975 % | 10,1175 % | 49,3663 % |
| 4 | 12,3588 % | 12,2800 % | 8,4013 % | 10,6325 % |
| 5 | 0,0000 % | 50,0425 % | No disponible | 0,0038 % |

*Los porcentajes representan el error medio de clasificación sobre los conjuntos de prueba. En el escenario 5, QDA no pudo estimarse correctamente en las simulaciones debido a problemas asociados a la matriz de covarianzas.*

### Principales conclusiones

**Escenario 1. Clases claramente separadas**

Los cuatro modelos obtienen tasas de error prácticamente nulas. La distancia entre las medias permite distinguir las clases con mucha facilidad, por lo que todos presentan un comportamiento similar.

**Escenario 2. Mayor solapamiento entre clases**

Al aproximar las medias de ambas distribuciones, aumenta el error de clasificación hasta aproximadamente un 7,8 %. Los cuatro algoritmos mantienen resultados muy parecidos.

**Escenario 3. Diferentes estructuras de covarianzas**

QDA obtiene una tasa de error del 10,12 %, considerablemente inferior a la del resto de modelos. Esto refleja su capacidad para adaptarse a matrices de covarianzas diferentes entre clases.

**Escenario 4. Correlaciones opuestas**

Aunque las dos clases comparten el mismo vector de medias, presentan estructuras de correlación diferentes. QDA consigue el menor error, seguido de Naive Bayes, mientras que la regresión logística y LDA obtienen resultados menos favorables.

**Escenario 5. Matrices de covarianzas singulares**

La regresión logística y Naive Bayes consiguen errores prácticamente nulos gracias a la separación entre las medias. LDA presenta dificultades importantes y QDA no consigue estimarse correctamente debido a la singularidad de las matrices de covarianzas.

### Conclusión general

Los resultados muestran que el rendimiento de un clasificador depende en gran medida de la estructura estadística de los datos.

Mientras que la regresión logística y Naive Bayes funcionan especialmente bien cuando existe una separación clara entre las clases, QDA destaca en los escenarios donde las matrices de covarianzas son diferentes.

Por otro lado, LDA presenta limitaciones cuando no se cumplen sus supuestos sobre la estructura de covarianzas.

En conjunto, el análisis pone de manifiesto que no existe un modelo que sea siempre superior al resto y que conocer las características de los datos es fundamental para elegir un método de clasificación adecuado.

## 📉 Visualizaciones

El proyecto incluye diferentes representaciones gráficas para facilitar la interpretación de los resultados:

- Distribución de las clases en los conjuntos de entrenamiento y prueba.
- Comparación de las tasas de error de los cuatro clasificadores.
- Boxplots de los errores obtenidos en las 200 simulaciones.
- Comparación de resultados entre los cinco escenarios.

## 📁 Estructura del repositorio

```text
Comparative Analysis of Classification Models/
│
├── README.md
│
├── reports/
│   └── comparacion-metodos-clasif.pdf
│
└── report/
    └── comparacion-metodos-clasif.Rmd
```

## 🚀 Reproducibilidad

Para ejecutar el proyecto:

1. Clonar o descargar este repositorio.
2. Abrir el archivo `.Rmd` desde RStudio.
3. Instalar las dependencias necesarias.
4. Ejecutar el documento mediante la opción **Knit**.

Instalación de paquetes:

```r
install.packages(c(
  "MASS",
  "e1071",
  "knitr"
))
```

El informe genera un documento reproducible que incluye el código utilizado, las simulaciones, las visualizaciones y la interpretación de los resultados.


## 👨‍💻 Autor

Proyecto de análisis estadístico y Machine Learning desarrollado con R.

**Rafael Molero Navarro**

Interés en Data Science, análisis estadístico y modelización predictiva.

---

*Análisis estadístico y comparación de modelos de clasificación | R*
