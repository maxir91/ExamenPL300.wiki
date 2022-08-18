# Introducción a la optimización del rendimiento
La optimización del rendimiento, también conocida como ajuste del rendimiento, implica la realización de cambios en el estado actual del modelo de datos para que se ejecute de forma más eficaz. Básicamente, cuando el modelo de datos está optimizado, funciona mejor.

![image](https://user-images.githubusercontent.com/11634026/183407561-56c451cc-3032-4c86-92c0-def539945d5c.png)

El proceso de optimización del rendimiento implica minimizar el tamaño del modelo de datos y realizar el uso más eficaz de los datos en el modelo, lo que incluye lo siguiente:

* Asegurarse de que se usan los tipos de datos correctos.

* Eliminar las columnas y filas innecesarias.

* Evitar los valores repetidos.

* Reemplazar columnas numéricas por medidas.

* Reducir las cardinalidades.

* Analizar los metadatos del modelo.

* Resumir los datos siempre que sea posible.

# Uso de variables para mejorar el rendimiento y solucionar problemas
Algunas expresiones implican el uso de muchas funciones anidadas y la reutilización de la lógica de expresiones. Estas expresiones tardan más tiempo en procesarse y son difíciles de leer y, por tanto, es complicado solucionar problemas en ellas. Si usa variables, puede ahorrar tiempo de procesamiento de las consultas. Este cambio es un paso en la dirección correcta hacia la optimización del rendimiento de un modelo de datos.

El uso de variables en el modelo de datos proporciona las ventajas siguientes:

* _**Rendimiento mejorado**_: las variables pueden hacer que las medidas sean más eficaces porque eliminan la necesidad de que Power BI evalúe varias veces la misma expresión. Puede lograr los mismos resultados en una consulta en aproximadamente la mitad del tiempo de procesamiento original.

* _**Mejora de la legibilidad**_: las variables tienen nombres cortos y autodescriptivos, y se usan en lugar de una expresión ambigua de varias palabras. Al usar variables, es posible que le resulte más fácil leer y comprender las fórmulas.

* _**Depuración simplificada**_: puede usar variables para depurar una fórmula y probar expresiones, lo que puede resultar útil durante la solución de problemas.

* _**Complejidad reducida**_: las variables no requieren el uso de las funciones DAX EARLIER o EARLIEST, que son difíciles de comprender. Estas funciones eran necesarias antes de que se introdujeran las variables y se escribieron en expresiones complejas que incorporaban nuevos contextos de filtro. Ahora que puede usar variables en lugar de esas funciones, puede escribir menos fórmulas complejas.

## Uso de variables para mejorar el rendimiento

![image](https://user-images.githubusercontent.com/11634026/183407592-2da1caf0-39d7-46f8-bae3-ef408f242b27.png)

En la primera definición de medida de la tabla, la fórmula es ineficaz porque requiere que Power BI evalúe dos veces la misma expresión. La segunda definición es más eficiente porque, debido a la variable, Power BI solo debe evaluar la expresión PARALLELPERIOD una vez.

Si el modelo de datos tiene varias consultas con varias medidas, el uso de variables podría reducir el tiempo total de procesamiento de consultas a la mitad y mejorar el rendimiento general del modelo de datos. Además, esta solución es sencilla; imagínese el ahorro a medida que las fórmulas son más complicadas, por ejemplo, cuando se trata de porcentajes y totales acumulados.

## Uso de variables para mejorar la legibilidad
Además de mejorar el rendimiento, es posible que observe cómo el uso de variables hace que el código sea más fácil de leer.

## Uso de variables para solucionar problemas de varios pasos
Puede usar variables para ayudarle a depurar una fórmula e identificar cuál es el problema. Las variables ayudan a simplificar la tarea de solucionar problemas del cálculo de DAX mediante la evaluación de cada variable por separado, que luego se vuelven a llamar después de la expresión RETURN.

En el ejemplo siguiente, se prueba una expresión asignada a una variable. Para realizar la depuración, se reescribe temporalmente la expresión RETURN para escribir en la variable. La definición de medida devuelve solo la variable SalesPriorYear porque es lo que viene después de la expresión RETURN.

> Sales YoY Growth % =
> VAR SalesPriorYear =  CALCULATE([Sales], PARALLELPERIOD('Date'[Date], -12, MONTH))
> VAR SalesPriorYear% = DIVIDE(([Sales] - SalesPriorYear), SalesPriorYear)  
> RETURN  SalesPriorYear%

La expresión RETURN solo mostrará el valor SalesPriorYear. Esta técnica permite revertir la expresión cuando se ha completado la depuración. También hace que los cálculos sean más fáciles de comprender debido a la complejidad reducida del código de DAX.

# Revisión del rendimiento de medidas, relaciones y objetos visuales
Si el modelo de datos tiene varias tablas, relaciones y cálculos complejos, varios objetos visuales y datos redundantes, existe la posibilidad de que el rendimiento de los informes sea deficiente. El bajo rendimiento de un informe da lugar a una experiencia del usuario negativa.

![image](https://user-images.githubusercontent.com/11634026/185496396-9eec45f1-cbba-45be-b38b-57e9b5a3e296.png)

Para optimizar el rendimiento, primero debe identificar la procedencia del problema; en otras palabras, averigüe qué elementos del informe y del modelo de datos provocan los problemas de rendimiento. Después, puede tomar medidas para resolver esos problemas y, por tanto, mejorar el rendimiento.

## Identificación de cuellos de botella de rendimiento del informe
Para lograr un rendimiento óptimo en los informes, debe crear un modelo de datos eficaz que tenga consultas y medidas que se ejecuten con rapidez. Si tiene una buena base, puede mejorar aún más el modelo mediante el análisis de los planes de consulta y las dependencias, y luego realizar cambios para optimizar todavía más el rendimiento.

### Análisis del rendimiento
Puede usar el Analizador de rendimiento de Power BI Desktop para ayudarle a determinar el rendimiento de cada uno de los elementos del informe cuando los usuarios interactúan con ellos.

Antes de ejecutar el Analizador de rendimiento, para obtener los resultados más precisos en el análisis (la prueba), _**asegúrese de empezar con una caché vacía, tanto para los de objetos visuales como para el motor de datos.**_

* Caché de objetos visuales: cuando se carga un objeto visual, esta caché no se puede borrar sin cerrar Power BI Desktop y abrirlo de nuevo. Para evitar cualquier tipo de almacenamiento en caché, debe iniciar el análisis con una caché de objetos visuales limpia.

> Para asegurarse de que tiene una caché de objetos visuales limpia, agregue una página en blanco al archivo de Power BI Desktop (.pbix) y, después, con esa página seleccionada, guarde y cierre el archivo. Vuelva a abrir el archivo de Power BI Desktop (.pbix) que quiera analizar. Se abrirá por la página en blanco.

* Caché del motor de datos: cuando se ejecuta una consulta, los resultados se almacenan en caché, por lo que los resultados del análisis serán engañosos. Tendrá que borrar la caché de datos antes de volver a ejecutar el objeto visual.

> Para borrar la caché de datos, puede reiniciar Power BI Desktop o conectar DAX Studio al modelo de datos y, después, llamar a Borrar caché.

Para comenzar el proceso de análisis, seleccione Iniciar grabación, seleccione la página del informe que quiera analizar e interactúe con los elementos del informe que quiera medir. Verá que los resultados de las interacciones se muestran en el panel Analizador de rendimiento mientras trabaja. Cuando haya terminado, seleccione el botón Detener.

![image](https://user-images.githubusercontent.com/11634026/183407653-cbd78b91-e1b0-475a-974d-10797b119168.png)

### Revisión de los resultados
Puede revisar los resultados de la prueba de rendimiento en el panel Analizador de rendimiento. Para revisar las tareas en orden de duración, de mayor a menor, haga clic con el botón derecho en el icono Ordenar situado junto al encabezado de columna Duración (ms) y, después, seleccione Tiempo total en orden Descendente.

![image](https://user-images.githubusercontent.com/11634026/183855839-d03aa950-100e-46a6-a40b-91d233782b71.png)

La información de registro de cada uno de los objetos visuales muestra cuánto tiempo se ha tardado (duración) en completar las siguientes categorías de tareas:

* _**Consulta DAX**_: el tiempo que ha tardado el objeto visual en enviar la consulta, junto con el tiempo que ha tardado Analysis Services en devolver los resultados.

* _**Presentación visual**_: el tiempo que ha tardado el objeto visual en representarse en la pantalla, incluido el tiempo necesario para la recuperación de imágenes web o la geocodificación.

* _**Otros**_: el tiempo que ha tardado el objeto visual en preparar las consultas, esperar a que se completen otros objetos visuales o realizar otras tareas de procesamiento en segundo plano. Si en esta categoría se muestra una duración larga, la única manera real de reducirla consiste en optimizar las consultas DAX para otros objetos visuales, o bien reducir el número de objetos visuales en el informe.

![image](https://user-images.githubusercontent.com/11634026/183407685-df876f74-4341-4fe3-b0ee-9ff5ab12c6be.png)

Para analizar las consultas con más detalle, puede usar DAX Studio, una herramienta gratuita de código abierto proporcionada por otro servicio.

# Resolución de problemas y optimización del rendimiento
Los resultados del análisis identificarán áreas de mejora y oportunidades de optimización del rendimiento. Es posible que tenga que realizar mejoras en los objetos visuales, la consulta DAX u otros elementos del modelo de datos.

## Objetos visuales
Si identifica objetos visuales como el cuello de botella que genera un rendimiento deficiente, debería encontrar una manera de mejorar el rendimiento con un impacto mínimo en la experiencia del usuario.
Tenga en cuenta el número de objetos visuales en la página del informe; _**menos objetos visuales equivale a un mejor rendimiento**_. Pregúntese si un objeto visual es realmente necesario y si agrega valor al usuario final. Si la respuesta es no, debe quitar ese objeto visual.
Examine el número de campos de cada uno de los objetos visuales. Cuanto más objetos visuales tenga en el informe, más probabilidades de problemas de rendimiento. Además, cuanto mayor sea el número de objetos visuales, más abarrotado puede aparecer el informe y perder claridad. El límite superior de los objetos visuales es de _**100 campos**_ (medidas o columnas), por lo que un objeto visual con más de 100 campos se cargará con lentitud.

## Consulta DAX
Un buen punto de partida es cualquier consulta DAX que tarde más de 120 milisegundos.

![image](https://user-images.githubusercontent.com/11634026/183407779-011059ca-11b2-4589-ad66-83c921a3e9d3.png) 

# Modelo de datos
Si la duración de las medidas y los objetos visuales muestran valores bajos (en otras palabras, tienen un tiempo de duración breve), no es el motivo de los problemas de rendimiento. En su lugar, si la consulta DAX muestra un valor de duración alto, es probable que una medida se haya escrito de forma incorrecta o que se haya producido un problema con el modelo de datos. El problema se podría deber a las relaciones, las columnas o los metadatos del modelo, o bien podría ser el estado de la opción Fecha y hora automáticas

## Relaciones
Debe revisar las relaciones entre las tablas para asegurarse de que ha establecido las relaciones correctas. Compruebe que las propiedades de cardinalidad de las relaciones están configuradas correctamente. Por ejemplo, una columna del lado "uno" que contiene valores únicos podría estar configurada incorrectamente como una columna del lado "varios".

## Columnas
Se recomienda no importar las columnas de datos que no se necesitan. Para evitar la eliminación de columnas en el Editor de Power Query, debe tratar de controlarlas en el origen al cargar los datos en Power BI Desktop.
Cuando se quita una columna innecesaria, se reduce el tamaño del modelo de datos lo que, a su vez, da como resultado un tamaño de archivo más pequeño y un tiempo de actualización más rápido. Además, como el conjunto de datos solo contiene datos relevantes, se mejorará el rendimiento general del informe.

## Metadatos
Los metadatos son información sobre otros datos. Los metadatos de Power BI contienen información sobre el modelo de datos, como el nombre, el tipo de datos y el formato de cada una de las columnas, el esquema de la base de datos, el diseño del informe, cuándo se ha modificado el archivo por última vez, la frecuencia de actualización de los datos y mucho más.

Puede usar el Editor de Power Query en Power BI Desktop para examinar columnas, filas y valores de datos sin procesar.

Entre las opciones de Power Query se incluyen las siguientes:

* _**Columnas innecesarias**_: evalúa la necesidad de cada columna. Si una o más columnas no se van a usar en el informe y, por tanto, no son necesarias, debe quitarlas mediante la opción Quitar columnas de la pestaña Inicio.

* _**Filas innecesarias**_: comprueba las primeras filas del conjunto de datos para ver si están vacías o si contienen datos que no se necesitan en los informes; en ese caso, quita esas filas mediante la opción Quitar filas de la pestaña Inicio.

* _**Tipo de datos**_: evalúa los tipos de datos de columna para asegurarse de que todos sean correctos. Si identifica un tipo de datos incorrecto, puede cambiarlo si selecciona la columna, selecciona Tipo de datos en la pestaña Transformación y después el tipo de datos correcto en la lista.

* _**Nombres de consulta**_: examina los nombres de consulta (tabla) en el panel Consultas. Como ha hecho con los nombres de encabezado de columna, debe cambiar los nombres de consulta poco comunes o útiles por otros más obvios o con los que el usuario esté familiarizado. Puede cambiar el nombre de una consulta si hace clic con el botón derecho en ella, selecciona Cambiar nombre, edita el nombre según corresponda y presiona Entrar.

* _**Detalles de columna**_: el Editor de Power Query tienen las tres opciones de vista previa de datos siguientes que puede usar para analizar los metadatos asociados a las columnas. Puede encontrar estas opciones en la pestaña Vista, como se muestra en la siguiente captura de pantalla.

> 1) _**Calidad de columnas**_: determina qué porcentaje de elementos de la columna son válidos, tienen errores o están vacíos. Si el porcentaje válido no es 100, debe investigar el motivo, corregir los errores y rellenar los valores vacíos.

> 2) _**Distribución de columnas**_: identifica el número de elementos distintos que tiene y el número de elementos únicos. Esta información es útil cuando se quiere identificar la cardinalidad de una columna. Lo investigará más adelante en este módulo.

> 3) _**Perfil de columna**_: muestra más estadísticas de la columna y un gráfico en el que se muestra la distribución de los elementos únicos.

![image](https://user-images.githubusercontent.com/11634026/185497533-536dbf7f-dd1c-437e-affc-ad3a744d4f18.png)

Otros metadatos que debe tener en cuenta son la información sobre la totalidad del modelo de datos, como el tamaño de archivo y las frecuencias de actualización de los datos. Estos metadatos se pueden encontrar en el archivo de Power BI Desktop asociado (.pbix). Los datos que se cargan en Power BI Desktop se comprimen y almacenan en el disco mediante el motor de almacenamiento VertiPaq. El tamaño del modelo de datos tiene un impacto directo sobre su rendimiento; un modelo de datos de menor tamaño usa menos recursos (memoria) y aumenta la velocidad de las actualizaciones de datos, los cálculos y la representación de los objetos visuales en los informes.

# Característica Fecha y hora automáticas
Otro elemento que se debe tener en cuenta al optimizar el rendimiento es la opción Fecha y hora automáticas de Power BI Desktop. De forma predeterminada, esta característica está habilitada globalmente, lo que significa que _**Power BI Desktop crea automáticamente una tabla calculada oculta para cada columna de fecha, siempre que se cumplan determinadas condiciones. Las nuevas tablas ocultas se agregan a las que ya existen en el conjunto de datos**_.
La opción Fecha y hora automáticas le permite trabajar con la inteligencia de tiempo al filtrar, agrupar y explorar los períodos de tiempo del calendario. Se recomienda mantener habilitada la opción Fecha y hora automáticas solo cuando se trabaje con períodos de tiempo de calendario y cuando tenga requisitos de modelo sencillos en lo que respecta al tiempo.
Si el origen de datos ya define una tabla de dimensiones de fecha, se debe usar esa tabla para definir el tiempo de forma coherente dentro de la organización, y debe deshabilitar la opción Fecha y hora automáticas global. 
Deshabilitar esta opción puede reducir el tamaño del modelo de datos y la frecuencia de actualización.

![image](https://user-images.githubusercontent.com/11634026/183858770-2cbf91a4-f3fe-48f8-8b76-182b8b522692.png)

# Reducción de la cardinalidad
La cardinalidad es un término que se usa para describir la unicidad de los valores de una columna. La cardinalidad también se usa en el contexto de las relaciones entre dos tablas, donde describe la dirección de la relación.

## Identificación de niveles de cardinalidad en columnas
Anteriormente, cuando ha usado el Editor de Power Query para analizar los metadatos, en la opción Distribución de columnas de la pestaña Vista se mostraban estadísticas de la cantidad de elementos diferentes y únicos de cada columna de los datos.

* _**Recuento de valores distintos**_: el número total de valores distintos en una columna concreta.

* _**Recuento de valores únicos**_: el número total de valores que solo aparecen una vez en una columna concreta.

![image](https://user-images.githubusercontent.com/11634026/183407823-68d476e3-2d03-4531-93eb-f31251dcfad4.png)

> _**Una columna con muchos valores repetidos en su rango (el recuento de elementos distintos es bajo) tendrá un nivel bajo de cardinalidad.**_
> _**Por el contrario, una columna con muchos valores únicos en su rango (el recuento de elementos únicos es alto) tendrá un nivel de cardinalidad alto.**_

> _**La cardinalidad baja genera un rendimiento más optimizado, por lo que es posible que tenga que reducir el número de columnas de cardinalidad alta del conjunto de datos.**_

## Reducción de la cardinalidad de las relaciones

Las relaciones pueden tener una cardinalidad diferente. La cardinalidad es la dirección de la relación y cada relación del modelo se debe definir con un tipo de cardinalidad. Las opciones de cardinalidad en Power BI son las siguientes:

* _**Varios a uno (*:1)**_: esta relación es el tipo predeterminado más común. Significa que la columna de una tabla puede tener más de una instancia de un valor y que la otra tabla relacionada, a menudo conocida como tabla de búsqueda, solo tiene una instancia de un valor.

* _**Uno a uno (1:1)**_: en este tipo de relación, la columna de una tabla solo tiene una instancia de un valor determinado y la otra tabla relacionada solo tiene una instancia de un valor determinado.

* _**Uno a varios (1:*)**_: en este tipo de relación, la columna de una tabla solo tiene una instancia de un valor determinado y la otra tabla relacionada puede tener más de una instancia de un valor.

* _**Varios a varios (:)**_: en los modelos compuestos, puede establecer una relación de varios a varios entre las tablas, lo que elimina los requisitos de valores únicos en las tablas. También quita las soluciones alternativas anteriores, como la incorporación de tablas nuevas solo para establecer relaciones.

Durante el desarrollo, creará y editará las relaciones en el modelo, de modo que, cuando cree relaciones en él, independientemente de la cardinalidad que haya elegido, debe asegurarse siempre de que las dos columnas que usa para participar en una relación compartan el mismo tipo de datos. El modelo no funcionará si intenta crear una relación entre dos columnas, donde una tiene un tipo de datos de texto y la otra un tipo de datos entero.

## Mejora del rendimiento mediante la reducción de los niveles de cardinalidad
Power BI Desktop ofrece distintas técnicas que se pueden usar para reducir los datos que se cargan en los modelos de datos, como la de resumen. _**La reducción de los datos que se cargan en el modelo mejorará la cardinalidad de las relaciones del informe**_. Por esta razón, es importante que se esfuerce por minimizar los datos que se cargarán en los modelos. Esto es especialmente cierto para los modelos grandes o los modelos que prevé que crecerán de tamaño con el tiempo.
Posiblemente la técnica más eficaz para reducir el tamaño de un modelo sea usar una tabla de resumen del origen de datos. Mientras que una tabla de detalles puede contener todas las transacciones, una tabla de resumen contendrá un registro por día, semana o mes. Podría ser un promedio de todas las transacciones diarias, por ejemplo.
Por tanto, se puede lograr una reducción de datos incluso más significativa mediante la agrupación por fecha a nivel de mes. Podría lograr una reducción posible del 99 % del tamaño del modelo; pero ya no se podrían crear informes en el nivel de día o de pedido individual. La decisión de resumir los datos de tipo de hechos siempre implicará una compensación con los detalles de los datos. Una desventaja es que podría perder la capacidad de profundizar en los datos porque el detalle ya no existe. Esta contrapartida se podría mitigar mediante el uso de un diseño de modelo mixto.
En Power BI Desktop, un diseño de modo mixto genera un modelo compuesto. Básicamente, permite determinar el modo de almacenamiento de cada tabla. Por tanto, se puede establecer la propiedad Modo de almacenamiento de cada tabla en Importar o DirectQuery.
Una técnica eficaz para reducir el tamaño del modelo consiste en establecer la propiedad Modo de almacenamiento para tablas de tipos de hechos mayores en DirectQuery. Este enfoque de diseño puede funcionar bien junto con las técnicas que se usan para resumir los datos. Por ejemplo, los datos de ventas resumidos se podrían usar para lograr informes de "resumen" de alto rendimiento. Se podría crear una página de obtención de detalles para mostrar las ventas pormenorizadas de un contexto de filtro específico (y reducido) y mostrar todos los pedidos de ventas en contexto. La página de obtención de detalles incluiría objetos visuales basados en una tabla de DirectQuery para recuperar los datos del pedido de ventas (los detalles).

![image](https://user-images.githubusercontent.com/11634026/183407862-35e8f7f3-ca4c-4612-ac32-2efb6859d00f.png)

![image](https://user-images.githubusercontent.com/11634026/183407901-54964237-c521-4c1e-beac-8e7e1f3e7f79.png)

# Optimización de modelos de DirectQuery con el almacenamiento de nivel de tabla

DirectQuery es una manera de obtener datos en Power BI Desktop. El método DirectQuery implica la conexión directa a los datos en su repositorio de origen desde Power BI Desktop. Es una alternativa a la importación de datos en Power BI Desktop.

![image](https://user-images.githubusercontent.com/11634026/183408203-1af47ae8-897e-443c-8f07-e8501ba86ce5.png)

_**Cuando se usa el método DirectQuery, la experiencia global del usuario depende en gran medida del rendimiento del origen de datos subyacente.**_
Los tiempos de respuesta de consulta lentos darán lugar a una experiencia del usuario negativa y, en el peor de los casos, las consultas podrían agotar el tiempo de espera. Además, el número de usuarios que abren los informes en un momento dado afectará a la carga que se coloca en el origen de datos. Por ejemplo, si el informe tiene 20 objetos visuales y lo usan 10 personas, habrá 200 consultas o más en el origen de datos, ya que cada objeto visual emitirá una o más.

Desafortunadamente, el rendimiento del modelo de Power BI no solo se verá afectado por el del origen de datos subyacente, sino también por otros factores que no se pueden controlar, como los siguientes:

* _**Latencia de red**_; las redes más rápidas devuelven datos con más rapidez.

* _**El rendimiento del servidor del origen de datos y la cantidad de cargas de trabajo adicionales en ese servidor**_. Por ejemplo, considere las implicaciones de una actualización de servidor que se realiza mientras cientos de usuarios utilizan el mismo servidor por distintos motivos.

## Implicaciones del uso de DirectQuery

![image](https://user-images.githubusercontent.com/11634026/183408240-8e1476f9-eb2b-4482-b3c4-f1e4194cf807.png)

Un procedimiento recomendado consiste en importar los datos en Power BI Desktop, pero es posible que la organización necesite usar el modo de conectividad de datos de DirectQuery por uno de los motivos siguientes (ventajas de DirectQuery):

* Es adecuado cuando los datos cambian con frecuencia y se necesitan crear informes en tiempo real.

* Puede controlar datos de gran tamaño sin necesidad de agregarlos previamente.

* Aplica las restricciones de soberanía de datos para cumplir con los requisitos legales.

* Se puede usar con un origen de datos multidimensional que contenga medidas como SAP Business Warehouse (BW).

## Comportamiento de las conexiones de DirectQuery
Cuando se usa DirectQuery para conectarse a los datos de Power BI Desktop, la conexión se comporta de esta forma:

* Al usar inicialmente la característica Obtener datos de Power BI Desktop, se selecciona el origen. Si se conecta a un origen relacional, puede seleccionar un conjunto de tablas y cada una de ellas definirá una consulta que devuelve un conjunto de datos de forma lógica. Si selecciona un origen multidimensional, como SAP BW, solo puede seleccionar el origen.

* _**Al cargar los datos, no se importan en Power BI Desktop; solo se carga el esquema**_. Al crear un objeto visual dentro de Power BI Desktop, se envían consultas al origen subyacente para recuperar los datos necesarios. El tiempo que se tarda en actualizar el objeto visual depende del rendimiento del origen de datos subyacente.

* Si se realizan cambios en los datos subyacentes, no se reflejarán inmediatamente en los objetos visuales existentes en Power BI debido al almacenamiento en caché. Tendrá que realizar una actualización para ver esos cambios. Las consultas necesarias se muestran para cada uno de los objetos visuales, que se actualizan en consecuencia.

* _**Al publicar el informe en el servicio Power BI, se genera un conjunto de datos, como sucede con la importación. Pero con ese conjunto de datos no se incluye ningún dato**_.

* Cuando se abre un informe existente en el servicio Power BI (o se crea uno) se vuelve a consultar el origen subyacente para recuperar los datos necesarios. En función de la ubicación del origen original, es posible que tenga que configurar una puerta de enlace de datos local.

* Puede anclar objetos visuales, o páginas de informe completas, como iconos del panel. Los iconos se actualizan de forma automática según una programación, por ejemplo, cada hora. Puede controlar la frecuencia de esta actualización para ajustarla a sus necesidades. Al abrir un panel, los iconos reflejan los datos en el momento de la última actualización y es posible que no incluyan los últimos cambios realizados en el origen de datos subyacente. Siempre puede actualizar un panel abierto para asegurarse de que esté actualizado.

## Limitaciones de las conexiones de DirectQuery
El uso de DirectQuery puede tener implicaciones negativas. Las limitaciones varían en función del origen de datos específico que se use. Debe tener en cuenta los aspectos siguientes:

* _**Rendimiento**_: como se ha indicado antes, la experiencia global del usuario depende en gran medida del rendimiento del origen de datos subyacente.

* _**Seguridad**_: si usa varios orígenes de datos en un modelo de DirectQuery, es importante comprender cómo se mueven los datos entre los orígenes de datos subyacentes y las implicaciones de seguridad asociadas. También debe identificar si se aplican reglas de seguridad a los datos del origen subyacente porque, en Power BI todos los usuarios pueden ver los datos.

* _**Transformación de datos**_: en comparación con los datos importados, los datos que se originen desde DirectQuery tienen limitaciones en cuanto a la aplicación de técnicas de transformación de datos en el Editor de Power Query. Por ejemplo, si se conecta a un origen _**OLAP**_, como SAP BW, no puede hacer ninguna transformación; se toma el modelo externo completo del origen de datos. Si quiere realizar cualquier transformación en los datos, tendrá que hacerlo en el origen de datos subyacente.

* _**Modelado**_: algunas de las funcionalidades de modelado que tiene con los datos importados no están disponibles, o están limitadas, cuando se usa DirectQuery.

* _**Generación de informes**_: casi todas las funcionalidades de generación de informes que tiene con los datos importados también se admiten para los modelos de DirectQuery, siempre que el origen subyacente ofrezca un nivel de rendimiento adecuado. Pero cuando el informe se publica en el servicio Power BI, _**no se admiten las características Conclusiones rápidas y Preguntas y respuestas**_. Además, el uso de la característica Explorar en Excel probablemente generará un rendimiento más bajo.

# Optimización del origen de datos subyacente (base de datos conectada)
La primera parada es el origen de datos. Tendrá que optimizar la base de datos de origen tanto como sea posible, ya que todo lo que haga para mejorar su rendimiento mejorará también DirectQuery en Power BI. Las acciones que realice en la base de datos serán las más beneficiosas.

Considere la posibilidad de usar los siguientes procedimientos estándar de base de datos que se aplican a la mayoría de las situaciones:

* Evite el uso de columnas calculadas complejas porque la expresión de cálculo se insertará en las consultas de origen. Es más eficaz volver a insertar la expresión en el origen porque evita la desactivación. También puede considerar la posibilidad de agregar columnas de clave suplente a tablas de tipo de dimensión.

* Revise los índices y compruebe que la indexación actual es correcta. Si tiene que crear índices, asegúrese de que sean adecuados.

# Personalización de las opciones de Reducción de consulta
Power BI Desktop le ofrece la posibilidad de enviar menos consultas y de deshabilitar determinadas interacciones que darán lugar a una experiencia deficiente si las consultas resultantes tardan mucho tiempo en ejecutarse. Al aplicar estas opciones, se evita que las consultas visiten repetidamente el origen de datos, lo que mejora el rendimiento.

Están disponibles las siguientes opciones de reducción de consulta:

* _**Reducción del número de consultas enviadas**_: de forma predeterminada, cada objeto visual interactúa con todos los demás objetos visuales. Al activar esta casilla, se deshabilita la interacción predeterminada. Opcionalmente, puede elegir qué objetos visuales interactúan entre sí mediante la característica Editar interacciones.

* _**Segmentaciones**_: la opción Aplicar cambios en la segmentación al instante está seleccionada de manera predeterminada. Para forzar que los usuarios del informe apliquen manualmente los cambios de la segmentación, seleccione la opción Agregue un botón Aplicar a cada segmentación para aplicar los cambios cuando esté a punto.

* _**Filtros**_: la opción Aplicar los cambios del filtro básico al instante está seleccionada de manera predeterminada. Para forzar a los usuarios del informe a que apliquen manualmente los cambios de filtro, seleccione una de las opciones alternativas:

1) Agregar botones Aplicar a todos los filtros básicos para aplicar los cambios cuando esté listo

2) Agregar un único botón Aplicar al panel de filtros para aplicar los cambios a la vez (versión preliminar)

![image](https://user-images.githubusercontent.com/11634026/183408330-867ab2ab-5410-4eac-8dfc-fc8a39696d93.png)

![image](https://user-images.githubusercontent.com/11634026/183408370-0b1f89a2-b8e7-4268-aca3-2f997fb4a33f.png)

# Creación y administración de agregaciones
Cuando se agregan datos, se resumen y se presentan con un detalle (nivel) más alto. Por ejemplo, puede resumir todos los datos de ventas y agruparlos por fecha, cliente, producto, etc. El proceso de agregación reduce los tamaños de tabla en el modelo de datos, lo que le permite centrarse en los datos importantes y mejora el rendimiento de las consultas.

![image](https://user-images.githubusercontent.com/11634026/185500922-d1714ab4-ad33-4ac1-a5e3-c0465ee6ccef.png)

La organización podría decidir usar agregaciones en sus modelos de datos por los motivos siguientes:

* Si trabaja con una gran cantidad de datos (macrodatos), las agregaciones proporcionarán un mejor rendimiento de las consultas y le ayudarán a analizar y revelar las conclusiones de estos datos de gran tamaño. Los datos agregados se copian en caché y, por tanto, usan una fracción de los recursos necesarios para los datos detallados.

* Si experimenta una actualización lenta, las agregaciones le ayudarán a acelerar el proceso de actualización. El tamaño de caché más pequeño reduce el tiempo de actualización, por lo que los datos llegan antes a los usuarios. En lugar de actualizar lo que podrían ser millones de filas, actualizaría una cantidad menor de datos.

* Si tiene un modelo de datos de gran tamaño, las agregaciones pueden ayudarle a reducir y mantener su tamaño.

* Si prevé que el modelo de datos va a aumentar de tamaño, puede usar agregaciones como paso proactivo hacia la revisión futura del modelo de datos, lo que reduce el potencial de incidencias de rendimiento y actualización, así como de problemas de consulta generales.

## Creación de agregaciones
Antes de empezar a crear agregaciones, debe decidir el detalle (nivel) con el que quiere crearlas. En este ejemplo, quiere agregar los datos de ventas en el nivel del día.

Cuando decida el detalle, el paso siguiente consiste en elegir cómo quiere crear las agregaciones. Puede crearlas de maneras diferentes y cada método producirá los mismos resultados, por ejemplo:

* Si tiene acceso a la base de datos, puede crear una tabla con la agregación y, después, importar esa tabla en Power BI Desktop.

* Si tiene acceso a la base de datos, puede crear un vista para la agregación y, después, importar esa vista en Power BI Desktop.

* En Power BI Desktop, puede usar el Editor de Power Query para crear las agregaciones paso a paso.

En este ejemplo, se abre una consulta en el Editor de Power Query y se observa que los datos no se han agregado; tiene más de 999 filas, como se muestra en la captura de pantalla siguiente.

![image](https://user-images.githubusercontent.com/11634026/185501120-42e66073-901a-4ca5-ab6c-7fe34fdeec20.png)

Quiere agregar los datos por la columna OrderDate y ver las columnas OrderQuantity y SalesAmount. Para empezar, seleccione Elegir columnas en la pestaña Inicio. En la ventana que se muestra, seleccione las columnas que quiera en la agregación y, después, seleccione Aceptar.

![image](https://user-images.githubusercontent.com/11634026/185501152-cab9fccd-a637-4861-865c-71f5465f64ee.png)

Cuando las columnas seleccionadas se muestren en la página, seleccione la opción Agrupar por de la pestaña Inicio. En la ventana que se muestra, seleccione la columna por la que quiera realizar la agrupación (OrderDate) y escriba un nombre para la nueva columna (OnlineOrdersCount).

Seleccione la opción Avanzado y después el botón Agregar agregación para mostrar otra fila de columna. Escriba un nombre para la columna de agregación, seleccione la operación de la columna y, después, la columna a la que quiera vincular la agregación. Repita estos pasos hasta que haya agregado todas las agregaciones y, después, seleccione Aceptar.

![image](https://user-images.githubusercontent.com/11634026/185501199-59ede921-29a5-459e-bf20-9e76b4c36757.png)

La agregación puede tardar unos minutos en mostrarse, pero cuando lo haga, verá cómo se han transformado los datos. Los datos se agregarán a cada fecha y podrá ver los valores del recuento de pedidos, así como la suma respectiva del importe de ventas y la cantidad de pedidos.

![image](https://user-images.githubusercontent.com/11634026/185501223-52f786a1-6da2-4227-ad5f-ca8a8cb3ad4d.png)

En la pantalla, observe un breve mensaje en el que se mostrará el número de filas que tiene ahora el modelo de datos. Este número de filas debe ser significativamente menor que el número con el que ha empezado. También puede ver este número cuando vuelva a abrir el Editor de Power Query, como se muestra en la captura de pantalla siguiente. En este ejemplo, el número de filas se ha reducido a 30.

![image](https://user-images.githubusercontent.com/11634026/185501284-9106dbe6-d0d8-450e-bfa0-be54d2ee9b20.png)

## Administración de agregaciones
Cuando haya creado agregaciones, puede administrarlas en Power BI Desktop y realizar cambios en su comportamiento, si es necesario.
Puede abrir la ventana Administrar agregaciones desde cualquier vista de Power BI Desktop. En el panel Campos, haga clic con el botón derecho en la tabla y seleccione Administrar agregaciones.

![image](https://user-images.githubusercontent.com/11634026/185501338-cf64c145-f18a-4fc4-82c1-3a153174615d.png)

Para cada columna de agregación, puede seleccionar una opción en la lista desplegable Resumen y realizar cambios en la tabla y columna de detalles seleccionadas. Cuando haya terminado de administrar las agregaciones, seleccione Aplicar todo.

![image](https://user-images.githubusercontent.com/11634026/183408647-fdf57a85-df21-4cb9-8caf-c5cf76029d0c.png)

# References

• DA-100 Optimize a model for performance in Power BI

https://docs.microsoft.com/en-us/learn/modules/optimize-model-power-bi/