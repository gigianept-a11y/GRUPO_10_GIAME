# Diccionario de Variables - Grupo 10

Este documento describe las variables utilizadas en las prácticas calificadas y sesiones de **Métodos Estadísticos** (UPSJB), organizadas según cada conjunto de datos analizado.

## 1. Base principal: `tiroides.csv`
Ubicada en `data_tiroides/tiroides.csv`. Contiene registros de **383 pacientes** con cáncer de tiroides, con **17 variables** clínicas y patológicas en la matriz original y sin valores perdidos.

### Variables analizadas en las prácticas
| Variable | Tipo | Descripción | Unidad / Categorías |
| :--- | :--- | :--- | :--- |
| `Edad` | Numérica discreta | Edad del paciente al momento de la evaluación | Años |
| `Genero` | Categórica nominal | Género del paciente (referencia en modelos: Femenino) | Femenino, Masculino |
| `Fumador` | Categórica nominal | Condición de tabaquismo actual | Sí, No |
| `Historia_Fumador` *(verificar nombre exacto en el CSV)* | Categórica nominal | Antecedente de tabaquismo | Sí, No |
| `Historia_Radioterapia` | Categórica nominal | Antecedente de haber recibido radioterapia | Categorías clínicas |
| `Funcion_Tiroidea` | Categórica nominal | Estado funcional de la glándula tiroides | Categorías clínicas |
| `Adenopatias` | Categórica nominal | Presencia o localización de ganglios linfáticos aumentados de tamaño | Categorías clínicas |
| `Focalidad` | Categórica nominal | Distribución tumoral dentro de la glándula | Unifocal, Multifocal |
| `T` | Categórica ordinal | Tamaño y extensión local del tumor primario (sistema TNM) | Categorías T |
| `N` | Categórica ordinal | Compromiso de ganglios linfáticos regionales (sistema TNM) | Categorías N |
| `Etapa` | Categórica ordinal | Estadio clínico del cáncer de tiroides | I, II, III, IVA, IVB |
| `Riesgo` | Categórica ordinal | Nivel de riesgo clínico asignado al paciente | Bajo, Intermedio, Alto |
| `Recurrencia` | Categórica nominal | Presencia de recurrencia de la enfermedad (referencia: No) | No (71.8%), Sí (28.2%) |

### Variable derivada en el análisis
| Variable | Origen | Tipo | Criterio de codificación |
| :--- | :--- | :--- | :--- |
| `Recurrencia_binaria` | `Recurrencia` | Numérica binaria | `0` = No, `1` = Sí (creada para regresión logística binaria) |

---

## 2. Base de Machine Learning: `s13_hemodialisis.csv`
Ubicada en `data/s13_hemodialisis.csv`. Base simulada de **160 participantes** que iniciaron tratamiento de hemodiálisis, conformada por **55 variables** (1 identificador, 2 categóricas excluidas del cálculo de distancias y 52 variables numéricas estandarizadas).

| Variable / Grupo | Tipo | Descripción | Unidad / Uso en el análisis |
| :--- | :--- | :--- | :--- |
| `id` | Identificador | Código único de cada participante | Convertido a nombre de fila (`rownames`) |
| `Sexo` | Categórica nominal | Sexo del participante | Excluida para distancias euclidianas |
| `Enfermedad_Renal` | Categórica nominal | Enfermedad renal de base | Excluida para distancias euclidianas |
| Variables clínicas y antropométricas | Numéricas (52 en conjunto con laboratorio) | Incluyen edad, IMC y presión arterial | Estandarizadas con `scale()` |
| Parámetros hematológicos y renales | Numéricas | Incluyen hemoglobina (g/dL), creatinina, nitrógeno ureico y volumen urinario (mL/día) | Estandarizadas con `scale()` |
| Perfiles bioquímicos y electrolitos | Numéricas | Incluyen perfil hepático, perfil lipídico, potasio, calcio y fósforo | Estandarizadas con `scale()` |

---

## 3. Base de imputación múltiple: `s14_glucosa_circun.csv`
Ubicada en `data/s14_glucosa_circun.csv`. Incluye **194 participantes adultos** y **10 variables** (1 identificador y 9 variables clínicas), con un total de **43 valores perdidos** concentrados en 3 variables.

| Variable | Tipo | Descripción | Unidad / Categorías | Datos faltantes (`NA`) | Método MICE |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | Identificador | Código del participante | Numérico / texto | 0 | No aplica |
| `edad` | Numérica | Edad del participante | Años | 0 | Predictor |
| `sexo` | Categórica nominal | Sexo del participante | Categorías | 0 | Predictor |
| `circun_cintura` | Numérica continua | Circunferencia de cintura | cm | 0 | Predictor |
| `imc` | Numérica continua | Índice de masa corporal | kg/m² | 13 | `pmm` |
| `acido_urico` | Numérica continua | Nivel sérico de ácido úrico | Numérico | 0 | Predictor |
| `glucosa` | Numérica continua | Nivel de glucosa sérica | mg/dL | 22 | `pmm` |
| `hdl` | Numérica continua | Colesterol HDL | mg/dL | 0 | Predictor |
| `trigliceridos` | Numérica continua | Nivel sérico de triglicéridos | mg/dL | 0 | Predictor |
| `sindrom_metabolico` | Categórica binaria | Diagnóstico de síndrome metabólico | Sí / No (factor) | 8 | `logreg` |