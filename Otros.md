# Tipos de Licencia PBI
https://dataloop.dev/caracteristicas-y-tipos-de-licenciamiento-de-power-bi/

# Perfiles de datos
https://powerbidocs.com/2021/03/02/column-quality-column-distribution-column-profile/

# Función percentil (DAX)
https://dash-intel.com/powerbi/statistical_functions_percentile.php

# Power Apps en Power BI
https://docs.microsoft.com/en-us/power-apps/maker/canvas-apps/powerapps-custom-visual

# Group type to Bin / Group type to List
https://docs.microsoft.com/en-us/power-bi/create-reports/desktop-grouping-and-binning

# Deploying a personal data gateway
https://docs.microsoft.com/en-us/power-bi/connect-data/refresh-data

# Funciones DAX
## RELATED 
https://interactivechaos.com/es/dax/function/related

## RELATEDTABLE
https://interactivechaos.com/es/dax/function/relatedtable

## CALCULATE
https://interactivechaos.com/es/dax/function/calculate

## TREATAS
https://interactivechaos.com/es/dax/function/treatas

## SUMX
https://interactivechaos.com/es/dax/function/sumx

## TOPN
https://interactivechaos.com/es/dax/function/topn

## DIVIDE
https://interactivechaos.com/es/dax/function/divide

## DATESQTD
https://interactivechaos.com/es/dax/function/datesqtd

## IF
https://interactivechaos.com/es/dax/function/if

## ISFILTERED
https://interactivechaos.com/es/dax/function/isfiltered

## KEEPFILTERS
https://interactivechaos.com/es/dax/function/keepfilters

> KEEPFILTERS, por su parte, añade el filtro indicado sin modificar el contexto de filtro existente. Esto significa que si en el contexto actual, por ejemplo, se está imponiendo la condición Country="Spain" y se añade mediante la función KEEPFILTERS la condición Country="France", ambas condiciones se considerarán en el contexto de filtro (es decir, solo los registros que satisfagan ambas condiciones serán incluidos en el cálculo).

## ALL
https://interactivechaos.com/es/dax/function/all

> La función ALL es útil para realizar un cálculo que afecte a todas las filas de una tabla con independencia del contexto del cálculo. Suele utilizarse como función intermedia en un cálculo (normalmente como argumento en una función [CALCULATE](https://interactivechaos.com/es/dax/function/calculate)) para modificar el conjunto de filas sobre el que se quiere realizar. En la práctica -usada como argumento en una función CALCULATE- elimina el filtro del contexto.
> Tanto tabla como los argumentos column deben ser referencias a una tabla o a columnas. No es posible utilizar expresiones que devuelvan una tabla o una columna.
> El funcionamiento de esta función depende de la sintaxis que se esté usando:
> * Si se está incluyendo como argumento una tabla, la función ALL devuelve la tabla completa, con independencia de los filtros que se estuviesen aplicando.
> * Si se está incluyendo como argumento una o varias columnas, la función ALL devuelve los valores únicos de la columna o columnas en cuestión, ignorando los filtros que se estuviesen aplicando, con formato de tabla. Todas las columnas incluidas como argumentos deberán provenir de la misma tabla.

## ALLSELECTED
https://interactivechaos.com/es/dax/function/allselected

## ALLEXCEPT
https://interactivechaos.com/es/dax/function/allexcept

## CROSSFILTER
https://interactivechaos.com/es/dax/function/crossfilter

## REMOVEFILTERS
https://interactivechaos.com/es/dax/function/removefilters

> REMOVEFILTERS es un alias de la función [ALL](https://interactivechaos.com/es/dax/function/all). Sin embargo, al contrario que ésta, REMOVEFILTERS solo puede ser usada como argumento de [CALCULATE](https://interactivechaos.com/es/dax/function/calculate).

# Quiz
Preguntas separadas por temas.

![image](https://user-images.githubusercontent.com/11634026/185791528-d8133f94-2fff-434f-8ef8-6448d6a7e504.png)

Link: https://learndatainsights.com/data-analyst/analysing-data-with-microsoft-power-bi-da-100%e2%80%8b/

# Examtopics
https://www.examtopics.com/exams/microsoft/da-100/view/

# Testpreptraining
Link: https://www.testpreptraining.com/analyzing-data-with-microsoft-power-bi-da-100-free-test

# Microsoft PL-300 Exam Topics

![image](https://user-images.githubusercontent.com/11634026/183422820-761d3762-bcd4-4213-922c-e4b6619df79e.png)

![image](https://user-images.githubusercontent.com/11634026/183422849-e40bd5fd-2f7d-448e-a101-e86257bb4441.png)

![image](https://user-images.githubusercontent.com/11634026/183422888-ea6ff4cd-5cde-4de9-9f31-29ed13bb03dd.png)

![image](https://user-images.githubusercontent.com/11634026/183422923-e42a97ac-217a-4026-a360-b40533d3da55.png)

Referencia
https://www.study4exam.com/microsoft/syllabus/pl-300