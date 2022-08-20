# Introducción a los paneles
Los paneles de Microsoft Power BI son diferentes de los informes de Power BI. 
Los _**paneles**_ permiten a los consumidores de los informes crear un único artefacto de datos dirigidos que se personaliza solo para ellos. Los paneles pueden constar de objetos visuales anclados que se toman de informes distintos. 
Donde _**un informe de Power BI usa datos de un único conjunto de datos**_, _**un panel de Power BI puede contener objetos visuales de distintos conjuntos de datos**_.

![image](https://user-images.githubusercontent.com/11634026/183413924-a1221f98-17bf-4f7f-b519-c7b5dc85e650.png)

Los Paneles de Power BI es una característica que _**solo se incluye en el servicio Power BI**_. _**También se pueden ver paneles en dispositivos móviles, aunque no se pueden crear ahí.**_

## Paneles frente a informes
¿Cuándo querría crear un panel en lugar de un informe? En la lista siguiente se explican las similitudes y las diferencias clave que se deben tener en cuenta al determinar el camino adecuado para usted:

* Los paneles se pueden crear a partir de varios conjuntos de datos o informes.

* _**Los paneles no tienen los recuadros Filtro, Visualización y Campos**_ que se encuentran en Power BI Desktop, lo que significa que no se pueden agregar nuevos filtros y segmentaciones, y no se pueden realizar ediciones.

* _**Los paneles solo pueden ser de una sola página, mientras que los informes pueden tener varias**_.

* _**En un panel no se puede ver directamente el conjunto de datos subyacente, mientras que en un informe se puede ver el conjunto de datos en la pestaña Datos de Power BI Desktop**_.

* Tanto los paneles como los informes se pueden actualizar para mostrar los datos más recientes.

Los paneles permiten a los usuarios anclar objetos visuales de diferentes informes y conjuntos de datos en un solo lienzo, lo que facilita la agrupación de lo que se considera importante para el usuario. Por otro lado, _**los informes se centran más en poder visualizar y aplicar transformaciones a un único conjunto de datos**_. _**Considere los paneles como el paso siguiente que quiere realizar después de crear los informes en Power BI Desktop**_.

## Administración de iconos en un panel
Los iconos son los elementos individuales del informe, o instantáneas, de los datos que posteriormente se anclan a un panel. Los iconos se pueden originar en muchos lugares, como informes, conjuntos de datos, otros paneles, Microsoft Excel, SQL Server Reporting Services y muchos más. Al anclar un elemento de informe a un panel, se crea una conexión directa entre el panel y el informe del que procede la instantánea.

## Anclaje de un icono a un panel
Se han cargado los informes en el servicio Power BI y ahora está viendo el informe en el servicio Power BI. ¿Cómo se crea un panel? Se puede anclar una página de informe completa o iconos individuales. Ambas opciones se tratarán más adelante.

El proceso de anclaje extrae los objetos visuales del informe y los "ancla" a un panel para facilitar su visualización. Cuando haga cambios en los objetos visuales del informe y, luego, vuelva a realizar la publicación en el servicio Power BI, los cambios se reflejarán en el panel.

![image](https://user-images.githubusercontent.com/11634026/184110029-361e6ac6-e0de-4caf-875a-efb377c71bd8.png)

Después de haber seleccionado el icono, aparecerá una ventana en la que se puede optar por anclar este código visual a un panel nuevo o a uno existente.

![image](https://user-images.githubusercontent.com/11634026/184110068-402a5df9-c16a-4d18-906f-2bae2fde6159.png)

# Incorporación de un tema de panel
Al crear paneles, debería plantearse el garantizar que se aplique el mismo tema a los paneles para crear una imagen coherente.
Hay una serie de temas disponibles para su uso en el servicio Power BI. Vaya a un panel, seleccione la flecha desplegable de edición y, luego, elija Tema del panel.

![image](https://user-images.githubusercontent.com/11634026/183413966-059e798b-caa8-48a6-8099-fc12c726cf5f.png)

Puede elegir entre una serie de temas, como Claro (tema predeterminado), Oscuro, Apto para personas daltónicas y Personalizado, donde puede crear su propio tema. También puede cargar su propio tema JSON o descargar el tema actual.

# Establecimiento de la vista para dispositivos móviles
Como alternativa, también puede optimizar los paneles en la vista para dispositivos móviles en el servicio Power BI. 
Para ver un panel en la vista para dispositivos móviles, seleccione la flecha desplegable de edición y elija _**Diseño para móviles**_, tal y como se muestra en el siguiente panel Sales.

![image](https://user-images.githubusercontent.com/11634026/183414010-e8239a70-d8b5-4463-a7dc-0db07be4b877.png)

![image](https://user-images.githubusercontent.com/11634026/183414040-fffd07a7-a1d6-4b4a-a2ee-a0343af933b5.png)

Como alternativa, también puede optimizar los paneles en la vista para dispositivos móviles en el servicio Power BI. Para ver un panel en la vista para dispositivos móviles, seleccione la flecha desplegable de edición y elija Diseño para móviles, tal y como se muestra en el siguiente panel Sales.

# Configuración de un panel en tiempo real
Los datos de streaming pueden proceder de una serie de orígenes, entre los que se incluyen redes sociales, sensores de fábrica, métricas de uso del servicio y otros orígenes que contienen una transmisión constante de puntos de datos.

_**Los datos que proceden de un conjunto de datos de streaming no se almacenan en un modelo de datos de Power BI, sino que lo hacen en una caché temporal. Por consiguiente, no se pueden modelar los datos con este tipo de conjunto de datos.**_ La única manera de visualizar los datos de un origen de datos de streaming es crear un icono directamente en un panel y usar un origen de datos de streaming personalizado. Estos iconos están optimizados para mostrar los datos rápidamente y, dado que no existe ninguna base de datos de la que extraer los datos, estos tipos de iconos tienen una latencia baja y son más adecuados para los datos que no necesitan transformaciones adicionales, como la temperatura o la humedad.

![image](https://user-images.githubusercontent.com/11634026/183414117-dc282454-834e-4cea-b9f0-2b5a505a25c2.png)

## Visualización de datos en tiempo real en Power BI
Para visualizar los datos de streaming, debe crear un icono nuevo directamente en un panel nuevo o existente.
Para completar esta tarea, vaya a y abra un panel existente, seleccione la flecha desplegable de edición y, luego, Agregar icono. Aparecerá la ventana siguiente, en la que se puede seleccionar Conjuntos de datos de streaming personalizados en Datos en tiempo real.

![image](https://user-images.githubusercontent.com/11634026/184113936-c0be3176-81e3-4895-9f0e-8b515437ffbf.png)

# Configuración de alertas de datos
La configuración de alertas de datos es un proceso sencillo de completar en un panel en Power BI. Las alertas de datos se pueden usar para notificarle a usted o a un usuario que un punto de datos específico está por encima, por debajo o en un umbral específico que puede establecer. Estas alertas son características que _**solo están disponibles en el servicio Power BI y están disponibles en elementos de informe como, por ejemplo, objetos visuales de KPI, medidores y tarjetas**_.

## Configuración de alertas
Después de cargar los informes en el servicio Power BI y de anclar los objetos visuales elegidos a un panel, seleccione los puntos suspensivos (...) en la esquina del icono para el que quiere establecer una alerta y, después, elija Administrar alertas.

![image](https://user-images.githubusercontent.com/11634026/183414136-1f641998-0d93-4d84-91c0-7e6c63745d3c.png)

En la ventana resultante, seleccione _**Agregar regla de alertas**_, lo cual agregará una alerta nueva. Asegúrese de que el conmutador de alternancia Activo esté Activado, asigne un nombre a la alerta (en este caso, use el nombre Alerta para el total de vales) y, después, establezca la condición. Llegados a este punto, puede elegir el umbral para el que quiere crear la alerta, que incluye las opciones Por encima o Por debajo de un umbral específico.
Luego, seleccione con qué frecuencia quiere que se envíen las alertas. Estas alertas se enviarán directamente al Centro de notificaciones en Power BI, pero también se pueden configurar los mensajes de correo electrónico para que se le envíen si se cruza el umbral.

![image](https://user-images.githubusercontent.com/11634026/184110742-6e84201c-9495-4122-a618-9bab9fc80815.png)

Esta característica está disponible para quien tenga acceso al panel, no solo para el propietario. Por lo tanto, cuando el equipo de ventas comienza a configurar las alertas de datos, puede personalizarlas para que, quien use el informe, pueda tener su propio conjunto de alertas. Además, puede habilitar o deshabilitar la alerta mediante el conmutador de alternancia.

# Anclaje de una página de informe activa a un panel
El proceso de creación de informes y paneles es iterativo. A medida que los datos se actualizan constantemente y los requisitos empresariales cambian, se espera que los informes y paneles también cambien de dos formas: en los filtros o segmentaciones que se podrían tener y también en los elementos de informe, gráficos y tarjetas que se tienen. Por este motivo, es fundamental que Power BI admita este proceso iterativo. A través de la función innata de Power BI para anclar páginas de informe activa a un panel, puede asegurarse de que no está usando datos antiguos y que los objetos visuales de los paneles reflejan los cambios en directo.

## Anclaje de una página activa
Al anclar un objeto visual, se puede agregar a un panel nuevo o existente. _**Puede hacer lo mismo con los informes completos; al anclar una página de informe, todos los objetos visuales de dicho informe se anclan a un panel y también están activos, lo que significa que los cambios que realice en el informe se reflejarán inmediatamente en el panel al que haya anclado el informe**_.

Después de seleccionar Anclar elemento activo, se le redirigirá a una ventana nueva donde puede ver el panel. En el panel, se pueden modificar los objetos visuales según sea necesario. Tenga en cuenta que todos los filtros y segmentaciones siguen funcionando y que los objetos visuales tienen los mismos datos que en el informe.

![image](https://user-images.githubusercontent.com/11634026/183414166-df510cc1-9105-443c-bafb-4170fd7899fc.png)

Cualquier cambio que realice en el informe de vales se mostrará automáticamente en el panel cuando se actualice la página. En Power BI Desktop, se pueden realizar cambios en los objetos visuales o datos según sea necesario y, después, implementarlos en el archivo adecuado del área de trabajo, que actualizará el informe y también el panel de forma simultánea.
Ahora ha obtenido información sobre cómo anclar objetos visuales como iconos individuales y como páginas de informe activas completas. 

> _**Advertencia: Los paneles están diseñados para ser una colección de varios orígenes, no solo como un "panel de inicio" para los informes. Se recomienda anclar, sobre todo, en el nivel de icono y, si es necesario, también se puede anclar la página de informe completa.**_

![image](https://user-images.githubusercontent.com/11634026/183414212-83064b59-2786-47bc-8f83-a5368b99541d.png)

# Exploración de los datos mediante la formulación de preguntas
Los paneles del servicio Power BI se componen de un lienzo de iconos interactivos, o elementos de informe, que cuentan una historia de datos.

## Característica Preguntas y respuestas
La característica Preguntas y respuestas es una herramienta dentro de Power BI Desktop que permite formular preguntas en lenguaje natural sobre los datos.
Para buscar la característica Preguntas y respuestas, vaya al panel en el servicio Power BI. En la cinta de opciones superior se encuentra el cuadro de búsqueda Pregunte algo sobre sus datos.

![image](https://user-images.githubusercontent.com/11634026/184111481-55db2750-e4ae-4cbc-8944-a40428f5f0b7.png)

Después de activar esta casilla, se le enrutará a la página siguiente.

![image](https://user-images.githubusercontent.com/11634026/184111511-abec007e-1d6f-428b-ae98-fa7635b6bc7c.png)

El objeto visual Preguntas y respuestas consta de tres elementos principales:

* _**Cuadro de pregunta**_: en este elemento, el usuario puede escribir sus preguntas sobre los datos. Un ejemplo de una pregunta podría ser el siguiente: ¿Cuál ha sido el promedio del importe de venta por categoría? Al escribir esta pregunta se desencadenará el motor de análisis de lenguaje natural de Power BI para analizar y determinar los datos adecuados que se deben mostrar.

* _**Iconos de sugerencias rellenados previamente**_: este elemento contiene iconos con sugerencias rellenadas previamente para las preguntas que el usuario puede plantearse preguntar. Cuando el usuario selecciona uno de estos iconos, se le mostrará el análisis. Por ejemplo, si selecciona el icono categoría de producto principal designada por las ventas de marzo, obtendrá el objeto visual siguiente que se convierte a partir del objeto visual Preguntas y respuestas.

![image](https://user-images.githubusercontent.com/11634026/183414284-259c0ea1-8988-4afc-91ed-06da1b2172a6.png)

* _**Icono Anclar visualización**_: este icono se encuentra en la parte superior derecha del objeto visual, tal como se muestra en la imagen siguiente.

![image](https://user-images.githubusercontent.com/11634026/184111634-d4627854-919f-4a41-b5fd-85e12b3176ea.png)

# Configuración de la clasificación de datos
Por ejemplo, considere que ha creado algunos paneles para el equipo de ventas en su organización. Quiere asegurarse de que los usuarios a los que se ha concedido acceso saben cómo se clasifican los datos de estos paneles. Su organización tiene varias formas de clasificar los datos, y quiere incorporar y personalizar la clasificación de datos de tal modo que los paneles tengan estas clasificaciones personalizadas. La clasificación de datos en el servicio Power BI permite completar esta tarea.

## Configuración de la clasificación de datos en paneles
La clasificación de datos ayuda al propietario del panel a aumentar el reconocimiento de la seguridad para los espectadores de un panel, de modo que sepan qué nivel de seguridad se debe tener en cuenta cuando se ve o se comparte dicho panel. La clasificación de datos no aplica directivas porque la protección de datos sí lo hace.
La clasificación de datos es una característica que se puede activar y desactivar en función de las necesidades empresariales de su organización. Todos los paneles tienen como valor predeterminado un tipo de clasificación en concreto; sin embargo, el propietario del panel puede realizar cambios manualmente en la clasificación.

Puede elegir entre las clasificaciones: _**Gran impacto, Bajo impacto e Impacto medio**_.

Al abrir el panel, ahora lo marcará esta clasificación de datos nueva, tal como se muestra en la captura de pantalla siguiente.

![image](https://user-images.githubusercontent.com/11634026/183414304-72dc5869-c880-4e9d-9b8d-636e83c8e669.png)

Ahora se ha agregado la clasificación de datos personalizada a los paneles y el equipo de ventas está satisfecho. La clasificación de datos es una característica importante porque permite agregar un nivel de seguridad a los paneles de Power BI. Además, dado que puede personalizarlos de cualquier manera que requiera la organización, también agrega una capa de personalización a los paneles.

![image](https://user-images.githubusercontent.com/11634026/183414331-0303bb90-dec8-41e1-94c0-6d418a566cba.png)

# References

• DA-100 Create dashboards in Power BI

https://docs.microsoft.com/en-us/learn/modules/create-dashboards-power-bi/

# Lab: Creating a Power BI Dashboard

https://docs.microsoft.com/en-us/learn/modules/create-dashboards-power-bi/9-lab