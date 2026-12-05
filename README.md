# Portafolio de Métodos Estadísticos (Grupo 10)

> **Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
> **Escuela Profesional:** Medicina Humana  
> **Asignatura:** Métodos Estadísticos (Ciclo 2026-II)  
> **Docente:** Segundo Vicente Castro López  
> **Autora:** Pereyra Terrazas, Gianella Maribi  
> **Grupo:** Grupo 10  

## Presentación
Este repositorio documenta el desarrollo práctico y reproducible de los análisis bioestadísticos elaborados a lo largo del semestre en R, RStudio y Quarto. El trabajo principal se realiza sobre la base clínica **`tiroides.csv`** (383 pacientes con cáncer de tiroides y 17 variables), complementada en la última unidad con las bases **`s13_hemodialisis.csv`** y **`s14_glucosa_circun.csv`**.

## Desarrollo por unidades y semanas

| Etapa | Base de datos | Temas y procedimientos aplicados | Paquetes principales |
| :--- | :--- | :--- | :--- |
| **Unidad 1 (PC 1-3)** | `tiroides.csv` | Inspección de estructura, verificación de valores perdidos, estadística descriptiva (tendencia central y dispersión), resúmenes agrupados y Tabla 1 exportable a Word | `tidyverse`, `rio`, `here`, `gtsummary`, `finalfit`, `flextable` |
| **Unidad 2 (PC 2-1)** | `tiroides.csv` | Conversión a factores, visualización de variables categóricas y numéricas (barras, histogramas de frecuencia/densidad y boxplots) y cálculo de tamaño de muestra para prevalencia | `ggplot2`, `gridExtra`, `GGally`, `forcats`, `epiR` |
| **Unidad 2 (PC 2-2)** | `tiroides.csv` | Prueba de Chi-cuadrado de bondad de ajuste para niveles de riesgo y regresión logística binaria (OR e IC 95%) para recurrencia según edad y focalidad | `dplyr`, `rio`, `here`, `stats` |
| **Unidad 3 (PC 3-1)** | `tiroides.csv` | Modelos de regresión logística binaria univariados por focalidad tumoral, edad y género con reporte automatizado en tabla clínica | `tidyverse`, `gtsummary`, `car` |
| **Unidad 4 (PC 4-1)** | `s13_hemodialisis.csv` | Machine Learning no supervisado: estandarización de 52 variables numéricas, distancia euclidiana, agrupamiento jerárquico (Ward y dendrogramas) y K-Means con método del codo | `factoextra`, `cluster`, `tidyverse` |
| **Unidad 4 (PC 4-2)** | `s14_glucosa_circun.csv` | Diagnóstico y visualización de patrones de datos faltantes, imputación múltiple con MICE (`pmm` y `logreg`, $m = 20$) y regresión logística multivariada posterior | `mice`, `ggmice`, `gtsummary`, `tidyverse` |

## Documentación complementaria
* **[Diccionario de Variables](documentos/diccionario.md):** Descripción técnica de las variables originales y derivadas de las tres bases.
* **[Glosario de Términos](documentos/glosario.md):** Definiciones estadísticas, computacionales y clínicas aplicadas en las prácticas.

## Estructura del repositorio
* **data_tiroides/:** Base de datos principal (`tiroides.csv`).
* **data/:** Bases de datos complementarias (`s13_hemodialisis.csv` y `s14_glucosa_circun.csv`).
* **documentos/:** Diccionario de variables y glosario metodológico.
* **practicas/:** Documentos fuente (`.qmd`) y reportes generados (`.html`).
* **resultados/:** Tablas descriptivas exportadas (`.docx`) y gráficos guardados.

## Reproducibilidad
1. Clonar o descargar el repositorio y abrir el proyecto en RStudio.
2. Verificar la instalación de los paquetes indicados en la tabla de desarrollo.
3. Abrir el archivo `.qmd` correspondiente dentro de `practicas/` y ejecutar **Render** para regenerar el reporte.

## Estado
Completado.
