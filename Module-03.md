# Forma de los datos iniciales

El Editor de Power Query de Power BI Desktop permite dar forma (transformar) los datos importados. Se pueden realizar acciones como, por ejemplo, cambiar el nombre de columnas o tablas, convertir texto en números, quitar filas, configurar la primera fila como encabezado y mucho más.

## Introducción al Editor de Power Query  
Para empezar a dar forma a los datos, abra el Editor de Power Query seleccionando la opción Transformar datos en la pestaña Inicio de Power BI Desktop.

![image](https://user-images.githubusercontent.com/11634026/185402385-354dd333-f0b8-4d50-9b42-e2d1cd273e42.png)

En el Editor de Power Query, los datos de la consulta seleccionada se muestran en el centro de la pantalla y, en el lado izquierdo, el panel Consultas muestra las consultas disponibles (tablas).  

Al trabajar en el Editor de Power Query, se registran todos los pasos que se realizan para dar forma a los datos. Después, cada vez que la consulta se conecta al origen de datos, aplica automáticamente los pasos, por lo que los datos siempre tendrán la forma especificada. El Editor de Power Query solo realiza cambios en una vista determinada de los datos, de modo que pueda tener confianza en los cambios que se han realizado en el origen de datos original. Se puede ver una lista de los pasos en el lado derecho de la pantalla, en el panel Configuración de la consulta, junto con las propiedades de la consulta. 

# Identificación de encabezados y nombres de columna 
El primer paso para dar forma a los datos iniciales es identificar los encabezados y nombres de columna en los datos y, después, evaluar dónde se encuentran para asegurarse de que están en el lugar correcto.

![image](https://user-images.githubusercontent.com/11634026/183398813-4cee21d8-0d0c-4503-aa26-63b9c2e9323b.png)

## Promoción de encabezados
Cuando se crea una tabla en Power BI Desktop, el Editor de Power Query da por hecho que todos los datos pertenecen a las filas de la tabla. Sin embargo, un origen de datos podría tener una primera fila que contenga nombres de columna, que es lo que ha ocurrido en el ejemplo SalesTarget anterior. Para corregir esta imprecisión, se debe promover la primera fila de la tabla en los encabezados de columna.

![image](https://user-images.githubusercontent.com/11634026/185402850-431adaf3-1341-4b9a-814a-dcc02f8bb35c.png)

## Cambio de nombre de columnas 
El paso siguiente para dar forma a los datos es examinar los encabezados de columna. Es posible que descubra que una o más columnas tienen encabezados incorrectos, que un encabezado contiene un error ortográfico o que la convención de nomenclatura del encabezado no es coherente o descriptivo. 
Se puede cambiar el nombre de los encabezados de columna de dos maneras. Un enfoque consiste en hacer clic con el botón secundario en el encabezado, seleccionar Cambiar nombre, editar el nombre y luego presionar Entrar. De forma alternativa, puede hacer doble clic en el encabezado de columna y sobrescribir el nombre que quiere cambiar por el correcto. 

## Eliminación de filas superiores 
Al dar forma a los datos, es posible que tenga que quitar algunas de las filas superiores, por ejemplo, si están en blanco o si contienen datos que no se necesitan en los informes. 

![image](https://user-images.githubusercontent.com/11634026/185403135-fbae0d99-82f2-4ae9-8414-b1996bae42c4.png)

## Eliminación de columnas
Un paso clave en el proceso de dar forma a los datos consiste en quitar las columnas innecesarias. Es mucho mejor quitar las columnas lo antes posible. Una manera de quitar columnas sería limitar la columna al obtener los datos del origen de datos.

Examine cada columna y pregúntese si realmente necesita los datos que contiene. Si no tiene previsto usar esos datos en un informe, la columna no agrega ningún valor al modelo de datos. Por lo tanto, se debería quitar. Siempre tiene la opción de agregar la columna más adelante, si sus requisitos cambian con el tiempo. 

Se pueden quitar las columnas de dos maneras. El primer método consiste en seleccionar las columnas que quiere quitar y, después, en la pestaña Inicio, seleccionar Quitar columnas. 

![image](https://user-images.githubusercontent.com/11634026/185403327-a9494104-2e83-4c02-85e8-a45bd3a31296.png)

También puede seleccionar las columnas que quiere mantener y, después, en la pestaña Inicio , seleccionar Quitar columnas > Quitar otras columnas.

![image](https://user-images.githubusercontent.com/11634026/185403364-cbc0905c-8fd7-44a5-9727-a1a2fd64a72e.png)

# Anulación de dinamización de columnas (Unpivot columns)
La anulación de dinamización es una característica útil de Power BI. Se puede usar esta característica con datos de cualquier origen de datos, pero lo más frecuente es usarlo al importar datos desde Excel. En el ejemplo siguiente se muestra un documento de Excel de ejemplo con datos de ventas.

![image](https://user-images.githubusercontent.com/11634026/185404080-24dd9b09-def1-4e50-b623-a697da7b61b0.png)

Aunque los datos inicialmente pueden tener sentido, sería difícil crear un total de todas las ventas combinadas de 2018 y 2019. El objetivo sería usar estos datos en Power BI con tres columnas: **Month, Year y SalesAmount**.

Al importar los datos en Power Query, tendrán un aspecto similar al de la imagen siguiente.

![image](https://user-images.githubusercontent.com/11634026/185404240-5250dff0-3a41-4ad7-9469-d55e60347f2c.png)

Después, cambie el nombre de la primera columna a Month. No se ha etiquetado correctamente el nombre de esta columna porque el encabezado de Excel etiquetaba las columnas 2018 y 2019. _**Resalte las columnas 2018 y 2019, seleccione la pestaña Transformar en Power Query y, después, Anular dinamización.**_

![image](https://user-images.githubusercontent.com/11634026/185404333-754a56c7-c30b-4035-832a-24979fd08f53.png)

_**Puede cambiar el nombre de la columna Attribute a Year y la columna Value a SalesAmount.**_

La anulación de dinamización simplifica el proceso de creación de medidas DAX en los datos posteriormente. Al completar este proceso, ahora ha creado una forma más sencilla de segmentar los datos con las columnas Year y Month.

# Columnas dinámicas (Pivot columns)
Si los datos a los que se van a dar forma son planos (es decir, tienen mucho detalle pero no se organizan ni agrupan de ninguna manera), la falta de estructura puede complicar la capacidad de identificar patrones en estos datos.

Puede usar la característica Columna dinámica para convertir los datos planos en una tabla que contenga un valor agregado para cada valor único de una columna. Por ejemplo, tal vez se quiera usar esta característica para resumir los datos mediante funciones matemáticas diferentes, como  Recuento, Mínimo, Máximo, Mediana, Media o Suma. 

En el siguiente ejemplo

![image](https://user-images.githubusercontent.com/11634026/185404812-5ee7c2c4-8635-4cb3-bc00-39e3b0bb2fd5.png)

Se pueden dinamizar las columnas para obtener la cantidad de subcategorías de producto en cada categoría de producto.

En la pestaña Transformar, seleccione Transformar > Columnas dinámicas.

![image](https://user-images.githubusercontent.com/11634026/185404897-ab55f766-a88a-4fbb-aa97-1bbf82cf60e8.png)

En la ventana Columna dinámica que se muestra, seleccione una columna de la lista  Columna de valores, como Nombre de subcategoría. Expanda las opciones avanzadas y seleccione una opción de la lista  Función de valor agregado como, por ejemplo, Recuento (todos) y, después, seleccione Aceptar. 

![image](https://user-images.githubusercontent.com/11634026/185404944-55c1887f-f9d4-4e6d-827a-2a353dd0ee64.png)

En la imagen siguiente se ilustra el modo en que la característica Columna dinámica cambia la manera en que se organizan los datos.

![image](https://user-images.githubusercontent.com/11634026/185404994-a27a3793-5dfb-4dbf-ab92-dc4631128fab.png)

El Editor de Power Query registra todos los pasos que se llevan a cabo para dar forma a los datos y la lista de pasos se muestra en el panel  Configuración de la consulta.

Ejemplo Pivot - Unpivot

![image](https://user-images.githubusercontent.com/11634026/183759749-59fe8477-0653-4841-a273-8ea5b8f0b2f0.png)

![image](https://user-images.githubusercontent.com/11634026/183398911-a5d070de-d154-4ba7-9ded-507656b9993f.png)

# Simplificación de la estructura de datos
Cuando se importan datos de varios orígenes en Power BI Desktop, los datos conservan sus nombres de tabla y de columna predefinidos. Puede que se quieran cambiar algunos de estos nombres para que estén en un formato coherente, con el que sea más fácil trabajar y más claro para el usuario. Se puede usar el Editor de Power Query en Power BI Desktop para realizar estos cambios de nombre y simplificar la estructura de datos. 

## Cambio de nombre de una consulta 
Es recomendable cambiar los nombres de consulta poco comunes o de escasa utilidad por nombres que sean más obvios o con los que el usuario esté familiarizado.

![image](https://user-images.githubusercontent.com/11634026/183760271-b0c9f9ae-6755-49ad-a8d1-8d731f869391.png)

## Reemplazo de valores
Puede usar la característica Reemplazar valores en el Editor de Power Query para reemplazar cualquier valor por otro en la columna seleccionada. 

![image](https://user-images.githubusercontent.com/11634026/183760310-bba6e658-d94c-491d-b6be-7022a4e8a85c.png)

## Reemplazo de valores NULL
En ocasiones, es posible que los orígenes de datos contengan valores NULL. Por ejemplo, una cantidad de gastos de transporte en un pedido de ventas podría tener un valor NULL si es sinónimo de cero. Si el valor sigue siendo NULL, las medias no se calcularán correctamente. Una solución sería cambiar los valores NULL a cero, lo que generará la media de gastos de transporte más precisa.

![image](https://user-images.githubusercontent.com/11634026/183760411-a1ddfd5b-41f5-41e5-a62d-fba39b297c7d.png)

## Eliminación de duplicados 
También se pueden quitar los duplicados de las columnas para conservar solo los nombres únicos en una columna seleccionada mediante la característica Quitar duplicados en Power Query. 

![image](https://user-images.githubusercontent.com/11634026/183760445-a02e3109-fabe-4e00-ac63-a9bfafcbfb41.png)

# Evaluación y cambio de tipos de datos de columna
Al importar una tabla desde cualquier origen de datos, Power BI Desktop inicia automáticamente el examen de las primeras 1000 filas (configuración predeterminada) e intenta detectar el tipo de datos en las columnas. Pueden producirse algunas situaciones en las que Power BI Desktop no detecte el tipo de datos correcto. Si se producen tipos de datos incorrectos, experimentará incidencias de rendimiento.

![image](https://user-images.githubusercontent.com/11634026/183400064-588fa151-ecfb-4e9e-ad4d-f522e3d1d747.png)

## Implicaciones de los tipos de datos incorrectos
La información siguiente proporciona conclusiones sobre los problemas que pueden surgir cuando Power BI no detecta el tipo de datos correcto.

Los tipos de datos incorrectos impedirán la creación de determinados cálculos, la derivación de jerarquías o la creación de relaciones adecuadas con otras tablas.

Por ejemplo, si se intenta calcular la cantidad de pedidos del año hasta la fecha se obtendrá el error siguiente, que indica que el tipo de datos de la columna OrderDate no es de fecha, lo cual es necesario en los cálculos basados en el tiempo.

> Quantity of Orders YTD = TOTALYTD(SUM('Sales'[OrderQty]), 'Sales'[OrderDate])

![image](https://user-images.githubusercontent.com/11634026/185406699-ffc9a9bc-5d33-48ec-87fe-b9712606932c.png)

Otra incidencia con el hecho de tener un tipo de datos incorrecto aplicado en un campo de fecha es la incapacidad de crear una jerarquía de fechas, que permite analizar los datos de manera anual, mensual o semanal.

![image](https://user-images.githubusercontent.com/11634026/185406762-32a3eca8-b6cd-4907-8f3e-684bae413426.png)

## Cambio del tipo de datos de columna
El tipo de datos de una columna se puede cambiar en dos lugares: en el Editor de Power Query y en la vista Informe de Power BI Desktop mediante las herramientas de columna. _**Es mejor cambiar el tipo de datos en el Editor de Power Query antes de cargar los datos.**_

### Cambio en el Editor de Power Query
En el Editor de Power Query, se puede cambiar el tipo de datos de columna de dos maneras. Una forma consiste en seleccionar la columna en la que ocurre la incidencia, luego Tipo de datos en la pestaña Transformar y, por último, el tipo de datos correcto en la lista.

![image](https://user-images.githubusercontent.com/11634026/183761240-29d8e975-d8da-4bf8-91e1-e202403574ea.png)

Otro método consiste en seleccionar el icono de tipo de datos situado junto al encabezado de columna y, después, el tipo de datos correcto en la lista.

![image](https://user-images.githubusercontent.com/11634026/185407206-8ef48feb-2cab-4c9e-ba3d-dd7c9cd370ea.png)

Como ocurre con cualquier otro cambio que realice en el Editor de Power Query, el cambio que realice en el tipo de datos de columna se guardará como un paso programado. Este paso se denomina _**Tipo cambiado**_ y se repetirá cada vez que se actualicen los datos.

# Combinación de varias tablas en una sola
La capacidad de combinar consultas es eficaz, ya que permite anexar o combinar diferentes tablas o consultas.
Se pueden combinar las tablas de dos maneras diferentes: _**combinación y anexo**_.

## Anexo de consultas (Append queries)
Al anexar consultas, se agregarán filas de datos a otra tabla o consulta. Por ejemplo, se podrían tener dos tablas, una con 300 filas y otra con 100, y al anexar las consultas, acabará con 400 filas. Al combinar consultas, se agregarán columnas de una tabla (o consulta) a otra. 

_**Para combinar dos tablas, se debe tener una columna que sea la clave entre las dos tablas.**_

Antes de empezar a combinar consultas, se pueden quitar de las tablas las columnas extrañas que no se necesiten para esta tarea. 

![image](https://user-images.githubusercontent.com/11634026/183761582-a95e3d54-eddf-4009-a4fc-d4a30cb0ea37.png)

Una vez que haya terminado el nuevo formato, se pueden combinar las consultas.

En la pestaña Inicio de la cinta de opciones del Editor de Power Query, seleccione la lista desplegable para Anexar consultas. Puede seleccionar Anexar las consultas como una consulta nueva, lo que significa que la salida del anexo dará como resultado una nueva consulta o tabla, o bien  Anexar consultas, que agregará las filas de una tabla existente a otra.

![image](https://user-images.githubusercontent.com/11634026/183761711-193655d3-1747-4fb9-aaad-084e761e5f0a.png)

Una vez agregadas las tablas que se quieren anexar, seleccione Aceptar. Se le enrutará a una consulta nueva que contiene todas las filas de las tres tablas.

![image](https://user-images.githubusercontent.com/11634026/183761739-97aa7f9a-11d4-4fb4-887d-52a400a90cff.png)

Ahora se ha creado correctamente una tabla maestra que contiene la información de los empleados, proveedores y clientes.

## Combinación de consultas (Merge queries)
Al combinar consultas, lo que se hace es combinar los datos de varias tablas en una basándose en una columna que es común entre las tablas. Este proceso es similar a la cláusula JOIN en SQL.

![image](https://user-images.githubusercontent.com/11634026/183761853-6ed6b254-4e78-409c-a01e-47122c5c4f84.png)

Vaya a  Inicio en la cinta de opciones del Editor de Power Query y seleccione el menú desplegable Combinar consultas, donde puede seleccionar Fusionar consultas para crear una nueva.

![image](https://user-images.githubusercontent.com/11634026/183761938-faf38feb-9b7e-418a-82a5-34b2627aa660.png)

También puede elegir cómo combinar las dos tablas, un proceso que también es similar a las instrucciones JOIN en SQL. Entre las opciones de combinación se incluyen las siguientes: 

* _**Externa izquierda**_: muestra todas las filas de la primera tabla y solo las filas coincidentes de la segunda.

* _**Externa completa**_: muestra todas las filas de ambas tablas.

* _**Interna**_: muestra las filas coincidentes entre las dos tablas.

![image](https://user-images.githubusercontent.com/11634026/183761999-2996560f-1f3c-4d9e-93bb-412069b9fb9b.png)

# Uso del Editor avanzado para modificar el código M
Cada vez que se da forma a los datos en Power Query, se crea un paso en el proceso de Power Query. Estos pasos se pueden reordenar, eliminar y modificar donde tenga sentido. Es probable que cada paso de limpieza que ha realizado se haya creado mediante la interfaz gráfica, pero Power Query usa el lenguaje M en segundo plano. Los pasos combinados están disponibles para su lectura mediante el Editor avanzado de Power Query. El lenguaje M siempre está disponible para su lectura y modificación de forma directa. 

![image](https://user-images.githubusercontent.com/11634026/183400153-c64ac2ce-2dc9-4fef-b81e-9cfdc1991da4.png)

![image](https://user-images.githubusercontent.com/11634026/183400185-4b3120e4-4e7c-4bae-8039-e7d5f6e7bb45.png)

# Generación de perfiles de datos en Power BI
La generación de perfiles de datos se trata de analizar los matices de los datos: la determinación de anomalías, el examen y el desarrollo de las estructuras de datos subyacentes, así como la consulta de estadísticas de datos, como recuentos de filas, distribuciones de valores, valores mínimos y máximos, promedios y mucho más.

## Examen de las estructuras de datos
Antes de empezar a examinar los datos en el Editor de Power Query, en primer lugar debe obtener información sobre las estructuras de datos subyacentes en las que se organizan los datos. Se puede ver el modelo de datos actual en la pestaña Modelo de Power BI Desktop.

![image](https://user-images.githubusercontent.com/11634026/185409951-a8abe050-11db-4938-a3ed-6db94e4ed693.png)

En la pestaña Modelo se pueden editar propiedades de tabla y columna específicas seleccionando una tabla o columnas, y puede transformar los datos mediante el botón  Transformar datos, que le lleva al Editor de Power Query. Asimismo, puede administrar, crear, editar y eliminar relaciones entre diferentes tablas mediante la opción Administrar relaciones, que se encuentra en la cinta de opciones. 

# Búsqueda de anomalías y estadísticas de datos
Una vez que se ha creado una conexión a un origen de datos y ha seleccionado Transformar datos, se abre el Editor de Power Query, donde se puede determinar si existen anomalías en los datos. Las anomalías de datos son valores atípicos que hay en los datos. Determinar las anomalías puede ayudar a identificar qué aspecto tiene la distribución normal de los datos y si existen puntos de datos específicos que se deben investigar más. El Editor de Power Query determina las anomalías de datos mediante la característica _**Distribución de columnas**_.

Seleccione Ver en la cinta de opciones y, en Vista previa de datos, puede elegir entre algunas opciones. Para comprender las anomalías y las estadísticas de los datos, seleccione las opciones _**Distribución de columnas, Calidad de columna y Perfil de columna**_. 

_**Calidad de columna**_ y  _**Distribución de columnas**_ se muestran en los gráficos encima de las columnas de datos. _**Calidad de columna**_ muestra los porcentajes de datos válidos, erróneos y vacíos. En una situación ideal, se quiere que el 100 por cien de los datos sean válidos. 

![image](https://user-images.githubusercontent.com/11634026/185410774-44facce6-aa2f-4525-ab16-bd1b0f119162.png)

> De forma predeterminada, Power Query examina las primeras 1000 filas del conjunto de datos. Para cambiar esto, seleccione el estado de generación de perfiles en la barra de estado y seleccione Generación de perfiles de columnas en función del conjunto de datos completo.

_**Distribución de columnas**_ muestra la distribución de los datos en la columna y los recuentos de valores distintos y únicos. Ambos pueden indicarle los detalles sobre los recuentos de datos. Los valores distintos son todos los diferentes valores de una columna, incluidos los duplicados y los valores NULL, mientras que los valores únicos no incluyen los duplicados ni los valores NULL. Por lo tanto, distinct en esta tabla indica el número total de valores que hay presentes, mientras que  unique indica cuántos de esos valores aparecen solo una vez.

_**Perfil de columna**_ proporciona una visión más detallada de las estadísticas de las columnas para las primeras 1000 filas de datos. Esta columna proporciona varios valores distintos, incluido el recuento de filas, que es importante al comprobar si la importación de los datos se ha realizado correctamente. Por ejemplo, si la base de datos original tenía 100 filas, podría usar este recuento de filas para comprobar que las 100 filas se importaron correctamente. Además, en este recuento de filas se mostrará el número de filas que Power BI ha considerado como valores atípicos, filas y cadenas vacías, y los valores mínimo y máximo, que indicarán, respectivamente, el valor más pequeño y el más grande de una columna. Esta distinción es especialmente importante en el caso de los datos numéricos, ya que le notificará inmediatamente si tiene un valor máximo más allá de lo que su empresa identifique como "máximo". Este valor llama su atención de estos valores, lo que significa que puede centrar sus esfuerzos al profundizar más en los datos. En el caso de que los datos estuvieran en la columna de texto, tal como se ha mostrado en la imagen anterior, el valor mínimo es el primer valor y el valor máximo es el último valor en orden alfabético.

Además, el gráfico  _**Distribución de valores**_ indica los recuentos de cada uno de los valores diferentes de esa columna específica. Al examinar el gráfico de la imagen anterior, observe que la distribución de valores indica que el nombre "Anthony Grosse" es el que más veces aparece en la columna SalesPerson  y "Lily Code" el que menos. Esta información es especialmente importante porque identifica los valores atípicos. Si un valor aparece mucho más que otros valores en una columna, la característica Distribución de valores permite identificar un lugar en el que empezar a investigar el motivo de que esto ocurra.

> En una columna numérica, Estadísticas de columna incluirá también el número de ceros y valores NULL, junto con el valor medio de la columna, la desviación estándar de los valores de la columna y el número de valores pares e impares que hay en esta columna. Estas estadísticas proporcionan una idea de la distribución de los datos en la columna y son importantes porque resumen los datos de la columna y sirven como punto inicial para determinar cuáles son los valores atípicos.

![image](https://user-images.githubusercontent.com/11634026/183400401-5b115c83-80db-4e43-92b6-9ed8eaa10fd7.png)

# References

• DA-100 Clean, transform, and load data in Power BI

https://docs.microsoft.com/en-us/learn/modules/clean-data-power-bi/

# Lab: Transforming and Loading Data

https://docs.microsoft.com/en-us/learn/modules/clean-data-power-bi/8-lab