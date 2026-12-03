# Protocolo de investigación

## 1. Datos generales

- Universidad: Universidad Privada San Juan Bautista.
- Facultad: Ciencias de la Salud.
- Carrera profesional: Medicina Humana.
- Curso: Sistematización y Métodos Estadísticos.
- Docente: Dr. Vicente Castro López.
- Grupo: 11.
- Ciclo: V.
- Semestre académico: 2026-II.

## 2. Título de la investigación

Análisis estadístico de las características clínicas y su relación con el estado vital en pacientes con cáncer de mama.

## 3. Introducción

El cáncer de mama es una enfermedad caracterizada por el crecimiento descontrolado de células del tejido mamario. Su evolución puede estar relacionada con diferentes características clínicas, como la edad, el tamaño del tumor, el grado tumoral, el compromiso de los ganglios linfáticos y la presencia de receptores hormonales.

El análisis estadístico permite organizar e interpretar la información clínica de los pacientes. Nguyen y colaboradores (2020) estudiaron diferentes factores pronósticos relacionados con la supervivencia y recurrencia del cáncer de mama, proporcionando evidencia científica para comprender la importancia de estas características.

La presente investigación se desarrollará utilizando la base de datos s05_pac_cancer_mama.csv. Se emplearán RStudio y Quarto para realizar los procedimientos estadísticos, mientras que GitHub permitirá organizar los archivos y documentar el desarrollo del proyecto.

## 4. Planteamiento del problema

Los pacientes con cáncer de mama pueden presentar diferentes características clínicas y tumorales que se relacionan con su evolución.

Mediante el análisis de la base de datos disponible se buscará identificar las características de los pacientes y evaluar su asociación con el estado vital registrado.

## 5. Pregunta de investigación

¿Qué características clínicas se encuentran asociadas con el estado vital de los pacientes con cáncer de mama incluidos en la base de datos estudiada?

## 6. Justificación

Esta investigación permitirá comprender la importancia de las características clínicas y tumorales en el estudio del cáncer de mama.

Desde el punto de vista académico, permitirá aplicar los conocimientos adquiridos durante el curso de Sistematización y Métodos Estadísticos, mediante el procesamiento y análisis de una base de datos relacionada con la medicina.

Asimismo, el uso de RStudio, Quarto y GitHub permitirá desarrollar habilidades para organizar información científica, interpretar resultados y elaborar documentos reproducibles.

## 7. Objetivo general

Analizar las características clínicas y su asociación con el estado vital de los pacientes con cáncer de mama mediante métodos estadísticos descriptivos e inferenciales.

## 8. Objetivos específicos

- Identificar y clasificar las variables de la base de datos.
- Revisar la calidad de los datos e identificar valores faltantes.
- Describir la distribución de la edad y el tamaño tumoral.
- Identificar las características del estadio clínico y grado tumoral.
- Describir la distribución de los receptores hormonales.
- Determinar las frecuencias y porcentajes según el estado vital.
- Elaborar tablas y gráficos estadísticos.
- Evaluar la asociación entre las características clínicas seleccionadas y el estado vital.
- Interpretar los resultados y relacionarlos con la evidencia científica seleccionada.

## 9. Marco teórico

### 9.1. Cáncer de mama

Es una enfermedad producida por la proliferación anormal de células del tejido mamario, que puede extenderse hacia otros tejidos del organismo.

### 9.2. Tamaño tumoral

Representa una característica clínica importante para describir la extensión del tumor.

### 9.3. Estadio clínico

Permite clasificar la extensión de la enfermedad considerando diferentes características del tumor y su propagación.

### 9.4. Grado tumoral

Describe las características de las células tumorales y su grado de diferenciación respecto a las células normales.

### 9.5. Receptores hormonales

Los receptores de estrógeno y progesterona permiten caracterizar biológicamente el tumor y aportan información relevante para el manejo clínico.

### 9.6. Ganglios linfáticos positivos

Corresponden a los ganglios linfáticos en los que se identifica compromiso por células tumorales.

