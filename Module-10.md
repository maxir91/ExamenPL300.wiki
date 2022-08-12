# Advanced Analytics

![image](https://user-images.githubusercontent.com/11634026/183416768-4a76f5f8-5350-48fd-b2da-6bf85dd30121.png)

# Exploración del resumen estadístico

## Funciones estadísticas
Power BI Desktop tiene varias funciones DAX que puede usar para obtener estadísticas rápidas basadas en los datos.

![image](https://user-images.githubusercontent.com/11634026/183416829-9f0e1ee2-b453-43bc-8286-e72fdd53fd5c.png)

> Pero para evitar problemas de rendimiento, es mejor crear manualmente las medidas estadísticas mediante funciones DAX para calcular el promedio, la suma, el valor mínimo o máximo, etc. 

> Average Qty =
> AVERAGE ( Sales[Order Qty] )

## Análisis N principales
La función TOPN de DAX devuelve las N filas principales de una tabla especificada. El análisis N principales es una excelente manera de presentar los datos que pueden ser importantes, como los 10 productos más vendidos, los 10 equipos de mejor rendimiento de una organización o los 10 mejores clientes.

## Uso del objeto visual Preguntas y respuestas para encontrar los N principales
El objeto visual de preguntas y respuestas es una herramienta eficaz, ya que permite a los usuarios obtener rápidamente respuestas sobre los datos de forma independiente, lo que ahorra tiempo para todos los implicados.

![image](https://user-images.githubusercontent.com/11634026/184311376-6e442921-0a35-4602-b1c8-285f1454d4bc.png)

Ahora puede usar el objeto visual para obtener respuestas. En este caso, quiere saber cuáles son los 10 productos más vendidos.

![image](https://user-images.githubusercontent.com/11634026/184311395-d6809633-c4f8-40c3-a6d2-e36dbcbcd799.png)

## Uso de un tipo de filtro Superior N
Superior N es una opción de filtrado que está disponible en el panel Filtros.

![image](https://user-images.githubusercontent.com/11634026/184311461-f552b168-a77c-4d5a-85c9-666e383b408b.png)

## Uso de una función DAX TOPN

También puede calcular los 10 productos más vendidos en DAX mediante la función TOPN. Esta opción puede resultar útil si quiere presentar los 10 principales en un contexto diferente, como la cantidad de los 10 productos más vendidos que han contribuido al total de ventas.

Top 10 Products =
SUMX ( TOPN ( 10, Product, Product[Total Sales]), [Total Sales] )

En la imagen siguiente se muestra una comparación de los 10 productos principales con respecto a las ventas totales.

![image](https://user-images.githubusercontent.com/11634026/184311555-19d341d0-ad6c-4acc-b0ad-903cde653b28.png)

# Identificación de valores atípicos con objetos visuales de Power BI
Un valor atípico es un tipo de anomalía en los datos, algo que no esperaba o que le ha sorprendido, según promedios o resultados históricos. Querrá identificar los valores atípicos para aislar los puntos de datos que difieran significativamente de otros y, luego, adoptar medidas para investigar el motivo de las diferencias.

## Uso de un objeto visual para identificar valores atípicos
El mejor objeto visual que puede usar para identificar valores atípicos es el gráfico de dispersión, el cual muestra la relación entre dos valores numéricos. Los gráficos de dispersión muestran patrones en grandes conjuntos de datos y, por tanto, resultan idóneos para mostrar valores atípicos.

![image](https://user-images.githubusercontent.com/11634026/183416880-39435b37-297b-4696-931e-02b1a2fc080a.png)

Ahora que puede identificar los valores atípicos en los datos, puede investigar las causas de su existencia y tomar medidas correctivas.

## Uso de DAX para identificar valores atípicos
Puede usar DAX para crear una medida que identifique los valores atípicos de los datos.

Outliers =
CALCULATE 
([Order Qty],
 FILTER (
          VALUES ( Product[Product Name] ),
          COUNTROWS ( FILTER ( Sales, [Order Qty] >= [Min Qty] ) ) > 0
        )
)

![image](https://user-images.githubusercontent.com/11634026/183416908-84927d1f-2b6c-4649-b913-e142f3b4c29b.png)

![image](https://user-images.githubusercontent.com/11634026/183416955-9a7ccddc-a7b1-4a50-8e1d-a0f2d438c769.png)

![image](https://user-images.githubusercontent.com/11634026/183416986-0ddea08b-78f3-4115-adcd-93c8f4a2abc0.png)

![image](https://user-images.githubusercontent.com/11634026/183417042-099b27a9-afd3-4d3d-908f-27e92ebf02eb.png)

![image](https://user-images.githubusercontent.com/11634026/183417123-581600d4-0710-4690-8631-92a3ccd1cfb7.png)

![image](https://user-images.githubusercontent.com/11634026/183417158-9cb5cf66-11ff-4a5c-99ed-d016be353683.png)

![image](https://user-images.githubusercontent.com/11634026/183417193-2761b60e-e263-490a-ae4b-6c6dc011627e.png)

# Data Insights through AI Visuals

![image](https://user-images.githubusercontent.com/11634026/183417349-c7dab165-1ea4-4840-badf-b5e4f762d271.png)

![image](https://user-images.githubusercontent.com/11634026/183417394-5d1a3380-feca-4495-af69-9df8f9aaf02b.png)

![image](https://user-images.githubusercontent.com/11634026/183417424-a18ee6d6-e41c-4132-9356-99bbbebf351f.png)

![image](https://user-images.githubusercontent.com/11634026/183417462-f08f3d6b-a8f6-4417-a619-f85a3fabdd4e.png)

![image](https://user-images.githubusercontent.com/11634026/183417492-095f72fc-fbe9-4a81-9a38-eb2461c6330e.png)

![image](https://user-images.githubusercontent.com/11634026/183417511-7a0dd88d-bc10-43fc-961f-7a80e58b7cc8.png)

# References

• DA-100 Perform analytics in Power BI

https://docs.microsoft.com/en-us/learn/paths/perform-analytics-power-bi/

• Work with AI visuals

https://docs.microsoft.com/en-us/learn/modules/ai-visuals-power-bi/

# Lab: Data Analysis in Power BI

https://docs.microsoft.com/en-us/learn/modules/ai-visuals-power-bi/5-lab