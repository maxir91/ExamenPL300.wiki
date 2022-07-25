Power BI Desktop es una aplicación gratuita para PC que le permite recopilar, transformar y visualizar sus datos. En este módulo, aprenderá a buscar y recopilar datos de distintos orígenes y a limpiar o transformar esos datos

Power BI Desktop y el servicio Power BI trabajan en conjunto. Puede crear informes y paneles en Power BI Desktop y después publicarlos en el servicio Power BI para que otros usuarios los utilicen.

![image](https://user-images.githubusercontent.com/11634026/180873283-a8a960a4-f823-4c2b-afa7-d8e6ce5dc352.png)

# Exploración de Power BI Desktop

![image](https://user-images.githubusercontent.com/11634026/180873520-ed6970ec-ccde-4f6c-8bc8-147fecdd5e66.png)

## Explorar el entorno de creación de informes
En Power BI Desktop, empezará a crear informes en la vista Informe. Trabajará en cinco áreas principales:

![image](https://user-images.githubusercontent.com/11634026/180873661-b685a131-fa08-47f7-a85c-88695e231957.png)

1) Cinta de opciones: muestra las tareas comunes asociadas con los informes y las visualizaciones.
2) Vista Informe o lienzo: donde se crean y se organizan las visualizaciones. Para cambiar entre las vistas Informe, Datos y Modelo, seleccione los iconos de la columna izquierda.
3) Pestaña Páginas: ubicada en la parte inferior de la página, en esta área se seleccionaría o agregaría una página de informe.
4) Panel de visualizaciones: donde puede cambiar las visualizaciones, personalizar los colores o ejes, aplicar filtros, arrastrar campos, etc.
5) Panel Campos: donde los filtros y los elementos de consulta se pueden arrastrar a la vista Informe o al área Filtros del panel Visualizaciones.

## Crear un objeto visual
Para crear un objeto visual, arrastre un campo de la lista Campos a la vista Informe.

