# Código y análisis estadístico de cáncer de mama

Esta carpeta contiene el código original de referencia y los documentos elaborados mediante RStudio y Quarto para el desarrollo de la investigación.

## Tema de investigación

Análisis estadístico de las características clínicas y su relación con el estado vital en pacientes con cáncer de mama.

## Base de datos

- Archivo: s05_pac_cancer_mama.csv.
- Ubicación: data/s05_pac_cancer_mama.csv.
- Número de pacientes: 755.
- Número de variables: 19.

## Script original de referencia

- Archivo: 05_est_descript_visualización.qmd.
- Autor original: Kevin J. Paez.
- Formato: Quarto (.qmd).
- Fuente: Repositorio Basic_Stat_Methods.

## Documentos elaborados

- [Código reproducible en Quarto](LRPD03_analisis_cancer_mama.qmd).
- [Informe final en HTML](LRPD03_analisis_cancer_mama.html).

## Procedimientos estadísticos realizados

- Importación de la base de datos.
- Identificación y clasificación de variables.
- Identificación de valores faltantes.
- Estadística descriptiva.
- Tablas de frecuencias y porcentajes.
- Elaboración de gráficos estadísticos.
- Elaboración de la Tabla 1 de características clínicas.
- Regresión logística univariada.
- Regresión logística multivariada.
- Selección del modelo mediante Backward.
- Evaluación de la colinealidad.
- Elaboración de tablas de odds ratio.
- Interpretación de los resultados.
- Discusión y conclusiones.

## Modelo estadístico final

La variable dependiente fue el estado vital de los pacientes con cáncer de mama.

Las variables independientes fueron:

- Edad.
- Tamaño tumoral.
- Ganglios linfáticos positivos.
- Receptor de estrógeno.
- Receptor de progesterona.

El modelo final incluyó 755 pacientes y presentó un AIC de 636,13.

## Herramientas utilizadas

- R.
- RStudio.
- Quarto.
- GitHub.
- Posit Cloud.

## Paquetes utilizados

- tidyverse.
- rio.
- here.
- ggplot2.
- gtsummary.
- flextable.
- broom.helpers.
- performance.

## Fuente de referencia

https://github.com/KJPaez1/Basic_Stat_Methods

Se respetó la autoría del código original y se adaptaron los procedimientos estadísticos a los objetivos de la investigación.

## Estado del proyecto

- Base de datos: incorporada y analizada.
- Script original: incorporado.
- Análisis descriptivo: realizado.
- Análisis inferencial: realizado.
- Modelo de regresión logística: elaborado.
- Documento reproducible en Quarto: generado.
- Informe final en HTML: generado.

---

Universidad Privada San Juan Bautista

Medicina Humana - Grupo 11 - 2026-II.
