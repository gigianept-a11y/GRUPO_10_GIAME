# Portafolio de Métodos Estadísticos (Grupo 10)

> **Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
> **Escuela Profesional:** Medicina Humana  
> **Asignatura:** Métodos Estadísticos (Ciclo 2026-II)  
> **Docente:** Segundo Vicente Castro López  
> **Grupo:** Grupo 10  

## Integrante
* Pereyra Terrazas, Gianella Maribi

## Presentación
Este repositorio documenta el trabajo práctico y los análisis bioestadísticos elaborados semana a semana durante el semestre en R, RStudio y Quarto. El desarrollo principal se apoya en la base de datos clínica **`[nombre_de_su_base.csv]`**, integrando limpieza de datos, visualización, inferencia estadística y modelamiento reproducible.

## Desarrollo semanal del curso

| Semanas | Temas y procedimientos aplicados | Paquetes y recursos clave |
| :--- | :--- | :--- |
| **Semanas 1 a 3** | Introducción a R y RStudio, importación de datos, exploración estructural, manejo de valores perdidos (`NA`) y recodificación de variables | `tidyverse`, `rio`, `here` |
| **Semana 4** | Estadística descriptiva (tendencia central y dispersión), resúmenes agrupados y elaboración de Tabla 1 exportable | `gtsummary`, `finalfit`, `flextable` |
| **Semanas 5 y 6** | Visualización gráfica de variables categóricas y continuas (barras, histogramas, boxplots y dispersión), cálculo de tamaño de muestra y poder estadístico | `ggplot2`, `gridExtra`, `GGally`, `epiR` |
| **Semana 7** | Pruebas no paramétricas (Chi-cuadrado de bondad de ajuste e independencia), evaluación de normalidad (Shapiro-Wilk y Q-Q plot) y regresión lineal simple | `stats`, `ggplot2`, `knitr` |
| **Semanas 8 a 10** | Comparación de grupos (prueba *t* de Student y ANOVA), regresión logística binaria (OR) y regresión de Poisson (IRR) | `gtsummary`, `car`, `broom` |
| **Semanas 11 y 12** | Análisis de supervivencia (Kaplan-Meier, prueba Log-Rank y regresión de Cox con HR) y modelos multivariados (selección por AIC y colinealidad VIF) | `survival`, `survminer`, `ggsurvfit`, `performance` |
| **Semanas 13 y 14** | Aprendizaje automático no supervisado (agrupamiento jerárquico, K-Means y PCA) e imputación múltiple de datos faltantes | `factoextra`, `cluster`, `mice`, `naniar`, `VIM` |

## Estructura del repositorio
* **data/:** Bases de datos en formato `.csv` empleadas en las sesiones y evaluaciones.
* **documentos/:** Diccionario de variables y material de consulta.
* **practicas/:** Documentos reproducibles (`.qmd`) y reportes generados (`.html`).
* **resultados/:** Tablas descriptivas, modelos y gráficos exportados.
* **scripts/:** Códigos de práctica desarrollados durante las clases semanales.

## Reproducibilidad
1. Descargar o clonar el repositorio en RStudio.
2. Verificar la instalación de los paquetes indicados en la tabla semanal.
3. Abrir el archivo `.qmd` de la práctica correspondiente y ejecutar **Render** para generar el reporte actualizado.

## Estado
Finalizado.
