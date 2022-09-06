# Introducción a DAX
Expresiones de análisis de datos (DAX) es un lenguaje de programación que se utiliza en Microsoft Power BI para crear columnas calculadas, medidas y tablas personalizadas. Es una colección de funciones, operadores y constantes que se pueden usar en una fórmula, o expresión, para calcular y devolver uno o más valores.

![image](https://user-images.githubusercontent.com/11634026/183403527-904bfe74-a4ed-46a6-89b0-51f7567dcb63.png)

# Uso de medidas
Las columnas calculadas son útiles cuando debe operar fila a fila.
Por ejemplo, considere una situación en la que requiere una agregación que opere sobre todo el conjunto de datos y necesite las ventas totales de todas las filas. Además, quiere segmentar y desglosar los datos por otros criterios como ventas totales por año, empleado o producto.
Para realizar estas tareas, usaría una medida.

![image](https://user-images.githubusercontent.com/11634026/183403577-60d4df49-fbfb-441b-852e-6b6470e4dd35.png)

# Uso de columnas calculadas
DAX permite aumentar los datos que se incorporan desde distintos orígenes de datos mediante la creación de una columna calculada que no existía originalmente en el origen de datos.

![image](https://user-images.githubusercontent.com/11634026/183403630-5ddd1e95-43ff-4c4d-874f-d5821211ace2.png)

## Creación de una columna personalizada
Las tres formas de crear una columna personalizada en Power BI son las siguientes:

* Cree la columna en la consulta de origen al obtener los datos, por ejemplo, agregando el cálculo a una vista en una base de datos relacional.
Usar el lenguaje SQL es una forma eficaz de crear una columna, ya que de este modo el origen de datos realizaría los cálculos automáticamente. En Power BI, la columna calculada aparecería como cualquier otra columna.

* Cree una columna personalizada en Power Query.

* Cree una columna calculada con DAX en Power BI Desktop.

> Las columnas calculadas se materializan en la extensión de archivo. pbix de Power BI, lo que significa que cada vez que se agrega una columna calculada, se aumenta el tamaño del archivo global. 
> Tener demasiadas columnas calculadas ralentizará el rendimiento y hará que se alcance antes el tamaño máximo de archivo de Power BI.
> Cuando se crea una columna calculada mediante DAX, no es necesario actualizar el conjunto de datos para ver la nueva columna. En el resto de métodos, necesitaría una actualización para ver los cambios.
> La columna calculada DAX no se comprime tan bien como los otros métodos. Los demás tipos de columna se comprimen, lo que hace que el archivo. pbix sea más pequeño y el rendimiento normalmente sea mejor.
> Además, una manera de evitar el uso de una columna calculada es usar una de las funciones X, como SUMX, COUNTX, MINX.
> Estas funciones permiten crear medidas que son conscientes de los datos de filas individuales y calculan los totales en función de los totales de la fila. Estas funciones se denominan funciones de iterador porque, aunque se usan en medidas, recorren en iteración las filas individuales para realizar los cálculos. _**Una función X funcionará mejor y usará menos espacio en disco que una columna calculada.**_

# Diferencias entre una columna calculada y una medida
_**La diferencia fundamental entre una columna calculada y una medida es que una columna calculada crea un valor para cada fila de una tabla.**_ Por ejemplo, si la tabla tiene 1000 filas, tendrá 1000 valores en la columna calculada. Los valores de las columna calculada se almacenan en el archivo .pbix de Power BI. Cada columna calculada aumentará el espacio que se usa en ese archivo y, potencialmente, aumentará el tiempo de actualización.

_**Las medidas se calculan a petición.**_ Power BI calcula el valor correcto cuando el usuario lo solicita. Cuando antes arrastró la medida Total Sales (Total de ventas) al informe, Power BI calculó el total correcto y mostró el objeto visual. Las medidas no se agregan al espacio en disco total del archivo .pbix de Power BI.

Las medidas se calculan en función de los filtros utilizados por el usuario del informe. Estos filtros se combinan para crear el contexto de filtro.

![image](https://user-images.githubusercontent.com/11634026/183403647-eae08f7c-7ee1-4394-82f1-17d7f7eb14f5.png)

![image](https://user-images.githubusercontent.com/11634026/183403699-9240e136-2ec3-4bdb-b667-a958a3aa26e7.png)

# Comprensión del contexto

![image](https://user-images.githubusercontent.com/11634026/183403808-2ea165b9-2e33-4ff4-83b6-217c8a8b8151.png)

Los tres objetos visuales usan exactamente la misma medida DAX: Total Sales (Total de ventas).

Los objetos visuales generan resultados diferentes. Por ejemplo, el primer objeto visual muestra la medida Total Sales (Total de ventas) para todo el conjunto de elementos. En este conjunto de datos, Total Sales (Total de ventas) es 1,35 millones de dólares. En el segundo objeto visual, Total Sales (Total de ventas) se desglosa por año. Por ejemplo, en 2014, Total Sales (Total de ventas) es de 0,23 millones de dólares. En el tercer objeto visual, Total Sales (Total de ventas) se desglosa por identificador de producto.

Las interacciones entre objetos visuales también cambiarán el modo en que se calcula la medida de DAX. Por ejemplo, si selecciona el segundo objeto visual y selecciona luego 2015, los resultados aparecen como se muestra en la siguiente captura de pantalla.

![image](https://user-images.githubusercontent.com/11634026/183848493-9f0af1f1-31a1-4a97-b54d-1a71c906ba05.png)

La selección de 2015 en el segundo visual cambió el contexto de filtro para la medida de DAX. Modificó el primer visual para que sea igual a las ventas de 2015: 0,66 millones de dólares. También se desglosó Total Sales By Product ID (Ventas totales por identificador de producto), pero solo se muestran los resultados de 2015. Estos cálculos cambiaron rápidamente en la memoria y mostraron los resultados de forma muy interactiva para el usuario.

# Uso de la función Calculate

![image](https://user-images.githubusercontent.com/11634026/183403835-07ad05ae-b1f0-4387-a43d-bcd092368a0c.png)

La función CALCULATE es el método para crear una medida DAX que reemplazará ciertas partes del contexto que se usan para expresar el resultado correcto.

Por ejemplo, si desea crear una medida que calcule siempre las ventas totales de 2015, con independencia del año seleccionado en otros objetos visuales de Power BI, debe crear una medida similar a la del ejemplo siguiente:

> Total Sales for 2015 = CALCULATE(SUM('Sales OrderDetails'[Total Price]), YEAR('Sales OrderDetails'[orderdate]) = 2015)

En este ejemplo, CALCULATE está agregando la columna Total Price (Precio total), tal como hizo en la medida anterior. Sin embargo, en lugar de operar sobre todo el conjunto de datos mientras utiliza lo que el contexto del filtro le indique, está reemplazando el contexto del filtro para el año 2015. Independientemente del año seleccionado como filtro para otros informes, con esta medida siempre obtendrá el total de 2015. 

![image](https://user-images.githubusercontent.com/11634026/183848896-c9831e81-41cf-492d-ac12-488704cc750a.png)

![image](https://user-images.githubusercontent.com/11634026/183403872-f649dbab-1a4b-4712-bd1b-e34896b2eaa2.png)

# DAX Avanzado

## Uso de relaciones de forma eficaz

Otra función DAX que le permite invalidar el comportamiento predeterminado es USERELATIONSHIP.

![image](https://user-images.githubusercontent.com/11634026/183403960-b5823935-c6c0-4b5d-bf30-5198b8429ec8.png)

La captura de pantalla anterior muestra una relación establecida entre las columnas _**Date (Fecha)**_ y _**OrderDate (Fecha de pedido)**_, tal como se muestra en la línea resaltada que conecta las dos. La línea continua entre las dos tablas indica que se trata de la relación activa, lo que significa que, de forma predeterminada, cualquier división en la tabla de fechas en la que se muestren las medidas de los datos de ventas estará a lo largo de la columna OrderDate (Fecha de pedido). Existe una relación discontinua entre las columnas Date (Fecha) y ShipDate (Fecha de envío), lo que indica que se trata de una relación inactiva. Esta relación nunca se usará a menos que se declare explícitamente en una medida.

> Sales by Ship Date = CALCULATE(Sum(Sales[TotalPrice]), USERELATIONSHIP(Sales[ShipDate],'Calendar'[Date]))

## Creación de medidas de suma parcial
En situaciones en las que no desee el comportamiento de evaluación estándar de Power BI, puede usar las funciones CALCULATE o USERELATIONSHIP. Sin embargo, existen más circunstancias en las que no desea el comportamiento estándar. Una de esas situaciones es cuando se tiene un problema de suma parcial que resolver. Las medidas estándar son conceptos simples, donde pueden usar las funciones SUM, AVERAGE, MIN y MAX.

![image](https://user-images.githubusercontent.com/11634026/183404025-07b0c57e-78cb-4319-894a-a4a77b47aa1f.png)

En ocasiones, la suma de una medida no tiene sentido, por ejemplo, al realizar recuentos de inventario en un almacén. Por ejemplo, si el lunes tiene 100 bicicletas de montaña, y el martes tiene 125 bicicletas de montaña, no querrá sumar estos valores para indicar que ha tenido 225 bicicletas de montaña entre esos dos días. En este caso, si desea conocer los niveles de existencias de marzo, deberá indicar a Power BI que no agregue la medida, sino que tome el último valor del mes de marzo y lo asigne a cualquier objeto visual.

Puede usar la función CALCULATE para completar esta acción, junto con la función LastDate, tal como se muestra en el ejemplo siguiente:

> Last Inventory Count =
> CALCULATE (
>     SUM ( 'Warehouse'[Inventory Count] ),
>     LASTDATE ( 'Date'[Date] ))

Este enfoque hará que SUM deje de cruzar todas las fechas. En su lugar, solo utilizará la función SUM en la última fecha del período de tiempo, con lo que se crea eficazmente una medida de suma parcial.

# Trabajo con inteligencia de tiempo
Todos los analistas de datos tendrán que tratar con el tiempo. Las fechas son importantes, por lo que le recomendamos encarecidamente que cree o importe una tabla de fechas. Este enfoque ayuda a realizar cálculos de fecha y hora mucho más sencillos en DAX.

![image](https://user-images.githubusercontent.com/11634026/183404118-13eed326-e117-42cf-82c1-3ef546e37450.png)

Observe que los totales se incrementan para cada mes pero luego se restablecen cuando cambia el año.

> YTD Total Sales = TOTALYTD 
> ( 
>     SUM('Sales OrderDetails'[Total Price]) 
>     , Dates[Date]
> )

La medida YTD Total Sales (Total de ventas del año hasta la fecha) usa una función DAX integrada denominada TOTALYTD. Esta función toma un argumento para el tipo de cálculo. Puede usar la función SUM para obtener el precio total, como ha hecho en este módulo. El segundo argumento en el que desea trabajar es el campo Dates (Fechas). Puede usar la tabla Dates (Fechas) y agregar esta medida al objeto visual y obtendrá el resultado total en ejecución que está buscando. Puede usar todas las funciones con el año hasta la fecha, el mes hasta la fecha y el trimestre hasta la fecha.

Otro ejemplo de trabajo con el tiempo sería comparar las ventas actuales con las ventas de un período de tiempo anterior. Por ejemplo, si desea ver las ventas totales del mes junto a las ventas totales del mes anterior, debe especificar la definición de la medida DAX

> Total Sales Previous Month = CALCULATE
> (
>     sum('Sales OrderDetails'[Total Price])
>     , PREVIOUSMONTH(Dates[Date])
> )

Esta medida utiliza la función CALCULATE, que indica que se está invalidando el contexto para evaluar esta expresión como se desea. Va a sumar el precio total, como ha estado haciendo en este módulo. En el segundo argumento, se usa PREVIOUSMONTH para el reemplazo, lo que indica a Power BI que, independientemente del mes que sea el valor predeterminado, el sistema debe reemplazarlo para que sea el mes anterior.

![image](https://user-images.githubusercontent.com/11634026/183851366-b334031b-822a-4bf8-a71b-e16634fc9144.png)

![image](https://user-images.githubusercontent.com/11634026/183404146-549579f0-ae8c-456c-a119-8d620d08901e.png)

# References

• DA-100 Introduction to creating measures using DAX in Power BI

https://docs.microsoft.com/en-us/learn/modules/create-measures-dax-power-bi/

# Lab: Introduction to DAX in Power BI Desktop

https://docs.microsoft.com/en-us/learn/modules/create-measures-dax-power-bi/6-lab

# Lab: Advanced DAX in Power BI Desktop

https://docs.microsoft.com/en-us/learn/modules/create-measures-dax-power-bi/8-lab