### 9.7. Estado vital

Representa la condición registrada del paciente, clasificada en vivo o fallecido.

### 9.8. Supervivencia en meses

Representa el tiempo registrado en la base de datos. Su interpretación debe considerar el estado vital y las características del seguimiento.

### 9.9. Estadística descriptiva

Permite organizar y resumir la información mediante frecuencias, porcentajes, medidas de tendencia central, medidas de dispersión, tablas y gráficos.

### 9.10. Regresión logística binaria

Es un método estadístico que permite evaluar la asociación entre diferentes variables explicativas y una variable dependiente con dos posibles categorías.

## 10. Hipótesis

### Hipótesis nula (H0)

Las características clínicas seleccionadas no presentan una asociación estadísticamente significativa con el estado vital de los pacientes con cáncer de mama.

### Hipótesis alternativa (H1)

Al menos una de las características clínicas seleccionadas presenta una asociación estadísticamente significativa con el estado vital de los pacientes con cáncer de mama.

## 11. Metodología

### 11.1. Enfoque de investigación

Cuantitativo.

### 11.2. Tipo y diseño de investigación

Estudio observacional, no experimental, de alcance descriptivo y analítico, mediante el análisis secundario de una base de datos existente.

### 11.3. Fuente de información

Se utilizará la base de datos s05_pac_cancer_mama.csv, disponible en el repositorio Basic_Stat_Methods de Kevin J. Paez.

Ubicación dentro del repositorio:

data/s05_pac_cancer_mama.csv

### 11.4. Población y muestra

La base de datos original contiene 755 registros y 19 variables.

Inicialmente se considerará la totalidad de los registros disponibles. El número definitivo de registros utilizados en cada análisis dependerá de la revisión de la información y de los valores faltantes.

### 11.5. Recolección de información

Se utilizará una fuente secundaria de información. No se realizarán entrevistas, encuestas ni procedimientos clínicos adicionales.

## 12. Variables de estudio

| Variable | Nombre en la base de datos | Tipo |
|---|---|---|
| Edad | Edad | Cuantitativa |
| Raza | Raza | Cualitativa nominal |
| Estado marital | Estado_marital | Cualitativa nominal |
| Estadio tumoral T | Estadio_T | Cualitativa ordinal |
| Estadio ganglionar N | Estadio_N | Cualitativa ordinal |
| Estadio clínico | Estadio_6th | Cualitativa ordinal |
| Diferenciación celular | Diferenciacion | Cualitativa ordinal |
| Grado tumoral | Grado | Cualitativa ordinal |
| Extensión de la enfermedad | Estadio_A | Cualitativa |
| Tamaño tumoral | Tam_tumor | Cuantitativa |
| Receptor de estrógeno | Recep_estrogeno | Cualitativa dicotómica |
| Receptor de progesterona | Recep_progesterona | Cualitativa dicotómica |
| Ganglios examinados | Ganglio_regional_examin | Cuantitativa discreta |
| Ganglios positivos | Ganglio_regional_pos | Cuantitativa discreta |
| Supervivencia en meses | Supervivencia_meses | Cuantitativa |
| Estado vital | Estado_des | Cualitativa dicotómica |
| Expresión de Ki-67 | Ki67_express | Cuantitativa |
| Hemoglobina | hemoglobina_g_dL | Cuantitativa continua |
| Albúmina | Albumina_g_dL | Cuantitativa continua |

### Variable dependiente

Estado vital:

- Vivo.
- Fallecido.

### Variables independientes de interés

- Edad.
- Tamaño tumoral.
- Grado tumoral.
- Estadio clínico.
- Número de ganglios linfáticos positivos.
- Receptor de estrógeno.
- Receptor de progesterona.
- Hemoglobina.
- Albúmina.
- Expresión de Ki-67.

La selección definitiva se realizará después de revisar la calidad de los datos y las características de las variables.

## 13. Plan de análisis estadístico

### 13.1. Importación de datos

