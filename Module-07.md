# Trazar un diseño de informe
El diseño de página de los informes que cree en Power BI Desktop probablemente dependerá de los requisitos empresariales, del contexto de los datos subyacentes y de los requisitos del resultado.

![image](https://user-images.githubusercontent.com/11634026/183410093-06fee743-d893-42a4-aaa6-8af479868c1e.png)

## Procedimientos recomendados para el diseño de informes

* Dibuje un boceto del diseño del informe. Esto le ayudará a hacerse una idea del aspecto que tendrá y le evitará dedicarle mucho tiempo a diseñarlo físicamente. 
También puede dibujar varios bocetos, probar ideas diferentes en ellos y analizar estas ideas con su equipo para ayudarle a elegir el mejor diseño.

* Céntrese en la información más importante. Resalte las partes principales del informe con un color llamativo o un icono de resumen para que destaquen y para dirigir la atención de los usuarios a las métricas clave.

* Seleccione el fondo adecuado para el contexto del informe. Un fondo blanco puede hacer que el informe tenga una apariencia limpia y profesional, mientras que un fondo negro puede dirigir la atención a los elementos resaltados y coloridos del informe. El uso de imágenes de fondo puede agregar interés visual.

En la imagen siguiente se muestra un diseño de informe mal realizado que conviene debe evitar.

![image](https://user-images.githubusercontent.com/11634026/183410139-3e0624b6-a914-43e3-a713-71fbc2dbecf1.png)

## Página del informe
Usted y los usuarios de los informes pueden ver los informes en pantallas con diferentes tamaños y relaciones de aspecto.

![image](https://user-images.githubusercontent.com/11634026/183965157-b0dcc94d-b67a-402e-aad4-db8e43928fc7.png)

Para acceder a la configuración de la página, seleccione el espacio en blanco en el lienzo del informe para abrir el panel Formato.

![image](https://user-images.githubusercontent.com/11634026/183965224-1fdb380c-5c3e-4165-b0c2-70d4bc92dea2.png)

## Objetos visuales
Es posible que quiera usar una combinación de objetos visuales en el informe, como tarjetas, gráficos, tablas, segmentaciones, etc. Es importante usar el número correcto de objetos visuales en una página y, luego, ajustar su tamaño y colocarlos estratégicamente.

## Número de objetos visuales
Tenga en cuenta el número de objetos visuales (incluidas las segmentaciones) que quiere usar en cada página del informe. El uso de más objetos visuales puede tener un efecto opuesto al que intenta conseguir. Un mayor número de objetos visuales puede hacer que el informe parezca abarrotado y que los usuarios se vean abrumados porque no saben dónde centrar la atención. Además, los objetos visuales son un factor clave del rendimiento del informe, ya que contribuyen a los problemas de rendimiento. Cuantos menos objetos visuales use, mejor será el rendimiento.
Es mejor limitar el número de objetos visuales que se usa en una página. Examine cada objeto visual y pregúntese si es necesario. Si un objeto visual no agrega valor para el público, no debería usarlo en el informe.
En lugar de usar varios objetos visuales, puede proporcionar la información de otras formas, como páginas de obtención de detalles e información sobre herramientas de la página del informe.

## Colocación de objetos visuales
Se recomienda colocar el objeto visual más importante en la esquina superior izquierda del informe, ya que los usuarios del informe probablemente van a leer de izquierda a derecha y de arriba abajo. También es posible que quiera colocar el logotipo de la organización en esta área o cerca de ella. Luego puede organizar los demás objetos visuales en consecuencia.

## Tamaño de los objetos visuales
Al agregar un objeto visual a un informe, Power BI determina su tamaño de forma predeterminada. Puede cambiar el tamaño del objeto visual para asegurarse de que presenta la información mostrada de forma óptima.

## Interacción de objetos visuales
Los objetos visuales que se agregan al informe interactúan entre sí. Por ejemplo, si selecciona un elemento de un objeto visual, como una categoría de producto, los demás objetos visuales se actualizan en relación con ese elemento: podrían resaltar o filtrar los datos específicos que muestran. 

## Jerarquías de los objetos visuales
Es probable que tenga varias jerarquías en los datos, así que debe tener en cuenta cómo afectan estas jerarquías a la manera en que se muestran los datos en los objetos visuales y a la experiencia de navegación de los usuarios del informe.

# Elección de una visualización efectiva
Power BI Desktop ofrece una serie de opciones de visualización integradas que están disponibles directamente desde el panel Visualizaciones. Al seleccionar los campos que quiere mostrar en una visualización, puede experimentar con todos los tipos de visualización diferentes para encontrar el que mejor se adapte a sus necesidades. Si no puede encontrar un objeto visual que satisfaga sus necesidades, puede descargar otros desde _**Microsoft AppSource**_, o bien importar objetos visuales personalizados propios.
En función del tipo de datos de los campos seleccionados, puede que una o varias visualizaciones no sean adecuadas. Por ejemplo, los datos geográficos no se mostrarán correctamente como una visualización de gráfico de embudo o gráfico de líneas.

![image](https://user-images.githubusercontent.com/11634026/183410174-40b9cc3b-fd38-4673-86f9-0fa6fc10524d.png)

## Visualizaciones de tabla y matriz
La _**Tabla**_ es una cuadrícula que contiene datos relacionados en una serie lógica de filas y columnas. La tabla admite dos dimensiones y también puede contener encabezados y una fila para los totales.

![image](https://user-images.githubusercontent.com/11634026/184102213-5a3ddae4-4d30-44b4-a0b6-51388c4d52d8.png)

La visualización _**Matriz**_ es similar a la de tabla, pero permite seleccionar uno o más elementos (filas, columnas, valores) en la matriz para resaltar otros objetos visuales en la página del informe.

![image](https://user-images.githubusercontent.com/11634026/184102246-40ae8586-f2cf-45f3-8dc6-f984cb5a498a.png)

## Gráficos de barras y de columnas
Power BI Desktop tiene una variedad de visualizaciones de gráficos de barras y columnas que presentan datos específicos en distintas categorías en un formato apilado o agrupado. El formato apilado apilará unos elementos de información sobre otros.

![image](https://user-images.githubusercontent.com/11634026/184102322-e1eece4f-d9ea-4ddf-acff-f122da99b0a0.png)

## Gráficos de líneas y de área
Las visualizaciones de gráfico de líneas y gráfico de área _**son útiles para ayudarle a presentar tendencias a lo largo del tiempo**_. El gráfico de área básico se basa en el gráfico de líneas, y el área entre el eje y la línea está rellenada. La diferencia principal entre estos dos tipos de gráficos es que el gráfico de áreas resalta la magnitud del cambio en el tiempo.

![image](https://user-images.githubusercontent.com/11634026/184102390-2704a526-d293-4ce5-8e69-6173dc0c7ef9.png)

## Gráfico circular, gráfico de anillos y Treemap
Las visualizaciones de gráfico circular, gráfico de anillos y Treemap _**muestran la relación de las partes con el todo mediante la división de los datos en segmentos**_. Desde la perspectiva del análisis de datos, estos gráficos no son útiles porque la interpretación de los datos que presentan puede ser complicada. Pero estos gráficos se suelen usar por motivos estéticos debido a los segmentos multicolor que muestran. _**Son más adecuados para ilustrar porcentajes, como las cinco ventas principales por producto o país**_, o bien cualquier otra categoría disponible.

El gráfico circular es un círculo sólido, mientras que el gráfico de anillos tiene un centro que está en blanco y deja espacio para una etiqueta o un icono.

![image](https://user-images.githubusercontent.com/11634026/184102572-d9f36269-b6cb-4aea-aa63-669ecc15dcfd.png)

> _**Al usar gráficos circulares, gráficos de anillos y Treemap, intente evitar presentar demasiadas categorías, porque se generan segmentos finos (o rectángulos) que no proporcionan ningún valor añadido al usuario. Si tiene que presentar todas las categorías del conjunto de datos, es mejor usar otro tipo de objeto visual, como un gráfico de columnas.**_

Para presentar los datos, los gráficos circulares y los de anillos los dividen en segmentos, mientras que la visualización _**Treemap muestra los datos como un conjunto de rectángulos anidados**_. Cada nivel de la jerarquía se representa mediante un rectángulo de color (rama) que contiene rectángulos más pequeños (hojas). El espacio dentro de cada rectángulo se asigna en función del valor que se mide. _**Los rectángulos se organizan por tamaño desde la esquina superior izquierda (el más grande) a la esquina inferior derecha (el más pequeño).**_

![image](https://user-images.githubusercontent.com/11634026/184102655-33a425c3-aeae-47cc-99e5-7477773779c9.png)

_**Treemap**_ es idóneo para visualizar lo siguiente:

* _**Grandes cantidades de datos jerárquicos cuando un gráfico de barras no puede controlar de manera eficaz el gran número de valores**_.

* Las proporciones entre las partes y el todo.

* El patrón de distribución de la medida en cada nivel de categorías de la jerarquía.

* Atributos, mediante codificación del color y del tamaño.

* Detectar patrones, valores atípicos, colaboradores más importantes y excepciones.

## Gráficos combinados
La visualización de gráfico combinado es una combinación de un gráfico de columnas y un gráfico de líneas que puede tener uno o dos ejes Y. La combinación de los dos gráficos en uno permite:

* _**Comparar varias medidas con distintos intervalos de valores**_.

* Ilustrar la correlación entre dos medidas en un solo objeto visual.

* Identificar si una medida cumple el destino definido por otra.

* Conservar espacio en la página del informe.

![image](https://user-images.githubusercontent.com/11634026/184102861-6f919bb7-dd0c-47cd-97e0-b00694a8b4e8.png)

## Visualización de tarjeta
La visualización de tarjeta _**muestra un solo valor**_: un único punto de datos. 
Este tipo de visualización es idóneo para mostrar estadísticas importantes de las que quiere realizar el seguimiento en el panel o informe de Power BI, como el valor total, las ventas del año actual o el cambio de año a año.

![image](https://user-images.githubusercontent.com/11634026/184102920-d28f904b-b81d-415a-afee-317e184d13f0.png)

## Visualización de embudo
La visualización de embudo muestra un proceso lineal con fases conectadas secuenciales, donde los elementos fluyen secuencialmente de una fase a la siguiente.
Los gráficos de embudo suelen verse en contextos empresariales o de ventas. Por ejemplo, son útiles para representar un flujo de trabajo, como el paso de un cliente potencial a un posible interesado, a través de una propuesta y una venta.

![image](https://user-images.githubusercontent.com/11634026/184102988-54684a97-9c54-4e97-9889-55b36aaa1ad9.png)

Los gráficos de embudo son opciones excelentes en los contextos siguientes:

* Cuando los datos son secuenciales y pasan por al menos cuatro fases.

* Cuando se espera que el número de elementos de la primera fase sea mayor que el de la última.

* Para calcular un resultado potencial (ingresos, ventas, ofertas, etc.) por fases.

* Para calcular y realizar el seguimiento de tasas de conversión y retención.

* Para mostrar cuellos de botella en un proceso lineal.

## Gráfico de medidor
Un gráfico de medidor radial tiene un arco circular y muestra un único valor que _**mide el progreso hacia un objetivo o destino**_.
El valor al final del arco representa el valor máximo predeterminado, que siempre será el doble del valor real. Para crear un objeto visual realista, siempre debe especificar cada uno de los valores. Puede realizar esta tarea si coloca el campo correcto que contiene una cantidad en los campos Valor de destino, Valor mínimo y Valor máximo del panel Visualización.
El sombreado del arco representa el progreso hacia ese destino. El valor dentro del arco representa el valor del progreso. Power BI distribuye todos los valores posibles de manera uniforme a lo largo del arco, desde el valor mínimo (en el extremo izquierdo) al máximo (en el extremo derecho).

![image](https://user-images.githubusercontent.com/11634026/184103212-c09f687b-8f08-4ccd-9c4a-d08c2da786a6.png)

Los medidores radiales se pueden usar para mostrar el progreso que se realiza hacia un objetivo o destino, o bien pueden mostrar el estado de una única medida. Pero los medidores radiales _**ocupan mucho espacio en comparación con las conclusiones que proporcionan**_. Es más eficaz usar un par de medidores con un minigráfico para que los usuarios puedan ver la tendencia y saber qué hacer con ella.

## Visualización de cascada
La visualización de cascada (también conocida como gráfico de puente) muestra un total acumulado a medida que se suman o restan valores, lo que _**resulta útil para mostrar una serie de cambios positivos y negativos**_. El gráfico se compone de columnas con codificación de colores, para que pueda identificar rápidamente los aumentos y las disminuciones. Las columnas de valores iniciales y finales suelen comenzar en el eje horizontal, mientras que los valores intermedios son columnas flotantes.

![image](https://user-images.githubusercontent.com/11634026/184103339-6e22da39-1ce1-41da-a64d-03f3de806e15.png)

Los gráficos de cascada se pueden usar para:

* Visualizar cambios a lo largo del tiempo o entre distintas categorías.

* Auditar los cambios más importantes que contribuyen al valor total.

* Trazar el beneficio anual de la organización mediante la representación de varias fuentes de ingresos para ayudar a determinar el beneficio total (o las pérdidas).

* Ilustrar la plantilla inicial y final de la organización en un año.

* Visualizar cuánto dinero ingresa y gasta cada mes, y el saldo de la cuenta.

## Gráfico de dispersión
_**La visualización de gráfico de dispersión es efectiva cuando se compara un gran número de puntos de datos sin tener en cuenta el tiempo**_. El gráfico de dispersión tiene dos ejes de valores para mostrar: un conjunto de datos numéricos a lo largo de un eje horizontal y otro conjunto de valores numéricos a lo largo de un eje vertical. El gráfico muestra puntos en la intersección de un valor numérico X e Y, y combina estos valores en puntos de datos únicos. Estos puntos de datos pueden estar distribuidos de manera uniforme o desigual por el eje horizontal, en función de los datos. Puede establecer el número de puntos de datos, hasta un _**máximo de 10 000**_.

Es posible que quiera usar un gráfico de dispersión en lugar de uno de líneas, ya que le permite cambiar la escala del eje horizontal. Los gráficos de dispersión también permiten:

* _**Mostrar relaciones entre dos valores numéricos**_.

* Trazar dos grupos de números como una serie de coordenadas x e y.

* Convertir el eje horizontal en una escala logarítmica.

* _**Mostrar los datos de hojas de cálculo que incluyen pares o conjuntos de valores agrupados**_.

* _**Mostrar patrones en grandes conjuntos de datos, por ejemplo, mediante la representación de tendencias lineales o no lineales, clústeres y valores atípicos**_.

* _**Comparar grandes número de puntos de datos sin tener en cuenta el tiempo**_. Cuanto más datos incluya en un gráfico de dispersión, mejores comparaciones podrá realizar.

![image](https://user-images.githubusercontent.com/11634026/184103543-5f9a87c8-cfba-4f5b-bfa5-006f247a6aa8.png)

## Mapas
Power BI se integra con Bing Maps para proporcionar coordenadas de mapa predeterminadas (un proceso denominado geocodificación), para que puede crear mapas. Al combinarse, usan algoritmos para identificar la ubicación correcta; pero en ocasiones se trata de la mejor aproximación.

Para asociar información cuantitativa y de categorías con ubicaciones espaciales, se usa un mapa básico (de burbuja). Este tipo de objeto visual de mapa muestra ubicaciones geográficas precisas de los puntos de datos de un mapa, como se muestra en la imagen siguiente. En un mapa de relleno se usa sombreado, tonalidades o patrones para mostrar la diferencia proporcional de un valor en una región geográfica. Del mismo modo, en los mapas de formas se usan colores para mostrar comparaciones relativas de regiones geográficas. También puede usar un mapa ArcGIS para mostrar información gráfica de forma más interactiva.

![image](https://user-images.githubusercontent.com/11634026/184103709-81c6703f-d8fd-487c-9b60-cd6ed6e0e27a.png)

## Visualización de segmentación
La visualización de segmentación es un gráfico independiente que se puede usar para filtrar otros objetos visuales de la página. Las segmentaciones proporcionan un método más avanzado y personalizado de filtrado, en comparación con el panel Filtros, que es adecuado para las operaciones de filtrado más básicas.

Las segmentaciones adoptan muchos formatos diferentes, entre los que se incluyen los de lista, lista desplegable y botones, y se les puede dar formato para permitir la selección de uno, varios o todos los valores disponibles.

Las segmentaciones son idóneas para:

* Visualizar filtros importantes o que se usan con frecuencia en el lienzo del informe para facilitar el acceso.

* Simplificar la capacidad de ver el estado de filtrado actual sin tener que abrir una lista desplegable.

* Filtrar por columnas innecesarias y ocultas en las tablas de datos.

* Crear informes más específicos mediante la colocación de segmentaciones junto a objetos visuales importantes.

> _**El uso de una segmentación establecida en un formato desplegable aplazará las consultas que se envían al conjunto de datos y puede ayudar a mejorar el rendimiento.**_

## Visualización de Preguntas y respuestas
La visualización Preguntas y respuestas permite formular preguntas en lenguaje natural y obtener respuestas en forma de un objeto visual. Esta capacidad de hacer preguntas es valiosa para los consumidores y para usted, el autor del informe. Este tipo de visualización puede ayudarle a crear objetos visuales en el informe y también se puede usar como una herramienta para que los consumidores obtengan respuestas con rapidez.

La visualización de Preguntas y respuestas consta de los cuatro componentes principales siguientes:

* El cuadro de pregunta, donde los usuarios escriben su pregunta y se muestran sugerencias para ayudarles a completarla.

* Una lista rellenada previamente de preguntas sugeridas.

* Un icono que los usuarios pueden seleccionar para convertir el objeto visual Preguntas y respuestas en un objeto visual estándar.

* Un icono que los usuarios pueden seleccionar para abrir las herramientas de Preguntas y respuestas, que permite a los diseñadores configurar el motor de lenguaje natural subyacente. Al escribir consultas en lenguaje natural con Preguntas y respuestas de Power BI puede especificar el tipo de objeto visual en la consulta. En el ejemplo siguiente se muestra cómo implementar Ventas netas por país.

![image](https://user-images.githubusercontent.com/11634026/184104426-45694e3d-f399-468d-903a-eb6533d2784b.png)

# Adición de elementos de visualización a los informes

![image](https://user-images.githubusercontent.com/11634026/183410211-5ec44d9e-8114-43ee-b370-a8a3688ba05b.png)

En Power BI Desktop, cada objeto visual se representa mediante un icono en el panel Visualizaciones. Entre los tipos de objetos visuales disponibles se incluyen gráficos, mapas, tarjetas, una tabla, una matriz y muchos más.

# Importación de un objeto visual personalizado
Además de las visualizaciones integradas en Power BI Desktop, cientos de desarrolladores han creado una gran variedad de objetos visuales entre los que puede elegir. Si tiene en mente un objeto visual concreto, es probable que lo encuentre en _**Marketplace**_. Si no lo puede encontrar, Power BI le permite crear uno propio.
Los objetos visuales personalizados que están disponibles en _**Microsoft AppSource**_ son creados por Microsoft y asociados de Microsoft. Algunos de estos objetos visuales personalizados están certificados y otros no. El estado certificado significa que el objeto visual cumple los requisitos de código del equipo de Microsoft Power BI; el código del objeto visual se prueba para comprobar que no accede a recursos o servicios externos, y que sigue instrucciones y patrones de codificación seguros. El proceso de certificación es opcional, lo que significa que un objeto visual sin certificar no necesariamente carece de seguridad.

![image](https://user-images.githubusercontent.com/11634026/183410252-f3f90e08-3bfc-417a-8d6e-97e81e8a469c.png)

# Adición de un objeto visual de R o Python
Si usa el lenguaje de programación R o Python, puede utilizarlos para visualizar los datos en Power BI Desktop. Power BI Desktop tiene una opción de visualización integrada para R y Python a la que puede acceder en el panel Visualizaciones y el proceso para crear estos objetos visuales es casi el mismo. También puede importar un objeto visual de R o Python personalizado desde Microsoft AppSource.

> _**Si decide utilizar un objeto visual de R o Python, y quiere actualizar los datos en el servicio Power BI, tendrá que usar una puerta de enlace personal.**_

![image](https://user-images.githubusercontent.com/11634026/183410280-6e536d30-8c55-4bbd-9d11-bdeb3e9bc7fc.png)

# Formato y configuración de visualizaciones
Power BI Desktop ofrece diversas opciones para personalizar el aspecto de las visualizaciones seleccionadas, como los colores y el formato del texto que contienen. Debe dedicar tiempo a explorar las opciones para determinar qué impacto tienen en un objeto visual.

![image](https://user-images.githubusercontent.com/11634026/183410308-13183cc2-472d-4b56-92ab-0331ec20dd1a.png)

Las opciones de formato disponibles dependerán del tipo de visualización que haya seleccionado.
Entre las opciones de formato comunes se incluyen Título, Fondo y Borde.

En la sección _**Título**_ puede agregar un título al objeto visual, si no tiene uno, o bien editarlo, si ya tiene uno. El objetivo del título es describir con claridad qué datos se presentan en el objeto visual. Para dar formato al título puede cambiar el texto, el tamaño del texto, la fuente, el color, el fondo y la alineación. En la sección siguiente se muestra un ejemplo de personalización de un título.

En la sección _**Fondo**_ puede establecer cualquier color o imagen como fondo para el objeto visual. Si piensa usar una imagen como fondo, intente seleccionar una que no tenga líneas o formas que dificulten la lectura de los datos para el usuario. Es mejor mantener un fondo blanco para que los datos presentados se puedan ver con claridad. En la sección siguiente se muestra un ejemplo de personalización de un fondo.

En la sección _**Borde**_, puede establecer un borde alrededor del objeto visual para aislarlo de otros elementos del lienzo, lo que facilita la lectura y comprensión de los datos para el usuario. Puede cambiar el color del borde y el radio para que sean coherentes con la combinación de colores.

## Información sobre herramientas
El uso de la información sobre herramientas es una forma inteligente de proporcionar más información contextual y detalles a los puntos de datos de un objeto visual. Al agregar un objeto visual, la información sobre herramientas predeterminada muestra el valor y la categoría del punto de datos, pero puede personalizar esta información para que se adapte a sus necesidades. Por ejemplo, es posible que quiera proporcionar a los usuarios del informe información y contexto adicionales, o bien especificar más puntos de datos que quiera que los usuarios vean al mantener el mouse sobre el objeto visual.

![image](https://user-images.githubusercontent.com/11634026/184105512-b9f0415e-2883-423f-95bf-5a1aed0870b7.png)

Otra forma de usar la información sobre herramientas es para mostrar información gráfica. (_**ToolTips**_)

![image](https://user-images.githubusercontent.com/11634026/184105638-32063f84-7a2e-43ab-8473-d474c12b31a6.png)

# Uso de interacciones básicas
En Power BI Desktop, los informes son dinámicos. Al hacer una selección en un solo objeto visual del informe, otros objetos visuales podrían cambiar para reflejar esa selección. Del mismo modo, si hay jerarquías en los datos, puede moverse hacia arriba y hacia abajo en la jerarquía para ver los datos en diferentes niveles.

## Visualización de interacciones

Cuando existen varios objetos visuales en la misma página del informe, todos ellos interactúan entre sí. Por ese motivo, debe familiarizarse con estas interacciones para ver cómo cambia el informe.

![image](https://user-images.githubusercontent.com/11634026/183410333-3e368971-60ce-4c69-accf-ca814ac60457.png)

## Uso de jerarquías
Una jerarquía es una estructura en la que los grupos se clasifican uno encima de otro de acuerdo con un estado específico.
En lo que respecta a las fechas, Power BI crea las jerarquías automáticamente. Al seleccionar la jerarquía en el panel Campos, se agregará la jerarquía de fechas al apartado Eje en el panel Visualizaciones y se creará un objeto visual en blanco listo para agregar campos adicionales. Los iconos de jerarquía se colocan encima del objeto visual.

![image](https://user-images.githubusercontent.com/11634026/183972217-7be31ab4-73e3-4474-8644-9b85b35c89b6.png)

Cuando agrega otro campo al objeto visual, este se convierte en un recurso útil y puede usar los iconos de jerarquía para navegar por la jerarquía.

En la imagen, el campo Ventas brutas se ha agregado al objeto visual y puede ver los datos en el nivel más alto (año). Después, si selecciona el botón _**Expandir todo un nivel en la jerarquía**_, la jerarquía se amplía un nivel (trimestre). Si volviera a seleccionar ese botón, el objeto visual se actualizaría para mostrar el siguiente nivel inferior en la jerarquía (mes), y así sucesivamente.

![image](https://user-images.githubusercontent.com/11634026/183972606-3c6161fe-b659-4abd-a591-bb8087be8b58.png)

Otra opción de navegación es el botón _**Ir al siguiente nivel de la jerarquía**_. Después de seleccionar cualquiera de las opciones de jerarquía, seleccione el botón _**Resumir**_ para retroceder a un nivel superior en la jerarquía.

## Edición de interacciones
Puede usar controles de interacción de los objetos visuales para personalizar el impacto de las visualizaciones en la página del informe, en otras palabras, para filtrarlas y resaltarlas.
Por ejemplo, al seleccionar un elemento de un objeto visual, los otros objetos visuales se actualizan para mostrar los datos de ese elemento; _**pueden resaltar o filtrar los datos seleccionados**_. Puede evitar que esto suceda o cambiar una acción de resaltado a una acción de filtrado y viceversa. Por lo tanto, tiene la capacidad de determinar qué datos se muestran para una selección específica que ha realizado.
Para habilitar los controles de interacción de los objetos visuales, seleccione una visualización, vaya a la pestaña Formato de la cinta de opciones y seleccione Editar interacciones.

![image](https://user-images.githubusercontent.com/11634026/184092395-eafbb858-4230-47ab-858f-eb458c362dd2.png)

El botón _**Editar interacciones**_ se vuelve gris para mostrar que está habilitado, y los iconos _**Filtrar, Resaltar o Ninguno**_ se agregan al resto de visualizaciones de la página del informe.

Para cambiar la interacción de un objeto visual seleccionado, seleccione el icono de interacción requerido. Recuerde que la interacción aplicada se muestra en negrita.

* La interacción seleccionada tiene un filtrado cruzado porque el icono _**Filtrar**_ se muestra en negrita.

* Puede cambiar la interacción al resaltado cruzado si selecciona el icono _**Resaltado**_.

* Puede quitar todas las interacciones seleccionando el icono _**Ninguno**_.

_**Tenga en cuenta que el número de interacciones entre los objetos visuales afectará al rendimiento del informe**_. 
Para optimizar el rendimiento del informe, debe tener en cuenta las opciones de _**reducción de consultas**_ disponibles en Power BI Desktop. Tiene la opción de enviar menos consultas (lo que reducirá el consumo de ancho de banda de las consultas) si deshabilita el resaltado o el filtrado cruzados de forma predeterminada. 
También puede deshabilitar algunas interacciones que dan lugar a una experiencia deficiente si las consultas resultantes tardan mucho tiempo en ejecutarse.

## Obtención de detalles
Puede usar la característica _**Obtener detalles**_  para crear una página en el informe que se centre en una entidad específica, como un producto, una categoría o una región. Después, puede acceder a esta página al obtener detalles de los objetos visuales relacionados que están en otras páginas del informe. La información que se muestra en la página de obtención de detalles será específica del elemento que seleccione en el objeto visual.

En este ejemplo, creará una página de obtención de detalles para la entidad Categoría del producto. 
Para empezar, cree una página en el informe y cambie su nombre a Página de detalles. En esa página, agregue un objeto visual para la entidad para la que quiere proporcionar la obtención de detalles (una tabla que muestra los datos de los campos Categoría, Subcategoría, País, Ventas brutas y Ventas netas).

![image](https://user-images.githubusercontent.com/11634026/184092865-72f7d5b3-bd9b-4f65-a7e5-2e508c82b1ba.png)

Después, desde la sección Valores del panel Visualizaciones, arrastre el campo (Nombre de la categoría) para el que quiere habilitar la obtención de detalles al apartado de filtros Obtener detalles.

![image](https://user-images.githubusercontent.com/11634026/184092894-cd398caf-1511-442f-b197-94b479b923e9.png)

Asegúrese de que la opción _**Mantener todos los filtros**_ esté activada de modo que se apliquen los mismos filtros en la página Detalles al obtener detalles de un objeto visual.

Power BI Desktop crea automáticamente un objeto visual de botón Atrás en la página. Este botón se crea con fines de navegación para que los usuarios del informe puedan volver a la página del informe en la que se encontraban.

![image](https://user-images.githubusercontent.com/11634026/184092958-765ec471-b016-40d3-973c-543302733a16.png)

## Obtención de detalles de varios informes
_**La característica Obtención de detalles de varios informes permite pasar contextualmente de un informe a otro en la misma área de trabajo o aplicación del servicio Power BI**_. Esta característica permite conectar dos o más informes que tienen contenido relacionado. 
También puede pasar contexto de filtro junto con esa conexión entre informes.

Para habilitar la característica Obtención de detalles de varios informes, primero debe validar los modelos de datos para los informes de origen y de destino. _**Aunque no es necesario que los esquemas de cada informe sean los mismos, ambos modelos de datos deben contener los campos que quiere pasar. Además, los nombres de los campos y los nombres de las tablas a las que pertenecen tienen que ser idénticos. Las cadenas deben coincidir, y distinguen mayúsculas de minúsculas. Si no son idénticas, debe actualizar el nombre del campo o de la tabla en el modelo subyacente.**_

Una vez validados los modelos de datos, debe habilitar la característica Obtención de detalles de varios informes en Power BI Desktop. Vaya a Archivo > Opciones y configuración > Opciones, desplácese hacia abajo en las opciones de Archivo actual y seleccione Configuración de informes. En la sección Obtención de detalles de varios informes, active la casilla Permitir a los objetos visuales de este informe utilizar los destinos de obtención de detalles de otros informes y seleccione Aceptar.

![image](https://user-images.githubusercontent.com/11634026/184093560-6d054f82-6bf8-43c7-a2b7-adb888d2b8df.png)

Una vez configurada la página de destino, vaya a la sección Obtención de detalles del panel Visualizaciones y establezca la opción Entre varios informes como activada. Después, arrastre los campos que quiera usar como destino de la obtención de detalles al apartado de filtros Obtener detalles. Para cada campo, seleccione si quiere permitir la obtención de detalles cuando el campo se usa como una categoría, o bien cuando se resume como una medida.

![image](https://user-images.githubusercontent.com/11634026/184093639-f3e3ddc1-e7df-491d-b5f0-ac0844503e5c.png)

Seleccione si quiere que la opción Mantener todos los filtros esté activada o desactivada para el objeto visual. 
Si no quiere que los filtros aplicados al objeto visual de origen se pasen al objeto visual de destino, desactive la opción.

De manera similar a que cuando crea una página de obtención de detalles para un único informe, Power BI Desktop agrega automáticamente un botón Atrás a la página de obtención de detalles de destino. A pesar de ello, en este caso, _**debe eliminar el botón Atrás porque solo funciona para la navegación dentro de un informe.**_

# Configuración del formato condicional
El formato condicional en Power BI Desktop permite especificar colores de celda personalizados (incluidos degradados de color) basados en valores de campo. También puede usar el formato condicional para representar valores de celda con barras de datos, iconos de KPI o vínculos web activos.
Es posible que quiera usar el formato condicional para resaltar o diferenciar los datos que se muestran en el objeto visual. Este enfoque le ayudará a usted y a otros usuarios a ver fácilmente información clave de los datos.

![image](https://user-images.githubusercontent.com/11634026/183410357-2387dbc8-d2fc-4fd3-944c-9685186650b8.png)

# Accesibilidad del informe
El diseño de un informe que ofrezca una experiencia accesible beneficia a todos los usuarios del informe, ya que garantiza que este tenga un diseño eficaz y que use un formato y una combinación de colores o un tema coherentes.
En general, cuando se usa Power BI con un lector de pantalla, se recomienda desactivar el modo de examen o exploración.
Para mejorar el proceso de creación de informes con lectores de pantalla, hay un menú contextual disponible. El menú permite mover campos del cuadro hacia arriba o hacia abajo por la lista Campos. El menú también permite mover campos a otros cuadros, como Leyenda, Valor, Múltiplos pequeños e Informaciones sobre herramientas.

![image](https://user-images.githubusercontent.com/11634026/183410442-6c3edb4c-07de-4b63-94fe-c897321adae7.png)

## Estándares de accesibilidad
Power BI está comprometido con los estándares de accesibilidad de las Directrices de accesibilidad a contenido web (WCAG).

Las Directrices de accesibilidad a contenido web (WCAG) ayudan a que el contenido web sea accesible para personas con discapacidades. Estos son los principios clave de las directrices:

* _**Perceptible**_: la información y los componentes de la interfaz de usuario se deben presentar a los usuarios en formas que puedan percibir.

* _**Ejecutable**_: los componentes de la interfaz de usuario y la navegación deben ser ejecutables.

* _**Comprensible**_: la información y el funcionamiento de la interfaz de usuario deben ser comprensibles.

## Características de accesibilidad
Las siguientes características de accesibilidad están integradas en Power BI Desktop, por lo que no es necesario realizar ninguna configuración en ese sentido:

* _**Navegación mediante teclado**_

* Compatibilidad con el lector de pantalla

* Vista de colores en contraste alto

* Modo de enfoque

* Presentación de tabla de datos

Entre las características de accesibilidad que es necesario configurar se incluyen:

* _**Texto alternativo**_: Para adaptarse a los usuarios de informes que usan lectores de pantalla, puede usar texto alternativo para describir la apariencia y la función de los objetos (como un objeto visual, una forma, etc.) de la página del informe. El texto alternativo ayuda a que los usuarios entiendan lo que está intentando comunicar con esos objetos, aunque no puedan verlos.
Si no quiere usar texto estático, puede usar medidas de Expresiones de análisis de datos (DAX) y formato condicional para crear texto alternativo dinámico. Luego, los lectores de pantalla llaman a valores específicos de los datos que un usuario del informe está viendo.

![image](https://user-images.githubusercontent.com/11634026/185503662-f4c106b6-3963-47dd-90e7-f6f7094c6dcb.png)

* _**Orden de tabulación**_: Para ayudar a los usuarios de teclado a navegar por el informe en un orden que coincida con el modo en que lo harían los usuarios visuales, puede establecer el orden de tabulación.
Para establecer el orden de tabulación, seleccione la pestaña Vista de la cinta y, luego el panel Selección. En el panel Selección que se muestra, use los botones de flecha para colocar los objetos en el orden correcto, o bien seleccione un objeto con el mouse y arrástrelo a la posición que quiera de la lista.

![image](https://user-images.githubusercontent.com/11634026/185503682-687abdfd-5906-42a0-896f-6302c29067da.png)

* _**Títulos y etiquetas**_: Para ayudar a todos los usuarios, debe proporcionar títulos claros, concisos y descriptivos para los objetos visuales y las páginas del informe. Evite el uso de acrónimos o jerga que los nuevos usuarios o los usuarios externos de la organización no vayan a entender.

![image](https://user-images.githubusercontent.com/11634026/183966579-5c8d40f4-528b-4d5f-92b6-55995b19f3c0.png)

* _**Marcadores**_: Se recomienda evitar el uso de color (incluido el formato condicional de características) como única forma de transmitir información. En su lugar, puede usar marcadores para transmitir series diferentes. En el caso de los objetos visuales de línea, área y combinado, así como de los objetos visuales de dispersión y burbuja, puede activar los marcadores y usar una forma diferente para cada línea.

![image](https://user-images.githubusercontent.com/11634026/185503752-85980093-7fa8-448c-97cd-5c99659339b1.png)

* _**Temas**_: Para que los informes sean aún más accesibles, asegúrese de que haya suficiente contraste entre el texto y los colores de fondo; la relación de contraste debe ser de al menos 4,5:1.

![image](https://user-images.githubusercontent.com/11634026/183410472-caf48209-215a-4e8c-a65a-63051cb310ed.png)

![image](https://user-images.githubusercontent.com/11634026/183410598-8fa10418-9c4c-49fa-aefc-001b2e356281.png)

# Enhance the Report

![image](https://user-images.githubusercontent.com/11634026/183410665-b769360c-6a7d-4f31-b1fb-d7e99698d873.png)

# Aplicación de criterios de segmentación, filtrado y ordenación
Power BI Desktop proporciona tres herramientas que se pueden usar para editar y configurar las interacciones entre las visualizaciones que se agregan a un informe: _**segmentaciones, filtros y ordenación**_.
El proceso de filtrado le permite quitar todos los datos que no necesita para poder centrarse en los que sí necesita. Puede aplicar el filtrado directamente mediante el panel Filtros, o bien agregando y usando una segmentación. Las segmentaciones y los filtros son similares, ya que ambos permiten filtrar los datos innecesarios. Experimente con ambas opciones para ver cuál es el mecanismo más adecuado para su informe. Puede usar una de las dos opciones o una combinación de ambas.
Al contrario que el filtrado, el proceso de ordenación permite resaltar la información importante sin quitar ninguno de los datos.

## Adición de una segmentación
Una segmentación es un tipo de filtro que se puede agregar a un informe para que los usuarios puedan segmentar los datos del informe según un valor concreto, como el año o la ubicación geográfica. Las segmentaciones limitan la parte del conjunto de datos que se muestra en las otras visualizaciones del informe.

Puede usar una segmentación para:

* Proporcionar un acceso más rápido a los filtros más importantes o de uso frecuente

* Simplificar la capacidad del usuario de ver el estado de filtrado actual sin tener que abrir una lista desplegable

* Filtrar el contenido según columnas innecesarias y ocultas en las tablas de datos

* Crear informes más específicos (colocando segmentaciones junto a objetos visuales importantes)

* Pasar las consultas al modelo de datos mediante una segmentación desplegable, especialmente cuando se usa DirectQuery

Las segmentaciones no se admiten para los campos de entrada ni las funciones de obtención de detalles.
Al agregar una segmentación de datos, puede cambiarla para rellenar una lista de elementos que quiere usar para filtrar los elementos de la página. Puede hacer que esa lista aparezca en un formato desplegable si quiere ahorrar espacio para datos más importantes en la página del informe. En lugar de usar un formato de lista, puede convertir la segmentación en botones para facilitar el filtrado de datos a los usuarios. También puede usar una segmentación con columnas de fecha, para seleccionar un intervalo de datos diferente con el control deslizante.

Puede agregar todas las segmentaciones que quiera a una página de informe. Si usa un tipo de lista de segmentación, puede configurar los controles de selección. Seleccione la segmentación y, en el panel Formato, expanda la sección Controles de selección para ver las opciones siguientes:

* _**Selección única**_: esta opción está desactivada de forma predeterminada. Garantiza que solo se puede seleccionar un elemento cada vez.

* _**Selección múltiple con Control**_: de forma predeterminada, esta opción está activada. Permite seleccionar varios elementos presionando la tecla CTRL.

* _**Mostrar opción "Seleccionar todo"**_: esta opción está desactivada de forma predeterminada. Si activa esta opción, se agregará una casilla Seleccionar todo a la segmentación. Es posible que quiera agregar esta opción para poder seleccionar o anular la selección de todos los elementos de la lista rápidamente. Al activar esta opción Seleccionar todo, si selecciona un elemento, se anula su selección, lo que permite un tipo de filtro is-not.

Aunque las segmentaciones son útiles, si quiere filtrar los datos de forma básica, no necesita agregar segmentaciones a su informe. Power BI Desktop tiene un panel Filtros desde el que puede controlar las operaciones básicas de segmentación. Por lo tanto, en función de sus requisitos, puede ahorrar tiempo y esfuerzo si evita el uso de las segmentaciones y usa el panel Filtros. Al usar este panel, puede reducir el número total de objetos visuales de un informe, lo que mejorará su rendimiento.

![image](https://user-images.githubusercontent.com/11634026/184095520-0db93218-87cf-4c97-8f1f-d942a680a340.png)

## Personalización de filtros
Desde la perspectiva del usuario del informe, el panel Filtros contiene los filtros que ha agregado al informe como diseñador del informe. Los filtros permiten a los usuarios interactuar con los objetos visuales a _**nivel de informe, página y objeto visual**_.

Como diseñador del informe, puede personalizar el panel Filtros en Power BI Desktop de la siguiente manera:

* Agregue y quite los campos por los que quiere filtrar.

* Cambie el estado del filtro.

* Dé formato al panel Filtros y personalícelo para que se integre mejor en el informe.

* Defina si el panel Filtros está expandido o contraído de forma predeterminada cuando un usuario abre el informe.

* Oculte todo el panel Filtros o filtros específicos que no quiera que vean los consumidores del informe.

* Controle y cree un marcador para el estado de visibilidad, expandido o contraído, del panel Filtros.

* Bloquee los filtros que no quiera que editen los consumidores.

Puede expandir y contraer el panel Filtros, de modo que puede ocultarlo cuando no lo necesite. Al expandir el panel Filtros, en función del elemento del informe que haya seleccionado, verá las siguientes secciones:

* _**Filtros de este objeto visual**_: filtros que se aplican únicamente al elemento visual seleccionado. Esta sección solo se muestra si tiene un objeto visual seleccionado.

* _**Filtros de esta página**_: filtros que se aplican a toda la página que está abierta actualmente.

* _**Filtros de todas las páginas**_: filtros que se aplican a todas las páginas del informe.

* _**Obtención de detalles**_: filtros que se aplican a una sola entidad en un informe.

![image](https://user-images.githubusercontent.com/11634026/184096158-997750e2-b3f2-43de-93a0-b642911a5e6e.png)

## Ordenación de datos
Puede ordenar los datos que se muestran en los objetos visuales para que se muestren según sus especificaciones.
La ordenación ayuda a mostrar los datos más importantes de la forma más lógica, como en orden alfabético o numérico.

Para ordenar un objeto visual, empiece por seleccionar el botón Más opciones… en la esquina superior derecha de ese objeto visual, donde encontrará tres opciones de ordenación:

* _**Orden descendente**_: ordena el objeto visual por la columna seleccionada de mayor a menor valor.

* _**Orden ascendente**_: ordena el objeto visual por la columna seleccionada de menor a mayor valor.

* _**Ordenar por**_: ordena los datos por una columna específica. Mantenga el puntero sobre esta opción para mostrar la lista de columnas entre las que puede seleccionar.

![image](https://user-images.githubusercontent.com/11634026/184096502-b01d104d-943f-49eb-9a28-f5f782dff672.png)

# Optimización del rendimiento de informes
Una vez creado el informe, su rendimiento dependerá de la rapidez con la que se puedan cargar los datos en la página del informe. 
Se recomienda probar el informe en Power BI Report Server para ver cómo funciona desde la perspectiva del usuario.

## Análisis del rendimiento
Para investigar la causa de los problemas, el primer paso consiste en usar la herramienta _**Analizador de rendimiento**_ de Power BI Desktop. 
El Analizador de rendimiento le permite conocer el rendimiento de cada uno de los elementos del informe, como los objetos visuales y las fórmulas DAX. Para ello, el Analizador de rendimiento proporciona registros que miden (en tiempo de duración) cómo funciona cada uno de los elementos del informe cuando los usuarios interactúan con ellos. Al examinar las duraciones de los registros, puede identificar qué elementos del informe consumen más o menos recursos. Puede descubrir dónde están los cuellos de botella, lo que ofrece un buen punto de partida para realizar cambios.

> _**Antes de ejecutar el Analizador de rendimiento, asegúrese de borrar la caché de objetos visuales y la caché del motor de datos; de lo contrario, los resultados no serán precisos. Además, debe configurar el informe para que se abra en una página en blanco.**_

Después de borrar las cachés y abrir el informe en una página en blanco, para ejecutar el Analizador de rendimiento, vaya a la pestaña Vista, seleccione Analizador de rendimiento y haga clic en Iniciar grabación.

![image](https://user-images.githubusercontent.com/11634026/184099399-363dc958-52bd-4027-a803-fef851cdb891.png)

Interactúe con el informe como lo haría un usuario y, después, detenga la grabación. Los resultados de las interacciones se mostrarán en el panel Analizador de rendimiento mientras trabaja. Cuando termine, seleccione el botón Detener.

![image](https://user-images.githubusercontent.com/11634026/184099450-7c03cc25-9c6b-43cc-b47e-2f110ce7e07a.png)

## Mejora del rendimiento
Los resultados del análisis identificarán áreas de mejora y resaltarán los elementos que necesita optimizar.
Un motivo habitual de que haya un rendimiento deficiente es la presencia de demasiados objetos visuales en la misma página. 

Si identifica los objetos visuales como el cuello de botella que ha provocado un rendimiento deficiente, tome estas medidas para optimizar el informe:

* Reduzca el número de objetos visuales en la página del informe, ya que menos objetos visuales equivale a un mejor rendimiento. Si un objeto visual no es necesario y no agrega valor al usuario, debería quitarlo. En lugar de usar varios objetos visuales en la página, tenga en cuenta otras formas de proporcionar detalles adicionales, como páginas de obtención de detalles e información sobre herramientas de la página del informe.

* Reduzca el número de campos de cada uno de los objetos visuales. El límite superior de los objetos visuales es de 100 campos, por lo que un objeto visual con más de 100 campos se cargará con lentitud (y tendrá un aspecto recargado y confuso). Identifique los campos que no son necesarios para el objeto visual y quítelos.

Si descubre que los objetos visuales no son la causa del problema de rendimiento, examine detenidamente los resultados de la consulta DAX que se muestran en el panel Analizador de rendimiento y analícelos en profundidad. Por ejemplo, puede que necesite examinar otros elementos del modelo de datos, como las relaciones y las columnas.

Si ha realizado cambios necesarios para optimizar el rendimiento del informe y ha determinado que el informe funciona bien, pero algunos usuarios siguen experimentando un rendimiento deficiente, el rendimiento podría verse afectado por otros factores. Entre ellos se incluyen el ancho de banda, el servidor, el firewall y otros factores externos que no se pueden controlar.

![image](https://user-images.githubusercontent.com/11634026/183410864-d8087669-b876-4f79-ae0b-20b145fe405f.png)

# Optimización de los informes para su uso en dispositivos móviles
Cuando termine de crear el informe para la vista web normal, puede realizar cambios con el fin de optimizarlo para su uso en teléfonos y tabletas.
Para crear una versión del informe optimizada para dispositivos móviles, puede hacer lo siguiente:

* Diseñar una vista para dispositivos móviles, donde puede arrastrar y colocar determinados objetos visuales en un lienzo que emula un teléfono.

* Usar objetos visuales y segmentaciones que sean adecuados para su uso en pantallas pequeñas y dispositivos móviles.

Para publicar una versión del informe optimizada para dispositivos móviles, puede publicar el informe principal como hizo anteriormente. Las versiones web y móvil se publican al mismo tiempo.

## Diseño de informes móviles
Para diseñar una vista optimizada para dispositivos móviles de la página de un informe, primero abra la vista de diseño para móviles de esa página. En Power BI Desktop, abra una página específica del informe, seleccione la pestaña Vista y, luego, Diseño para móviles.
Esta selección hará que se muestre un lienzo desplazable en forma de teléfono y un panel Visualizaciones en el que se enumeran todos los objetos visuales que se encuentran en la página del informe original. Cada objeto visual aparece con su nombre, para facilitar su identificación, y un indicador de visibilidad que resulta útil cuando se trabaja con marcadores. El indicador de visibilidad de un objeto visual cambia en función del estado de visibilidad de dicho objeto en la vista actual del informe web.

![image](https://user-images.githubusercontent.com/11634026/185740287-280d9737-3b14-4b3b-ab26-d14174d0f94d.png)

Para agregar un objeto visual al lienzo del diseño para móviles, arrastre el objeto visual desde el panel Visualizaciones al lienzo del teléfono, o haga doble clic en el objeto visual en el panel Visualizaciones. Después, puede cambiar el tamaño y la posición del objeto visual igual que haría en una página de informe. Repita estos pasos para agregar otros objetos visuales al lienzo de diseño para dispositivos móviles.

![image](https://user-images.githubusercontent.com/11634026/185740344-ae9e7d2c-ffb1-4880-b3a5-17c6caeee56d.png)

## Configuración de objetos visuales y segmentaciones para su uso en informes móviles
De forma predeterminada, muchos objetos visuales de Power BI tienen un diseño dinámico, es decir, se adaptan dinámicamente para mostrar la mayor cantidad posible de datos e información, independientemente del tamaño de la pantalla. A medida que cambia el tamaño de un objeto visual, Power BI da prioridad a los datos y realiza pequeños cambios, como quitar el relleno o cambiar la posición de la leyenda, para que los datos permanezcan visibles. 
En lo que respecta a la configuración de objetos visuales para informes móviles, Power BI hace todo el trabajo. Aun así, si quiere desactivar este diseño dinámico, puede hacerlo en la sección General de la configuración del formato del objeto visual.

En cuanto a las segmentaciones, las cuales permiten filtrar en el lienzo los datos del informe, puede que quiera modificar algunos valores para optimizarlos para su uso en dispositivos móviles. Vuelva al modo de creación de informes normal para editar la configuración de la segmentación y, luego, considere los siguientes puntos:

* Decida si quiere permitir que los lectores de los informes seleccionen solo un elemento o varios.

* Decida la orientación de la segmentación: vertical, horizontal o dinámica (las segmentaciones con un diseño dinámico deben ser horizontales). Si permite que la segmentación tenga un diseño dinámico, se mostrarán más o menos opciones a medida que cambien su tamaño y su forma. Si el tamaño de la segmentación se reduce mucho, se convertirá en un icono de filtro en la página del informe.

![image](https://user-images.githubusercontent.com/11634026/184100890-1daaa1b2-adef-4022-a312-a59ef336bdfc.png)

# Comentarios sobre los informes
Al publicar el informe en el servicio web de Power BI, los consumidores del informe pueden agregar comentarios. Los comentarios pueden ser útiles para los aspectos personales o para iniciar una conversación sobre un elemento del informe con sus compañeros. 
Los comentarios también están disponibles para los informes paginados, paneles y objetos visuales. Cualquier usuario con los permisos adecuados puede ver esos comentarios. Al agregar un comentario a un determinado objeto visual en lugar del informe en su totalidad, el contexto del comentario es más claro y actúa como un marcador personal.

![image](https://user-images.githubusercontent.com/11634026/183410899-a7e09598-d4b7-4289-a753-c116f7aedaaf.png)

# Adición de botones, marcadores y selecciones

* _**Marcadores**_: capturan la vista configurada actualmente de una página del informe, de modo que pueda volver rápidamente a ella más adelante. Puede usar marcadores por distintos motivos. Por ejemplo, puede usarlos para hacer un seguimiento de su propio progreso al crear informes. También puede usarlos para crear una presentación con un estilo parecido a PowerPoint que recorra los marcadores en orden, lo cual permite exponer el contenido a modo de historia.

* _**Botones**_: crean una experiencia más interactiva para los usuarios de informes. Mediante la adición de botones con acciones asignadas, el informe se comporta de forma similar a una aplicación, donde los usuarios pueden pasar el cursor por el contenido, seleccionarlo e interactuar con él.

* _**Selecciones**_: permiten determinar qué elementos del informe son visibles y qué elementos están ocultos. Las selecciones se usan junto con los marcadores y los botones.

![image](https://user-images.githubusercontent.com/11634026/183410937-6ca249d4-02f7-4cd7-b67d-7f4737e63033.png)

## Adición de marcadores
Al agregar un marcador, se guardan con él los siguientes elementos:

> * Página actual

> * Filtros

> * Segmentaciones de datos, incluidos el tipo de segmentación de datos (por ejemplo, desplegable o lista) y el estado de la segmentación de datos

> * Estado de selección visual (por ejemplo, filtros de resaltado cruzado)

> * Criterio de ordenación

> * Ubicación de detalles

> * Visibilidad de un objeto (mediante el panel  Selección )

> * Modos Destacado o Foco sobre cualquier objeto visible

Cuando haya agregado todos los objetos visuales y otros elementos de la página y les haya dado formato, podrá agregar un marcador para que capture una instantánea de la página en su estado actual.

## Adición de botones
Puede usar botones con muchos fines, como para cambiar entre dos objetos visuales de un informe, para explorar en profundidad los datos de un objeto visual o para desplazarse de una página del informe a otra.

Se pueden agregar acciones a los botones.

Acciones:

* _**Atrás**_: devuelve al usuario a la página anterior del informe. Esta opción es útil para las páginas de obtención de detalles o para aquellas a las que se accede desde una página principal.

* _**Marcador**_: presenta la página del informe que está asociada a un marcador definido para el informe actual.

* _**Obtención de detalles**_: proporciona al usuario una página de obtención de detalles filtrada por su selección sin usar marcadores.

* _**Navegación de páginas**_: lleva al usuario a una página diferente del informe, también sin usar marcadores, por lo que es una forma eficaz de crear una experiencia de navegación para los usuarios del informe. Este tipo de botón se describe más adelante en este módulo.

> * _**Preguntas y respuestas**_: abre una ventana del buscador de preguntas y respuestas, donde los usuarios pueden escribir preguntas para encontrar rápidamente la información que buscan y especificar el tipo de objetos visuales en los que quieren ver dicha información. Esta opción puede ser útil si quiere ahorrar espacio en el informe, pero quiere seguir ofreciendo una funcionalidad de preguntas y respuestas a los usuarios.

* _**Dirección URL web**_: abre un sitio web en una nueva ventana del explorador. Por ejemplo, puede que quiera proporcionar a los usuarios un acceso rápido al sitio web o la intranet de su organización desde un informe.

![image](https://user-images.githubusercontent.com/11634026/183410974-7311f7e5-44a4-400d-8e9e-fa2059ccd77c.png)

# Uso de indicadores clave de rendimiento
_**Los indicadores clave de rendimiento (KPI) son excelentes para ayudarle a realizar el seguimiento del progreso hacia un objetivo específico en el tiempo**_. 
Para usar un KPI, se necesitan tres datos:

* _**Una unidad de medida de la que se quiere realizar el seguimiento**_; por ejemplo, las ventas totales, el número de contrataciones de empleados, el número de préstamos o el de alumnos inscritos.

* _**Un objetivo de la medida con el que se pueda comparar el progreso**_.

* _**Una serie temporal**_; por ejemplo, diaria, mensual o anual.

![image](https://user-images.githubusercontent.com/11634026/183411001-9d118e56-8a71-4934-894b-6340c50c4221.png)

# Publicación y exportación de informes
Cuando haya terminado de diseñar el informe, puede publicarlo en el área de trabajo del servicio Power BI. 
También hay opciones para exportarlo a Microsoft Excel.

## Publicación de informes
Al publicar un informe, Power BI Desktop empaqueta el informe y los datos (incluidas todas las visualizaciones, las consultas y las medidas personalizadas) y los carga en el servicio Power BI.
Es posible que se le pida que guarde los cambios; en ese caso, seleccione Guardar y guarde el archivo de Power BI (.pbix).
Puede que se le pida que inicie sesión en Power BI. En ese caso, escriba sus credenciales de inicio de sesión para continuar.
En la ventana Publicar en Power BI, seleccione el destino en el que quiere publicar el informe.

## Exportación de informes
Power BI permite exportar datos visuales, informes y conjuntos de datos. Puede exportar a varios formatos distintos, como CSV, Excel y PDF.

![image](https://user-images.githubusercontent.com/11634026/183411037-5f42ca0e-013c-4a25-aa0e-9098d2b24709.png)

![image](https://user-images.githubusercontent.com/11634026/183411058-fb73444b-17fa-4d23-aafa-7f8e965c7d0e.png)

# References

• DA-100 Work with Power BI visuals

https://docs.microsoft.com/en-us/learn/modules/visuals-power-bi/

• DA-100 Create a data-drive story with Power BI

https://docs.microsoft.com/en-us/learn/modules/data-driven-story-power-bi/

# Lab: Designing a Report in Power BI

https://docs.microsoft.com/en-us/learn/modules/visuals-power-bi/8-lab

# Lab: Enhancing Power BI Reports with Interactions and Formatting

https://docs.microsoft.com/en-us/learn/modules/data-driven-story-power-bi/13-lab