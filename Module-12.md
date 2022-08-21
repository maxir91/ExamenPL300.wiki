# Creación de informes dinámicos con parámetros
Los informes dinámicos son aquellos en los que un desarrollador puede cambiar los datos de acuerdo con las especificaciones del usuario. Los informes dinámicos son valiosos, ya que un único informe se puede usar para varios propósitos. Si usa informes dinámicos, tendrá menos informes individuales que crear, lo que ahorrará tiempo y recursos de la organización.

Puede usar los parámetros determinando los valores cuyos datos quiere ver en el informe y el informe se actualiza en consecuencia filtrando los datos automáticamente.

## Creación de informes dinámicos para valores individuales
Para crear un informe dinámico, primero debe escribir la consulta SQL. Después, usará la característica Obtener datos de Power BI Desktop para conectarse a la base de datos.

![image](https://user-images.githubusercontent.com/11634026/184986871-0390cdee-614e-4d6f-88a2-f2c231a733ad.png)

Dentro de Power Query, En la pestaña Inicio, seleccione Administrar parámetros > Nuevo parámetro.

![image](https://user-images.githubusercontent.com/11634026/184986961-ef19e793-957f-4be5-87ae-3571b14fab52.png)

Ahora se mostrará una consulta nueva para el parámetro que ha creado.

![image](https://user-images.githubusercontent.com/11634026/184986986-61e60e8b-a64a-479d-9f88-af013d4c3200.png)

Ahora tendrá que ajustar el código de la consulta SQL para evaluar el nuevo parámetro.

En el editor avanzado de la consulta.

![image](https://user-images.githubusercontent.com/11634026/184987038-1e02f7b0-cdbd-49e8-9509-8d3f2a51be53.png)

## Creación de informes dinámicos para varios valores
Para proporcionar varios valores a la vez, primero debe crear una hoja de cálculo de Microsoft Excel que tenga una tabla con una sola columna que contenga la lista de valores.

A continuación, use la característica Obtener datos de Power BI Desktop para conectarse a los datos de esa hoja de cálculo de Excel.

Tendrá que crear una función que pasará la nueva consulta.

![image](https://user-images.githubusercontent.com/11634026/184987343-4a2e5531-441c-40cc-ada3-9471cade767a.png)

Escriba un nombre para la función y, después, seleccione Aceptar.

![image](https://user-images.githubusercontent.com/11634026/184987389-e082a7ba-bea9-49db-8ced-0cb461f689fb.png)

Para asegurarse de que Consulta1 no aparece en la lista de campos del informe, lo que podría confundir a los usuarios, puede deshabilitar su carga en el informe si hace clic con el botón derecho en Consulta1 y selecciona Habilitar carga (seleccionada de forma predeterminada) para deshabilitar la característica.

![image](https://user-images.githubusercontent.com/11634026/184987424-cd9554b2-9ab0-448a-9ed5-90e2682176d5.png)

Seleccione la consulta que ha cargado desde la hoja de cálculo de Excel y, después, en la pestaña Agregar columna, seleccione Invocar función personalizada para ejecutar la función personalizada que ha creado.

![image](https://user-images.githubusercontent.com/11634026/184987517-9a16f5b3-1d9b-4973-8496-afd510828a2a.png)

La opción Nuevo nombre de columna se actualizará de forma automática y la tabla que contiene los valores que va a pasar a través del parámetro se seleccionará de forma predeterminada.

![image](https://user-images.githubusercontent.com/11634026/184987630-56e7e2bc-7947-4180-9fbe-48cb14a14e4f.png)

![image](https://user-images.githubusercontent.com/11634026/184987646-aa7070df-6900-4f59-9b60-454d8152d0af.png)

Seleccione el icono de dos flechas en el encabezado de la nueva columna y active las casillas de las columnas que quiera cargar.

![image](https://user-images.githubusercontent.com/11634026/184987668-a486613b-aba3-4cdb-b24b-af4bea05f4ed.png)

Ahora debería poder ver los datos de las columnas que ha seleccionado para cada valor (identificador de vendedor).

![image](https://user-images.githubusercontent.com/11634026/184987690-d6986614-b564-4bde-be92-57f6765980f3.png)

# Creación de parámetros de hipótesis (What-If)
_**Puede usar los parámetros de hipótesis para ejecutar escenarios y análisis de tipos de escenarios en los datos.**_ Los parámetros e hipótesis son adiciones eficaces a los modelos de datos e informes de Power BI, ya que permiten consultar datos históricos para analizar los posibles resultados si se hubiera producido un escenario diferente.

## Creación de un parámetro de hipótesis
En la pestaña Modelado

![image](https://user-images.githubusercontent.com/11634026/184988086-c806307f-c1ea-4b9c-b7ef-dd651662e953.png)

Configure el nuevo parámetro en la ventana Parámetro de hipótesis.

![image](https://user-images.githubusercontent.com/11634026/184988139-42eeb51b-23be-437e-8334-c2f95c3673a6.png)

El nuevo objeto visual de segmentación aparecerá en la página del informe actual. Puede desplazar el control deslizante para ver el aumento de los números según la configuración que ha aplicado. También debería ver un nuevo campo para la tabla Porcentaje de previsión de ventas en el panel Campos y, al expandirlo, el parámetro de hipótesis debe estar seleccionado.

![image](https://user-images.githubusercontent.com/11634026/184988339-3507d70b-3b08-4a9b-b1d3-919e580ea3cf.png)

Del mismo modo, también debería ver que se ha creado una medida. Puede usar esta medida para visualizar el valor actual del parámetro de hipótesis.

![image](https://user-images.githubusercontent.com/11634026/184988357-2831873d-e14d-48e8-b4b2-ba04b463cfa6.png)

Después de haber creado un parámetro de hipótesis, el parámetro y la medida se convertirán en parte del modelo; por tanto, estarán disponibles en todo el informe y se pueden usar en otras páginas del informe.

![image](https://user-images.githubusercontent.com/11634026/183421870-b958db5b-f91e-49e6-8a12-8efb55b7890f.png)

![image](https://user-images.githubusercontent.com/11634026/183421909-5bf18aa9-e333-4e95-aa83-f324e8c0f30a.png)

# Configuración de una actualización de conjunto de datos programada
La característica _**Actualización programada de Power BI**_ permite definir la frecuencia y las franjas horarias para actualizar un conjunto de datos concreto. La programación de la actualización de los datos le permitirá ahorrar tiempo, ya que no tendrá que actualizarlos manualmente. También garantiza que los usuarios puedan acceder a los datos más actualizados.

![image](https://user-images.githubusercontent.com/11634026/183421996-ed54b5ae-b830-49c2-9bea-d7363770b067.png)

> _**Aunque puede establecer una hora para la actualización, tenga en cuenta que es posible que la actualización no se lleve a cabo en ese momento exacto. Power BI inicia las actualizaciones programadas en cuanto puede. El objetivo es iniciar la actualización en un plazo de 15 minutos desde la franja de tiempo programada, pero se puede producir un retraso de hasta una hora si el servicio no puede asignar antes los recursos necesarios.**_

# Configuración de opciones de actualización incremental
La característica Actualización incremental de Power BI es popular porque permite actualizar rápidamente conjuntos de datos de gran tamaño y tan a menudo como sea necesario, sin tener que volver a cargar cada vez los datos históricos.

> _**La actualización incremental solo se debe usar en orígenes de datos y consultas que admitan el plegado de consultas (Query Folding). Si no se admite el plegado de consultas, la actualización incremental podría dar lugar a una experiencia de usuario incorrecta porque, aunque todavía emitirá las consultas para las particiones pertinentes, extraerá todos los datos, potencialmente varias veces.**_

La directiva de actualización se aplica al publicar en el servicio Power BI, que después se encarga de administrar particiones para cargas de datos optimizadas, lo que se traduce en las ventajas siguientes:

* _**Actualizaciones más rápidas**_: solo se actualizan los datos que hay que cambiar. Por ejemplo, si tiene datos de 5 años y solo necesita actualizar los últimos 10 días, ya que estos son los únicos datos que han cambiado, la actualización incremental solo actualizará esos 10 días de datos. Como puede imaginar, el tiempo que se tarda en actualizar los datos de 10 días es mucho menor que los de 5 años.

* _**Actualizaciones más confiables**_: ya no hay que mantener abiertas conexiones de datos de larga duración para programar una actualización.

* _**Reducción del consumo de recursos**_: como solo tiene que actualizar la cantidad de datos más pequeña, se reduce el consumo general de memoria y otros recursos.

Este proceso implica los siguientes pasos:

* _**Definir los parámetros de filtro.**_

* _**Usar los parámetros para aplicar un filtro.**_

* _**Definir la directiva de actualización incremental.**_

* _**Publicar los cambios en el servicio Power BI.**_

## Definición de los parámetros de filtro
Con independencia de que use o no la actualización incremental, los grandes conjuntos de datos se suelen filtrar cuando se importan en Power BI Desktop, porque el archivo PBIX está limitado por los recursos de memoria disponibles en el equipo de escritorio. En la actualización incremental, los conjuntos de datos se filtran por dos parámetros de fecha y hora: _**RangeStart y RangeEnd**_. Estos parámetros tienen un doble propósito. En Power BI Desktop, son la ventana de filtrado, ya que restringen los datos usados al intervalo comprendido entre las fechas de inicio y de finalización. Una vez que se han publicado en el servicio, los parámetros se convierten en la ventana deslizante para determinar qué datos se van a extraer.

![image](https://user-images.githubusercontent.com/11634026/184991645-76a275f5-285e-4525-9eb5-106ead36cf9a.png)

## Aplicación del filtro
En la columna Fecha correspondiente, haga clic con el botón derecho en esa columna y seleccione Filtro personalizado.

![image](https://user-images.githubusercontent.com/11634026/184991697-1c535cd3-9254-427a-bd5a-1248d3087f42.png)

## Definición de la directiva de actualización incremental
Una vez filtrados los datos, puede definir la directiva de actualización incremental para la tabla de datos, que configura el proceso de actualización.
Haga clic con el botón derecho en la tabla correspondiente y seleccione _**Actualización incremental**_.

![image](https://user-images.githubusercontent.com/11634026/184991735-c5638ba9-1a91-4b5b-a234-6284d345534b.png)

En la ventana Actualización incremental que se muestra, active la opción Actualización incremental. Después, configure la actualización según sea necesario. En este ejemplo, definirá una directiva de actualización para almacenar los datos de cinco años naturales completos más los del año actual hasta la fecha, y actualizará 10 días de datos de forma incremental.

![image](https://user-images.githubusercontent.com/11634026/184991768-e50c4a81-4d80-45fe-8ae1-943654546504.png)

La primera operación de actualización del servicio Power BI cargará los datos históricos de los últimos cinco años. Las operaciones de actualización posteriores son incrementales y actualizarán los datos que hayan cambiado en los últimos 10 días hasta la fecha actual. Las actualizaciones incrementales también quitarán los años naturales cuya antigüedad sea superior a cinco años antes de la fecha actual.

![image](https://user-images.githubusercontent.com/11634026/183422029-a9ca7ca8-65ac-4d7e-8691-72b5d970884e.png)

# Administración y promoción de conjuntos de datos
Para asegurarse de que la organización tiene datos coherentes para tomar decisiones y una referencia cultural de datos correcta, es importante crear y compartir conjuntos de datos optimizados, y luego aprobarlos como el único origen de la verdad. Los creadores de informes pueden volver a usar esos conjuntos de datos aprobados para generar informes precisos y estandarizados.

Power BI ofrece dos maneras de aprobar los conjuntos de datos:

* _**Promoción**_: promueva los conjuntos de datos cuando estén listos para usarse de forma generalizada. _**Los administradores de Power BI tienen permisos para promover conjuntos de datos**_.

* _**Certificación**_: _**solicite la certificación para un conjunto de datos promovido a un usuario administrador definido en la configuración de administrador de inquilinos de certificación del conjunto de datos**_. Esta certificación agrega otro nivel de seguridad para los conjuntos de datos. La certificación puede ser un proceso muy selectivo, por lo que solo se usan en la organización los conjuntos de datos realmente confiables y autoritativos.

## Promoción de un conjunto de datos
> Solo puede promover un conjunto de datos si es un usuario administrador de Power BI o el propietario de ese conjunto de datos.

## Certificación de un conjunto de datos

> _**Solo puede certificar un conjunto de datos si aparece como usuario en la configuración del inquilino**_. La opción de certificación aparecerá atenuada para otros usuarios.

![image](https://user-images.githubusercontent.com/11634026/183422064-0e9a5048-b430-4cc2-9b6e-32f875a12d59.png)

# Uso de una puerta de enlace de Power BI para conectarse a orígenes de datos locales
_**El software de puerta de enlace actúa como un puente; permite que las organizaciones conserven bases de datos y otros orígenes de datos en sus redes locales y accedan a esos datos locales en servicios en la nube, como Power BI y Microsoft Azure Analysis Services.**_
Una puerta de enlace facilita la comunicación rápida en segundo plano y que fluye desde un usuario en la nube hasta el origen de datos local y luego vuelve a la nube.

![image](https://user-images.githubusercontent.com/11634026/183422097-7f210bb6-4403-4767-b094-5f9e46154599.png)

Hay dos tipos de puerta de enlace local:

* _**Modo de organización**_ : permite que varios usuarios se conecten a varios orígenes de datos locales y es adecuado para escenarios complejos.

* _**Modo personal**_ : permite que un usuario se conecte a los orígenes de datos. Este tipo de puerta de enlace solo se puede usar con Power BI y no se puede compartir con otros usuarios, por lo que es adecuado en aquellos casos en los que es el único de su organización que crea informes. 
Instalará la puerta de enlace en el equipo local, que debe permanecer en línea para que la puerta de enlace funcione.

## Uso de una puerta de enlace local
Para poder conectarse al origen de datos local, tiene que [instalar la puerta de enlace de datos local](https://docs.microsoft.com/es-es/data-integration/gateway/service-gateway-install/) y, después, configurarla para que se adapte a las necesidades de la organización. 
Normalmente esta tarea la realiza un administrador de la organización.

Cuando trabaja en la nube e interactúa con un elemento que está conectado a un origen de datos local, se producen las siguientes acciones:

* El servicio en la nube crea una consulta y las credenciales cifradas para el origen de datos local. La consulta y las credenciales se envían a la cola de la puerta de enlace para su procesamiento.

* El servicio en la nube de puerta de enlace analiza la consulta e inserta la solicitud en Microsoft Azure Service Bus.

* Service Bus envía las solicitudes pendientes a la puerta de enlace.

* La puerta de enlace obtiene la consulta, descifra las credenciales y, después, se conecta a uno o varios orígenes de datos con esas credenciales.

* La puerta de enlace envía la consulta al origen de datos para su ejecución.

* Los resultados se envían desde el origen de datos a la puerta de enlace y luego al servicio en la nube. El servicio usa entonces los resultados.

![image](https://user-images.githubusercontent.com/11634026/184990640-0c01eada-e93f-40ae-a9d0-2006179a4934.png)

# Aumento del rendimiento con almacenamiento en caché de consultas (Premium)
Con la característica Caché de consultas, puede usar los servicios de almacenamiento en caché locales del servicio Power BI para procesar los resultados de la consulta. En lugar de basarse en el conjunto de datos para calcular las consultas, lo que en caso de sobrecarga puede reducir el rendimiento, puede usar recursos en la nube en las capacidades Premium del servicio Power BI para cargar el informe y, por tanto, garantizar un rendimiento constante. 

## Almacenamiento en caché de consultas 
_**Caché de consultas es una característica de almacenamiento en caché local que mantiene los resultados por usuario y por informe. Se trata de un servicio que solo está disponible para los usuarios con Power BI Premium o Power BI Embedded.  **_

Cuando se usa el almacenamiento en caché de consultas, los resultados de la consulta solo son específicos para el usuario, y solo se puede usar el almacenamiento en caché de consultas en una página específica de un informe. El uso de la caché de consultas tiene varias ventajas:  

* _**Reduce el tiempo de carga y aumenta la velocidad de la consulta para mejorar el rendimiento de los informes**_, los paneles y los iconos del panel. Esto se acentúa principalmente en los conjuntos de datos que no se actualizan a menudo y a los que se accede con frecuencia.  

* _**Respeta los marcadores y los filtros predeterminados**_, por lo que, aunque la caché de consultas, los marcadores que haya creado todavía existirán. 

* Los resultados de la consulta en caché son específicos del usuario. 

* Se siguen todas las etiquetas de seguridad.   

* Reduce la carga en la capacidad dedicada. 

> _**Al pasar de  Activar a  Desactivar se borrarán todos los resultados de las consultas guardadas anteriores. Al deshabilitar la caché de consultas (ya sea a través de la opción predeterminada o la de  Desactivar), se producirá un pequeño retraso en la carga de las consultas, ya que las consultas del informe se ejecutan sobre el conjunto de datos, que no tiene consultas guardadas a las que revertir**_.

> _**Si se habilita la caché de consultas en muchos conjuntos de datos y se produce una actualización, es posible que se reduzca el rendimiento, ya que se procesan un gran número de consultas a la vez**_.  

# Solución de problemas de conectividad del servicio
Para los servicios en la nube, como SharePoint, no se necesita ninguna puerta de enlace, porque los datos ya están en la nube. Solo tiene que proporcionar las credenciales de autorización para configurar una conexión con un origen de datos.
Si el informe no se puede actualizar, asegúrese de que las credenciales del origen de datos estén actualizadas.

![image](https://user-images.githubusercontent.com/11634026/184992841-53c0fb10-3c9b-4abd-825e-b7a6a2a8c7fb.png)

![image](https://user-images.githubusercontent.com/11634026/183422120-6f7b0852-88ea-4723-a3f1-480a3064f06c.png)

# References

• DA-100 Manage datasets in Power BI

https://docs.microsoft.com/en-us/learn/modules/manage-datasets-power-bi/