Se importará la base de datos mediante RStudio, utilizando como referencia el archivo 05_est_descript_visualización.qmd.

### 13.2. Revisión de la información

Se revisará el número de registros, la estructura de la base de datos, los tipos de variables y los valores faltantes.

### 13.3. Estadística descriptiva

Para las variables cuantitativas se calcularán las medidas pertinentes:

- Media.
- Mediana.
- Desviación estándar.
- Valor mínimo.
- Valor máximo.
- Rango intercuartílico.

Para las variables cualitativas se calcularán frecuencias absolutas y porcentajes.

### 13.4. Representación gráfica

Se elaborarán gráficos según las características de las variables:

- Histogramas.
- Gráficos de barras.
- Diagramas de caja.
- Diagramas de dispersión, cuando corresponda.

### 13.5. Análisis estadístico inferencial

Se plantea utilizar la regresión logística binaria para evaluar la asociación entre las características clínicas seleccionadas y el estado vital registrado.

Se calcularán:

- Odds ratio (OR).
- Intervalos de confianza del 95 %.
- Valores p.

Se considerará un nivel de significancia estadística de 0,05.

Se revisará la selección de variables, el ajuste del modelo y la presencia de colinealidad.

El tiempo de supervivencia no se utilizará como predictor clínico basal del estado vital. La evaluación formal de la supervivencia requeriría métodos que consideren el tiempo de seguimiento y la censura.

### 13.6. Interpretación de resultados

Los resultados se interpretarán de acuerdo con los objetivos de la investigación y se discutirán considerando el artículo científico seleccionado.

Las asociaciones estadísticas no se interpretarán como relaciones de causa y efecto.

## 14. Herramientas utilizadas

- RStudio.
- Lenguaje R.
- Posit Cloud.
- Quarto.
- GitHub.
- Microsoft Word.
- PubMed.

## 15. Consideraciones éticas

La investigación se realizará con fines académicos mediante el análisis secundario de una base de datos existente.

Se verificará que la información utilizada no contenga datos personales identificables y se respetará la autoría de los materiales consultados.

Los resultados serán presentados de manera objetiva, sin modificar ni inventar información.

## 16. Resultados esperados

Se espera describir las principales características clínicas y tumorales de los pacientes con cáncer de mama y evaluar su asociación con el estado vital.

Asimismo, se espera obtener tablas, gráficos estadísticos y un documento reproducible que permita comprender los procedimientos realizados.

## 17. Referencias bibliográficas

1. Nguyen D, Yu J, Reinhold WC, Yang SX. Association of independent prognostic factors and treatment modality with survival and recurrence outcomes in breast cancer. JAMA Netw Open. 2020;3(7):e207213. doi:10.1001/jamanetworkopen.2020.7213.

Disponible en:

https://pubmed.ncbi.nlm.nih.gov/32644137/

2. Paez KJ. Basic_Stat_Methods. GitHub.

Disponible en:

https://github.com/KJPaez1/Basic_Stat_Methods

# Protocolo de investigación

## 1. Datos generales

- Universidad: Universidad Privada San Juan Bautista.
- Facultad: Ciencias de la Salud.
- Carrera profesional: Medicina Humana.
- Curso: Sistematización y Métodos Estadísticos.
- Docente: Dr. Vicente Castro López.
- Grupo: 11.
- Ciclo: V.
- Semestre académico: 2026-II.

## 2. Título de la investigación

Análisis estadístico de las características clínicas y su relación con el estado vital en pacientes con cáncer de mama.

## 3. Introducción

El cáncer de mama es una enfermedad caracterizada por el crecimiento descontrolado de células del tejido mamario. Su evolución puede estar relacionada con diferentes características clínicas, como la edad, el tamaño del tumor, el grado tumoral, el compromiso de los ganglios linfáticos y la presencia de receptores hormonales.

El análisis estadístico permite organizar e interpretar la información clínica de los pacientes. Nguyen y colaboradores (2020) estudiaron diferentes factores pronósticos relacionados con la supervivencia y recurrencia del cáncer de mama, proporcionando evidencia científica para comprender la importancia de estas características.

