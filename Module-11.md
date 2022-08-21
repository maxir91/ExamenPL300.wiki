# Crear un área de trabajo
La primera tarea consiste en crear un área de trabajo mediante estos pasos:

1) Vaya al [servicio Power BI](https://powerbi.microsoft.com/).

2) Seleccione el menú desplegable Áreas de trabajo.

3) Seleccione el botón Crear un área de trabajo en la parte inferior del panel resultante.

![image](https://user-images.githubusercontent.com/11634026/185786897-d5d3a154-5aaf-4624-9be4-7eefb60b2df7.png)

4) En la ventana Crear un área de trabajo, escriba la información en los campos Nombre del área de trabajo y Descripción y, luego, cargue una Imagen del área de trabajo.

![image](https://user-images.githubusercontent.com/11634026/185786906-d14e25ea-fe89-4920-a34e-6739d161e5aa.png)

5) En el menú desplegable Avanzado, puede crear una lista de contactos de usuarios que recibirán notificaciones en caso de que se produzcan problemas con el área de trabajo.

De forma predeterminada, estos usuarios son los administradores del área de trabajo, pero también puede agregar usuarios específicos. También puede agregar esta área de trabajo a una instancia concreta de OneDrive y elegir si esta área de trabajo formará parte de una capacidad dedicada. Las capacidades dedicadas son características de _**Power BI Premium**_ que garantizan que el área de trabajo tenga sus propios recursos computacionales, en lugar de compartir recursos con otros usuarios.

6) Una vez que haya rellenado los campos correspondientes en la ventana Crear un área de trabajo, seleccione Guardar.

