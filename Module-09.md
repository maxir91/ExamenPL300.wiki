# Introducción a los informes paginados

Los informes paginados permiten a los desarrolladores de informes crear artefactos de Power BI con requisitos de representación estrechamente controlados. Los informes paginados son ideales para crear facturas de ventas, recibos, pedidos de compra y datos tabulares.

![image](https://user-images.githubusercontent.com/11634026/183415876-6b978b54-0727-40d0-ab51-d545ad53caea.png)

Los informes paginados proporcionan una vista de píxel perfecto de los datos. El término píxeles perfectos significa que se tiene control total sobre cómo se representa el informe. Si se quiere un pie de página en cada recibo de venta que se cree, la solución adecuada es un informe paginado.
Los informes paginados de Power BI son descendientes de SQL Server Reporting Services (SSRS), que se presentó por primera vez en 2004. Los informes paginados de Power BI y SSRS tienen mucho en común.

Además, puede usar los informes paginados si prevé imprimir el informe en papel o si quiere un recibo electrónico, un pedido de compra o una factura. Los informes paginados también representan muy bien los datos en formato de tabla. Puede tener criterios de ordenación personalizados, encabezados interactivos y direcciones URL en los resultados, lo que permite una integración sencilla con aplicaciones personalizadas.

Los informes paginados de Power BI también pueden mostrar todos los datos en un único elemento de informe, como una tabla. Si tiene 25 000 registros y quiere que los informes se impriman en 100 páginas, puede hacerlo. Si quiere que cada tercer registro se imprima con un fondo rosa claro, también puede hacerlo.

> _**Los informes paginados de Power BI no se crean en Power BI Desktop, sino que se compilan mediante el Generador de informes de Power BI.**_ 
> _**Los informes paginados de Power BI son una característica de Power BI Premium.**_

![image](https://user-images.githubusercontent.com/11634026/183415942-ad756659-cdc3-4b1b-a602-3d3f11ead11c.png)

# Crear Reportes Paginados

## Obtención de datos

![image](https://user-images.githubusercontent.com/11634026/183416041-a39659ce-0c05-4ca0-a9cb-9e84f6402702.png)

El primer paso en la creación de un informe consiste en obtener datos de un origen de datos. Aunque es posible que este proceso parezca similar a la obtención de datos en Power BI, es diferente. Los informes paginados de Power BI no utilizan Power Query al conectarse a los orígenes de datos.
_**La obtención de datos en un informe paginado de Power BI no implica pasos de limpieza de datos**_. De hecho, los datos no se almacenan en un conjunto de datos de informe paginado de Power BI. Cuando se actualizan los datos en el informe, se recuperan del origen de datos en un formato sin modificar, según la consulta que se ha usado para recuperarlos.
Se pueden recopilar datos de varios orígenes de datos, como Microsoft Excel, Oracle, SQL Server y muchos más. Sin embargo, una vez recopilados, _**los distintos orígenes de datos no se pueden combinar en un único modelo de datos**_. Cada origen debe usarse para un propósito diferente. 
_**Los informes paginados de Power BI pueden utilizar un conjunto de datos del servicio Power BI.**_ Estos conjuntos de datos han usado Power Query para limpiar y modificar los datos. La diferencia está en que este trabajo se ha realizado en Power BI Desktop o SQL Server Data Tools antes de usar el Generador de informes de Power BI, que no dispone de esa herramienta en la interfaz de usuario.

### Creación y configuración de un origen de datos
Para recuperar datos, abra el Generador de informes de Power BI. En la pantalla Introducción, seleccione Nuevo informe.
Haga clic con el botón derecho en la carpeta Orígenes de datos y seleccione Agregar origen de datos.

![image](https://user-images.githubusercontent.com/11634026/184119269-1bdd53e1-7fc6-4f25-9913-9172eda6b643.png)

En la pestaña General, asigne un nombre al origen de datos.

Después de asignarle un nombre, seleccione la cadena de conexión correcta seleccionando el botón Compilar.

![image](https://user-images.githubusercontent.com/11634026/184119308-2fcbefdb-5f47-41f0-bc87-a288baadaa4b.png)

Una vez que haya seleccionado Compilar, aparecerá la pantalla Propiedades de conexión. Las propiedades de esta pantalla serán únicas para cada origen de datos. En la ilustración siguiente se muestra un ejemplo de lo que puede ver en la pantalla. En la ilustración se muestran las propiedades de una conexión SQL Server que el autor del informe escribirá:

1) Nombre del servidor

2) Nombre de la base de datos

3) Botón para probar la conexión

4) Seleccione Aceptar para continuar.

![image](https://user-images.githubusercontent.com/11634026/184119383-58db5dba-42c1-456e-aefe-e799fe7190c1.png)

### Creación y configuración de un conjunto de datos
Un origen de datos es la información de conexión a un recurso determinado, como SQL Server. Un conjunto de datos es la información guardada de la consulta en el origen de datos, no los datos. Los datos siempre residen en su ubicación original.
Haga clic con el botón derecho en Conjuntos de datos, en la ventana Vista de informe, y seleccione Agregar conjunto de datos. Asegúrese de que está seleccionado el origen de datos correcto. Esta acción ejecutará la consulta en el origen de datos correcto.

En la ventana que se muestra, se puede hacer lo siguiente:

1) Asignar un nombre a la consulta.

2) Elegir si se quiere utilizar un comando de texto o un procedimiento almacenado.