La presente investigación se desarrollará utilizando la base de datos s05_pac_cancer_mama.csv. Se emplearán RStudio y Quarto para realizar los procedimientos estadísticos, mientras que GitHub permitirá organizar los archivos y documentar el desarrollo del proyecto.

## 4. Planteamiento del problema

Los pacientes con cáncer de mama pueden presentar diferentes características clínicas y tumorales que se relacionan con su evolución.

Mediante el análisis de la base de datos disponible se buscará identificar las características de los pacientes y evaluar su asociación con el estado vital registrado.

## 5. Pregunta de investigación

¿Qué características clínicas se encuentran asociadas con el estado vital de los pacientes con cáncer de mama incluidos en la base de datos estudiada?

## 6. Justificación

Esta investigación permitirá comprender la importancia de las características clínicas y tumorales en el estudio del cáncer de mama.

Desde el punto de vista académico, permitirá aplicar los conocimientos adquiridos durante el curso de Sistematización y Métodos Estadísticos, mediante el procesamiento y análisis de una base de datos relacionada con la medicina.

Asimismo, el uso de RStudio, Quarto y GitHub permitirá desarrollar habilidades para organizar información científica, interpretar resultados y elaborar documentos reproducibles.

## 7. Objetivo general

Analizar las características clínicas y su asociación con el estado vital de los pacientes con cáncer de mama mediante métodos estadísticos descriptivos e inferenciales.

## 8. Objetivos específicos

- Identificar y clasificar las variables de la base de datos.
- Revisar la calidad de los datos e identificar valores faltantes.
- Describir la distribución de la edad y el tamaño tumoral.
- Identificar las características del estadio clínico y grado tumoral.
- Describir la distribución de los receptores hormonales.
- Determinar las frecuencias y porcentajes según el estado vital.
- Elaborar tablas y gráficos estadísticos.
- Evaluar la asociación entre las características clínicas seleccionadas y el estado vital.
- Interpretar los resultados y relacionarlos con la evidencia científica seleccionada.

## 9. Marco teórico

### 9.1. Cáncer de mama

Es una enfermedad producida por la proliferación anormal de células del tejido mamario, que puede extenderse hacia otros tejidos del organismo.

### 9.2. Tamaño tumoral

Representa una característica clínica importante para describir la extensión del tumor.

### 9.3. Estadio clínico

Permite clasificar la extensión de la enfermedad considerando diferentes características del tumor y su propagación.

### 9.4. Grado tumoral

Describe las características de las células tumorales y su grado de diferenciación respecto a las células normales.

### 9.5. Receptores hormonales

Los receptores de estrógeno y progesterona permiten caracterizar biológicamente el tumor y aportan información relevante para el manejo clínico.

### 9.6. Ganglios linfáticos positivos

Corresponden a los ganglios linfáticos en los que se identifica compromiso por células tumorales.

### 9.7. Estado vital

Representa la condición registrada del paciente, clasificada en vivo o fallecido.

### 9.8. Supervivencia en meses

Representa el tiempo registrado en la base de datos. Su interpretación debe considerar el estado vital y las características del seguimiento.

### 9.9. Estadística descriptiva

Permite organizar y resumir la información mediante frecuencias, porcentajes, medidas de tendencia central, medidas de dispersión, tablas y gráficos.

### 9.10. Regresión logística binaria

Es un método estadístico que permite evaluar la asociación entre diferentes variables explicativas y una variable dependiente con dos posibles categorías.

## 10. Hipótesis

### Hipótesis nula (H0)

Las características clínicas seleccionadas no presentan una asociación estadísticamente significativa con el estado vital de los pacientes con cáncer de mama.

### Hipótesis alternativa (H1)

Al menos una de las características clínicas seleccionadas presenta una asociación estadísticamente significativa con el estado vital de los pacientes con cáncer de mama.

## 11. Metodología

### 11.1. Enfoque de investigación

