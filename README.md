# Investigación sobre cáncer de mama

## 1. Datos generales

- Universidad: Universidad Privada San Juan Bautista.
- Facultad: Ciencias de la Salud.
- Escuela Profesional: Medicina Humana.
- Curso: Sistematización y Métodos Estadísticos.
- Docente: Dr. Vicente Castro López.
- Grupo: 11.
- Ciclo: V.
- Semestre académico: 2026-II.
- Evaluación: PC4 - LRPD03.

## 2. Título de la investigación

Análisis estadístico de las características clínicas y su relación con el estado vital en pacientes con cáncer de mama.

## 3. Introducción

El cáncer de mama es una enfermedad que presenta diferentes características clínicas y tumorales que pueden relacionarse con la evolución de los pacientes.

La presente investigación analiza una base de datos de 755 pacientes con cáncer de mama, utilizando procedimientos estadísticos descriptivos e inferenciales mediante RStudio.

El proyecto permite aplicar los conocimientos adquiridos durante el curso de Sistematización y Métodos Estadísticos, utilizando herramientas que facilitan la reproducibilidad de la investigación.

## 4. Objetivo general

Analizar las características clínicas y tumorales y su asociación con el estado vital de los pacientes con cáncer de mama.

## 5. Metodología

Estudio observacional, no experimental, de alcance descriptivo y analítico, mediante el análisis secundario de la base de datos s05_pac_cancer_mama.csv.

Se realizaron los siguientes procedimientos:

- Importación y revisión de la base de datos.
- Identificación y clasificación de variables.
- Evaluación de valores faltantes.
- Análisis estadístico descriptivo.
- Elaboración de tablas y gráficos.
- Regresión logística univariada.
- Regresión logística multivariada.
- Selección del modelo mediante Backward.
- Interpretación y discusión de los resultados.

## 6. Base de datos

- Archivo: s05_pac_cancer_mama.csv.
- Número de pacientes: 755.
- Número de variables: 19.
- Fuente: Basic_Stat_Methods de Kevin J. Paez.

## 7. Principales resultados

| Estado vital | Frecuencia | Porcentaje |
|---|---:|---:|
| Vivo | 623 | 82,5 % |
| Fallecido | 132 | 17,5 % |
| Total | 755 | 100 % |

### Regresión logística multivariada

| Variable | OR ajustado | Valor p |
|---|---:|---:|
| Edad | 1,02 | 0,040 |
| Tamaño tumoral | 1,01 | 0,064 |
| Ganglios positivos | 1,07 | <0,001 |
| Receptor de estrógeno positivo | 0,41 | 0,014 |
| Receptor de progesterona positivo | 0,38 | <0,001 |

El modelo final conservó cinco variables independientes y presentó un AIC de 636,13.

## 8. Conclusiones

- El estadio tumoral T4 presentó la mayor proporción de pacientes fallecidos.
- La edad y los ganglios linfáticos positivos se asociaron con mayores odds de fallecimiento.
- Los receptores de estrógeno y progesterona positivos se asociaron con menores odds de fallecimiento.
- El tamaño tumoral no presentó significancia estadística en el modelo ajustado.
- Los resultados representan asociaciones estadísticas y no demuestran causalidad.

## 9. Organización del repositorio

| Carpeta | Contenido |
|---|---|
| [data](data) | Base de datos y diccionario descriptivo de variables |
| [documentos](documentos) | Protocolo, artículo científico y video educativo |
| [graficos](graficos) | Gráficos estadísticos elaborados en RStudio |
| [resultados](resultados) | Tablas y resultados estadísticos |
| [scripts](scripts) | Código original, documento Quarto e informe HTML |

## 10. Informe reproducible

- [Documento Quarto](scripts/LRPD03_analisis_cancer_mama.qmd).
- [Informe final HTML](scripts/LRPD03_analisis_cancer_mama.html).
- [Protocolo de investigación](documentos/protocolo_investigacion.md).
- [Evidencia científica](documentos/articulo_cientifico.md).
- [Video educativo](documentos/video_educativo.md).

## 11. Evidencia científica

Nguyen D, Yu J, Reinhold WC, Yang SX. Association of independent prognostic factors and treatment modality with survival and recurrence outcomes in breast cancer. JAMA Netw Open. 2020;3(7):e207213.

https://pubmed.ncbi.nlm.nih.gov/32644137/

## 12. Herramientas utilizadas

- Lenguaje R.
- RStudio.
- Posit Cloud.
- Quarto.
- GitHub.
- Microsoft Word.
- PubMed.

## 13. Fuente del código original

Kevin J. Paez - Basic_Stat_Methods.

https://github.com/KJPaez1/Basic_Stat_Methods

## 14. Consideraciones académicas

La investigación fue desarrollada con fines académicos, respetando la autoría de las fuentes consultadas y documentando los procedimientos estadísticos realizados.

## 15. Estado del proyecto

- Base de datos: analizada.
- Protocolo de investigación: elaborado.
- Evidencia científica: incorporada.
- Análisis estadístico: realizado.
- Gráficos estadísticos: elaborados.
- Modelo de regresión logística: elaborado.
- Informe final reproducible: generado.

---

Universidad Privada San Juan Bautista

Facultad de Ciencias de la Salud

Medicina Humana - Grupo 11

2026-II