![image](https://user-images.githubusercontent.com/11634026/183419326-8002e334-e6ab-4781-8b64-ae5bfaa719c2.png)

De forma predeterminada, estos usuarios son los administradores del área de trabajo, pero también puede agregar usuarios específicos. También puede agregar esta área de trabajo a una instancia concreta de OneDrive y elegir si esta área de trabajo formará parte de una capacidad dedicada. Las capacidades dedicadas son características de Power BI Premium que garantizan que el área de trabajo tenga sus propios recursos computacionales, en lugar de compartir recursos con otros usuarios.

# Asignación de roles de área de trabajo
Los roles del área de trabajo le permiten designar quién puede hacer lo que se encuentra dentro de un área de trabajo.

![image](https://user-images.githubusercontent.com/11634026/183419378-cc27db63-814d-4266-87c0-1ec486c68917.png)

Entre las capacidades de los tipos de roles en un área de trabajo se incluyen las siguientes:

## Administrador

* Puede agregar y quitar otros usuarios

* Puede publicar, actualizar o compartir una aplicación en un área de trabajo

* Puede crear, editar, eliminar y publicar informes y contenido en un área de trabajo

* Puede ver informes y paneles e interactuar con ellos en un área de trabajo

* Puede configurar actualizaciones de datos

## Miembro

* Puede agregar usuarios con permisos inferiores

* No puede eliminar usuarios

* No puede eliminar el área de trabajo

* No puede actualizar los metadatos sobre el área de trabajo

## Colaborador

* No puede agregar ni quitar usuarios

* No puede publicar, actualizar ni editar una aplicación en un área de trabajo a menos que se le proporcione esta capacidad por parte de administradores o miembros

* Puede crear, actualizar y publicar contenido e informes dentro de un área de trabajo

* Puede programar actualizaciones de datos

## Visor

* No puede agregar ni quitar usuarios

* Solo puede ver un informe o un panel de un área de trabajo

* Puede leer los datos almacenados en flujos de datos del área de trabajo

> _**Si el área de trabajo está respaldada por una capacidad Premium, un usuario que no sea de Pro puede ver el contenido dentro del área de trabajo en el rol de Visor.**_

<html>
<body>
<!--StartFragment-->

Funcionalidad | Administrador | Miembro | Colaborador | Visor
-- | -- | -- | -- | --
Actualizar y eliminar el área de trabajo. | ✔️ |   |   |  
Agregar o quitar usuarios, incluidos otros administradores. | ✔️ |   |   |  
Permitir que los colaboradores actualicen la aplicación para esta área de trabajo | ✔️ |   |   |  
Agregar miembros u otros usuarios con permisos inferiores. | ✔️ | ✔️ |   |  
Publicar, anular la publicación y cambiar los permisos de una aplicación | ✔️ | ✔️ |   |  
Actualizar una aplicación. | ✔️ | ✔️ | Si se permite 1 |  
Compartir un elemento o una aplicación.2 | ✔️ | ✔️ |   |  
Permitir que otros usuarios vuelvan a compartir elementos.2 | ✔️ | ✔️ |   |  
Destacar aplicaciones en la página principal de los compañeros | ✔️ | ✔️ |   |  
Administrar los permisos de conjunto de datos.3 | ✔️ | ✔️ |   |  
Destacar paneles e informes en la página principal de los compañeros | ✔️ | ✔️ | ✔️ |  
Cree, edite y elimine contenido, como informes, en el área de trabajo. | ✔️ | ✔️ | ✔️ |  
Publicar informes en el área de trabajo, eliminar contenido. | ✔️ | ✔️ | ✔️ |  
Crear un informe en otra área de trabajo en función de un conjunto de datos de esta área de trabajo.3 | ✔️ | ✔️ | ✔️ |  
Copiar un informe.3 | ✔️ | ✔️ | ✔️ |  
Cree métricas basadas en un conjunto de datos del área de trabajo. 3 | ✔️ | ✔️ | ✔️ |  
Programar las actualizaciones de datos a través de la puerta de enlace local.4 | ✔️ | ✔️ | ✔️ |  
Modificar la configuración de la conexión de la puerta de enlace.4 | ✔️ | ✔️ | ✔️ |  
Ver un elemento e interactuar con él.5 | ✔️ | ✔️ | ✔️ | ✔️
Leer los datos almacenados en los flujos de trabajo del área de trabajo | ✔️ | ✔️ | ✔️ | ✔️

<!--EndFragment-->
</body>
</html>

1: Los _**colaboradores**_ pueden [actualizar la aplicación asociada al área de trabajo](https://docs.microsoft.com/es-es/power-bi/collaborate-share/service-create-the-new-workspaces#allow-contributors-to-update-the-app), si el administrador del área de trabajo delega este permiso en ellos. Sin embargo, no pueden publicar una nueva aplicación ni cambiar quién tiene permiso para ello.

2: Los usuarios con los roles _**Colaborador**_ y _**Visor**_ también pueden compartir elementos en un área de trabajo si tienen permisos para volver a compartir.

3: Para copiar un informe en otra área de trabajo, y para crearlo en un área de trabajo en función de un conjunto de datos de esta área de trabajo, necesita el [permiso de compilación para el conjunto de datos](https://docs.microsoft.com/es-es/power-bi/connect-data/service-datasets-build-permissions). En el caso de los conjuntos de datos del área de trabajo original, si tiene al menos el rol _**Colaborador**_, tendrá automáticamente permiso de compilación mediante el rol de área de trabajo. Vea [Copia de informes desde otras áreas de trabajo](https://docs.microsoft.com/es-es/power-bi/connect-data/service-datasets-copy-reports) para obtener más información.

4: Tenga en cuenta que también necesita permisos en la puerta de enlace. Estos permisos se administran en otro lugar, independientemente de los roles y los permisos del área de trabajo. Vea [Administración de una puerta de enlace local](https://docs.microsoft.com/es-ES/data-integration/gateway/service-gateway-manage) para más información.

5: Incluso aunque no tenga una licencia de Power BI Pro, puede ver los elementos e interactuar con ellos en el servicio Power BI si los elementos están en un área de trabajo de una capacidad Premium.

> _**Nota: Puede asignar roles a los usuarios, ya sea de forma individual o en grupo, incluso si no pueden usar el rol. En otras palabras, puede asignar a los usuarios que no tengan licencias de Power BI Pro o PPU un rol que requiera una licencia. Consulte [Licencias](https://docs.microsoft.com/es-es/power-bi/collaborate-share/service-roles-new-workspaces#licenses) en este artículo para más información.**_
> _**Para imponer [seguridad de nivel de fila (RLS)](https://docs.microsoft.com/es-es/power-bi/enterprise/service-admin-rls) a los usuarios que exploran el contenido de un área de trabajo, use el rol de espectador. También puede aplicar RLS sin ofrecer acceso a la nueva área de trabajo. [Publique una aplicación](https://docs.microsoft.com/es-es/power-bi/collaborate-share/service-create-distribute-apps) y distribúyala a esos usuarios, o utilice el [uso compartido para distribuirles contenido](https://docs.microsoft.com/es-es/power-bi/collaborate-share/service-share-dashboards).**_

# Licencias
Licencias
Si una de las nuevas áreas de trabajo está en una capacidad compartida, todos los usuarios que agregue a ella necesitarán una licencia de Power BI Pro o Premium por usuario (PPU). Estos usuarios pueden colaborar en los paneles e informes de la nueva área de trabajo. Si quiere distribuir contenido a otros usuarios dentro de la organización, asigne licencias de Power BI Pro a esos usuarios o coloque el área de trabajo en una capacidad Power BI Premium.

Cuando la nueva área de trabajo está en una capacidad Power BI Premium, los usuarios con el rol de Visor pueden acceder al área de trabajo incluso si no tienen una licencia de Power BI Pro o Premium por usuario (PPU). Sin embargo, si asigna a estos usuarios un rol superior, como administrador, miembro o colaborador, se les pedirá que inicien una evaluación Pro al intentar acceder al área de trabajo. Si quiere que los usuarios sin licencias Pro o Premium por usuario (PPU) usen el rol de Visor, asegúrese de que no tengan también otros roles de área de trabajo, ya sea como usuarios individuales o como parte de un grupo de usuarios, y asegúrese también de que no utilicen un área de trabajo clásica. Las áreas de trabajo clásicas no admiten roles.

# Creación y configuración de una aplicación
Después de crear el área de trabajo de la aplicación y de asignar los roles específicos de los colaboradores, le interesa agregar contenido al área de trabajo. El contenido puede estar en forma de informes, paneles, conjuntos de datos, flujos de datos, etc. _**Una aplicación es una ventana de solo lectura publicada para ver los datos que permite la distribución y la visualización masivas.**_ Cuando esté listo para compartir aplicaciones con los usuarios, puede publicar la aplicación. Este proceso requiere una licencia de Power BI Pro. 
La utilización y la visualización de una aplicación requieren una licencia de Pro o una capacidad Premium que las respalden.

Después de agregar el contenido al área de trabajo de la aplicación, puede crear la aplicación. Vaya al área de trabajo y, en la cinta, seleccione + Nuevo, tal y como se muestra en la siguiente captura de pantalla. En esta cinta, puede optar por crear un informe, un conjunto de datos, un conjunto de datos de streaming o un flujo de datos, entre otras cosas.

![image](https://user-images.githubusercontent.com/11634026/184982357-cc1d21d8-3e22-406b-9fc0-2fb01e296025.png)

También puede seleccionar el botón Obtener datos en la esquina inferior izquierda de la barra de navegación y, luego, importar los informes ya existentes desde Power BI Desktop para agregarlos a la aplicación del área de trabajo.

Además, puede configurar la aplicación y activar la opción para incluir el informe o el panel en la aplicación al publicarla.
Si no quiere incluir este informe o panel en la aplicación, puede desactivar esta opción.

![image](https://user-images.githubusercontent.com/11634026/184982447-dedf8e58-a674-493b-91bc-804e07f5f67a.png)

Cuando esté listo para publicar la aplicación con su colección de informes, paneles y conjuntos de datos, vuelva al área de trabajo y seleccione Crear aplicación.

Puede compilar la aplicación asignándole un nombre, agregando una descripción y, si es necesario, agregando un logotipo o un color de tema.

![image](https://user-images.githubusercontent.com/11634026/184982559-79986f73-bdd8-4d3c-90aa-e1d4f56139bf.png)

En la pestaña _**Navegación**_, puede cambiar el orden en el que el contenido se orienta al usuario creando un panel de navegación personalizado.
Por ejemplo, puede modificar el nombre del contenido, cambiar el vínculo y agregarlo a una sección específica en el panel de navegación. También puede agregar contenido externo a Power BI a través de un vínculo. Este contenido externo también puede incluirse en el área de contenido. Por ejemplo, a un vídeo de YouTube o un conjunto de diapositivas de PowerPoint debe corresponder una dirección URL de inserción, no la dirección URL original.

![image](https://user-images.githubusercontent.com/11634026/184982637-ebdfa6ce-d014-4786-a7f5-e3ce0a6689e5.png)

En la pestaña _**Permisos**_, puede conceder acceso a todos los usuarios de la organización o elegir los usuarios que tienen acceso. También puede conceder permisos de compilación y uso compartido a los usuarios, lo que significa que pueden crear y compartir el contenido de la aplicación. La pestaña Permisos proporciona unas cuantas opciones adicionales. Con permisos de compilación, puede permitir que los usuarios se conecten a conjuntos de datos subyacentes para que puedan volver a usar y compilar sus propios informes mediante el mismo conjunto de datos. Los permisos de compilación son necesarios si los usuarios quieren exportar los datos subyacentes o generar nuevo contenido sobre los datos. También puede permitir que los usuarios solo creen una copia del informe para verlo en otra área de trabajo, donde pueden modificar y eliminar objetos visuales según sus necesidades. También puede conceder permisos a los usuarios para que puedan compartir informes y conjuntos de datos subyacentes.

![image](https://user-images.githubusercontent.com/11634026/184982760-95ae0388-3fdd-4dfc-a945-06eb8b200abe.png)

Después de realizar las modificaciones necesarias, si selecciona Publicar aplicación, esta se publicará. Después, obtendrá la siguiente pantalla con un vínculo que puede compartir con los usuarios.

![image](https://user-images.githubusercontent.com/11634026/184982809-d639e9b2-d521-4fe5-b861-cb75f25cfb23.png)

# Actualización de áreas de trabajo
Después de publicar la aplicación, se da cuenta de que quiere realizar actualizaciones en el área de trabajo.
Para llevar a cabo esta tarea, vuelva al área de trabajo y realice las actualizaciones necesarias en los informes o paneles. El área de trabajo actúa como área de almacenamiento provisional en la que puede efectuar cualquier cambio, pero no se agregará a la aplicación hasta que seleccione Actualizar aplicación en la esquina superior derecha de la cinta (donde anteriormente seleccionó Publicar aplicación). Las actualizaciones de conjuntos de datos y de flujos de datos se actualizan inmediatamente. Cuando decida actualizar la aplicación, puede realizar cambios en las pestañas Configuración, Navegación y Permisos y, cuando esté listo, seleccione el botón Actualizar aplicación.

![image](https://user-images.githubusercontent.com/11634026/183419469-998937dc-46c5-401b-9235-268481b8be75.png)

![image](https://user-images.githubusercontent.com/11634026/183419491-a0d47876-514b-4bd7-90ad-860e9bbb9d9f.png)

# Supervisión del uso y el rendimiento

Es fundamental conocer el uso y el rendimiento del área de trabajo por las razones siguientes:

* Centra los esfuerzos en la mejora. Si sabe dónde se experimenta el peor rendimiento, puede concentrar sus esfuerzos de mejora en esas áreas.

* Cuantifica el impacto de los informes. _**Las métricas de uso ayudan a determinar la eficacia de los informes**_.

Estas métricas de rendimiento y de uso son características que se pueden usar en un área de trabajo. Gracias a ellas, puede ver quién usa sus informes, qué acciones se realizan en los informes y qué problemas de rendimiento existen.

## Configuración y vista de informes de métricas de uso

> Los informes de métricas de uso están disponibles para los usuarios de Power BI Pro y solo pueden acceder a ellos los usuarios con los tipos de roles de _**Administrador, Miembro o Colaborador**_.

Para ver los informes de métricas de uso, vaya al área de trabajo pertinente. Busque el informe o el panel cuyas métricas de uso quiere ver. Por ejemplo, si quiere ver el informe de métricas de uso de los datos de ventas, seleccione el botón de puntos suspensivos (…) y, luego, elija Ver informe de métricas de uso en el menú desplegable.

![image](https://user-images.githubusercontent.com/11634026/184983622-fd96bb2d-db07-4de9-83b0-baa798b984f6.png)

Cuando el informe de métricas de uso esté listo para su visualización, recibirá un mensaje que le indicará que vaya a un panel. En la pestaña Uso de informes, puede ver detalles como los siguientes:

* _**Gráficos de Viewers per day (Visores al día), Unique viewers per day (Visores únicos al día)**_, que no incluye a los usuarios que vuelven a los mismos informes varias veces, y _**Shares per day (Recursos compartidos al día)**_.

* Tarjetas de indicador clave de rendimiento de _**Número total de vistas, Total Viewers (Número total de visores) y Total Shares (Total de recursos compartidos)**_.

* _**Total views and shares ranking (Clasificación por número total de vistas y recursos compartidos)**_ (compara el comportamiento del informe con el de otros informes de la aplicación).

*_** Views by Users (Vistas por usuarios)**_ (incluye detalles sobre cada usuario específico que vio el panel).

También puede filtrar por el método de distribución del informe (por ejemplo, mediante uso compartido o directamente en el área de trabajo) y el tipo de plataforma (por ejemplo, móvil o web).

![image](https://user-images.githubusercontent.com/11634026/183419583-ec007164-5034-4e02-97fe-98b6d0ac22d8.png)

También puede ver las métricas de rendimiento en la pestaña Report performance (Rendimiento del informe), tal y como se muestra en la siguiente captura de pantalla.

![image](https://user-images.githubusercontent.com/11634026/184983849-74117ef6-0b56-46ae-8ba8-15f1ee732790.png)

En la pestaña _**Report performance (Rendimiento del informe)**_, puede ver métricas como las siguientes:

* _**Typical opening time (Tiempo de apertura típico)**_: cuánto se tarda, en el percentil 50, en abrir el informe.

* _**Opening time trend (Tendencia de tiempo de apertura)**_: cómo cambia el tiempo de apertura típico a lo largo del tiempo. Esta métrica puede indicar cómo funciona el informe a medida que el número de usuarios comienza a crecer.

* _**Gráficos Daily/7-Day Performance (Rendimiento diario/en 7 días)**_: se resalta el rendimiento del 10 %, el 50 % y el 90 % de las acciones de apertura de informes a diario y durante un período de siete días.

* Se filtran por fecha, para que puede ver cómo cambia el rendimiento según el día.

# Recomendación de una estrategia de ciclo de vida de desarrollo
El proceso de desarrollo es iterativo; normalmente, es necesario crear una solución inicial, probarla en un entorno diferente, volver atrás para realizar revisiones según sea necesario y, por último, lanzar un producto final. Este proceso se conoce como ciclo de vida de desarrollo. Puede tener lugar de muchas maneras diferentes y en entornos distintos.

## Canalización de implementación (Premium)
La característica de canalización de implementación de Power BI administra el contenido de los paneles, los informes y los conjuntos de datos entre distintos entornos del ciclo de vida de desarrollo. Con esta característica, puede desarrollar y probar el contenido de Power BI en una ubicación centralizada y optimizar el proceso antes de implementar el contenido final en los usuarios. _**Esta característica de Power BI Premium requiere que sea administrador de capacidades**_.

Estas son las ventajas de usar la canalización de implementación:

* _**Mayor productividad**_: mediante esta característica, puede reutilizar canalizaciones de implementación anteriores asegurándose de que los esfuerzos no se dupliquen.

* _**Entrega de contenido más rápida**_: el desarrollo de informes se vuelve más simplificado, lo que significa que tarda menos en llegar a producción.

* _**Menor intervención humana requerida**_: al tener la posibilidad de reutilizar las canalizaciones de implementación, existe una menor posibilidad de que se produzca un error al trasladar contenido de un entorno a otro.

## Entornos de desarrollo
Normalmente, el desarrollo y la colaboración se producen en fases diferentes. Los informes y los paneles se integran y se recorren en iteración en una serie de fases controladas, o entornos, donde se realizan varias tareas.

* _**Desarrollo**_: lugar en el que los desarrolladores de paneles o modeladores de datos pueden crear contenido con otros desarrolladores. Esta fase es la primera de la canalización de implementación.

* _**Prueba**_: fase en la que un pequeño grupo de usuarios y evaluadores de aceptación de usuarios pueden ver y revisar nuevos informes, proporcionar comentarios y probar los informes con conjuntos de datos más grandes en busca de errores e incoherencias en los datos antes de que pasen a producción.

* _**Producción**_: fase en la que un público más amplio de usuarios puede usar informes probados que sean confiables y precisos. Se trata de la fase final de la canalización de implementación.

## Fase de pruebas
Después de colaborar con los equipos y de crear un informe preparado para pruebas, ya puede pasar a la fase de pruebas. Seleccione _**Implementación para pruebas**_, lo que creará un área de trabajo. De forma predeterminada, esta área de trabajo tiene el mismo nombre que el área de trabajo inicial, pero con el sufijo [Test].
Las pruebas deben emular las condiciones que los objetos experimentarán una vez que se hayan implementado para los usuarios. 
_**Por lo tanto, Power BI permite cambiar el origen de datos que se usa durante las pruebas.**_

![image](https://user-images.githubusercontent.com/11634026/184984776-1325a131-0722-411f-acf6-eaf5871f6706.png)

En la ventana Configuración resultante, seleccione el conjunto de datos correcto. 

> Para llevar a cabo esta tarea, _**cree parámetros en los parámetros de Power Query o agregue una nueva regla**_.

## Fase de producción
Está a punto de completar la canalización, que pasa del desarrollo a las pruebas y, finalmente, a la producción. 
En esta fase, _**debe crear una regla de origen de datos para asegurarse de usar los datos de producción**_.

Después de realizar una actualización del conjunto de datos, el área de trabajo de producción estará lista. Puede empaquetar el área de trabajo como una aplicación, que estará disponible para los usuarios.

![image](https://user-images.githubusercontent.com/11634026/184985024-c02f83d4-cb50-4621-9c44-e902549bcd83.png)

# Operaciones adicionales en la canalización de desarrollo
Ha creado una canalización de implementación y ha empezado a colaborar con otros desarrolladores de informes. Recibe una notificación de que uno de los otros desarrolladores ha modificado un informe. Para ver los cambios de este informe, seleccione el botón _**Comparar**_.

![image](https://user-images.githubusercontent.com/11634026/184985091-8e862a27-d955-4c78-bd15-574abd0197df.png)

La diferencia se registra normalmente como objetos agregados o quitados. Si decide que los cambios no se deben implementar en la siguiente fase, puede optar por omitir los cambios.

Utilice con cautela esta herramienta. _**Los informes dependen de sus conjuntos de datos**_. Si un conjunto de datos ha cambiado, pero no se implementa con un informe asociado, el informe no se comportará correctamente.

> _**Se recomienda usar canalizaciones de implementación en el servicio Power BI**_. Esta herramienta garantiza que se optimice el ciclo de vida de desarrollo y asegura que se pueda crear una ubicación centralizada para colaborar, realizar un seguimiento e implementar los informes.

# Solución de problemas de datos mediante la visualización de su linaje
La característica de vista de Linaje de Power BI permite actualizar rápidamente los conjuntos de datos y ver las relaciones entre los artefactos de un área de trabajo y sus dependencias externas.

## Linaje de datos
_**Linaje de datos hace referencia a la ruta de acceso que siguen los datos del origen de datos al destino.**_

La característica de vista de Linaje de Power BI es fundamental porque:

* Simplifica el proceso de solución de problemas, ya que puede ver la ruta de acceso de los datos desde el origen hasta el destino y determinar los puntos críticos y los cuellos de botella.

* Permite administrar las áreas de trabajo y observar la manera en que un único cambio en un conjunto de datos afecta a los informes y los paneles.

* Ahorra tiempo al facilitar la tarea de identificar los informes y los paneles que no se han actualizado.

> La vista de Linaje solo es accesible para los roles de _**Administrador, Colaborador y Miembro**_. Además, requiere una licencia de Power BI Pro y solo está disponible para las áreas de trabajo de la aplicación.

![image](https://user-images.githubusercontent.com/11634026/183419660-6a185978-a0c4-478d-ae8e-8956f67b8720.png)

En esta vista se muestran todos los artefactos del área de trabajo. Entre los artefactos se incluyen orígenes de datos, conjuntos de datos y flujos de datos, informes y paneles. Cada tarjeta representa un artefacto y las flechas entre estas tarjetas representan el flujo de los datos o la relación entre los distintos artefactos.

Puede ver el impacto de este conjunto de datos en todas las áreas de trabajo. Al seleccionar el icono de la ventana de superposición de la esquina inferior derecha de una tarjeta de conjunto de datos, puede determinar el análisis de impacto del conjunto de datos.

![image](https://user-images.githubusercontent.com/11634026/184985837-1494af7a-b60a-420e-884a-7536a5efc4e1.png)

![image](https://user-images.githubusercontent.com/11634026/184985849-e8b2a282-e160-4fe3-9338-c49b8bd6063a.png)

# Configuración de la protección de datos
A medida que las empresas crecen, también lo hacen sus datos. A menudo, deben aplicarse requisitos y regulaciones estrictos para asegurarse de que estos datos confidenciales sean seguros. Power BI proporciona varias opciones diferentes para ayudarle a realizar esta tarea:

* Use las etiquetas de confidencialidad de Microsoft para etiquetar paneles, informes, conjuntos de datos y flujos de datos con la misma taxonomía que se usa para clasificar y proteger archivos en Microsoft 365.

* Agregue más medidas de protección, como el cifrado y las marcas de agua al exportar los datos.

* Use Microsoft Cloud App Security para supervisar e investigar actividades en Power BI.

## Etiquetas de confidencialidad
_**Las etiquetas de confidencialidad especifican los datos que se pueden exportar.**_ Estas etiquetas se configuran externamente para Power BI, que permite usarlas de forma rápida en los informes y paneles. _**Estas etiquetas permiten definir y proteger el contenido, incluso fuera de Power BI**_.

![image](https://user-images.githubusercontent.com/11634026/183419709-09b6e2f5-e83f-4a98-829a-9322fbd39f8e.png)

![image](https://user-images.githubusercontent.com/11634026/183419748-793856f0-99f0-4238-9cd1-2a2ed30d676c.png)

# References

• DA-100 Create and manage Workspaces in Power BI

https://docs.microsoft.com/en-us/learn/modules/create-manage-workspaces-power-bi/