Cuantitativo.

### 11.2. Tipo y diseño de investigación

Estudio observacional, no experimental, de alcance descriptivo y analítico, mediante el análisis secundario de una base de datos existente.

### 11.3. Fuente de información

Se utilizará la base de datos s05_pac_cancer_mama.csv, disponible en el repositorio Basic_Stat_Methods de Kevin J. Paez.

Ubicación dentro del repositorio:

data/s05_pac_cancer_mama.csv

### 11.4. Población y muestra

La base de datos original contiene 755 registros y 19 variables.

Inicialmente se considerará la totalidad de los registros disponibles. El número definitivo de registros utilizados en cada análisis dependerá de la revisión de la información y de los valores faltantes.

### 11.5. Recolección de información

Se utilizará una fuente secundaria de información. No se realizarán entrevistas, encuestas ni procedimientos clínicos adicionales.

## 12. Variables de estudio

| Variable | Nombre en la base de datos | Tipo |
|---|---|---|
| Edad | Edad | Cuantitativa |
| Raza | Raza | Cualitativa nominal |
| Estado marital | Estado_marital | Cualitativa nominal |
| Estadio tumoral T | Estadio_T | Cualitativa ordinal |
| Estadio ganglionar N | Estadio_N | Cualitativa ordinal |
| Estadio clínico | Estadio_6th | Cualitativa ordinal |
| Diferenciación celular | Diferenciacion | Cualitativa ordinal |
| Grado tumoral | Grado | Cualitativa ordinal |
| Extensión de la enfermedad | Estadio_A | Cualitativa |
| Tamaño tumoral | Tam_tumor | Cuantitativa |
| Receptor de estrógeno | Recep_estrogeno | Cualitativa dicotómica |
| Receptor de progesterona | Recep_progesterona | Cualitativa dicotómica |
| Ganglios examinados | Ganglio_regional_examin | Cuantitativa discreta |
| Ganglios positivos | Ganglio_regional_pos | Cuantitativa discreta |
| Supervivencia en meses | Supervivencia_meses | Cuantitativa |
| Estado vital | Estado_des | Cualitativa dicotómica |
| Expresión de Ki-67 | Ki67_express | Cuantitativa |
| Hemoglobina | hemoglobina_g_dL | Cuantitativa continua |
| Albúmina | Albumina_g_dL | Cuantitativa continua |

### Variable dependiente

Estado vital:

- Vivo.
- Fallecido.

### Variables independientes de interés

- Edad.
- Tamaño tumoral.
- Grado tumoral.
- Estadio clínico.
- Número de ganglios linfáticos positivos.
- Receptor de estrógeno.
- Receptor de progesterona.
- Hemoglobina.
- Albúmina.
- Expresión de Ki-67.

La selección definitiva se realizará después de revisar la calidad de los datos y las características de las variables.

## 13. Plan de análisis estadístico

### 13.1. Importación de datos

Se importará la base de datos mediante RStudio, utilizando como referencia el archivo 05_est_descript_visualización.qmd.

### 13.2. Revisión de la información

Se revisará el número de registros, la estructura de la base de datos, los tipos de variables y los valores faltantes.

### 13.3. Estadística descriptiva

Para las variables cuantitativas se calcularán las medidas pertinentes:

- Media.
- Mediana.
- Desviación estándar.
- Valor mínimo.
- Valor máximo.
- Rango intercuartílico.

Para las variables cualitativas se calcularán frecuencias absolutas y porcentajes.

### 13.4. Representación gráfica

Se elaborarán gráficos según las características de las variables:

- Histogramas.
- Gráficos de barras.
- Diagramas de caja.
- Diagramas de dispersión, cuando corresponda.

### 13.5. Análisis estadístico inferencial

Se plantea utilizar la regresión logística binaria para evaluar la asociación entre las características clínicas seleccionadas y el estado vital registrado.

Se calcularán:

- Odds ratio (OR).
- Intervalos de confianza del 95 %.
- Valores p.

