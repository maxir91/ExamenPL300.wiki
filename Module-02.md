# Obtención de datos

![image](https://user-images.githubusercontent.com/11634026/183395557-4735b8d6-92da-4df2-9323-fd329beef0a7.png)

## Archivos
A menudo, las organizaciones exportan y almacenan datos en archivos. Uno de los posibles formatos de archivo es el archivo plano. Un archivo plano es aquel que solo tiene una tabla de datos y en el que cada fila de datos está en la misma estructura. El archivo no contiene jerarquías. Probablemente, estará familiarizado con los tipos más comunes de archivos planos: los archivos de valores separados por comas (.csv), los archivos de texto delimitado (.txt) y los archivos de ancho fijo. Otro tipo serían los archivos de salida de diversas aplicaciones, como los libros de Microsoft Excel (.xlsx).

![image](https://user-images.githubusercontent.com/11634026/183395612-732bfa53-1913-4482-ba34-7e9ab2a218a9.png)

Ubicación del archivo plano
El primer paso es determinar qué ubicación de archivo desea utilizar para exportar y almacenar los datos.

Puede haber archivos de Excel en las siguientes ubicaciones:

* _**Local**_: puede importar datos de un archivo local en Power BI. El archivo no se mueve a Power BI y no permanece vinculado. En su lugar, se crea un conjunto de datos en Power BI, donde se cargan los datos del archivo de Excel. Por lo tanto, los cambios que se realicen en el archivo de Excel original no se reflejarán en el conjunto de datos de Power BI. Puede usar la importación de datos locales para los datos que no cambien.

* _**OneDrive para la Empresa**_ : puede extraer datos de OneDrive para la Empresa en Power BI. Este método es eficaz para mantener sincronizados un archivo de Excel y el conjunto de datos, los informes y los paneles de Power BI. Power BI se conecta periódicamente al archivo en OneDrive. Si se encuentra algún cambio, el conjunto de datos, los informes y los paneles se actualizan automáticamente en Power BI.

* _**OneDrive - Personal**_ : puede usar datos de archivos en una cuenta personal de OneDrive y aprovechar muchas de las ventajas que disfrutaría con OneDrive para la Empresa. Aun así, deberá iniciar sesión con su cuenta personal de OneDrive y seleccionar la opción Mantener la sesión iniciada.

* _**SharePoint**_ : el proceso de guardar archivos de Power BI Desktop en sitios de grupo de SharePoint es similar al de guardar en OneDrive para la Empresa. La principal diferencia es cómo se conecta al archivo desde Power BI. Puede especificar una dirección URL o conectarse a la carpeta raíz.

![image](https://user-images.githubusercontent.com/11634026/185240891-c9bec73e-0e3f-49dd-be6d-5da9ce786fbf.png)

### Cambio del archivo de origen
Es posible que tenga que cambiar la ubicación de un archivo de origen para un origen de datos durante el desarrollo o en caso de que la ubicación de almacenamiento de un archivo cambie. Para mantener los informes actualizados, deberá actualizar las rutas de conexión de los archivos en Power BI.
Power Query proporciona varias formas de llevar a cabo esta tarea para que pueda realizar este tipo de cambio cuando sea necesario.

* Configuración del origen de datos  
* Configuración de consulta  
* Editor avanzado

> Si va a cambiar una ruta de acceso de archivo, asegúrese de volver a conectarse al mismo archivo con la misma estructura de archivos. Cualquier cambio estructural en un archivo, como eliminar columnas del archivo de origen o cambiarles el nombre, interrumpirá el modelo de informes.

![image](https://user-images.githubusercontent.com/11634026/183454135-18c6da01-0fb9-4e54-8b9b-8598822c8f87.png)

## Orígenes de datos relacionales

![image](https://user-images.githubusercontent.com/11634026/183395633-00df1039-d88d-4d34-a4ff-3825ca227cb6.png)

Una vez que haya agregado los nombres del servidor y de la base de datos, se le pedirá que inicie sesión con un nombre de usuario y una contraseña. Tendrá tres opciones de inicio de sesión:

1) _**Windows**_ : use la cuenta de Windows (credenciales de Azure Active Directory).

2) _**Base de datos**_ : use las credenciales de la base de datos.  Por ejemplo, SQL Server tiene su propio sistema de inicio de sesión y autenticación, que se usa a veces.  Si el administrador de la base de datos le ha proporcionado un inicio de sesión único para la base de datos, es posible que tenga que escribir esas credenciales en la pestaña Base de datos.

3) _**Cuenta de Microsoft**_ : use las credenciales de la cuenta de Microsoft. Esta opción suele usarse para los servicios de Azure.

### Importación de los datos mediante la escritura de una consulta SQL  
Otra manera de importar datos consiste en escribir una consulta SQL para especificar solo las tablas y las columnas que se necesitan.
Para escribir una consulta SQL, en la ventana  Base de datos SQL Server , escriba los nombres del servidor y de la base de datos y, luego, seleccione la flecha situada junto a  Opciones avanzadas para expandir esta sección y ver las opciones. En el cuadro  Instrucción SQL , escriba la instrucción de consulta y seleccione Aceptar.

![image](https://user-images.githubusercontent.com/11634026/185241852-8de5b6bb-87e0-4d44-bc75-c546f02ec7a2.png)

### Modificación de la configuración del origen de datos  
Después de crear una conexión a un origen de datos y de cargar los datos en Power BI Desktop, puede regresar en cualquier momento y cambiar la configuración de conexión. Esta acción suele ser necesaria cuando lo requiere una directiva de seguridad de la organización, por ejemplo, si es necesario actualizar la contraseña cada 90 días. Puede cambiar el origen de datos, editar los permisos o borrarlos.

![image](https://user-images.githubusercontent.com/11634026/183454716-5c821e08-11ae-4795-b856-fa503d781d12.png)

También puede cambiar la configuración del origen de datos desde Power Query. Seleccione la tabla y elija la opción  Configuración de origen de datos  en la cinta de opciones Inicio . También puede ir al panel  Configuración de la consulta  en el lado derecho de la pantalla y seleccionar el icono de configuración situado junto a Origen (o hacer doble clic en Origen). 

![image](https://user-images.githubusercontent.com/11634026/185241998-e2a55f0f-0f79-45e4-9440-3565c24732da.png)

## Base de datos NoSQL
Algunas organizaciones no usan bases de datos relacionales, sino una base de datos  NoSQL . Una base de datos NoSQL (también denominada "no solo SQL" o  no relacional) es un tipo de base de datos flexible que no usa tablas para almacenar datos.  

![image](https://user-images.githubusercontent.com/11634026/183395671-ee614935-fa8a-4d71-963c-759bad50195b.png)

###  Importación de un archivo JSON
Es necesario extraer y normalizar los registros de tipo JSON para poder informar sobre ellos, por lo que debe transformar los datos antes de cargarlos en Power BI Desktop.
Una vez que se haya conectado a la cuenta de la base de datos, se abrirá la ventana  Navegador , en la que se mostrará una lista de las bases de datos en dicha cuenta. Seleccione la tabla que quiere importar.

![image](https://user-images.githubusercontent.com/11634026/185242418-b02d163a-15f4-498b-9127-6f5914e85d13.png)

En Power Query, seleccione el botón  ampliador situado a la derecha del encabezado  Column1 , que mostrará el menú contextual con una lista de campos. Seleccione los campos que quiere cargar en Power BI Desktop, desactive la casilla  Usar el nombre de columna original como prefijo  y seleccione  Aceptar.

![image](https://user-images.githubusercontent.com/11634026/185242508-fdcd3714-2da8-4e55-af2a-553d1250bdc9.png)

![image](https://user-images.githubusercontent.com/11634026/185242541-ab8acbee-84d2-4076-8a0e-30b4a5895878.png)

Los datos ahora parecen una tabla con filas y columnas. Los datos de Cosmos DB ya pueden relacionarse con los de otros orígenes de datos y usarse en un informe de Power BI.

## Servicios en línea
Para llevar a cabo sus operaciones cotidianas, las organizaciones suelen usar diversas aplicaciones de software, como SharePoint, OneDrive, Dynamics 365, Google Analytics, etc. Estas aplicaciones generan sus propios datos.

### Conexión con los datos de una aplicación
Cuando se conecte a los datos de una aplicación, comenzará de la misma forma que al conectarse a otros orígenes de datos, es decir, seleccionará la característica  Obtener datos en Power BI Desktop. Después, elija la opción que necesite en la categoría  Servicios en línea . En este ejemplo, seleccionará Lista de SharePoint Online.  
Una vez que haya seleccionado Conectar, se le pedirá la dirección URL de SharePoint. Esta dirección URL es la que se usa para iniciar sesión en el sitio de SharePoint a través de un explorador web. Puede copiar la dirección URL del sitio de SharePoint y pegarla en la ventana de conexión de Power BI. No es necesario escribir la ruta completa del archivo de dirección URL. Basta con cargar la dirección URL del sitio, ya que, cuando esté conectado, podrá seleccionar la lista específica que quiera cargar.

![image](https://user-images.githubusercontent.com/11634026/185243426-c96d7b76-c514-4320-9eb2-084002338646.png)

Después de especificar la dirección URL, seleccione  Aceptar. Power BI debe autorizar la conexión a SharePoint.

![image](https://user-images.githubusercontent.com/11634026/185243465-3c5a8853-4cb9-4e2a-ba82-af27a6ecfcaf.png)

## Azure Analysis Services

![image](https://user-images.githubusercontent.com/11634026/183395776-7f92b69c-446a-481e-9f59-d3169c15843f.png)

Azure Analysis Services es un producto de Azure que permite ingerir datos de varios orígenes de datos, generar relaciones entre los datos y crear cálculos en ellos. Los cálculos se generan mediante el uso de expresiones de análisis de datos (DAX). Azure Analysis Services es similar a la tecnología de almacenamiento y modelado de datos de Power BI.

La obtención de datos de cubos de Azure Analysis Services es similar a la obtención de datos de SQL Server, en el sentido de que se puede hacer lo siguiente:

* Autenticarse en el servidor.

* Elegir el cubo que se quiere usar.

* Seleccionar las tablas que se necesitan.

Las principales diferencias entre los cubos de Azure Analysis Services y SQL Server son estas:

* Los cubos de Analysis Services ya tienen cálculos.

* Si no necesita una tabla completa, puede consultar los datos directamente. En lugar de usar Transact-SQL (T-SQL) para consultar los datos, como haría en SQL Server, puede usar expresiones multidimensionales (MDX) o expresiones de análisis de datos (DAX).

### Conexión con los datos de Azure Analysis Services
Al seleccionar Analysis Services, se le solicitará la dirección del servidor y el nombre de la base de datos con dos opciones: Importar y Conectar en directo.

![image](https://user-images.githubusercontent.com/11634026/185244288-8c9dd53c-afd0-4f2e-841d-7c694ceb70fb.png)

El uso de la opción Conectar en directo ayuda a mantener los datos y los cálculos de DAX en su ubicación original, sin necesidad de importarlos todos en Power BI. Azure Analysis Services puede tener una programación de actualización rápida, lo que significa que, cuando se actualizan los datos en el servicio, los informes de Power BI se actualizan de inmediato, sin que haya que iniciar una programación de actualización de Power BI. Este proceso puede mejorar la pertinencia de los datos del informe.

![image](https://user-images.githubusercontent.com/11634026/183395888-4f73a8fc-f649-473c-8e8f-50f4d69042a2.png)

# Selección de un modo de almacenamiento
La forma más popular de usar datos en Power BI consiste en importarlos en un conjunto de datos de Power BI. La importación de datos conlleva su almacenamiento en el archivo de Power BI y su publicación junto con los informes de Power BI.

![image](https://user-images.githubusercontent.com/11634026/183395961-1905e1c5-21f4-45a3-b74d-d0fe8e8276ec.png)

Puede elegir entre tres tipos de modos de almacenamiento diferentes:

* Importar
* DirectQuery
* Dual (compuesto)

Para acceder a los modos de almacenamiento, cambie a la vista Modelo, seleccione una tabla de datos y, en el panel Propiedades que aparece, elija el modo que quiere usar en la lista desplegable Modo de almacenamiento.

### Modo Importar
El modo Importar permite crear una copia local de Power BI de los conjuntos de datos desde el origen de datos. Puede usar todas las características del servicio Power BI con este modo de almacenamiento, como Preguntas y respuestas y Conclusiones rápidas. Las actualizaciones de datos se pueden programar a petición. El modo Importar es el valor predeterminado a la hora de crear informes de Power BI.

### Modo DirectQuery
La opción DirectQuery es útil si no quiere guardar copias locales de los datos porque los datos no se almacenarán en caché. En su lugar, puede consultar las tablas específicas que necesite mediante consultas nativas de Power BI y los datos necesarios se recuperarán del origen de datos subyacente. Básicamente, está creando una conexión directa al origen de datos. El uso de este modelo garantiza que se vean siempre los datos más actualizados y que se cumplan todos los requisitos de seguridad. Además, este modo es adecuado cuando se tienen grandes conjuntos de datos de los que extraer datos. En lugar de cargar grandes cantidades de datos en Power BI, ya que ralentiza el rendimiento, puede usar DirectQuery para crear una conexión al origen y, al mismo tiempo, resolver los problemas de latencia de los datos.

### Dual (modo compuesto)
En el modo dual, puede identificar los datos que se van a importar directamente y los datos que se deben consultar. Todas las tablas que se incluyan en el informe serán el resultado de los modos Importar y DirectQuery. El uso del modo dual permite a Power BI elegir la forma más eficaz de recuperar los datos.

# Corregir problemas de rendimiento
En ocasiones, las organizaciones tienen que solucionar problemas de rendimiento al ejecutar informes. Power BI proporciona la herramienta _**Analizador de rendimiento**_ para ayudar a solucionar problemas y optimizar el proceso.

## Optimización del rendimiento en Power Query
> El rendimiento de Power Query depende del rendimiento en el nivel de origen de datos.

_**Power Query saca partido del buen rendimiento en el origen de datos a través de una técnica denominada "plegado de consultas" (Query Folding).**_

### Plegado de consultas (Query Folding)
El plegado de consultas del Editor de Power Query ayuda a aumentar el rendimiento de los informes de Power BI. El plegado de consultas es el proceso por el que las transformaciones y las modificaciones realizadas en el Editor de Power Query se siguen de forma simultánea como consultas nativas, o simples instrucciones SQL Select, mientras se realizan transformaciones activamente. _**La razón para implementar este proceso consiste en asegurarse de que estas transformaciones puedan tener lugar en el servidor de origen de datos original**_ y los recursos informáticos de Power BI no se sobrecarguen.

Puede usar Power Query para cargar datos en Power BI. Con el Editor de Power Query, puede realizar transformaciones adicionales en los datos, como cambiar el nombre de las columnas o eliminarlas, o bien anexar, analizar, filtrar o agrupar los datos.

Entre las ventajas del plegado de consultas se incluyen las siguientes:

* _**Mayor eficacia en las actualizaciones incrementales y de datos**_. Cuando se importan tablas de datos mediante el plegado de consultas, Power BI asigna mejor los recursos y actualiza los datos con más rapidez, ya que no tiene que ejecutarse en cada transformación localmente.

* _**Compatibilidad automática con los modos de almacenamiento DirectQuery y Dual**_. Todos los orígenes de datos de los modos de almacenamiento DirectQuery y Dual deben tener capacidades de procesamiento de servidor back-end para crear una conexión directa, lo que significa que el plegado de consultas es una función automática que se puede usar. Si todas las transformaciones se pueden reducir a una sola instrucción Select, puede producirse el plegado de consultas.

Después de agregar un nuevo origen de datos mediante Power Query, y una vez que se le haya redirigido al Editor de Power Query, vaya al panel de Configuración de la consulta y haga clic con el botón derecho en el último paso aplicado.

![image](https://user-images.githubusercontent.com/11634026/185245648-57099c38-c38c-44ce-b5ff-bf4e9d7a9fd5.png)


Si la opción Ver consulta nativa no está disponible (es decir, no se muestra en negrita), el plegado de consulta no es posible para este paso y tendrá que retroceder al área Pasos aplicados hasta llegar al paso en el que esté disponible Ver consulta nativa (mostrado en negrita). Este proceso revelará la consulta nativa que se usa para transformar el conjunto de datos.

Las consultas nativas no son posibles para las transformaciones siguientes:

* Agregar una columna de índice

* Combinar y anexar columnas de tablas diferentes con dos orígenes diferentes

* Cambiar el tipo de datos de una columna

Una buena pauta que conviene recordar es que, si se puede traducir una transformación en una instrucción SQL Select, que incluya operadores y cláusulas como GROUP BY, SORT BY, WHERE, UNION ALL y JOIN, se puede usar el plegado de consultas.

Aunque el plegado de consultas es una opción para optimizar el rendimiento al recuperar, importar y preparar los datos, otra opción es el Diagnóstico de consultas.

## Diagnóstico de consultas
Otra herramienta que se puede usar para estudiar el rendimiento de las consultas es el Diagnóstico de consultas. Esta característica permite determinar qué cuellos de botella existen (en caso de que los haya) al cargar y transformar los datos, actualizarlos en Power Query, ejecutar instrucciones SQL en el editor de consultas, etc.

Para acceder al Diagnóstico de consultas en el Editor de Power Query, vaya a Herramientas en la cinta de opciones Inicio. Cuando esté listo para empezar a transformar los datos o realizar otras modificaciones en el Editor de Power Query, seleccione Iniciar diagnósticos en la sección Diagnósticos de la sesión. Cuando haya terminado, asegúrese de seleccionar Detener diagnósticos.

![image](https://user-images.githubusercontent.com/11634026/185245814-5f87ada6-3783-4641-bc39-84635e7fad39.png)

Al seleccionar Paso del diagnóstico, se muestra el tiempo que se tarda en ejecutar el paso. Esto puede indicarle si un paso tarda más tiempo en completarse que otros, lo que servirá como punto de partida para una investigación más detallada.

![image](https://user-images.githubusercontent.com/11634026/185245916-fdf321b5-c2aa-46d7-84fa-30fb42a37b5a.png)

## Otras técnicas para optimizar el rendimiento  
Existen otras maneras de optimizar el rendimiento de las consultas en Power BI, como las siguientes:

* _**Procesar tantos datos como sea posible en el origen de datos inicial**_. Power Query y el Editor de Power Query permiten procesar datos, pero la potencia de procesamiento necesaria para completar esta tarea puede reducir el rendimiento en otras áreas de los informes. Por lo general, se recomienda procesar lo máximo posible en el origen de datos nativo.

* _**Usar consultas SQL nativas**_. Cuando use DirectQuery para las bases de datos SQL, como el caso de nuestro escenario, asegúrese de no extraer datos de procedimientos almacenados o expresiones de tabla común (CTE).

* _**Separar la fecha y la hora, si están enlazadas**_. Si alguna de las tablas tiene columnas que combinan la fecha y la hora, asegúrese de separarlas en columnas distintas antes de importarlas en Power BI. De esta manera, aumentarán las capacidades de compresión.


--- BORRAR


![image](https://user-images.githubusercontent.com/11634026/183396048-d55a8a1f-359e-42dc-8e89-43ff0abae668.png)

Otra herramienta que se puede usar para estudiar el rendimiento de las consultas es el Diagnóstico de consultas. Esta característica permite determinar qué cuellos de botella existen (en caso de que los haya) al cargar y transformar los datos, actualizarlos en Power Query, ejecutar instrucciones SQL en el editor de consultas, etc.
Al seleccionar Paso del diagnóstico, se muestra el tiempo que se tarda en ejecutar el paso. Esto puede indicarle si un paso tarda más tiempo en completarse que otros, lo que servirá como punto de partida para una investigación más detallada.
Esta herramienta es útil para analizar el rendimiento en Power Query al llevar a cabo tareas como la carga de conjuntos de datos, la ejecución de actualizaciones de datos o la realización de otras tareas de transformación.

![image](https://user-images.githubusercontent.com/11634026/183396099-5ed0577e-b078-472c-a19a-26bd1d15b28b.png)

El rendimiento de Power Query depende del rendimiento en el nivel de origen de datos. La diversidad de orígenes de datos que ofrece Power Query es muy amplia, así como las técnicas de optimización del rendimiento para cada origen, también muy variadas. Por ejemplo, si extrae datos de un servidor Microsoft SQL Server, debe seguir las instrucciones del producto para la optimización del rendimiento. Entre las técnicas recomendables de optimización del rendimiento de SQL Server se incluye la creación de índices

![image](https://user-images.githubusercontent.com/11634026/183396193-01204e33-4684-4d04-a395-801cc6f3ddb6.png)

Ayuda a aumentar el rendimiento de los informes de Power BI. El plegado de consultas es el proceso por el que las transformaciones y las modificaciones realizadas en el Editor de Power Query se siguen de forma simultánea como consultas nativas, o simples instrucciones SQL Select, mientras se realizan transformaciones activamente. La razón para implementar este proceso consiste en asegurarse de que estas transformaciones puedan tener lugar en el servidor de origen de datos original y los recursos informáticos de Power BI no se sobrecarguen.

Ventajas:

* Mayor eficacia en las actualizaciones incrementales y de datos. Cuando se importan tablas de datos mediante el plegado de consultas, Power BI asigna mejor los recursos y actualiza los datos con más rapidez, ya que no tiene que ejecutarse en cada transformación localmente.

* Compatibilidad automática con los modos de almacenamiento DirectQuery y Dual. Todos los orígenes de datos de los modos de almacenamiento DirectQuery y Dual deben tener capacidades de procesamiento de servidor back-end para crear una conexión directa, lo que significa que el plegado de consultas es una función automática que se puede usar. Si todas las transformaciones se pueden reducir a una sola instrucción Select, puede producirse el plegado de consultas.

Si la opción Ver consulta nativa no está disponible (es decir, no se muestra en negrita), el plegado de consulta no es posible para este paso y tendrá que retroceder al área Pasos aplicados hasta llegar al paso en el que esté disponible Ver consulta nativa (mostrado en negrita). Este proceso revelará la consulta nativa que se usa para transformar el conjunto de datos.

Las consultas nativas no son posibles para las transformaciones siguientes:

* Agregar una columna de índice
* Combinar y anexar columnas de tablas diferentes con dos orígenes diferentes
* Cambiar el tipo de datos de una columna

Una buena pauta que conviene recordar es que, si se puede traducir una transformación en una instrucción SQL Select, que incluya operadores y cláusulas como GROUP BY, SORT BY, WHERE, UNION ALL y JOIN, se puede usar el plegado de consultas.

![image](https://user-images.githubusercontent.com/11634026/183396212-2d2d7705-4e1a-460f-badb-ebc22b0c7a35.png)

# Resolve Data Errors

![image](https://user-images.githubusercontent.com/11634026/183396492-4bb5dbbd-09d4-418f-8b96-6ae991ceaaa0.png)

![image](https://user-images.githubusercontent.com/11634026/183396537-84562138-4d40-4337-b250-368f45161742.png)

# Otras técnicas para optimizar el rendimiento  
Existen otras maneras de optimizar el rendimiento de las consultas en Power BI, como las siguientes:

* Procesar tantos datos como sea posible en el origen de datos inicial. Power Query y el Editor de Power Query permiten procesar datos, pero la potencia de procesamiento necesaria para completar esta tarea puede reducir el rendimiento en otras áreas de los informes. Por lo general, se recomienda procesar lo máximo posible en el origen de datos nativo.

* Usar consultas SQL nativas. Cuando use DirectQuery para las bases de datos SQL, como el caso de nuestro escenario, asegúrese de no extraer datos de procedimientos almacenados o expresiones de tabla común (CTE).

* Separar la fecha y la hora, si están enlazadas. Si alguna de las tablas tiene columnas que combinan la fecha y la hora, asegúrese de separarlas en columnas distintas antes de importarlas en Power BI. De esta manera, aumentarán las capacidades de compresión.

# References

• DA-100 Prepare data for analysis

https://docs.microsoft.com/en-us/learn/modules/get-data/

• DA-100 Clean, Transform, and load data in Power BI

https://docs.microsoft.com/en-us/learn/modules/clean-data-power-bi

# Lab: Preparing Data

https://docs.microsoft.com/en-us/learn/modules/get-data/lab-prepare