![image](https://user-images.githubusercontent.com/11634026/180873867-3f4ff958-4821-4823-8cf4-2818a840d2bc.png)

Por ejemplo, Power BI Desktop creó automáticamente una visualización de mapa porque reconoció que el campo País contenía datos de geolocalización.

## Publicar un informe
Después de crear un informe con algunos objetos visuales, ya está listo para publicar en el servicio Power BI. En la cinta de opciones Inicio de Power BI Desktop, seleccione Publicar.

![image](https://user-images.githubusercontent.com/11634026/180873897-16706de2-3300-4c20-8815-662fd4911eb7.png)

## Anclaje de un objeto visual en un panel
Cuando ve un informe publicado en el servicio Power BI, puede elegir el icono Anclar para anclar ese objeto visual a un panel.

![image](https://user-images.githubusercontent.com/11634026/180873956-40a3ea4b-18db-44d1-83a9-aff3ab9c50d7.png)

# Conexión a orígenes de datos

Power BI Desktop se conecta a muchos tipos de orígenes de datos, incluidas bases de datos locales, hojas de cálculo y datos en servicios en la nube. A veces, cuando se recopilan los datos, no siempre son tan estructurados ni limpios como se quisiera. Para estructurar los datos, puede transformarlos, lo que significa que puede dividir columnas y cambiarles el nombre, cambiar los tipos de datos y crear relaciones entre las columnas.

![image](https://user-images.githubusercontent.com/11634026/180874204-4453aaba-8f2c-4244-95dc-35cd2f9d28c4.png)

## Establecer conexión con los datos
Cuando inicia Power BI Desktop, puede elegir Obtener datos en la cinta de opciones de la pestaña Inicio.

![image](https://user-images.githubusercontent.com/11634026/180874315-4917999e-aa6b-4ca1-8d09-cd649ee92fdd.png)

En Power BI Desktop, hay disponibles varios tipos de orígenes de datos. Seleccione un origen para establecer una conexión. En función de la selección, se le pedirá que busque el origen en su equipo o en la red. Es posible que se le pida iniciar sesión en un servicio para autenticar su solicitud.

## Elegir datos para importar
Una vez que se conecte, la primera ventana que verá será la del Navegador. La ventana Navegador muestra las tablas o entidades del origen de datos y, si selecciona una tabla o una entidad, tendrá una vista previa del contenido. Luego puede importar de inmediato las tablas o entidades seleccionadas mediante la selección de Cargar o puede seleccionar Transformar datos para transformar los datos y limpiarlos antes de la importación.

![image](https://user-images.githubusercontent.com/11634026/180874427-92cf8328-602d-4e66-add0-ca276da2e189.png)

Una vez que seleccione las tablas que quiere incluir en Power BI Desktop, seleccione el botón Cargar. Es posible que quiera realizar cambios en esas tablas antes de poder cargarlas. Por ejemplo, si solo quiere un subconjunto de clientes o un país o una región específicos, seleccione el botón Transformar datos y filtre los datos antes de cargarlos.

![image](https://user-images.githubusercontent.com/11634026/180874473-54627714-d683-4c79-88eb-25583dfe938c.png)

# Obtención de datos de Excel

![image](https://user-images.githubusercontent.com/11634026/180874606-12a23560-14dd-40c4-b701-20dffa44ff5b.png)

## Importar desde una unidad local
No importa dónde conserve los archivos, Power BI simplificará su importación. En Power BI, puede ir a Obtener datos > Archivos > Archivo local para seleccionar el archivo de Excel que quiera.

![image](https://user-images.githubusercontent.com/11634026/180874748-37f0aa2b-ff3e-4a8b-9f57-fa1eaaa020bb.png)

Después de hacer clic en el archivo Local, tendrá dos opciones. Puede importar los datos de Excel a Power BI o cargar el archivo de Excel en Power BI.

La importación conectará los datos de su libro para que pueda crear informes y paneles de Power BI. La carga llevará el archivo de Excel a Power BI para que pueda verlo e interactuar con él como lo haría en Excel Online.

## Crear informes
Una vez que se importan los datos del libro, se crea un conjunto de datos en Power BI, el que aparecerá en Conjuntos de datos.

![image](https://user-images.githubusercontent.com/11634026/180874820-dbd40745-27aa-4298-b263-8101b7b3fda0.png)

Ahora puede empezar a explorar los datos mediante la creación de informes y paneles. Seleccione el icono (...) junto al conjunto de datos y, luego, seleccione Crear informe. Aparece un lienzo de informe en blanco nuevo. A la derecha, en Campos, están sus tablas y columnas. Seleccione los campos para el usuario para el que quiere crear una visualización en el lienzo.

# Transformación de los datos para incluirlos en un informe
Power BI Desktop incluye la herramienta Editor de Power Query, que puede ayudarlo a darle forma a los datos y a transformarlos, para que estén listos para los modelos y las visualizaciones.

![image](https://user-images.githubusercontent.com/11634026/180874961-8af50c15-03c9-473c-81a3-3b111b716756.png)

## Inicio del Editor de Power Query
Para empezar, seleccione Transformar datos en la ventana Navegador para iniciar el Editor de Power Query. También puede iniciar el Editor de Power Query directamente desde Power BI Desktop con el botón Transformar datos de la cinta de opciones Inicio.

![image](https://user-images.githubusercontent.com/11634026/180875034-5568cba1-6207-476b-b85d-d4a9a8a38251.png)

Después de cargar los datos en el Editor de Power Query, verá la pantalla siguiente.

![image](https://user-images.githubusercontent.com/11634026/180875065-412e8ec7-5ab5-43c0-a4fa-58ebd2c785c2.png)

1) En la cinta de opciones, los botones activos le permiten interactuar con los datos de la consulta.
2) En el panel de la izquierda, se muestran las consultas (una para cada tabla o entidad) y están disponibles para seleccionarlas, verlas y darles forma.
3) En el panel del control, se muestran los datos de la consulta seleccionada que ya están disponibles para darles forma.
4) La ventana Configuración de la consulta muestra las propiedades de la consulta y los pasos aplicados.

## Transformar datos
En el panel central, si se hace clic con el botón secundario en una columna, se muestran las transformaciones disponibles. Entre los ejemplos de las transformaciones disponibles se incluyen la eliminación de una columna de la tabla, la duplicación de la columna con un nombre nuevo o el reemplazo de los valores. En este menú, también puede dividir las columnas de texto en múltiplos por delimitadores comunes.

![image](https://user-images.githubusercontent.com/11634026/180875200-3a7b74dd-c26c-414d-a506-04de03fad60f.png)

Si comete un error, puede deshacer cualquier paso en la lista Pasos aplicados.

A medida que aplica las transformaciones, cada paso aparece en la lista Pasos aplicados del panel de configuración de consulta. Puede usar esta lista para deshacer o revisar cambios específicos o, incluso, cambiar el nombre de un paso. Para guardar las transformaciones, seleccione Cerrar y aplicar en la pestaña Inicio.

![image](https://user-images.githubusercontent.com/11634026/180875262-2eeb332b-149f-4a80-92a8-3dd7690cf0cb.png)

## Combinación de datos de varios orígenes
Con Power BI Desktop, puede usar la herramienta Editor de Power Query para combinar datos de varios orígenes en un único informe.

![image](https://user-images.githubusercontent.com/11634026/180875349-9203d5cc-ce7a-481c-8faf-9685149242b7.png)

## Combinar y anexar consultas
También es posible combinar y anexar consultas. En otras palabras, Power BI extrae los datos que selecciona de varias tablas o archivos a una tabla única. Use la herramienta Anexar consultas para agregar los datos de una tabla nueva a una consulta existente. Power BI Desktop intenta coincidir con las columnas de sus consultas, lo que luego puede ajustar según sea necesario en el Editor de Power Query.

![image](https://user-images.githubusercontent.com/11634026/180875414-0d2fb5dc-3171-4f69-8b9c-9c4647bf6020.png)

## Escribir consultas personalizadas
Puede usar la herramienta Agregar columna personalizada para escribir expresiones de consulta personalizadas nuevas con el poderoso lenguaje M.

![image](https://user-images.githubusercontent.com/11634026/180875444-1c2b5ef7-50bb-405d-9db3-07c939819159.png)

# Limpieza de los datos para incluirlos en un informe
Si bien Power BI puede importar sus datos desde prácticamente cualquier origen, sus herramientas de visualización y modelado funcionan mejor con los datos en columna. En algunas ocasiones, los datos no tendrán el formato de columna simple, que es lo que suele pasar con las hojas de cálculo de Excel.

![image](https://user-images.githubusercontent.com/11634026/180875854-af38f250-3df4-4ded-a556-103da4f970c5.png)

Puede que un diseño de tabla que se vea bien no sea óptimo para las consultas automatizadas. Por ejemplo, la hoja de cálculo siguiente tiene encabezados que abarcan varias columnas.

![image](https://user-images.githubusercontent.com/11634026/180875941-59a4215a-c57c-45be-a6b5-f4f43c78595f.png)

## Limpiar datos
Afortunadamente, el Editor de Power Query tiene herramientas que lo ayudarán a transformar rápidamente tablas de varias columnas en conjuntos de datos que puede usar.

## Transponer datos
Con el uso de Transpose (Transponer) en el Editor de Power Query, puede intercambiar filas en columnas para que los datos tengan un mejor formato.

![image](https://user-images.githubusercontent.com/11634026/180876313-2b455f67-3402-4a17-9bc2-939c9834ea9f.png)


























