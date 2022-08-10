# Optimize the Data Model for Performance

![image](https://user-images.githubusercontent.com/11634026/183407561-56c451cc-3032-4c86-92c0-def539945d5c.png)

El proceso de optimización del rendimiento implica minimizar el tamaño del modelo de datos y realizar el uso más eficaz de los datos en el modelo, lo que incluye lo siguiente:

* Asegurarse de que se usan los tipos de datos correctos.

* Eliminar las columnas y filas innecesarias.

* Evitar los valores repetidos.

* Reemplazar columnas numéricas por medidas.

* Reducir las cardinalidades.

* Analizar los metadatos del modelo.

* Resumir los datos siempre que sea posible.

![image](https://user-images.githubusercontent.com/11634026/183407592-2da1caf0-39d7-46f8-bae3-ef408f242b27.png)

![image](https://user-images.githubusercontent.com/11634026/183407653-cbd78b91-e1b0-475a-974d-10797b119168.png)

# Identificación de cuellos de botella de rendimiento del informe

## Análisis del rendimiento
Puede usar el Analizador de rendimiento de Power BI Desktop para ayudarle a determinar el rendimiento de cada uno de los elementos del informe cuando los usuarios interactúan con ellos.

Antes de ejecutar el Analizador de rendimiento, para obtener los resultados más precisos en el análisis (la prueba), asegúrese de empezar con una caché vacía, tanto para los de objetos visuales como para el motor de datos.

* Caché de objetos visuales: cuando se carga un objeto visual, esta caché no se puede borrar sin cerrar Power BI Desktop y abrirlo de nuevo. Para evitar cualquier tipo de almacenamiento en caché, debe iniciar el análisis con una caché de objetos visuales limpia.

> Para asegurarse de que tiene una caché de objetos visuales limpia, agregue una página en blanco al archivo de Power BI Desktop (.pbix) y, después, con esa página seleccionada, guarde y cierre el archivo. Vuelva a abrir el archivo de Power BI Desktop (.pbix) que quiera analizar. Se abrirá por la página en blanco.

* Caché del motor de datos: cuando se ejecuta una consulta, los resultados se almacenan en caché, por lo que los resultados del análisis serán engañosos. Tendrá que borrar la caché de datos antes de volver a ejecutar el objeto visual.

> Para borrar la caché de datos, puede reiniciar Power BI Desktop o conectar DAX Studio al modelo de datos y, después, llamar a Borrar caché.

Para comenzar el proceso de análisis, seleccione Iniciar grabación, seleccione la página del informe que quiera analizar e interactúe con los elementos del informe que quiera medir. Verá que los resultados de las interacciones se muestran en el panel Analizador de rendimiento mientras trabaja. Cuando haya terminado, seleccione el botón Detener.

## Revisión de los resultados
Puede revisar los resultados de la prueba de rendimiento en el panel Analizador de rendimiento. Para revisar las tareas en orden de duración, de mayor a menor, haga clic con el botón derecho en el icono Ordenar situado junto al encabezado de columna Duración (ms) y, después, seleccione Tiempo total en orden Descendente.

![image](https://user-images.githubusercontent.com/11634026/183855839-d03aa950-100e-46a6-a40b-91d233782b71.png)

La información de registro de cada uno de los objetos visuales muestra cuánto tiempo se ha tardado (duración) en completar las siguientes categorías de tareas:

* Consulta DAX: el tiempo que ha tardado el objeto visual en enviar la consulta, junto con el tiempo que ha tardado Analysis Services en devolver los resultados.

* Presentación visual: el tiempo que ha tardado el objeto visual en representarse en la pantalla, incluido el tiempo necesario para la recuperación de imágenes web o la geocodificación.

* Otros: el tiempo que ha tardado el objeto visual en preparar las consultas, esperar a que se completen otros objetos visuales o realizar otras tareas de procesamiento en segundo plano. Si en esta categoría se muestra una duración larga, la única manera real de reducirla consiste en optimizar las consultas DAX para otros objetos visuales, o bien reducir el número de objetos visuales en el informe.

![image](https://user-images.githubusercontent.com/11634026/183407685-df876f74-4341-4fe3-b0ee-9ff5ab12c6be.png)

Para analizar las consultas con más detalle, puede usar DAX Studio, una herramienta gratuita de código abierto proporcionada por otro servicio.

# Resolución de problemas y optimización del rendimiento

## Objetos visuales
Si identifica objetos visuales como el cuello de botella que genera un rendimiento deficiente, debería encontrar una manera de mejorar el rendimiento con un impacto mínimo en la experiencia del usuario.
Tenga en cuenta el número de objetos visuales en la página del informe; menos objetos visuales equivale a un mejor rendimiento. Pregúntese si un objeto visual es realmente necesario y si agrega valor al usuario final. Si la respuesta es no, debe quitar ese objeto visual.
Examine el número de campos de cada uno de los objetos visuales. Cuanto más objetos visuales tenga en el informe, más probabilidades de problemas de rendimiento. Además, cuanto mayor sea el número de objetos visuales, más abarrotado puede aparecer el informe y perder claridad. El límite superior de los objetos visuales es de 100 campos (medidas o columnas), por lo que un objeto visual con más de 100 campos se cargará con lentitud.

## Consulta DAX
Un buen punto de partida es cualquier consulta DAX que tarde más de 120 milisegundos.

![image](https://user-images.githubusercontent.com/11634026/183407779-011059ca-11b2-4589-ad66-83c921a3e9d3.png) 



![image](https://user-images.githubusercontent.com/11634026/183407823-68d476e3-2d03-4531-93eb-f31251dcfad4.png)

![image](https://user-images.githubusercontent.com/11634026/183407862-35e8f7f3-ca4c-4612-ac32-2efb6859d00f.png)

![image](https://user-images.githubusercontent.com/11634026/183407901-54964237-c521-4c1e-beac-8e7e1f3e7f79.png)

# Optimize DirectQuery Models

![image](https://user-images.githubusercontent.com/11634026/183408203-1af47ae8-897e-443c-8f07-e8501ba86ce5.png)

![image](https://user-images.githubusercontent.com/11634026/183408240-8e1476f9-eb2b-4482-b3c4-f1e4194cf807.png)

![image](https://user-images.githubusercontent.com/11634026/183408330-867ab2ab-5410-4eac-8dfc-fc8a39696d93.png)

![image](https://user-images.githubusercontent.com/11634026/183408370-0b1f89a2-b8e7-4268-aca3-2f997fb4a33f.png)

#Create and Manage Aggregations

![image](https://user-images.githubusercontent.com/11634026/183408526-1182c186-8483-4473-b34e-822bd9cc4042.png)

![image](https://user-images.githubusercontent.com/11634026/183408573-3f8142f8-55df-4661-9be3-99700618afdf.png)

![image](https://user-images.githubusercontent.com/11634026/183408615-b6e3e51d-07b9-46b7-bff4-dbcf336ca1e1.png)

![image](https://user-images.githubusercontent.com/11634026/183408647-fdf57a85-df21-4cb9-8caf-c5cf76029d0c.png)

# References

• DA-100 Optimize a model for performance in Power BI

https://docs.microsoft.com/en-us/learn/modules/optimize-model-power-bi/