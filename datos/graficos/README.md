ESTADÍSTICA DESCRIPTIVA: RESUMEN DE DATOS
Gráficos estadísticos
La estadística descriptiva permite organizar, resumir y presentar grandes cantidades de datos de manera sencilla. Una de sus herramientas más importantes son los gráficos estadísticos, ya que permiten representar visualmente la información, facilitando la identificación de patrones, diferencias, tendencias y comportamientos de las variables.

En RStudio se pueden elaborar diferentes tipos de gráficos mediante funciones y paquetes especializados, como ggplot2, que permiten presentar los resultados de una investigación de forma clara y ordenada.

1. Gráficos de barras
Los gráficos de barras representan datos mediante barras rectangulares cuya altura o longitud indica la frecuencia o cantidad de cada categoría. Se utilizan principalmente para comparar variables cualitativas, como sexo, grupo sanguíneo, estado civil o nivel educativo.

En RStudio se pueden elaborar utilizando la función barplot() o el paquete ggplot2.

Su principal utilidad es comparar cantidades e identificar fácilmente qué categoría presenta mayor o menor frecuencia.

2. Histogramas
Los histogramas son gráficos que permiten representar la distribución de una variable cuantitativa mediante barras unidas entre sí. Los datos se agrupan en intervalos, mostrando la frecuencia con la que aparecen los valores dentro de cada intervalo.

En RStudio se utiliza principalmente la función hist().

Son útiles para analizar variables como edad, peso, talla, temperatura o presión arterial, ya que permiten observar la concentración y distribución de los datos.

3. Diagramas de dispersión
Los diagramas de dispersión representan la relación entre dos variables cuantitativas mediante puntos ubicados en un plano cartesiano. Cada punto corresponde a una observación y permite identificar si existe una relación entre ambas variables.

En RStudio se pueden elaborar mediante la función plot() o utilizando geom_point() del paquete ggplot2.

Se utilizan para observar relaciones entre variables, por ejemplo, entre la estatura y el peso de un grupo de personas.

4. Diagramas de caja
Los diagramas de caja, también conocidos como boxplots, permiten resumir la distribución de un conjunto de datos mediante sus cuartiles, mediana y valores extremos. También ayudan a identificar posibles valores atípicos.
En RStudio se utiliza la función boxplot() o geom_boxplot() del paquete ggplot2.
Son importantes para comparar la distribución de diferentes grupos y reconocer la variabilidad de los datos.

5. Gráficos de líneas
Los gráficos de líneas representan datos mediante puntos conectados por líneas, permitiendo observar los cambios o tendencias de una variable a lo largo del tiempo.

En RStudio se pueden elaborar mediante la función plot(type = \"l\") o utilizando geom_line() del paquete ggplot2.

Se utilizan para analizar la evolución de diferentes fenómenos, como el número de pacientes atendidos por mes, los cambios de temperatura o la variación de indicadores de salud.
Importancia de los gráficos estadísticos en RStudio
Los gráficos estadísticos son fundamentales porque permiten transformar datos numéricos en representaciones visuales fáciles de comprender. Además, ayudan a identificar patrones, comparar resultados, detectar valores atípicos y comunicar los hallazgos de una investigación.
