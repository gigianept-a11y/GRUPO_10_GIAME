# Glosario de Términos - Grupo 10

Definiciones breves de los conceptos estadísticos, computacionales y clínicos aplicados en el repositorio de **Métodos Estadísticos**.

## Conceptos estadísticos y epidemiológicos
* **Chi-cuadrado de bondad de ajuste:** Prueba no paramétrica que evalúa si las frecuencias observadas en una variable categórica se ajustan a proporciones teóricas esperadas.
* **Desviación estándar (DE):** Medida de dispersión que indica cuánto se alejan, en promedio, los datos numéricos respecto a su media.
* **Distribución normal (gaussiana):** Distribución simétrica en forma de campana en la que la media y la mediana coinciden; guía la elección entre media/DE y mediana/RIC.
* **Intervalo de confianza al 95% (IC 95%):** Rango de valores dentro del cual se espera que se encuentre el parámetro poblacional real con un 95% de confianza.
* **Media y mediana:** Medidas de tendencia central. La media es el promedio aritmético y la mediana es el valor que divide la muestra ordenada en dos mitades iguales (percentil 50).
* **Odds Ratio (OR):** Medida de asociación obtenida en la regresión logística que compara las probabilidades relativas (*odds*) de presentar un evento entre dos grupos. Un OR > 1 sugiere mayor riesgo, un OR < 1 sugiere un efecto protector y un OR = 1 indica ausencia de asociación.
* **Rango intercuartílico (RIC / IQR):** Medida de dispersión equivalente a la diferencia entre el percentil 75 (Q3) y el percentil 25 (Q1); se prefiere cuando los datos son asimétricos.
* **Regresión logística binaria:** Modelo estadístico usado para evaluar la asociación entre variables predictoras y un desenlace dicotómico (por ejemplo, presencia o ausencia de recurrencia).
* **Tamaño de muestra:** Número mínimo de participantes necesario para estimar un parámetro (como una prevalencia `Py`) con una precisión (`epsilon`) y un nivel de confianza definidos.
* **Valor p (`p-value`):** Probabilidad de observar un resultado igual o más extremo bajo la hipótesis nula. Un valor menor al nivel de significancia (generalmente 0.05) respalda rechazar la hipótesis nula.

## Machine Learning, imputación y herramientas en R
* **Agrupamiento jerárquico (*Hierarchical Clustering*):** Técnica de aprendizaje no supervisado que agrupa observaciones progresivamente según su similitud, representada en un dendrograma.
* **Aprendizaje no supervisado:** Rama del Machine Learning orientada a descubrir patrones o grupos naturales en los datos sin una variable de resultado previa.
* **Dendrograma:** Gráfico en forma de árbol que muestra las uniones sucesivas entre observaciones y grupos; una menor altura de unión refleja mayor similitud.
* **Distancia euclidiana:** Medida geométrica de disimilitud entre observaciones calculada a partir de variables numéricas estandarizadas.
* **Estandarización (`scale`):** Transformación de variables numéricas a media 0 y desviación estándar 1 para evitar que las unidades de medida dominen el cálculo de distancias.
* **Imputación múltiple (MICE):** Procedimiento (*Multivariate Imputation by Chained Equations*) que genera múltiples conjuntos de datos completos (`m = 20`) estimando cada valor perdido a partir del resto de variables.
* **K-Means:** Algoritmo de partición que divide los datos en `K` clústeres minimizando la distancia de cada observación a su centroide.
* **Método de Ward (`ward.D2`):** Criterio de enlace en agrupamiento jerárquico que une grupos minimizando el aumento de la variabilidad interna.
* **Método del codo (WSS):** Técnica gráfica que compara la suma de cuadrados dentro de los clústeres para distintos valores de `K` y orienta la elección del número de grupos.
* **Métodos `pmm` y `logreg`:** Algoritmos empleados dentro de MICE; *Predictive Mean Matching* (`pmm`) imputa variables cuantitativas usando valores observados plausibles, mientras que `logreg` aplica regresión logística para variables binarias.
* **Objeto `mids`:** Estructura generada por el paquete `mice` en R que almacena los conjuntos imputados, los métodos usados y la matriz de predictores.

## Términos clínicos de las bases analizadas
* **Adenopatías:** Aumento de tamaño o alteración de los ganglios linfáticos, evaluado como indicador de extensión regional en patología tiroidea.
* **Cáncer diferenciado de tiroides:** Neoplasia maligna originada en células foliculares tiroideas que conserva características celulares diferenciadas; constituye el contexto clínico de `tiroides.csv`.
* **Estadio clínico y clasificación TNM (`T`, `N`, `Etapa`):** Sistema estándar para clasificar la extensión anatómica de un tumor según su tamaño e invasión local (`T`), compromiso ganglionar regional (`N`) y estadio global (`Etapa` I a IVB).
* **Focalidad tumoral:** Distribución de los focos neoplásicos en la tiroides, clasificada como unifocal (un solo foco) o multifocal (múltiples focos).
* **Recurrencia:** Reaparición locorregional o distante de la enfermedad tras el tratamiento inicial.
* **Síndrome metabólico:** Conjunto de alteraciones metabólicas y cardiovasculares (como obesidad central, alteración glucémica y dislipidemia) evaluado en la base `s14_glucosa_circun.csv`.