3) Escribir una consulta en el cuadro de texto.

![image](https://user-images.githubusercontent.com/11634026/184119510-d8c89e79-72f9-4d3a-99cf-546dd45917c7.png)

## Creación de un informe paginado
Para crear un informe, se debe agregar un objeto visual a la superficie de diseño, de manera similar a lo que se haría en Power BI Desktop. Seleccione la pestaña Insertar de la cinta de opciones situada en la parte superior a fin de ver las opciones para agregar un objeto visual.

![image](https://user-images.githubusercontent.com/11634026/184119674-1cc6c496-28ef-4a1f-948f-6dd8ce0fc0c6.png)

![image](https://user-images.githubusercontent.com/11634026/183416071-590d1d80-138d-4e6c-bcc7-98daf18936c7.png)

## Incorporación de parámetros
Otro aspecto de la creación de un informe es agregar un parámetro. Los parámetros se pueden usar por distintos motivos, por ejemplo, cuando se quiere que el usuario escriba información que se muestre en un objeto visual del informe. El motivo más habitual para agregar un parámetro es que los datos que se recuperan del origen de datos se vean afectados.

Para agregar un parámetro, haga clic con el botón derecho en Parámetros y seleccione Agregar parámetro.

![image](https://user-images.githubusercontent.com/11634026/184119940-8ef1efbf-0321-4870-9f89-837b8d4a0ef9.png)

En la pestaña General, asigne un nombre al parámetro, seleccione el tipo de datos y, después, elija el aviso que verá el usuario.

![image](https://user-images.githubusercontent.com/11634026/184119967-53833718-ae49-4c61-a4a5-031ada5e3efe.png)

Después de crear un parámetro, se puede usar para interactuar con el informe. Si vuelve al conjunto de datos, puede conectar ese parámetro con la consulta.

![image](https://user-images.githubusercontent.com/11634026/184119991-b3d09eec-eb43-431b-b634-d4b87204b098.png)

La referencia de parámetro comienza con el símbolo de arroba (@). Agregue el nombre del parámetro al texto de la consulta. Ahora, cuando se actualice el informe, los datos se extraerán del origen de datos según la cláusula WHERE y el valor del parámetro.

## Trabajo con gráficos en el informe

![image](https://user-images.githubusercontent.com/11634026/183416092-df7f66e8-88e3-42b6-b788-9e9ca68377eb.png)

# Publicación del informe
Para publicar el informe, seleccione Archivo > Guardar como y Servicio Power BI. El informe aparecerá ahora en el servicio Power BI.

![image](https://user-images.githubusercontent.com/11634026/183416132-b4e47a63-a791-4052-9737-98541522e6fb.png)

## Procedimientos recomendados
La creación de un informe está pensada para informar e impulsar la acción por parte del usuario del informe. No basta con crear un informe con información de ventas; el autor del informe siempre debe plantearse varias preguntas:

* ¿Cuál es el propósito de este informe?

* ¿Quién usa el informe?

* ¿Cómo puedo ayudar a los usuarios a realizar un mejor trabajo?

* ¿Cuál es la información más importante y cómo se puede resaltar?

* ¿Es legible este informe?

* ¿Los usuarios pueden cambiar los elementos que necesitan si cambian sus preguntas?

* ¿Tengo objetos visuales que distraigan del mensaje principal del informe?

* ¿Este informe se centra en un solo tema o solo en unos pocos?

* ¿Se proporciona toda la información que el usuario espera ver en el informe?

Crear buenos _**encabezados y pies de página**_ es una excelente manera de ayudar al usuario a interpretar el informe. Se puede proporcionar una guía al usuario documentando el motivo por el que se ha creado este informe. Agregar una _**fecha y hora de implementación del informe**_ es una práctica excelente. En ocasiones, los informes se ejecutan y, luego, se guardan. Las personas que examinen un informe no sabrán que están examinando una versión anterior, a menos que el dato se resalte en un pie de página.

Los autores de informes deben plantearse las siguientes preguntas para probar el formato de entrega adecuado y asegurarse de que el informe se representa correctamente en ese formato:

* ¿El usuario quiere que se le envíe el informe en un mensaje de correo electrónico?

* ¿El usuario quiere el informe en un formato imprimible?

* ¿El usuario lee el informe en un explorador web?

Preste atención al alto y ancho de la página del informe. Compruebe que el informe no se está ejecutando fuera de la página cuando se representa para el usuario.

![image](https://user-images.githubusercontent.com/11634026/183416159-972286bd-ccc5-480a-9c7b-84dd426ef4cc.png)

# References

• DA-100 Create Paginated Reports

https://docs.microsoft.com/en-us/learn/modules/create-paginated-reports-power-bi/

# Lab: Creating a Paginated Report

https://docs.microsoft.com/en-us/learn/modules/create-paginated-reports-power-bi/6-lab