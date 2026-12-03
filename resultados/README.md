# Resultados estadísticos de cáncer de mama

Esta carpeta contiene los resultados obtenidos mediante el análisis estadístico de pacientes con cáncer de mama realizado en RStudio.

## Tema de investigación

Análisis estadístico de las características clínicas y su relación con el estado vital en pacientes con cáncer de mama.

## Base de datos

- Archivo: s05_pac_cancer_mama.csv.
- Número de pacientes: 755.
- Número de variables: 19.

## Resultados descriptivos

| Estado vital | Frecuencia | Porcentaje |
|---|---:|---:|
| Vivo | 623 | 82,5 % |
| Fallecido | 132 | 17,5 % |
| Total | 755 | 100 % |

## Proporción de fallecidos según el estadio tumoral

| Estadio tumoral | Porcentaje de fallecidos |
|---|---:|
| T1 | 10,8 % |
| T2 | 20,6 % |
| T3 | 20,4 % |
| T4 | 44,0 % |

El estadio T4 presentó la mayor proporción de pacientes fallecidos.

## Resultados de la regresión logística

| Variable | OR no ajustado | OR ajustado | Valor p ajustado |
|---|---:|---:|---:|
| Edad | 1,02 | 1,02 | 0,040 |
| Tamaño tumoral | 1,01 | 1,01 | 0,064 |
| Ganglios positivos | 1,08 | 1,07 | <0,001 |
| Receptor de estrógeno positivo | 0,19 | 0,41 | 0,014 |
| Receptor de progesterona positivo | 0,24 | 0,38 | <0,001 |

## Modelo final

- Método de selección: Backward.
- Número de pacientes analizados: 755.
- Variables independientes: 5.
- Criterio de información de Akaike (AIC): 636,13.
- Nivel de significancia: 0,05.

## Interpretación de los resultados

La edad y el número de ganglios linfáticos positivos se asociaron significativamente con mayores odds de fallecimiento.

Por cada ganglio positivo adicional, las odds de fallecimiento aumentaron aproximadamente un 7 %.

Los receptores de estrógeno y progesterona positivos se asociaron con menores odds de fallecimiento.

El tamaño tumoral no presentó significancia estadística después del ajuste por las demás variables.

## Archivos de resultados

- tabla_1_cancer_mama.docx
- tabla_final_regresion.docx

## Informe reproducible

- [Documento Quarto](../scripts/LRPD03_analisis_cancer_mama.qmd).
- [Informe HTML](../scripts/LRPD03_analisis_cancer_mama.html).

## Herramientas utilizadas

- R.
- RStudio.
- gtsummary.
- flextable.
- Quarto.
- Microsoft Word.
- GitHub.

## Consideraciones

Los resultados corresponden a asociaciones estadísticas y no permiten establecer relaciones de causalidad.

## Estado de la investigación

Análisis estadístico descriptivo e inferencial realizado y documentado mediante RStudio y Quarto.

---

Universidad Privada San Juan Bautista

Medicina Humana - Grupo 11 - 2026-II.
