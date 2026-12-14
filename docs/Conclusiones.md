# Conclusiones

Durante el desarrollo del proyecto se aprendió que detectar similitudes entre documentos requiere varios procesos,
como normalizar textos, generar fragmentos y calcular su similitud mediante Jaccard. También descubrimos que no basta
que el programa funcione, sino que debemos comprobar que sus funciones produzcan resultados correctos y analizar su
eficiencia.

Si volviéramos a comenzar, organizaríamos mejor las pruebas desde el inicio y evaluaríamos antes las diferentes
soluciones. Esto nos permitiría identificar errores más fácilmente y comparar el rendimiento de los algoritmos con mayor
precisión.

Finalmente, comprendimos que el rendimiento depende tanto del algoritmo usado como de la cantidad de documentos. Aunque
realizamos pruebas con corpus de hasta 400 documentos, todavía desconocemos el límite real de nuestra solución. Quedó
pendiente evaluar conjuntos más grandes y paralelizar de forma recursiva la construcción del índice, que es la etapa que 
más limita la versión paralela.    

## Amelia

Me encargué de `detectarDirecto`, `detectarConIndice`, `similitudesPar`, `fusionar`, `indiceInvertidoPar` y 
`detectarConIndicePar`, también participé en la elaboración de los informes del proyecto

Durante el proyecto comprendí que dividir el trabajo en varias tareas no siempre garantiza que el programa sea más 
rapido, también se debe tener en cuenta el tiempo necesario para unir los resultados. Las mediciones permitieron 
observar que reducir la cantidad de comparaciones tampoco garantiza un menor tiempo de ejecución

Si volviera a realizar el proyecto, evaluaría diferentes formas de dividir el trabajo y realizaría pruebas desde el 
inicio para identificar posibles mejoras. También realizaría pruebas con una mayor cantidad de documentos, porque 
desconocemos el límite de nuestra solución 

## Andrés

Me encargué de `normalizar`, `fragmentos`, `jaccard`, `parejas`, `parejasCandidatas` y `ranking`, con sus informes de 
proceso y de corrección. Son las etapas que no se reparten entre hilos: en la solución con índice de n = 400,
`parejasCandidatas` toma 15,7 ms (4,7 % del total) y `ranking` solo 0,011 ms, así que paralelizarlas no habría dado ganancia.

Lo que resultó distinto de lo esperado fue la comparación entre el índice y el paralelismo. 
Esperaba que el índice rindiera más. En el Mac pasó lo contrario en todos los tamaños: con n = 400 
la solución directa paralela mejora 5,5 veces y el índice secuencial 3,1 veces. Con n = 50 el índice 
ni siquiera gana (23,2 ms contra 22,0 ms del directo), porque construirlo tiene un costo fijo. 

Si empezara de nuevo, cambiaría `parejasCandidatas`: hoy genera todas las parejas hasta el mayor índice y las filtra, en vez
de construir directamente las candidatas. No medí esa alternativa, así que es una opinión; el beneficio sería pequeño porque
la etapa pesa menos del 5 %.

## Katherine

Me encargué de `huella`, `huellas`, `similitudes`, `indiceInvertido`, `huellasPar` y `detectarDirectoPar`. 
También aporté en la elaboración de los diferentes documentos del proyecto.

Durante el desarrollo aprendí cómo dividir un documento en fragmentos de k palabras y cómo comparar dos documentos 
para saber qué tan similares son. También comprendí que el índice invertido nos ayuda a evitar comparaciones 
innecesarias, ya que permite identificar los documentos que tienen fragmentos en común.

Algo que no esperaba era que, al utilizar 10 procesadores, no se alcanzara el rendimiento esperado: el modelo teórico 
estimaba que la versión paralela de `similitudes` sería casi 10 veces más rápida con n = 400 (documentos), pero en las 
pruebas solo obtuvimos una mejora de 5,63 veces, un poco más de la mitad de lo esperado. Una posible explicación es 
que el Mac tiene 4 núcleos de rendimiento y 6 de eficiencia, y no todos aportan lo mismo, aunque no realizamos pruebas 
para comprobarlo. Con estos resultados aprendí que aumentar la cantidad de procesadores no significa que el programa 
vaya a ser proporcionalmente más rápido.

Si volviera a realizar el proyecto, intentaría dividir el trabajo del índice invertido en más partes para aprovechar 
mejor los procesadores y realizaría nuevas pruebas para comprobar si esto mejora los tiempos de ejecución.

