A menudo, se conectará a varios orígenes de datos para crear informes. Todos esos datos deben funcionar de manera conjunta para crear un informe coherente. Por modelado se entiende preparar los datos conectados para usarlos.

![image](https://user-images.githubusercontent.com/11634026/181109925-e9330183-d6be-4e97-b350-fc24e699b5c6.png)

# Administración de las relaciones de datos
La vista de modelo de Power BI Desktop permite establecer visualmente la relación entre las tablas o los elementos. Una relación es donde dos o más tablas se vinculan entre sí porque contienen datos relacionados. Así se permite a los usuarios ejecutar consultas de datos relacionados en varias tablas. Use la vista modelo para obtener una vista de los datos en forma de diagrama.

![image](https://user-images.githubusercontent.com/11634026/181110307-e55b6985-e82d-4942-86f3-c7d924ab2aaa.png)

En la vista Modelo, verá que un bloque representa cada tabla y que las líneas entre ellas representan relaciones.

![image](https://user-images.githubusercontent.com/11634026/181110352-c776f6d2-9533-400a-b415-e5892c7351e1.png)

Agregar y quitar relaciones no tiene misterio. Para quitar una relación, haga clic con el botón derecho en la relación y seleccione Eliminar. Para crear una relación, arrastre el campo de una tabla y colóquelo en el campo de la otra tabla que quiere vincular.

![image](https://user-images.githubusercontent.com/11634026/181110398-3d875f5c-e91d-435a-8786-4591990fd84e.png)

Para obtener una vista más detallada de las relaciones entre datos, en la pestaña Inicio, seleccione Administrar relaciones. En el cuadro de diálogo Administrar relaciones, las relaciones aparecen como una lista en lugar de como un diagrama visual. En este cuadro de diálogo, puede seleccionar Detección automática para buscar relaciones en los datos nuevos o actualizados. Seleccione Editar para editar las relaciones manualmente. Encontrará opciones avanzadas en la sección Editar para establecer la Cardinalidad y la Dirección de filtro cruzado de las relaciones.

![image](https://user-images.githubusercontent.com/11634026/181110458-83a0dad6-9ed8-4cd5-9dfd-067633cf1baf.png)

En general, recomendamos minimizar el uso de relaciones bidireccionales. Pueden afectar de forma negativa al rendimiento de las consultas del modelo y, posiblemente, ofrecer experiencias confusas a los usuarios de sus informes.
Establecer unas relaciones precisas entre los datos permite crear cálculos complejos en varios elementos de datos.

# Creación de columnas calculadas
A veces, los datos que está analizando no contienen un campo que necesita. La respuesta puede estar en las columnas calculadas. Para crear una columna calculada, puede transformar dos o más elementos de datos existentes. Así, puede crear una columna combinando dos columnas en una.

![image](https://user-images.githubusercontent.com/11634026/181110736-b0a96759-29fa-4b69-be9c-d27513396622.png)

Una razón para crear una columna calculada es establecer una relación entre las tablas cuando no existe ningún campo único. La falta de una relación es obvia cuando se crea un objeto visual de tabla simple en Power BI Desktop y se obtiene el mismo valor en todas las entradas.

Para crear una columna calculada, seleccione Vista de datos en Power BI Desktop en el lado izquierdo del lienzo del informe.

![image](https://user-images.githubusercontent.com/11634026/181110840-37b9c83c-12ba-4320-b8eb-7b6e7c67a607.png)

En la pestaña Herramientas de tablas, seleccione Nueva columna para habilitar la barra de fórmulas. Puede especificar cálculos mediante DAX (Lenguaje de expresiones de análisis de datos). DAX es un lenguaje de fórmulas potente que permite crear cálculos sólidos. A medida que escriba una fórmula, Power BI Desktop mostrará fórmulas o elementos de datos coincidentes a modo de ayuda para crear la fórmula más rápidamente.

En la barra de fórmulas de Power BI se sugieren funciones DAX específicas y columnas de datos relacionadas a medida que escriba la expresión.

![image](https://user-images.githubusercontent.com/11634026/181110907-52471f15-330f-4fa5-a9a3-155d03601415.png)

# Optimización de los modelos de datos
Los datos importados suelen contener campos que no son necesarios en las tareas de informes y visualización. Tales datos pueden contener información innecesaria o estar disponibles en otra columna. Power BI Desktop tiene herramientas para optimizar los datos y hacer que sean más fáciles de usar a la hora de crear informes y objetos visuales.

![image](https://user-images.githubusercontent.com/11634026/181111178-500fd1b0-42df-42db-b39f-effd35b099f3.png)

## Ocultación de campos
Para ocultar un campo en el panel Campos de Power BI Desktop, haga clic con el botón derecho en la columna y seleccione Ocultar. Los campos ocultos no se eliminan. Si ha usado un campo oculto en algún objeto visual existente, los datos seguirán estando allí; lo único que sucede es que el campo oculto no aparece en el panel Campos.

## Ordenación de los datos de visualización por otro campo
La herramienta Ordenar por columna, disponible en la pestaña Herramientas de columnas, resulta útil para garantizar que los datos vayan a mostrarse en el orden previsto.

![image](https://user-images.githubusercontent.com/11634026/181111326-c0224061-a456-4422-aee4-d8224ad7fa49.png)

Establecer el tipo de datos de un campo es otra forma de optimizar la información para poder tratarla correctamente. Para cambiar un tipo de datos desde el lienzo del informe, seleccione la columna en el panel Campos y, después, use el menú desplegable Formato de la pestaña Herramientas de columnas para seleccionar una de las opciones de formato. Los objetos visuales que haya creado y que muestren ese campo se actualizarán automáticamente.

# Creación de medidas
En Power BI, las medidas son cálculos definidos en los datos que se realizan en el momento de la consulta. Las medidas se calculan al interactuar con los informes, y no se almacenan en la base de datos.

![image](https://user-images.githubusercontent.com/11634026/181111485-50ade2ba-3f3a-4c45-9107-d44b0e6bd95e.png)

## Creación de una medida
Para crear una medida, en la vista Informe, seleccione Nueva medida en la pestaña Modelado.

![image](https://user-images.githubusercontent.com/11634026/181111509-0ddf8bf6-d168-4727-a804-d576a39a2154.png)

En la barra de fórmulas, puede escribir la expresión DAX que define la medida. A medida que escriba el cálculo, Power BI irá sugiriendo funciones DAX y campos de datos relevantes.

## Aplicación de una medida
Después de crear una medida, aparecerá en una de las tablas del panel Campos, que se encuentra en el lado derecho de la pantalla. Power BI inserta la nueva medida en la tabla que esté seleccionada actualmente. Si bien no importa dónde se encuentre exactamente la medida en los datos, puede moverla fácilmente si la selecciona y usa el menú desplegable Tabla principal de la pestaña Herramientas de medición.

Puede usar una medida como cualquier otra columna de a tabla: solo tiene que arrastrarla y colocarla en el lienzo del informe o en los campos de visualización. Las medidas también se integran sin problemas con las segmentaciones de datos para segmentar datos sobre la marcha, lo que significa que puede definir una medida una vez y usarla en muchas visualizaciones diferentes.

# Creación de tablas calculadas
Las tablas calculadas son una función de DAX. La mayoría de las veces, los datos se pueden importar al modelo desde un origen de datos externo. Sin embargo, las tablas calculadas proporcionan los datos y cálculos intermedios que quiere que se almacenen como parte del modelo en lugar de como parte de una consulta. Puede usar tablas calculadas para combinar dos tablas, por ejemplo.

![image](https://user-images.githubusercontent.com/11634026/181111765-77059261-a4e9-41d8-b003-9226a0239a5e.png)

Para crear una tabla calculada, vaya a Vista de datos en Power BI Desktop, en el lado izquierdo del lienzo del informe. Seleccione Nueva tabla en la pestaña Herramientas de tablas para abrir la barra de fórmulas.

![image](https://user-images.githubusercontent.com/11634026/181111878-bb76c5ba-898b-4101-b1d5-a8f75f58d68f.png)

Una vez creada la tabla calculada, puede usarla como cualquier otra tabla en las relaciones, las fórmulas y los informes.

# Exploración de datos basados en tiempo
Analizar datos basados en tiempo con Power BI es fácil. Las herramientas de modelado de Power BI Desktop generan automáticamente campos que permiten explorar en profundidad los períodos de tiempo.

![image](https://user-images.githubusercontent.com/11634026/181115090-ca991046-72e8-4beb-8752-9b6a5d1c8166.png)

Al crear una visualización de tabla en el informe mediante un campo de fecha, Power BI Desktop incluye automáticamente los desgloses por período de tiempo. Por ejemplo, Power BI ha divido automáticamente el campo de fecha único de la tabla Fecha en año, trimestre, mes y día.

![image](https://user-images.githubusercontent.com/11634026/181115131-e298ef1c-2fb3-451f-b4ed-573410bd8536.png)

Los objetos visuales muestran datos en el nivel de año de forma predeterminada, pero este comportamiento se puede cambiar activando Explorar en profundidad en la esquina superior derecha del objeto visual.

![image](https://user-images.githubusercontent.com/11634026/181115163-eac5b946-4e78-4abb-a016-ff8771303cb5.png)

Al seleccionar las barras o líneas del gráfico, el sistema explorará en profundidad hasta el siguiente nivel de jerarquía de tiempo, por ejemplo, de años a trimestres. Puede seguir explorando en profundidad hasta alcanzar el nivel más granular de la jerarquía: días. Para retroceder en la jerarquía de tiempo, seleccione Explorar agrupando datos en la esquina superior izquierda del objeto visual.

![image](https://user-images.githubusercontent.com/11634026/181115196-33e5189b-c461-45f5-9fa4-91289b51f3ce.png)

También puede explorar en profundidad todos los datos que se muestran en el objeto visual, en lugar de hacerlo a través de un período seleccionado. Para ello, use el icono de flecha doble Ir al siguiente nivel de la jerarquía.

![image](https://user-images.githubusercontent.com/11634026/181115228-95670bf1-3a71-4bfa-820a-fce17a4c258a.png)

Siempre que el modelo tenga un campo de fecha, Power BI generará automáticamente distintas vistas correspondientes cada jerarquía de tiempo.

![image](https://user-images.githubusercontent.com/11634026/181115572-ff670ffc-8b5f-4c4a-9300-b5772e48bcdf.png)

![image](https://user-images.githubusercontent.com/11634026/181115621-3c9e8e6a-dc5a-4cd6-b736-808e7b9ebe29.png)



























