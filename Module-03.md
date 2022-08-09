# Shaping Data

![image](https://user-images.githubusercontent.com/11634026/183398760-5f753584-c90e-4d04-9b21-18245cff206b.png)

![image](https://user-images.githubusercontent.com/11634026/183398813-4cee21d8-0d0c-4503-aa26-63b9c2e9323b.png)

![image](https://user-images.githubusercontent.com/11634026/183398841-5ae68493-73c3-4d59-bfa5-cb9d1e591067.png)

![image](https://user-images.githubusercontent.com/11634026/183398884-0deb2ff7-eda5-4df3-b469-71b8e60dc25a.png)

Ejemplo

![image](https://user-images.githubusercontent.com/11634026/183759749-59fe8477-0653-4841-a273-8ea5b8f0b2f0.png)

![image](https://user-images.githubusercontent.com/11634026/183398911-a5d070de-d154-4ba7-9ded-507656b9993f.png)

# Simplificación de la estructura de datos
Cuando se importan datos de varios orígenes en Power BI Desktop, los datos conservan sus nombres de tabla y de columna predefinidos. Puede que se quieran cambiar algunos de estos nombres para que estén en un formato coherente, con el que sea más fácil trabajar y más claro para el usuario. Se puede usar el Editor de Power Query en Power BI Desktop para realizar estos cambios de nombre y simplificar la estructura de datos. 

## Cambio de nombre de una consulta 

![image](https://user-images.githubusercontent.com/11634026/183760271-b0c9f9ae-6755-49ad-a8d1-8d731f869391.png)

## Reemplazo de valores

![image](https://user-images.githubusercontent.com/11634026/183760310-bba6e658-d94c-491d-b6be-7022a4e8a85c.png)

## Reemplazo de valores NULL
En ocasiones, es posible que los orígenes de datos contengan valores NULL. Por ejemplo, una cantidad de gastos de transporte en un pedido de ventas podría tener un valor NULL si es sinónimo de cero. Si el valor sigue siendo NULL, las medias no se calcularán correctamente. Una solución sería cambiar los valores NULL a cero, lo que generará la media de gastos de transporte más precisa.

![image](https://user-images.githubusercontent.com/11634026/183760411-a1ddfd5b-41f5-41e5-a62d-fba39b297c7d.png)

## Eliminación de duplicados 

![image](https://user-images.githubusercontent.com/11634026/183760445-a02e3109-fabe-4e00-ac63-a9bfafcbfb41.png)

# Enhance the Data Structure

![image](https://user-images.githubusercontent.com/11634026/183400064-588fa151-ecfb-4e9e-ad4d-f522e3d1d747.png)

# Implicaciones de los tipos de datos incorrectos
Los tipos de datos incorrectos impedirán la creación de determinados cálculos, la derivación de jerarquías o la creación de relaciones adecuadas con otras tablas.
Otra incidencia con el hecho de tener un tipo de datos incorrecto aplicado en un campo de fecha es la incapacidad de crear una jerarquía de fechas, que permite analizar los datos de manera anual, mensual o semanal.

## Cambio del tipo de datos de columna
El tipo de datos de una columna se puede cambiar en dos lugares: en el Editor de Power Query y en la vista Informe de Power BI Desktop mediante las herramientas de columna. Es mejor cambiar el tipo de datos en el Editor de Power Query antes de cargar los datos.

Cambio en el Editor de Power Query

![image](https://user-images.githubusercontent.com/11634026/183761240-29d8e975-d8da-4bf8-91e1-e202403574ea.png)

![image](https://user-images.githubusercontent.com/11634026/183400102-06c46f03-a0a9-43b2-a0c4-dcc747ff24e7.png)

# Anexo de consultas
Al anexar consultas, se agregarán filas de datos a otra tabla o consulta. Por ejemplo, se podrían tener dos tablas, una con 300 filas y otra con 100, y al anexar las consultas, acabará con 400 filas. Al combinar consultas, se agregarán columnas de una tabla (o consulta) a otra. Para combinar dos tablas, se debe tener una columna que sea la clave entre las dos tablas.
Antes de empezar a combinar consultas, se pueden quitar de las tablas las columnas extrañas que no se necesiten para esta tarea. 

![image](https://user-images.githubusercontent.com/11634026/183761582-a95e3d54-eddf-4009-a4fc-d4a30cb0ea37.png)

Una vez que haya terminado el nuevo formato, se pueden combinar las consultas.

![image](https://user-images.githubusercontent.com/11634026/183761711-193655d3-1747-4fb9-aaad-084e761e5f0a.png)

![image](https://user-images.githubusercontent.com/11634026/183761739-97aa7f9a-11d4-4fb4-887d-52a400a90cff.png)

Ahora se ha creado correctamente una tabla maestra que contiene la información de los empleados, proveedores y clientes.

# Combinación de consultas
Al combinar consultas, lo que se hace es combinar los datos de varias tablas en una basándose en una columna que es común entre las tablas. Este proceso es similar a la cláusula JOIN en SQL.

![image](https://user-images.githubusercontent.com/11634026/183761853-6ed6b254-4e78-409c-a01e-47122c5c4f84.png)

Vaya a  Inicio en la cinta de opciones del Editor de Power Query y seleccione el menú desplegable Combinar consultas, donde puede seleccionar Fusionar consultas para crear una nueva.

![image](https://user-images.githubusercontent.com/11634026/183761938-faf38feb-9b7e-418a-82a5-34b2627aa660.png)

También puede elegir cómo combinar las dos tablas, un proceso que también es similar a las instrucciones JOIN en SQL. Entre las opciones de combinación se incluyen las siguientes: 

* Externa izquierda: muestra todas las filas de la primera tabla y solo las filas coincidentes de la segunda.

* Externa completa: muestra todas las filas de ambas tablas.

* Interna: muestra las filas coincidentes entre las dos tablas.

![image](https://user-images.githubusercontent.com/11634026/183761999-2996560f-1f3c-4d9e-93bb-412069b9fb9b.png)

![image](https://user-images.githubusercontent.com/11634026/183400153-c64ac2ce-2dc9-4fef-b81e-9cfdc1991da4.png)

![image](https://user-images.githubusercontent.com/11634026/183400185-4b3120e4-4e7c-4bae-8039-e7d5f6e7bb45.png)

# Profiling the Data

![image](https://user-images.githubusercontent.com/11634026/183400381-56429d2f-2cbc-4f69-9abe-261dc6b55145.png)

![image](https://user-images.githubusercontent.com/11634026/183400401-5b115c83-80db-4e43-92b6-9ed8eaa10fd7.png)

# References

• DA-100 Clean, transform, and load data in Power BI

https://docs.microsoft.com/en-us/learn/modules/clean-data-power-bi/

# Lab: Transforming and Loading Data

https://docs.microsoft.com/en-us/learn/modules/clean-data-power-bi/8-lab