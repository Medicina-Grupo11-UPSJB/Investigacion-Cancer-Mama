# Base de datos de cáncer de mama

## Información general

Esta carpeta contiene la base de datos utilizada para el análisis estadístico de las características clínicas y tumorales de pacientes con cáncer de mama.

- Archivo: s05_pac_cancer_mama.csv.
- Número de pacientes: 755.
- Número de variables: 19.
- Fuente: Basic_Stat_Methods de Kevin J. Paez.

## Diccionario descriptivo de variables

| Variable | Descripción |
|---|---|
| Edad | Edad del paciente |
| Raza | Grupo racial registrado |
| Estado_marital | Estado civil |
| Estadio_T | Estadio tumoral T |
| Estadio_N | Estadio ganglionar N |
| Estadio_6th | Estadio clínico |
| Diferenciacion | Diferenciación tumoral |
| Grado | Grado tumoral |
| Estadio_A | Extensión regional o distante |
| Tam_tumor | Tamaño tumoral |
| Recep_estrogeno | Receptor de estrógeno |
| Recep_progesterona | Receptor de progesterona |
| Ganglio_regional_examin | Ganglios regionales examinados |
| Ganglio_regional_pos | Ganglios regionales positivos |
| Supervivencia_meses | Tiempo de supervivencia registrado |
| Estado_des | Estado vital: vivo o fallecido |
| Ki67_express | Expresión de Ki-67 |
| hemoglobina_g_dL | Concentración de hemoglobina |
| Albumina_g_dL | Concentración de albúmina |

## Calidad de los datos

Se identificaron 89 valores faltantes en la variable de expresión de Ki-67, correspondientes al 11,8 % de los registros.

Las variables seleccionadas para la regresión logística no presentaron datos faltantes, permitiendo analizar los 755 pacientes.

## Variable dependiente

- Estado vital: vivo o fallecido.

## Variables independientes del modelo

- Edad.
- Tamaño tumoral.
- Ganglios linfáticos positivos.
- Receptor de estrógeno.
- Receptor de progesterona.

## Fuente de los datos

https://github.com/KJPaez1/Basic_Stat_Methods

## Estado

Base de datos importada, revisada, procesada y analizada mediante RStudio.
