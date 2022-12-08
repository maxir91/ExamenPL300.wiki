# Introduction to Data Modeling

![image](https://user-images.githubusercontent.com/11634026/183401761-21831edf-cb3c-4c9b-9aba-6210638c9678.png)

# Esquema Estrella

![image](https://user-images.githubusercontent.com/11634026/183401855-34842382-ca84-4dff-9686-e4bc702840f1.png)

En un esquema de estrella, cada tabla del conjunto de datos se define como una tabla de _**hechos o de dimensiones**_.
Las _**tablas de hechos**_ contienen valores de datos de eventos o de observación: pedidos de ventas, recuentos de productos, precios, fechas y horas de transacciones, y cantidades. Las tablas de hechos pueden contener varios valores repetidos. Por ejemplo, un producto puede aparecer varias veces en varias filas para diferentes clientes en fechas distintas.
Las _**tablas de dimensiones**_ contienen los detalles sobre los datos de las tablas de hechos: productos, ubicaciones, empleados y tipos de pedido. Estas tablas están conectadas a la tabla de hechos a través de columnas de clave. Las tablas de dimensiones se usan para filtrar y agrupar los datos de las tablas de hechos. Por el contrario, las tablas de dimensiones contienen valores únicos.

Las tablas de hechos suelen ser mucho mayores que las de dimensiones porque en ellas se producen numerosos eventos, como ventas individuales. Las tablas de dimensiones suelen ser más pequeñas porque está limitado al número de elementos que puede filtrar y agrupar.

![image](https://user-images.githubusercontent.com/11634026/183401890-d18380b1-03eb-4ad1-8f4a-c5c5af30fe37.png)

# Uso de tablas

## Configuración del modelo de datos y creación de relaciones entre tablas
Suponiendo que ya ha recuperado los datos y los ha limpiado en Power Query, puede ir a la pestaña Modelo, donde se encuentra el modelo de datos.
En la imagen siguiente se muestra cómo se puede ver la relación entre las tablas Order (Pedido) y Sales (Ventas) a través de la columna OrderDate (FechaDePedido).

![image](https://user-images.githubusercontent.com/11634026/185413959-a2440d09-79ed-4059-83e7-36eebe39d0bc.png)

Para administrar estas relaciones, vaya a Administrar relaciones en la cinta, donde aparecerá la siguiente ventana.

![image](https://user-images.githubusercontent.com/11634026/185413986-493c666f-969a-4acf-b8f0-7392a1c4f7a4.png)

En esta vista, puede crear, editar y eliminar relaciones entre las tablas y también detectar automáticamente las relaciones que ya existen. Al cargar los datos en Power BI, la característica Detección automática le ayudará a establecer relaciones entre columnas con nombres similares. Las relaciones pueden estar inactivas o activas. Solo puede existir una relación activa entre las tablas.

## Configuración de propiedades de tablas y columnas
En la vista Modelo de Power BI Desktop se proporcionan muchas opciones en las propiedades de columna que puede ver o actualizar. Un método sencillo para acceder a este menú y actualizar las tablas y los campos consiste en hacer clic con la tecla Ctrl o Mayús presionada en los elementos de esta página.

![image](https://user-images.githubusercontent.com/11634026/185414192-c192e400-3b3b-4888-b60b-7c11c8f27eba.png)

En la pestaña General, puede:

* Editar el nombre y la descripción de la columna.

> * _**Agregar sinónimos que se pueden usar para identificar la columna cuando se use la característica Preguntas y respuestas.**_

* Agregar una columna a una carpeta para organizar aún más la estructura de las tablas.

* Ocultar o mostrar la columna.

En la pestaña Formato, puede hacer lo siguiente:

* Cambiar el tipo de datos.

* Aplicar formato a la fecha.

En la pestaña Avanzado, puede hacer lo siguiente:

* Ordenar por una columna específica.

* Asignar una categoría específica a los datos.

* Resumir los datos.

* Determinar si la columna o la tabla contiene valores NULL.

> Además, Power BI tiene una nueva funcionalidad para actualizar estas propiedades en muchas tablas y campos si hace clic con la tecla Ctrl o Mayús presionada en los elementos.

# Creación de una tabla de fechas común
Durante la creación de informes en Power BI, un requisito empresarial común consiste en realizar cálculos en función de fechas y horas. Las organizaciones quieren conocer el comportamiento de su empresa a lo largo de meses, trimestres, años fiscales, etc.

![image](https://user-images.githubusercontent.com/11634026/183402040-0176335f-64c1-4b05-af14-894944c4d481.png)

Se puede crear una tabla de fechas común de estas formas:

* _**Datos de origen**_: Las tablas de datos de origen están consolidadas y listas para su uso inmediato. Si tiene una tabla de este tipo, agréguela al modelo de datos y no use otros métodos descritos en esta sección. Se recomienda usar una tabla de fechas de origen porque es probable que se comparta con otras herramientas que podría utilizar además de Power BI.

* _**DAX**_: Puede usar las funciones de expresión de análisis de datos (DAX) CALENDARAUTO() o CALENDAR() para crear la tabla de fechas común. CALENDAR() devuelve un intervalo de fechas contiguo en función de fechas de inicio y de finalización que se especifican como argumentos en la función. Como alternativa, la función CALENDARAUTO() devuelve un intervalo de fechas completo y contiguo que se determina de forma automática a partir del conjunto de datos. La fecha de inicio se elige como la más temprana del conjunto de datos y la fecha de finalización es la última, además de los datos que se han rellenado para el mes fiscal, que puede optar por incluir como argumento en la función CALENDARAUTO().

* _**Power Query**_: Para definir una tabla de fechas común, puede utilizar M, el lenguaje de desarrollo que se usa para generar consultas en Power Query.
En la vista Nueva consulta, escriba la siguiente fórmula de M para crear una tabla de calendario:

![image](https://user-images.githubusercontent.com/11634026/183766951-3dd74c9d-478c-4303-b6ec-6d5ce007d039.png)

## Marcado de la tabla de fechas como oficial
La primera tarea para marcar la tabla como la tabla de fechas oficial consiste en encontrarla en el panel Campos. Haga clic con el botón derecho en el nombre de la tabla y, después, seleccione Marcar como tabla de fechas.

![image](https://user-images.githubusercontent.com/11634026/183767083-ff4089fe-7cf2-4089-939c-810c97df4e41.png)

_**Al marcar la tabla como una tabla de fechas, Power BI realiza validaciones para asegurarse de que los datos no contienen valores NULL, son únicos y contienen valores de fecha continuos a lo largo de un período. **_
También puede elegir columnas específicas de la tabla para marcarlas como la fecha, lo que puede resultar útil si tiene muchas columnas dentro de la tabla. Haga clic con el botón derecho en la tabla, seleccione Marcar como tabla de fechas y después Configuración de la tabla de fechas.

![image](https://user-images.githubusercontent.com/11634026/183767132-1f24e978-457a-4162-913f-e3b1db4dd57d.png)

Al seleccionar Marcar como tabla de fechas se quitarán las jerarquías generadas de forma automática del campo Fecha de la tabla que haya marcado como tabla de fechas. Para otros campos de fecha, la jerarquía automática seguirá presente hasta que establezca una relación entre ese campo y la tabla de fechas, o bien hasta que desactive la característica Fecha y hora automáticas.

![image](https://user-images.githubusercontent.com/11634026/183402100-38ff6b29-6877-4efd-8676-e8761bb5fd96.png)

# Uso de relaciones y cardinalidad
A diferencia de otros sistemas de administración de bases de datos, Power BI tiene el concepto de direccionalidad para una relación. Esta direccionalidad desempeña un papel importante en el filtrado de datos entre varias tablas.

![image](https://user-images.githubusercontent.com/11634026/185418308-9f67e4cf-86e7-42f9-8d27-556d4683c3fa.png)

## Relaciones
A continuación se muestran diferentes tipos de relaciones que encontrará en Power BI.

> Relación de varios a uno (*:1) o de uno a varios (1: *)

* Describe una relación en la que se tienen muchas instancias de un valor en una columna que están relacionadas con una sola instancia correspondiente en otra columna.

* Describe la direccionalidad entre las tablas de hechos y las de dimensiones.

* Es el tipo de direccionalidad más común y la predeterminada de Power BI cuando se crean relaciones de forma automática.

Un ejemplo de una relación de uno a varios sería entre las tablas CountryName (NombreDePaís) y Territory (Territorio), donde puede tener muchos territorios asociados a un único país.

![image](https://user-images.githubusercontent.com/11634026/183769629-6b0edb60-b56c-4556-be71-56a46831694f.png)

> Relación uno a uno (1:1):

* Describe una relación en la que solo una instancia de un valor es común entre dos tablas.

* Requiere valores únicos en las dos tablas.

* No se recomienda porque esta relación almacena información redundante y sugiere que el modelo no está diseñado correctamente. _**Se recomienda combinar las tablas.**_

Un ejemplo de relación uno a uno sería si tuviera productos e identificadores de producto en dos tablas diferentes. La creación de una relación uno a uno es redundante y estas dos tablas se deben combinar.

![image](https://user-images.githubusercontent.com/11634026/183769689-cb2cbea7-0cf5-44d3-be3b-ecee5d99e12f.png)

> Relación de varios a varios ( * . * ):

* Describe una relación en la que muchos valores son comunes entre dos tablas.

* No requiere valores únicos en ninguna de las tablas de una relación.

* No se recomienda; la falta de valores únicos genera ambigüedad y es posible que los usuarios no sepan a qué hace referencia cada columna de valores.

Por ejemplo, en la imagen siguiente se muestra una relación de varios a varios entre las tablas Sales (Ventas) y Order (Pedido) por la columna OrderDate (FechaDePedido), porque varias ventas pueden tener varios pedidos asociados. Se genera ambigüedad porque las dos tablas pueden tener la misma fecha de pedido.

![image](https://user-images.githubusercontent.com/11634026/183769721-b19dbddc-ff71-4ddf-8a1b-cb94222176a4.png)

## Dirección de filtro cruzado
Los datos se pueden filtrar en uno o en los dos lados de una relación.

* Con una dirección de filtro cruzado única:

Solo se puede usar una tabla de una relación para filtrar los datos. Por ejemplo, la Tabla 1 se puede filtrar por la Tabla 2, pero la Tabla 2 no se puede filtrar por la Tabla 1.

> Sugerencia: Siga la dirección de la flecha de la relación entre las tablas para saber en qué dirección fluirá el filtro. Normalmente querrá que estas flechas apunten a la tabla de hechos.

En el caso de una relación de uno a varios o de varios a uno, la dirección del filtro cruzado será desde el lado "uno", lo que significa que el filtrado se producirá en la tabla que tiene muchos valores.

* Con ambas direcciones de filtro cruzado o el filtrado cruzado bidireccional:

Una tabla de una relación se puede usar para filtrar la otra. Por ejemplo, se puede filtrar una tabla de dimensiones a través de la tabla de hechos y las tablas de hechos se pueden filtrar a través de la tabla de dimensiones.

Es posible que el rendimiento sea menor al usar el filtrado cruzado bidireccional con relaciones de varios a varios.

> Una advertencia con respecto al filtrado cruzado bidireccional: las relaciones de filtrado cruzado bidireccionales no se deben habilitar a menos que se comprendan totalmente las consecuencias de hacerlo. Si se habilitan, se pueden provocar ambigüedades, sobremuestreos, resultados inesperados y una posible degradación del rendimiento.

## La cardinalidad y la dirección del filtro cruzado
En el caso de las _**relaciones uno a uno**_, la única opción disponible es el filtrado cruzado bidireccional. 
Los datos se pueden filtrar en cualquier lado de esta relación y generar un valor distinto e inequívoco. Por ejemplo, puede filtrar por un identificador de producto y obtener un único producto, y puede filtrar por un producto y obtener un identificador de producto único.

En el caso de las _**relaciones de varios a varios**_, puede elegir filtrar por una sola dirección única o las dos mediante el filtrado cruzado bidireccional. La ambigüedad asociada con el filtrado cruzado bidireccional se amplifica en una relación de varios a varios porque existen varias rutas entre diferentes tablas. Si crea una medida, un cálculo o un filtro, se pueden producir consecuencias no deseadas en las que se filtran los datos y, en función de la relación que elija el motor de Power BI al aplicar el filtro, el resultado final podría ser diferente. 
Esta situación también se produce con las relaciones bidireccionales y es un motivo para tener cuidado al usarlas.

# Resolución de desafíos de modelado
El modelado de datos consiste en establecer y mantener relaciones para que pueda visualizar eficazmente los datos en el formato que requiera la empresa. Al crear estas relaciones, un problema común que podría encontrarse es la existencia de relaciones circulares.

## Dependencias de relaciones
Para entender las relaciones circulares, primero debe comprender las dependencias.

Por ejemplo, imagine que tiene la siguiente columna calculada Totales en la tabla Ventas.

> Ventas["CostoTotal"] = Ventas["Cantidad"] * Ventas["Precio"]

CostoTotal depende de Cantidad y Precio, por lo que si se produce un cambio en la cantidad o el precio, también se producirá un cambio en CostoTotal. En este ejemplo se describe una dependencia de una columna en otras, pero también puede tener dependencias entre medidas, tablas y relaciones.

Tenga en cuenta las siguientes relaciones entre SalesPerson, Sales y Customer. Un cambio en Customer producirá un cambio en Sales, lo que provocará cambios en SalesPerson. Estos tipos de dependencias pueden existir dentro de las relaciones.

![image](https://user-images.githubusercontent.com/11634026/183402228-25873891-ec90-4b46-9ede-5ae7f8db5b16.png)

![image](https://user-images.githubusercontent.com/11634026/183402344-7122f7bb-9cb6-451c-aa56-ddc51b3dad6f.png)

# Uso de dimensiones
Al crear un esquema de estrella, tendrá tablas de dimensiones y de hechos. Las tablas de hechos contienen información sobre eventos como pedidos de ventas, fechas de envío, distribuidores y proveedores. Las tablas de dimensiones almacenan detalles sobre entidades comerciales, como productos o tiempo, y se conectan a las tablas de hechos a través de una relación.

Puede usar jerarquías como un origen para facilitar la obtención de detalles en las tablas de dimensiones. Estas jerarquías forman segmentos naturales en los datos. Por ejemplo, puede tener una jerarquía de fechas en la que se puedan segmentar en años, meses, semanas y días. Las jerarquías son útiles porque permiten explorar en profundidad detalles concretos de los datos en lugar de verlos solo de forma general.

## Jerarquías
Al crear objetos visuales, Power BI escribe de forma automática valores del tipo de fecha como una jerarquía (si la tabla no se ha marcado como tabla de fechas).

![image](https://user-images.githubusercontent.com/11634026/185416675-b3e13161-09bb-4857-8aa7-2750f4f6a3e8.png)

En la columna Date anterior, la fecha se muestra progresivamente con más detalles mediante el año, el trimestre, el mes y el día. También puede crear jerarquías de forma manual.

Por ejemplo, imagine que quiere crear un gráfico de barras apiladas de Ventas totales por categoría y subcategoría. Puede realizar esta tarea si crea una jerarquía en la tabla Product (Producto) para categorías y subcategorías. Para crear una jerarquía, vaya al panel Campos de Power BI y, después, haga clic con el botón derecho en la columna para la que quiera la jerarquía. Seleccione Nueva jerarquía, como se muestra en la imagen siguiente.

![image](https://user-images.githubusercontent.com/11634026/185416790-04f10574-22d6-4dc1-b9a0-51a6a7df0063.png)

Después, arrastre y coloque la columna de subcategoría en la jerarquía que ha creado. Esta columna se agregará como un subnivel en la jerarquía.

![image](https://user-images.githubusercontent.com/11634026/185416819-3b9b2239-7a15-4f6d-ab90-5d722d2a0f2f.png)

Ahora, puede crear el objeto visual si selecciona un gráfico de barras apiladas en el panel Visualizaciones. Agregue la jerarquía Nombre de categoría en el campo Eje y Total Sales en el campo Valores.

![image](https://user-images.githubusercontent.com/11634026/185416844-4740c42f-92d6-4248-bb40-b13e442cf622.png)

Puede explorar en profundidad el objeto visual para ver Categoría y Subcategoría, en función de lo que quiera ver. Las jerarquías permiten ver niveles de datos crecientes en una sola vista.

![image](https://user-images.githubusercontent.com/11634026/185416870-84014722-ba48-4239-b5ea-36f45f853fcc.png)

## Jerarquía de elementos primarios y secundarios

![image](https://user-images.githubusercontent.com/11634026/183768387-6d9b3799-e106-43e7-832a-e20f57f5b7b6.png)

La columna Manager determina la jerarquía y, por tanto, es el elemento primario, mientras que los empleados son los "elementos secundarios". En este ejemplo, quiere poder ver todos los niveles de esta jerarquía. Power BI no muestra de forma predeterminada todos los niveles de la jerarquía, por lo que su responsabilidad es asegurarse de que los ve todos, o bien de "aplanar" la jerarquía para que pueda verlos con más detalle.

### Aplanamiento de la jerarquía de elementos primarios y secundarios
El proceso de visualización de varios niveles secundarios en función de un elemento primario de nivel superior se conoce como aplanamiento de la jerarquía. En este proceso, se crean varias columnas en una tabla para mostrar la ruta jerárquica del elemento primario al secundario en el mismo registro. Usará PATH(), una función DAX simple que devuelve una versión de texto de la ruta de administración de cada empleado, y PATHITEM() para separar esta ruta en cada nivel jerárquico de administración.

Path = PATH(Employee[Employee ID], Employee[Manager ID])

La ruta completada entre el empleado y el director aparece en la nueva columna, como se muestra en la captura de pantalla siguiente.

![image](https://user-images.githubusercontent.com/11634026/183768559-0d238133-55ba-4611-a850-8495f2101c99.png)

 Para aplanar la jerarquía, puede separar cada nivel mediante la función PATHITEM.

Para ver los tres niveles de la jerarquía por separado, puede crear cuatro columnas de la misma manera que antes, si escribe las ecuaciones siguientes. Usará la función PATHITEM para recuperar el valor que se encuentra en el nivel correspondiente de la jerarquía.

Nivel 1 = PATHITEM(Employee[Path],1)

Nivel 2 = PATHITEM(Employee[Path],2)

Nivel 3 = PATHITEM(Employee[Path],3)

![image](https://user-images.githubusercontent.com/11634026/183768643-523513bd-c8f3-4250-b053-a8bed55d0bef.png)

Ahora, puede crear una jerarquía en el panel Campos, como ha hecho antes. Haga clic con el botón derecho en Nivel 1, porque es el primer nivel de la jerarquía y, después, seleccione Nueva jerarquía. Luego, arrastre y coloque Nivel 2 y Nivel 3 en esta jerarquía.

Ahora ha aplanado correctamente una jerarquía para poder ver los niveles individuales.

Anteriormente, se ha han descrito dimensiones que solo tienen una relación con una tabla de hechos. Pero hay situaciones en las que la tabla de dimensiones tendrá varias relaciones con una tabla de hechos.

# Dimensiones realizadoras de roles (Role-playing dimensions)

![image](https://user-images.githubusercontent.com/11634026/183402473-aa928c05-6278-4fbd-8028-cd3c1d2bfd88.png)

Las dimensiones realizadoras de roles tienen varias relaciones válidas con las tablas de hechos, lo que significa que se puede usar la misma dimensión para filtrar varias columnas o tablas de datos. Como resultado, puede filtrar los datos de otra manera en función de la información que necesite recuperar.

![image](https://user-images.githubusercontent.com/11634026/183402644-48efbbca-47ee-4c32-bcbc-049de98e9bb0.png)

# Definición de la granularidad de los datos
La granularidad de los datos es el detalle que se representa dentro de los datos, lo que significa que cuanto mayor sea la granularidad, mayor será el nivel de detalle.
Podría limitarse a la granularidad de los datos definida semanal, mensual o trimestralmente. Por lo general, cuanto menor sea la cantidad de registros con la que se trabaja, más rápido funcionarán los informes y los objetos visuales. Este enfoque se traduce en una frecuencia de actualización más rápida para todo el conjunto de datos, lo que podría permitirle actualizar con más frecuencia.
Pero ese enfoque tiene un inconveniente. Si los usuarios quieren profundizar en cada una de las transacciones, resumir la granularidad impedirá que lo hagan, lo que puede afectar de forma negativa a su experiencia. Es importante negociar el nivel de granularidad de los datos con los usuarios del informe, para que comprendan las implicaciones de estas opciones.

# References

• DA-100 Design a data model in Power BI

https://docs.microsoft.com/en-us/learn/modules/design-model-power-bi

# Lab: Data Modeling in Power BI Desktop

https://docs.microsoft.com/en-us/learn/modules/design-model-power-bi/8-lab

# Lab: Advanced Data Modeling in Power BI Desktop

https://docs.microsoft.com/en-us/learn/modules/design-model-power-bi/9-lab











