# Exploración del resumen estadístico
A menudo, los datos se entrelazan con estadísticas, puesto que son una forma de explorarlos. Las estadísticas muestran la distribución de los datos y ayudan a identificar conclusiones importantes y tendencias clave, así como a determinar si existen valores atípicos.

## Funciones estadísticas
Power BI Desktop tiene varias funciones DAX que puede usar para obtener estadísticas rápidas basadas en los datos.

![image](https://user-images.githubusercontent.com/11634026/183416829-9f0e1ee2-b453-43bc-8286-e72fdd53fd5c.png)

> _**Pero para evitar problemas de rendimiento, es mejor crear manualmente las medidas estadísticas mediante funciones DAX para calcular el promedio, la suma, el valor mínimo o máximo, etc. **_

> Average Qty =
> AVERAGE ( Sales[Order Qty] )

## Histograma
Los histogramas y las curvas de campana son la manera más común de mostrar estadísticas sobre los conjuntos de datos. En términos de Power BI, puede representar un histograma con uno de los objetos visuales de gráfico de barras o de columnas, y representar una curva de campana con un gráfico de áreas, como se muestra en la imagen siguiente. También puede usar el objeto visual Preguntas y respuestas para formular una pregunta directa sobre los elementos superiores o inferiores de una lista.

![image](https://user-images.githubusercontent.com/11634026/185762944-76d5605a-714b-4942-9982-60188f621210.png)

_**En Power BI, un gráfico de barras o de columnas típico relaciona dos puntos de datos: una medida y una dimensión. Un histograma se diferencia ligeramente de un gráfico de barras estándar en que solo visualiza un único punto de datos.**_

## Análisis N principales
La función TOPN de DAX devuelve las N filas principales de una tabla especificada. El análisis N principales es una excelente manera de presentar los datos que pueden ser importantes, como los 10 productos más vendidos, los 10 equipos de mejor rendimiento de una organización o los 10 mejores clientes.

## Uso del objeto visual Preguntas y respuestas para encontrar los N principales
El objeto visual de preguntas y respuestas es una herramienta eficaz, ya que permite a los usuarios obtener rápidamente respuestas sobre los datos de forma independiente, lo que ahorra tiempo para todos los implicados.

![image](https://user-images.githubusercontent.com/11634026/184311376-6e442921-0a35-4602-b1c8-285f1454d4bc.png)

Ahora puede usar el objeto visual para obtener respuestas. En este caso, quiere saber cuáles son los 10 productos más vendidos.

![image](https://user-images.githubusercontent.com/11634026/184311395-d6809633-c4f8-40c3-a6d2-e36dbcbcd799.png)

## Uso de un tipo de filtro Superior N
Superior N es una opción de filtrado que está disponible en el panel Filtros.

![image](https://user-images.githubusercontent.com/11634026/184311461-f552b168-a77c-4d5a-85c9-666e383b408b.png)

## Uso de una función DAX TOPN

También puede calcular los 10 productos más vendidos en DAX mediante la función TOPN. Esta opción puede resultar útil si quiere presentar los 10 principales en un contexto diferente, como la cantidad de los 10 productos más vendidos que han contribuido al total de ventas.

> Top 10 Products =
> SUMX ( TOPN ( 10, Product, Product[Total Sales]), [Total Sales] )

En la imagen siguiente se muestra una comparación de los 10 productos principales con respecto a las ventas totales.

![image](https://user-images.githubusercontent.com/11634026/184311555-19d341d0-ad6c-4acc-b0ad-903cde653b28.png)

# Identificación de valores atípicos con objetos visuales de Power BI
Un valor atípico es un tipo de anomalía en los datos, algo que no esperaba o que le ha sorprendido, según promedios o resultados históricos. Querrá identificar los valores atípicos para aislar los puntos de datos que difieran significativamente de otros y, luego, adoptar medidas para investigar el motivo de las diferencias.
El proceso de identificación de valores atípicos implica segmentar los datos en dos grupos: uno son los datos del valor atípico y el otro no.

## Uso de un objeto visual para identificar valores atípicos
> _**El mejor objeto visual que puede usar para identificar valores atípicos es el gráfico de dispersión, el cual muestra la relación entre dos valores numéricos. Los gráficos de dispersión muestran patrones en grandes conjuntos de datos y, por tanto, resultan idóneos para mostrar valores atípicos.**_

![image](https://user-images.githubusercontent.com/11634026/183416880-39435b37-297b-4696-931e-02b1a2fc080a.png)

Ahora que puede identificar los valores atípicos en los datos, puede investigar las causas de su existencia y tomar medidas correctivas.

## Uso de DAX para identificar valores atípicos
Puede usar DAX para crear una medida que identifique los valores atípicos de los datos.

> Outliers =
> CALCULATE 
> ([Order Qty],
>  FILTER (
>           VALUES ( Product[Product Name] ),
>           COUNTROWS ( FILTER ( Sales, [Order Qty] >= [Min Qty] ) ) > 0
>         )
> )

Una vez que ha creado una medida de valores atípicos, puede agrupar los productos en categorías mediante la característica de agrupación.
Después, debe agregar un objeto visual de gráfico de dispersión (puesto que es la mejor opción de visualización para mostrar valores atípicos). 
Cuando haya agregado el gráfico de dispersión, lo rellenará con los campos asociados a la fórmula DAX y la medida de valores atípicos.
En el gráfico de dispersión, podrá identificar los valores atípicos en los datos. Después, puede investigar las causas de su existencia y tomar medidas correctivas.

![image](https://user-images.githubusercontent.com/11634026/185763080-5b0bd36b-7044-44fa-aaa9-8e62e0c9d5d2.png)

# Realización de análisis de series temporales
_**El análisis de series temporales implica el análisis de una serie de datos en orden temporal, la identificación de información y tendencias significativas, y la realización de predicciones. El resultado del análisis de series temporales son los mejores datos que se pueden usar en actividades de previsión.**_
A menudo, el análisis de series temporales implica el uso de objetos visuales como gráficos de Gantt, la planeación de proyectos y conjuntos de datos de movimiento de acciones. En Power BI, puede usar objetos visuales para ver el progreso de los datos en el tiempo, lo que a su vez permite realizar observaciones, como si se ha producido algún evento importante que haya interrumpido los datos.

Para realizar un análisis de serie temporal en Power BI, debe usar un tipo de visualización adecuado para mostrar tendencias y cambios en el tiempo, como los gráficos de líneas, de área o de dispersión. _**También puede importar un objeto visual personalizado de serie temporal en Power BI Desktop desde Microsoft AppSource**_. En el ejemplo siguiente se usa un gráfico de dispersión estándar.

Además del intervalo de objetos visuales personalizados de serie temporal, _**Microsoft AppSource tiene un objeto visual personalizado de animación denominado Eje de reproducción que funciona como una segmentación dinámica y es una manera atractiva de mostrar tendencias y patrones temporales en los datos, sin interacción del usuario.**_

![image](https://user-images.githubusercontent.com/11634026/183416908-84927d1f-2b6c-4649-b913-e142f3b4c29b.png)

# Uso de la característica Analizar
La característica Analizar proporciona análisis adicionales generados por Power BI para un punto de datos seleccionado. Es posible que quiera usar esta característica para determinar si Power BI ha encontrado algo que no había visto antes, o bien para que Power BI le proporcione otras conclusiones de los datos. Esta característica es especialmente útil para analizar por qué la distribución de datos tiene el aspecto que tiene.

> _**Esta característica no funciona si tiene filtros no numéricos aplicados al objeto visual o si tiene filtros de medida aplicados.**_

En lugar de explorar los datos manualmente, puede usar la característica Analizar para obtener análisis descriptivos, rápidos y automatizados de los datos.

![image](https://user-images.githubusercontent.com/11634026/183416955-9a7ccddc-a7b1-4a50-8e1d-a0f2d438c769.png)

En el ejemplo, se selecciona la opción Explicación del aumento y se muestra una ventana con un nuevo objeto visual, como en la imagen siguiente.

![image](https://user-images.githubusercontent.com/11634026/184316161-7db56a8e-cdd2-4af5-b801-3f250dd2b814.png)

# Uso de objetos visuales personalizados de análisis avanzado
Además de las visualizaciones integradas que se ven en Power BI Desktop, _**Microsoft AppSource**_ ofrece una amplia biblioteca de objetos visuales personalizados que se pueden importar a Power BI Desktop.

> _**Algunas organizaciones prefieren no usar objetos visuales personalizados o solo permiten algunos concretos, por motivos de seguridad u otras razones.**_

![image](https://user-images.githubusercontent.com/11634026/183416986-0ddea08b-78f3-4115-adcd-93c8f4a2abc0.png)

# Revisión de Conclusiones rápidas
La característica Conclusiones rápidas de Power BI usa algoritmos de aprendizaje automático para analizar todo el conjunto de datos y generar conclusiones (resultados) de forma rápida.

> _**Esta característica solo está disponible en el servicio web de Power BI. Además, no funciona con DirectQuery; solo con los datos importados a Power BI.**_

## Obtención de conclusiones rápidas sobre el conjunto de datos
Para obtener conclusiones rápidas sobre el conjunto de datos, abra el servicio web de Power BI y seleccione la pestaña Contenido

![image](https://user-images.githubusercontent.com/11634026/184317691-1b47bb63-f21d-4006-98cc-28ce0396dba4.png)

![image](https://user-images.githubusercontent.com/11634026/183417042-099b27a9-afd3-4d3d-908f-27e92ebf02eb.png)

## Adición de una tarjeta de resultados de Conclusiones rápidas a un panel
Si ve una tarjeta de conclusiones especialmente interesante, puede agregarla al panel. En la página Conclusiones rápidas, mantenga el puntero sobre la tarjeta y, después, seleccione el icono de anclaje.

# Agrupación y discretización de datos para el análisis
Al crear objetos visuales, Power BI Desktop agrega los datos a grupos, en función de los valores que encuentra en los datos subyacentes. Puede refinar la presentación de esos grupos predeterminados. También puede crear grupos si agrupa dos o más puntos de datos en un objeto visual o si coloca valores en grupos del mismo tamaño (_**discretización**_).

> _**La agrupación se usa para las categorías de datos. La discretización es similar a la agrupación, pero se usa para agrupar campos continuos, como números y fechas.**_

## Creación de un grupo
En la imagen siguiente se muestra un gráfico de barras en el que Power BI ha segmentado automáticamente los datos de la forma que ha considerado más útil: Ventas totales por estado. Pero usted quiere agrupar algunas de las barras (estados) para poder verlas como una categoría, lo que ayudará al equipo de ventas a identificar las ciudades donde las ventas son mayores.
Para crear el grupo, use Ctrl+clic para seleccionar los puntos de datos del objeto visual que quiere agrupar. En este caso, se trata de los estados con ventas superiores a 500 000 USD. Haga clic con el botón derecho en uno de los puntos de datos seleccionados y, después, seleccione la opción Agrupar datos.

![image](https://user-images.githubusercontent.com/11634026/184312825-805a7f81-3e31-4089-a629-253a991f7f19.png)

Cuando se cree el grupo, observará que el objeto visual se actualiza para tener en cuenta el nuevo grupo.

![image](https://user-images.githubusercontent.com/11634026/184312878-2b449372-10c6-4752-b2e8-1af7160c4ca0.png)

## Modificación de un grupo
Editar las categorías que forman el grupo.
Haga clic con el botón derecho en el campo del grupo en el cubo Leyenda o en el panel Campos y, después, seleccione Editar grupos.

![image](https://user-images.githubusercontent.com/11634026/184313019-1ce5b7a8-401a-43f0-a34e-fda61f97b8d3.png)

## Creación de grupos de discretización
_**El proceso de discretización permite agrupar los datos de campos numéricos y de tiempo en "rangos" del mismo tamaño. Este enfoque permite visualizar e identificar tendencias en los datos de maneras más descriptivas. La discretización permite ajustar el tamaño de los datos que muestra Power BI Desktop.**_

Para empezar, en el panel Campos, haga clic con el botón derecho en el campo Order Qty para el que quiera crear las discretizaciones y, luego, seleccione Nuevo grupo. En la ventana Grupos que se muestra, establezca Tamaño de la discretización en el tamaño que quiera, ajuste otras opciones según sea necesario y, después, seleccione Aceptar.

![image](https://user-images.githubusercontent.com/11634026/184313135-558e8eb3-4593-4acd-bec1-12f124a7866d.png)

![image](https://user-images.githubusercontent.com/11634026/183417123-581600d4-0710-4690-8631-92a3ccd1cfb7.png)

# Aplicación de técnicas de agrupación en clústeres
_**La agrupación en clústeres permite identificar un segmento (clúster) de datos similares entre sí pero diferentes al resto de los datos.**_ 
La característica de agrupación en clústeres de Power BI permite encontrar rápidamente grupos de puntos de datos similares en un subconjunto de los datos. Analiza el conjunto de datos para identificar similitudes y diferencias en los valores de atributos y, después, separa los que tienen similitudes en un subconjunto de los datos. Estos subconjuntos de datos se denominan clústeres.

Por ejemplo, es posible que quiera buscar patrones en los datos de ventas, como el comportamiento general de los clientes. Puede segmentar los clientes en clústeres en función de sus similitudes, como la edad o la ubicación.

Para empezar, agregue la visualización Gráfico de dispersión al informe y, después, los campos obligatorios al objeto visual. En este ejemplo, agregará el campo Cantidad de pedidos al eje X, Ventas al eje Y, y Precio unitario al campo Valores. La imagen siguiente muestra muchos datos en el gráfico de dispersión, por lo que es difícil discernir grupos naturales.

![image](https://user-images.githubusercontent.com/11634026/183417158-9cb5cf66-11ff-4a5c-99ed-d016be353683.png)

Para aplicar la agrupación en clústeres al gráfico de dispersión, seleccione Más opciones (…) en la esquina superior derecha del objeto visual y, después, seleccione _**Buscar clústeres automáticamente**_.

En la imagen siguiente se muestra que el cuadro Número de clústeres está vacío de forma predeterminada, lo que significa que Power BI busca automáticamente el número de clústeres que considera que tiene más sentido para los datos.

![image](https://user-images.githubusercontent.com/11634026/184313851-a28dd2ab-78e6-4866-83ca-6fc86688d7b8.png)

Escriba el número de clústeres que quiere (3) en el cuadro y luego seleccione Aceptar. Power BI ejecutará el algoritmo de agrupación en clústeres y creará un campo de categorías con los distintos grupos de clústeres. 

![image](https://user-images.githubusercontent.com/11634026/184313910-8641c2cb-02f4-4fb7-82d7-e65ff712be76.png)

El nuevo campo de clúster se agrega al cubo del campo Leyenda del gráfico de dispersión, que ahora puede usar como origen de resaltado cruzado como cualquier otro campo Leyenda.

![image](https://user-images.githubusercontent.com/11634026/183417193-2761b60e-e263-490a-ae4b-6c6dc011627e.png)

# Data Insights through AI Visuals

![image](https://user-images.githubusercontent.com/11634026/183417349-c7dab165-1ea4-4840-badf-b5e4f762d271.png)

# Uso del objeto visual Preguntas y respuestas
La característica Preguntas y respuestas de Power BI permite explorar los datos con las propias palabras de los usuarios, dado que admite la formulación de preguntas en lenguaje natural y, después, ofrece respuesta a esas preguntas.
Power BI registra todas las preguntas que se le formulan, y se puede usar esta información para configurar la característica Preguntas y respuestas para que sea más eficaz. Si la característica Preguntas y respuestas responde a muchas preguntas, habrá menos usuarios que se dirijan a usted en busca de esas respuestas.

## Adición del objeto visual Preguntas y respuestas al lienzo del informe
Para acceder a la característica Preguntas y respuestas, debe agregar el objeto visual Preguntas y respuestas al informe.

![image](https://user-images.githubusercontent.com/11634026/184319766-60e2cbaa-4a39-4a9a-8d3a-6ae96cb18484.png)

La característica Preguntas y respuestas también está disponible como un botón, que es una opción útil si quiere ahorrar espacio en el lienzo del informe.

![image](https://user-images.githubusercontent.com/11634026/184319787-22f8f90e-1480-4e54-a601-b4c9ed05d0e1.png)

Para empezar a formular preguntas de inmediato, seleccione una de las preguntas sugeridas o escriba una en el cuadro de pregunta. A medida que escriba, Power BI mostrará automáticamente sugerencias para ayudarle a completar la pregunta.

![image](https://user-images.githubusercontent.com/11634026/183417394-5d1a3380-feca-4495-af69-9df8f9aaf02b.png)

## Configuración de la característica Preguntas y respuestas
Una vez que haya agregado el objeto visual Preguntas y respuestas a un informe, puede configurar la característica Preguntas y respuestas subyacente para que responda mejor a las preguntas sobre los datos. Básicamente, tendrá que enseñar a la característica Preguntas y respuestas a entender mejor a los usuarios. Esta configuración puede ser útil desde el principio para que el objeto visual esté listo para su uso. No obstante, la configuración no se reduce a eso; puede supervisar y revisar de forma proactiva las preguntas que provienen de los usuarios y, después, solucionar malentendidos o errores tipográficos comunes. También puede administrar los términos clave asociados a los datos mediante una biblioteca de _**sinónimos**_ que podrán utilizar los usuarios de la organización cuando formulen preguntas sobre los datos. La característica Preguntas y respuestas se puede calibrar de forma constante con el fin de mejorar las respuestas a las preguntas de la organización.

En este ejemplo, obtendrá comentarios de los usuarios que afirman que no pueden obtener datos de las ventas por país.
Para evaluar el problema, escriba ventas por país en el cuadro de pregunta. El objeto visual no se actualiza; no responde a la pregunta. En la imagen siguiente se muestra la palabra país subrayada en rojo. Cuando hay un subrayado de color rojo, Power BI indica que no entiende este término. Sabiendo que la palabra país no se utiliza en el conjunto de datos, decide usar el término región en su lugar y, en última instancia, descubrir por qué no se responde a la pregunta. En consecuencia, se percata de que tendrá que enseñar a Power BI lo que quiere decir mediante la adición de un término nuevo a su diccionario de sinónimos.

![image](https://user-images.githubusercontent.com/11634026/184320112-98d05ea1-a7d3-44a6-af39-1e616d438004.png)

Seleccione el icono de configuración situado a la derecha del cuadro de pregunta para abrir la ventana Configuración de Preguntas y respuestas. Después, seleccione la opción Enseñanza de Preguntas y respuestas.

Vuelva a escribir la pregunta y seleccione el botón Enviar. En la sección Definición de los términos que Preguntas y respuestas no ha entendido que se muestra, escriba el término alternativo o el sinónimo. En este caso, escriba región. En la imagen siguiente, Power BI muestra un resultado de vista previa para que compruebe si este término nuevo devolverá los resultados que busca. Si el resultado es correcto, seleccione Guardar.

![image](https://user-images.githubusercontent.com/11634026/184320167-126bfa59-bf35-4665-a954-1a06553b459a.png)

Ahora, cuando los usuarios busquen "ventas por país", Power BI sabrá que lo que realmente quieren decir es "ventas por región" y mostrará de forma automática los datos asociados en el objeto visual.

![image](https://user-images.githubusercontent.com/11634026/184320204-1f4820ba-1aac-4508-a817-37c486d2509e.png)

## Uso de la característica Preguntas y respuestas para crear objetos visuales
Cuando Power BI responde a una pregunta, y usted considera que el resultado del objeto visual es interesante o útil, puede agregarlo al informe como un objeto visual estándar.

Para convertir un resultado de Preguntas y respuestas en un objeto visual estándar, seleccione el icono situado junto al cuadro de pregunta.

![image](https://user-images.githubusercontent.com/11634026/184320282-242eb8d9-9b19-4e14-8c41-2f232a795ef9.png)

# Aplicación de Conclusiones de IA
La característica Conclusiones de IA le permite conectarse a una colección de modelos de aprendizaje automático previamente entrenados que puede aplicar a sus datos para mejorar los esfuerzos de preparación de datos.

Imagine que ahora quiere agregar análisis de texto al contenido del campo Comentarios en los datos de los vales. Este proceso le ayudará a ver si puede determinar la opinión de los clientes que aparecen en los vales de ayuda. Puede usar la característica Conclusiones de IA para realizar esta tarea.

![image](https://user-images.githubusercontent.com/11634026/183417424-a18ee6d6-e41c-4132-9356-99bbbebf351f.png)

> _**Para usar las opciones Text Analytics y Visión, se requiere una capacidad Premium.**_

En la pestaña Agregar columna, la opción de Conclusiones de IA más relevante para este ejemplo es Text Analytics. Esta opción incluye modelos de Cognitive Services de Azure, como Análisis de sentimiento, Extracción de frases clave y Detección de idioma, que derivan significado o fragmentos específicos del lenguaje de los datos de texto. Puede usar la opción Análisis de sentimiento o Extracción de frases clave para determinar las opiniones de los clientes en los vales de ayuda y mostrar visualmente los resultados en Power BI.

# Búsqueda de factores importantes con el objeto visual Influenciadores clave
_**El objeto visual Influenciadores clave permite comprender los factores que afectan a una métrica concreta. Analiza los datos de forma automática, clasifica los factores que importan y, después, los muestra como influenciadores clave**_. El objeto visual también le ayuda a contrastar la importancia relativa de estos factores, lo que significa que puede crear objetos visuales a la vez que comprende qué factores afectan a esos objetos visuales y por qué los objetos visuales aparecen tal y como lo hacen.

> _**Para establecer los influenciadores clave, primero agregue el objeto visual Influenciadores clave al informe; para ello, seleccione el icono Influenciadores clave en el panel Visualización. Después, rellene el objeto visual con las métricas que quiera medir. Como en este caso está interesado en las ventas, en el apartado Analizar, agregará el campo Ventas y, en el apartado Explicar por, agregará los campos Ciudad y Nombre de producto. El objeto visual se actualiza de acuerdo con los campos agregados y, después, muestra la influencia de esos campos en los datos.**_

> ![image](https://user-images.githubusercontent.com/11634026/183417462-f08f3d6b-a8f6-4417-a619-f85a3fabdd4e.png)

> _**Ahora puede usar la lista desplegable Qué influye en... para ver la causa de que los datos disminuyan o aumenten. En la imagen anterior se puede ver que las ventas de California probablemente sean superiores (130 700 USD) a las de otras ciudades.**_

# Uso del objeto visual Esquema jerárquico para desglosar una medida
El objeto visual Esquema jerárquico agrega automáticamente los datos y le permite profundizar en las dimensiones para poder verlos en varias dimensiones. Como Esquema jerárquico es un objeto visual de inteligencia artificial, puede usarlo para tareas de exploración improvisada y análisis de causa raíz.

Agregue el objeto visual Esquema jerárquico al informe; para ello, seleccione el icono Esquema jerárquico en el panel Visualización. Después, en el campo Analizar, agregue la medida o el agregado que quiera analizar. En el apartado del campo Explicar por, agregue las dimensiones que quiera explorar en profundidad. En este caso, quiere analizar el campo Ventas y explorar en profundidad varias dimensiones, como País, Ciudad y Producto, como se muestra en la imagen siguiente.

![image](https://user-images.githubusercontent.com/11634026/185762803-a8ef36a5-4727-4ed6-9e51-fd51afaeca2a.png)

El objeto visual se actualiza según los campos agregados y muestra el resultado del resumen de análisis. En este caso, el valor de las ventas es de 13 499 680,00 USD. Puede seleccionar el signo (+), que presentará las opciones de exploración en profundidad que ha agregado. Puede seleccionar cualquiera de los campos de la lista desplegable para explorar en profundidad los datos y ver cómo ha contribuido al resultado global.

En la parte superior de la lista de dimensiones que ha agregado, hay dos opciones adicionales marcadas con iconos de bombilla. Estas opciones se conocen como Divisiones de IA, y encontrarán los valores altos y bajos de los datos de forma automática.

![image](https://user-images.githubusercontent.com/11634026/185762811-8bd01ed0-57c0-4053-bb56-af85c4715f8b.png)

> _**El funcionamiento de las divisiones de IA consiste en considerar todos los campos disponibles y determinar en cuál de ellos profundizar para obtener el valor más alto o más bajo de la medida que se analiza. Puede usar los resultados de estas divisiones para averiguar en qué parte de los datos debe buscar a continuación.**_

En la imagen siguiente se muestra el resultado de seleccionar la división de IA Valor alto.

![image](https://user-images.githubusercontent.com/11634026/183417492-095f72fc-fbe9-4a81-9a38-eb2461c6330e.png)

![image](https://user-images.githubusercontent.com/11634026/183417511-7a0dd88d-bc10-43fc-961f-7a80e58b7cc8.png)

# References

• DA-100 Perform analytics in Power BI

https://docs.microsoft.com/en-us/learn/paths/perform-analytics-power-bi/

• Work with AI visuals

https://docs.microsoft.com/en-us/learn/modules/ai-visuals-power-bi/

# Lab: Data Analysis in Power BI

https://docs.microsoft.com/en-us/learn/modules/ai-visuals-power-bi/5-lab