Se considerará un nivel de significancia estadística de 0,05.

Se revisará la selección de variables, el ajuste del modelo y la presencia de colinealidad.

El tiempo de supervivencia no se utilizará como predictor clínico basal del estado vital. La evaluación formal de la supervivencia requeriría métodos que consideren el tiempo de seguimiento y la censura.

### 13.6. Interpretación de resultados

Los resultados se interpretarán de acuerdo con los objetivos de la investigación y se discutirán considerando el artículo científico seleccionado.

Las asociaciones estadísticas no se interpretarán como relaciones de causa y efecto.

## 14. Herramientas utilizadas

- RStudio.
- Lenguaje R.
- Posit Cloud.
- Quarto.
- GitHub.
- Microsoft Word.
- PubMed.

## 15. Consideraciones éticas

La investigación se realizará con fines académicos mediante el análisis secundario de una base de datos existente.

Se verificará que la información utilizada no contenga datos personales identificables y se respetará la autoría de los materiales consultados.

Los resultados serán presentados de manera objetiva, sin modificar ni inventar información.

## 16. Resultados esperados

Se espera describir las principales características clínicas y tumorales de los pacientes con cáncer de mama y evaluar su asociación con el estado vital.

Asimismo, se espera obtener tablas, gráficos estadísticos y un documento reproducible que permita comprender los procedimientos realizados.

## 17. Referencias bibliográficas

1. Nguyen D, Yu J, Reinhold WC, Yang SX. Association of independent prognostic factors and treatment modality with survival and recurrence outcomes in breast cancer. JAMA Netw Open. 2020;3(7):e207213. doi:10.1001/jamanetworkopen.2020.7213.

Disponible en:

https://pubmed.ncbi.nlm.nih.gov/32644137/

2. Paez KJ. Basic_Stat_Methods. GitHub.

Disponible en:

https://github.com/KJPaez1/Basic_Stat_Methods

## 18. Estado de la investigación

- Base de datos: incorporada y analizada.
- Código original de referencia: incorporado.
- Artículo científico: incorporado.
- Video educativo: incorporado.
- Protocolo de investigación: elaborado.
- Análisis descriptivo: realizado.
- Gráficos estadísticos: elaborados.
- Regresión logística univariada y multivariada: realizada.
- Selección del modelo mediante Backward: realizada.
- Informe final en Quarto y HTML: generado.

## 19. Actualización del análisis realizado

### Población analizada

Se analizaron 755 pacientes con cáncer de mama, de los cuales 623 se encontraban vivos y 132 habían fallecido.

### Variables incluidas en el modelo final

- Edad.
- Tamaño tumoral.
- Número de ganglios linfáticos positivos.
- Receptor de estrógeno.
- Receptor de progesterona.

La variable dependiente fue el estado vital, considerando la categoría Vivo como referencia.

### Procedimientos realizados

- Revisión y clasificación de variables.
- Identificación de valores faltantes.
- Elaboración de cuatro gráficos estadísticos.
- Comparación de proporciones según el estadio tumoral.
- Elaboración de la Tabla 1.
- Regresión logística univariada y multivariada.
- Selección del modelo mediante Backward.
- Elaboración de la tabla de OR ajustados.

El modelo seleccionado conservó cinco variables independientes y presentó un AIC de 636,13.

### Principales resultados

La edad, los ganglios linfáticos positivos y los receptores de estrógeno y progesterona presentaron asociaciones estadísticamente significativas con el estado vital.

El tamaño tumoral no alcanzó significancia estadística después del ajuste por las demás variables.

Las variables inicialmente previstas, como el grado tumoral, la hemoglobina, la albúmina y la expresión de Ki-67, no fueron incluidas en el modelo final.

### Informe final

- [Documento Quarto](../scripts/LRPD03_analisis_cancer_mama.qmd).
- [Informe HTML](../scripts/LRPD03_analisis_cancer_mama.html).

---

Universidad Privada San Juan Bautista

Medicina Humana - Grupo 11 - 2026-II.
