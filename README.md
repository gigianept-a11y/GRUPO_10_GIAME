# Sistematización de Métodos Estadísticos (Grupo 10)

> **Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
> **Escuela Profesional:** Medicina Humana  
> **Asignatura:** Métodos Estadísticos  
> **Docente:** Segundo Vicente Castro López  
> **Autora:** Pereyra Terrazas, Gianella Maribi  
> **Grupo:** Grupo 10  

## Descripción del proyecto
Repositorio en GitHub destinado a la documentación reproducible del proceso de análisis estadístico de datos clínicos mediante R, RStudio y Quarto. El análisis central se desarrolla sobre la cohorte **`tiroides.csv`** (383 pacientes con cáncer diferenciado de tiroides y 17 variables clínicas y patológicas), complementado en la Unidad 4 con las bases **`s13_hemodialisis.csv`** y **`s14_glucosa_circun.csv`**.

## Objetivo general
Sistematizar los procedimientos de análisis estadístico descriptivo, inferencial y predictivo en documentos reproducibles para facilitar la organización, interpretación y verificación de los resultados.

## Objetivos específicos
- Organizar, verificar y preparar bases de datos clínicas para su análisis en RStudio.
- Aplicar métodos estadísticos descriptivos, visualización de datos y cálculo de tamaño de muestra.
- Ejecutar pruebas de bondad de ajuste y modelos de regresión logística binaria (univariados y multivariados) para identificar factores predictivos de recurrencia.
- Implementar técnicas de aprendizaje no supervisado (conglomerados) e imputación múltiple de datos faltantes (MICE).
- Exportar tablas y gráficos pertinentes, documentando cada etapa mediante control de versiones en GitHub.

## Metodología
1. **Recolección y organización de datos:** Almacenamiento de las bases originales en `data/` y documentación de variables.
2. **Limpieza y preparación:** Inspección estructural, verificación de valores perdidos y recodificación de variables categóricas a factores.
3. **Análisis estadístico descriptivo y visualización:** Cálculo de medidas de resumen, Tabla 1 y gráficos exploratorios (`ggplot2`).
4. **Estimación muestral y pruebas inferenciales:** Cálculo de tamaño de muestra con `epiR` a partir de un antecedente científico real (Medas et al., 2019), prueba de Chi-cuadrado de bondad de ajuste y regresión logística binaria (OR crudo y ajustado).
5. **Métodos avanzados:** Análisis de conglomerados jerárquico y K-Means (`s13_hemodialisis.csv`) e imputación múltiple con MICE (`s14_glucosa_circun.csv`).
6. **Reporte reproducible e interpretación:** Consolidación de resultados en documentos Quarto (`.qmd`) y exportación directa de tablas (`.docx`) y gráficos (`.png`).

## Desarrollo por unidades y prácticas

| Etapa | Archivo | Base de datos | Procedimientos aplicados | Paquetes principales |
| :--- | :--- | :--- | :--- | :--- |
| **Unidad 1 (PC 1-3)** | `grupo_10_pc_1_3.qmd` | `tiroides.csv` | Inspección, valores perdidos, estadística descriptiva y Tabla 1 | `tidyverse`, `rio`, `here`, `gtsummary`, `finalfit`, `flextable` |
| **Unidad 2 (PC 2-1)** | `grupo_10__pc_2_1.qmd` | `tiroides.csv` | Conversión a factores, gráficos (barras, histogramas, boxplots) y tamaño de muestra | `ggplot2`, `forcats`, `epiR` |
| **Unidad 2 (PC 2-2)** | `grupo_10_pc_2_2.qmd` | `tiroides.csv` | Chi-cuadrado de bondad de ajuste y regresión logística binaria | `dplyr`, `rio`, `here`, `stats` |
| **Unidad 3 (PC 3-1)** | `Grupo_10_pc_3_1.qmd` | `tiroides.csv` | Modelos univariados de regresión logística y tabla clínica automatizada | `tidyverse`, `gtsummary`, `car` |
| **Unidad 4 (PC 4-1)** | `Grupo_10_pc_4_1.qmd` | `s13_hemodialisis.csv` | Agrupamiento jerárquico (Ward, dendrogramas) y K-Means (método del codo) | `factoextra`, `cluster`, `tidyverse` |
| **Unidad 4 (PC 4-2)** | `grupo_10_pc_4_2.qmd` | `s14_glucosa_circun.csv` | Patrones de datos faltantes, imputación múltiple MICE (`pmm`/`logreg`) y regresión logística multivariada | `mice`, `ggmice`, `gtsummary`, `tidyverse` |
| **Informe Integrador** | `articulo_cientifico.qmd` | `tiroides.csv` | Antecedente de Medas et al. (2019), suficiencia muestral ($n = 90$ vs. $N = 383$), Tabla 2 y Tabla 3 (OR crudo y ajustado) | `epiR`, `gtsummary`, `flextable`, `knitr`, `ggplot2` |

## Estructura del repositorio
- **`data/`**: Bases de datos utilizadas en las sesiones y prácticas del curso.
- **`prácticas calificadas/`**: Documentos Quarto (`.qmd`) correspondientes a las prácticas calificadas de las Unidades 1 a 4.
- **`scripts/`**: Códigos auxiliares de apoyo trabajados en clase.
- **`resultados_tabla/`**: Tablas clínicas exportadas a Word (`tabla_caracteristicas.docx` y `tabla_predictivos.docx`).
- **`resultados_graficos/`**: Gráficos generados desde Quarto para respaldar el análisis.
- **`articulo_cientifico.qmd`**: Documento reproducible con el cálculo muestral y el modelo final de factores predictivos de recurrencia.
- **[Diccionario de variables](diccionario%20de%20variables.md)**: Descripción técnica de las variables del proyecto.
- **[Glosario de variables (Grupo 10)](glosario%20de%20variables%20grupo_10.md)**: Definiciones estadísticas, computacionales y clínicas aplicadas.

## Antecedente científico de referencia
- Medas, F., Canu, G. L., Boi, F., Lai, M. L., Erdas, E., & Calò, P. G. (2019). Predictive factors of recurrence in patients with differentiated thyroid carcinoma: A retrospective analysis on 579 patients. *Cancers*, *11*(9), 1230. https://doi.org/10.3390/cancers11091230

## Reproducibilidad
1. Clonar o descargar el repositorio y abrir el proyecto en RStudio.
2. Verificar que las bases `.csv` se encuentren dentro de la carpeta `data/` y que los paquetes listados en la tabla estén instalados.
3. Abrir `articulo_cientifico.qmd` o cualquiera de los archivos dentro de `prácticas calificadas/` y ejecutar **Render**.

## Estado del proyecto
Completado.
