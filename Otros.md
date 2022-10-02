# Intro PL - 300
https://docs.microsoft.com/es-es/shows/exam-readiness-zone/preparing-for-pl-300-prepare-the-data-1-of-4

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

![image](https://user-images.githubusercontent.com/11634026/187781239-c46cd5c2-a282-4b4e-8d61-30f682f783be.png)

![image](https://user-images.githubusercontent.com/11634026/187781276-2b117883-9d93-4152-b0e1-0458f141a64f.png)

![image](https://user-images.githubusercontent.com/11634026/187781305-50817093-51b0-4708-a6da-a393f10f4ba4.png)

![image](https://user-images.githubusercontent.com/11634026/187781338-f493a70e-6dc3-4ad1-976d-0feb6c2d8ec1.png)

![image](https://user-images.githubusercontent.com/11634026/187781374-c00d82ba-ffe9-45f7-950e-3f0cf00db1ba.png)

![image](https://user-images.githubusercontent.com/11634026/187781400-900da68f-d6f0-4b32-83a2-0e67da5ef347.png)

Link: https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RWREll

# Material adicional

## Import Vs. DirectQuery Vs. Dual Vs. Live
https://vandalytic.com/tutorial-power-bi-importar-vs-direct-query-live/

## Plegado de COnsultas (Query Folding)
https://www.thepoweruser.com/es/2019/03/19/lazy-evaluation-query-folding-in-power-bi-power-query/

## Pivot y Unpivot
https://aprendebi.wordpress.com/2017/07/31/pivot-and-unpivot-con-power-bi/

### Unpivot
https://support.microsoft.com/en-us/office/unpivot-columns-power-query-0f7bad4b-9ea1-49c1-9d95-f588221c7098

### Pivot
https://support.microsoft.com/en-us/office/pivot-columns-power-query-abc9c8da-3be9-44c4-886e-0be331ab387a

## Anexar (Append) o Combinar (Merge) consultas.
https://biist.pro/__trashed-2

## Perfil, Calidad y Distribucion de los datos
https://www.thepoweruser.com/es/2019/08/13/perfil-calidad-y-distribucion-de-datos-en-power-bi-power-query/

## Cardinalidad / Direccion de filtros cruzados
https://www.kaitsconsulting.com/administrar-relacion-en-power-bi-desktop/

## Dimensiones realizadoras de roles (Role-playing dimensions)	
https://docs.microsoft.com/es-es/power-bi/guidance/star-schema#role-playing-dimensions

## Contexto
https://interactivechaos.com/es/manual/tutorial-de-power-bi/el-contexto

## Creación de medidas de suma parcial (Additive, Semi-Additive and No-Additive Measures)
https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/additive-semi-additive-non-additive-fact/

https://medium.com/@gdceccarini/what-are-additive-semi-additive-and-non-additive-measures-8c2eb50759f3

## DAX

### Time Intelligence 
https://interactivechaos.com/es/recursos-educativos/funciones-dax?title=&field_funcion_dax_categoria_value%5B%5D=Funciones+de+inteligencia+de+tiempo

### Filtros
https://interactivechaos.com/es/recursos-educativos/funciones-dax?title=&field_funcion_dax_categoria_value%5B%5D=Funciones+de+filtro

https://cartasdax.com/categorias/

## Clave subrogadas
https://www.businessintelligence.info/serie-dwh/claves-subrogadas.html#:~:text=Una%20clave%20subrogada%20es%20un,Preferiblemente%2C%20un%20entero%20autoincremental.

## Interacción de Relaciones (Filtrar, Resaltar o Ninguno)
https://docs.microsoft.com/es-es/power-bi/create-reports/service-reports-visual-interactions?tabs=powerbi-desktop#enable-the-visual-interaction-controls

## Tipo y Uso de distintos graficos
https://docs.microsoft.com/es-es/power-bi/visuals/power-bi-visualization-types-for-reports-and-q-and-a

## Jerarquias
https://docs.microsoft.com/es-es/power-bi/consumer/end-user-drill

## Diferencia entre Informes y Paneles (Dashboard)
https://powerbibogota.wordpress.com/2020/11/29/powerbi-servicio-diferencias-entre-informe-y-panel/

https://sumamoos.com/blog/power-bi-paneles-e-informes/#:~:text=Un%20panel%20permite%20anclar%20p%C3%A1ginas,ofrece%20el%20uso%20de%20filtros.

## Alertas de Datos
https://docs.microsoft.com/es-es/power-bi/consumer/end-user-alerts

## Reportes Paginados
https://www.abd.es/2021/10/power-bi-y-los-informes-paginados/

https://docs.microsoft.com/es-es/power-bi/paginated-reports/paginated-reports-download-rdl?source=recommendations

https://docs.microsoft.com/es-es/power-bi/report-server/quickstart-create-paginated-report

## Roles Area de trabajo
[Análisis de series temporales](https://docs.microsoft.com/es-es/power-bi/collaborate-share/service-roles-new-workspaces#workspace-roles)

## Metricas de uso
https://docs.microsoft.com/es-es/power-bi/collaborate-share/service-modern-usage-metrics#which-metrics-are-reported

## Canalizacion de implementacion
https://docs.microsoft.com/es-es/power-bi/create-reports/deployment-pipelines-process

## Etiquetas de confidencialidad
https://docs.microsoft.com/es-es/power-bi/enterprise/service-security-apply-data-sensitivity-labels

## Parametros
https://evamarcote.com/como-usar-los-parametros-en-power-bi/

## Parametro What-If
https://blogvisionarios.com/articulos-data/como-crear-parametros-what-if-en-power-bi/

## Promocion y Certificacion de Conjuntos de Datos
https://aglaia.es/blog/power-bi/certificar-y-promocionar-contenido/

## GateWay Personal Vs. OnPremise
https://powerbidocs.com/2021/02/22/personal-vs-on-premises-data-gateway-standard/

## RLS
https://docs.microsoft.com/es-es/power-bi/enterprise/service-admin-rls

# Guia Power BI
https://interactivechaos.com/es/manual/tutorial-de-power-bi

# Large datasets in Power BI Premium
https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-large-models

# Testing Power BI Premium Features With Power BI Embedded
https://blog.crossjoin.co.uk/2018/10/14/testing-power-bi-premium-features-with-power-bi-embedded/

# Format Date
https://www.linkedin.com/posts/helenrmwall_powerbi-dax-cheatsheet-activity-6982176495393796096-PC8o?utm_source=share&utm_medium=member_desktop