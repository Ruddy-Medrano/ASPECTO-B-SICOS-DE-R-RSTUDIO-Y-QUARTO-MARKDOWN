MANEJO DE VARIABLES EN RSTUDIO Y RESULTADOS ESTADÍSTICOS
El manejo de variables en RStudio permite organizar, procesar y analizar datos mediante diferentes herramientas estadísticas. Las variables representan características o información que se desea estudiar, como la edad, el sexo, el peso, la talla o los resultados de una encuesta. RStudio facilita el análisis de estos datos mediante comandos y funciones que permiten obtener resultados numéricos, tablas y gráficos para interpretar la información.
1. Tablas de frecuencias
Las tablas de frecuencias permiten organizar y resumir los datos de una variable, mostrando cuántas veces se repite cada valor o categoría dentro de un conjunto de datos. En RStudio se pueden elaborar utilizando funciones como table() y prop.table().

Entre sus principales elementos encontramos:
- Frecuencia absoluta: cantidad de veces que aparece un valor.
- Frecuencia relativa: proporción de veces que aparece un valor respecto al total.
- Frecuencia porcentual: porcentaje que representa cada categoría.
- Frecuencia acumulada: suma progresiva de las frecuencias.
Estas tablas facilitan la identificación de los valores más frecuentes y permiten presentar los resultados de manera ordenada.
2. Medidas de tendencia central
Las medidas de tendencia central son herramientas estadísticas que permiten identificar el valor central o representativo de un conjunto de datos. En RStudio se pueden calcular mediante diferentes funciones.

Las principales son:
- Media: es el promedio de todos los valores. En RStudio se utiliza la función mean().
- Mediana: es el valor que se encuentra en el centro cuando los datos están ordenados. Se calcula con median().
- Moda: es el valor que aparece con mayor frecuencia. Puede obtenerse mediante una función creada por el usuario.
Estas medidas permiten resumir la información y conocer el comportamiento general de los datos analizados.
3. Medidas de dispersión
Las medidas de dispersión permiten conocer qué tan separados o distribuidos se encuentran los datos con respecto a un valor central. Son importantes porque ayudan a identificar si los valores son similares o presentan grandes diferencias.

Las principales medidas son:
- Rango: diferencia entre el valor máximo y el mínimo. Se puede calcular con range() y restando ambos extremos.
- Varianza: mide la variabilidad de los datos respecto a la media. En RStudio se utiliza var().
- Desviación estándar: indica cuánto se alejan los datos, en promedio, respecto a la media. Se calcula con sd().
- Rango intercuartílico: representa la diferencia entre el tercer y el primer cuartil. Se obtiene con IQR().
Estas medidas permiten comprender mejor la variabilidad de los datos y complementar los resultados de las medidas de tendencia central.
4. Pruebas de hipótesis
Las pruebas de hipótesis son procedimientos estadísticos que permiten evaluar una afirmación sobre una población utilizando información obtenida de una muestra.

Se utilizan principalmente dos hipótesis:
- Hipótesis nula (H₀): plantea que no existe una diferencia, relación o efecto estadísticamente significativo.
- Hipótesis alternativa (H₁): plantea que sí existe una diferencia, relación o efecto significativo.
En RStudio se pueden realizar diferentes pruebas estadísticas, como:
- t.test(): permite comparar medias.
- chisq.test(): permite evaluar asociaciones entre variables categóricas.
- wilcox.test(): permite realizar comparaciones mediante una prueba no paramétrica.
Los resultados se interpretan mediante el valor p. Generalmente, si el valor p es menor que 0.05, se rechaza la hipótesis nula. Sin embargo, la interpretación también depende del tipo de prueba y del nivel de significancia establecido.
5. Análisis de correlación
El análisis de correlación permite identificar si existe una relación entre dos variables y conocer la dirección e intensidad de dicha relación.

En RStudio se utiliza principalmente la función cor() para calcular el coeficiente de correlación.

Los tipos principales son:
- Correlación positiva: ambas variables aumentan o disminuyen en la misma dirección.
- Correlación negativa: cuando una variable aumenta, la otra tiende a disminuir.
- Correlación nula o cercana a cero: no se identifica una relación lineal importante entre las variables.
El coeficiente de correlación de Pearson toma valores entre -1 y +1. Cuanto más cercano esté a estos extremos, mayor será la intensidad de la relación lineal. Es importante recordar que una correlación no significa necesariamente que una variable sea la causa de la otra.
6. Interpretación de resultados
La interpretación de resultados es el proceso mediante el cual se analizan y explican los datos obtenidos después de aplicar los procedimientos estadísticos en RStudio.

Esta etapa permite comprender el significado de los valores, identificar patrones, comparar resultados y establecer conclusiones relacionadas con el tema investigado.

Para realizar una interpretación adecuada se deben considerar:
- Los valores obtenidos en las tablas de frecuencias.
- Los resultados de la media, mediana y moda.
- La variabilidad representada por las medidas de dispersión.
- Los valores p de las pruebas de hipótesis.
- La dirección e intensidad de las relaciones entre variables.
