# Introduction to Data Modeling

![image](https://user-images.githubusercontent.com/11634026/183401761-21831edf-cb3c-4c9b-9aba-6210638c9678.png)

![image](https://user-images.githubusercontent.com/11634026/183401815-17e7705b-673c-46a2-8317-dcb0c5d374d3.png)

![image](https://user-images.githubusercontent.com/11634026/183401855-34842382-ca84-4dff-9686-e4bc702840f1.png)

En un esquema de estrella, cada tabla del conjunto de datos se define como una tabla de hechos o de dimensiones.
Las tablas de hechos contienen valores de datos de eventos o de observación: pedidos de ventas, recuentos de productos, precios, fechas y horas de transacciones, y cantidades. Las tablas de hechos pueden contener varios valores repetidos. Por ejemplo, un producto puede aparecer varias veces en varias filas para diferentes clientes en fechas distintas.
Las tablas de dimensiones contienen los detalles sobre los datos de las tablas de hechos: productos, ubicaciones, empleados y tipos de pedido. Estas tablas están conectadas a la tabla de hechos a través de columnas de clave. Las tablas de dimensiones se usan para filtrar y agrupar los datos de las tablas de hechos. Por el contrario, las tablas de dimensiones contienen valores únicos.

![image](https://user-images.githubusercontent.com/11634026/183401890-d18380b1-03eb-4ad1-8f4a-c5c5af30fe37.png)

# Working with Tables

![image](https://user-images.githubusercontent.com/11634026/183402001-b91c47ef-9f70-4bbf-8038-4d518f0e94ea.png)

![image](https://user-images.githubusercontent.com/11634026/183402040-0176335f-64c1-4b05-af14-894944c4d481.png)

# Creación de una tabla de fechas común
Se puede crear una tabla de fechas común de estas formas:

* Datos de origen: Las tablas de datos de origen están consolidadas y listas para su uso inmediato. Si tiene una tabla de este tipo, agréguela al modelo de datos y no use otros métodos descritos en esta sección. Se recomienda usar una tabla de fechas de origen porque es probable que se comparta con otras herramientas que podría utilizar además de Power BI.

* DAX: Puede usar las funciones de expresión de análisis de datos (DAX) CALENDARAUTO() o CALENDAR() para crear la tabla de fechas común. CALENDAR() devuelve un intervalo de fechas contiguo en función de fechas de inicio y de finalización que se especifican como argumentos en la función. Como alternativa, la función CALENDARAUTO() devuelve un intervalo de fechas completo y contiguo que se determina de forma automática a partir del conjunto de datos. La fecha de inicio se elige como la más temprana del conjunto de datos y la fecha de finalización es la última, además de los datos que se han rellenado para el mes fiscal, que puede optar por incluir como argumento en la función CALENDARAUTO().

* Power Query: Para definir una tabla de fechas común, puede utilizar M, el lenguaje de desarrollo que se usa para generar consultas en Power Query.
En la vista Nueva consulta, escriba la siguiente fórmula de M para crear una tabla de calendario:

![image](https://user-images.githubusercontent.com/11634026/183766951-3dd74c9d-478c-4303-b6ec-6d5ce007d039.png)

# Marcado de la tabla de fechas como oficial
La primera tarea para marcar la tabla como la tabla de fechas oficial consiste en encontrarla en el panel Campos. Haga clic con el botón derecho en el nombre de la tabla y, después, seleccione Marcar como tabla de fechas.

![image](https://user-images.githubusercontent.com/11634026/183767083-ff4089fe-7cf2-4089-939c-810c97df4e41.png)

Al marcar la tabla como una tabla de fechas, Power BI realiza validaciones para asegurarse de que los datos no contienen valores NULL, son únicos y contienen valores de fecha continuos a lo largo de un período. También puede elegir columnas específicas de la tabla para marcarlas como la fecha, lo que puede resultar útil si tiene muchas columnas dentro de la tabla. Haga clic con el botón derecho en la tabla, seleccione Marcar como tabla de fechas y después Configuración de la tabla de fechas.

![image](https://user-images.githubusercontent.com/11634026/183767132-1f24e978-457a-4162-913f-e3b1db4dd57d.png)

Al seleccionar Marcar como tabla de fechas se quitarán las jerarquías generadas de forma automática del campo Fecha de la tabla que haya marcado como tabla de fechas. Para otros campos de fecha, la jerarquía automática seguirá presente hasta que establezca una relación entre ese campo y la tabla de fechas, o bien hasta que desactive la característica Fecha y hora automáticas.

![image](https://user-images.githubusercontent.com/11634026/183402100-38ff6b29-6877-4efd-8676-e8761bb5fd96.png)

# Uso de relaciones y cardinalidad
A diferencia de otros sistemas de administración de bases de datos, Power BI tiene el concepto de direccionalidad para una relación. Esta direccionalidad desempeña un papel importante en el filtrado de datos entre varias tablas.

## Relaciones
A continuación se muestran diferentes tipos de relaciones que encontrará en Power BI.

* Relación de varios a uno (*:1) o de uno a varios (1: *)

> Describe una relación en la que se tienen muchas instancias de un valor en una columna que están relacionadas con una sola instancia correspondiente en otra columna.

> Describe la direccionalidad entre las tablas de hechos y las de dimensiones.

> Es el tipo de direccionalidad más común y la predeterminada de Power BI cuando se crean relaciones de forma automática.

![image](https://user-images.githubusercontent.com/11634026/183402175-d4b20fd0-26c1-44fe-a25e-6a423582b691.png)

![image](https://user-images.githubusercontent.com/11634026/183402228-25873891-ec90-4b46-9ede-5ae7f8db5b16.png)

![image](https://user-images.githubusercontent.com/11634026/183402277-39e6e5fb-b4fb-470e-92c3-4fb81f11e96d.png)

![image](https://user-images.githubusercontent.com/11634026/183402344-7122f7bb-9cb6-451c-aa56-ddc51b3dad6f.png)

# Dimensions and Hierarchies

![image](https://user-images.githubusercontent.com/11634026/183402437-e62aeb7c-3e69-4018-8b41-478f78e628df.png)

Estas jerarquías forman segmentos naturales en los datos. Por ejemplo, puede tener una jerarquía de fechas en la que se puedan segmentar en años, meses, semanas y días. Las jerarquías son útiles porque permiten explorar en profundidad detalles concretos de los datos en lugar de verlos solo de forma general.

Para crear una jerarquía, vaya al panel Campos de Power BI y, después, haga clic con el botón derecho en la columna para la que quiera la jerarquía. Seleccione Nueva jerarquía

![image](https://user-images.githubusercontent.com/11634026/183767810-b400ddbc-9cd8-4902-9541-55f5220bd097.png)

Después, arrastre y coloque la columna de subcategoría en la jerarquía que ha creado. Esta columna se agregará como un subnivel en la jerarquía.

![image](https://user-images.githubusercontent.com/11634026/183767847-3c1e19e7-08ee-4268-b1b3-a653bde2560c.png)

Puede explorar en profundidad el objeto visual para ver Categoría y Subcategoría, en función de lo que quiera ver. Las jerarquías permiten ver niveles de datos crecientes en una sola vista.

![image](https://user-images.githubusercontent.com/11634026/183767876-1b062099-9c3b-45a8-8c3d-a9576353db58.png)

# Jerarquía de elementos primarios y secundarios

![image](https://user-images.githubusercontent.com/11634026/183768387-6d9b3799-e106-43e7-832a-e20f57f5b7b6.png)

La columna Manager determina la jerarquía y, por tanto, es el elemento primario, mientras que los empleados son los "elementos secundarios". En este ejemplo, quiere poder ver todos los niveles de esta jerarquía. Power BI no muestra de forma predeterminada todos los niveles de la jerarquía, por lo que su responsabilidad es asegurarse de que los ve todos, o bien de "aplanar" la jerarquía para que pueda verlos con más detalle.

## Aplanamiento de la jerarquía de elementos primarios y secundarios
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

![image](https://user-images.githubusercontent.com/11634026/183402473-aa928c05-6278-4fbd-8028-cd3c1d2bfd88.png)

# Dimensiones realizadoras de roles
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











