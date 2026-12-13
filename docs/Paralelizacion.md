# Informe de paralelización

## Qué se paralelizó

Todo el paralelismo se construye con `parallel` del paquete `common`. No usamos colecciones paralelas (`.par`). Cada
versión paralela produce exactamente el mismo resultado que su versión secuencial, y eso se verificó con pruebas.

Para razonar sobre las ganancias usamos el modelo de trabajo y profundidad visto en clase: el trabajo `W` es el costo
total de la computación y la profundidad `D` es el costo del camino más largo de dependencias. Con `parallel`, la
profundidad de dos tareas es el máximo de las profundidades (más una constante), no su suma, y el tiempo con `P` núcleos
se estima como `T_P ≈ D + W/P`.

**Paralelismo de datos: `huellasPar`.** Resumir un documento no depende de los demás. `huellasPar` parte el corpus en
dos mitades, calcula la huella de cada mitad en paralelo y concatena los resultados en el mismo orden. El trabajo total
es el mismo que el de `huellas`, pero la profundidad es aproximadamente la mitad, porque la partición se hace una sola
vez y no se vuelve a subdividir. Por eso esta etapa no puede usar más de dos núcleos.

**Paralelismo de tareas (dividir y vencer):**

- `similitudesPar` trabaja sobre el vector de parejas. Si quedan como máximo `corte` parejas, las compara de forma
  secuencial. Si no, parte el vector en dos mitades, resuelve las dos con `parallel` y concatena, de modo que el orden
  de las mediciones es el de las parejas de entrada. El trabajo es proporcional al número de parejas; la profundidad es
  la de resolver secuencialmente un bloque de `corte` parejas más el coste de los niveles de partición. Es la etapa que
  más se beneficia del paralelismo, porque en la solución directa concentra casi todo el tiempo y crece con $n^2$.

- `indiceInvertidoPar` construye el índice de cada mitad del corpus en paralelo y después los une con `fusionar`. Hay un
  detalle que no avisan los tipos: la mitad derecha se indexa sobre un vector que empieza en cero, así que hay que
  sumarle el tamaño de la mitad izquierda a todos sus documentos antes de fusionar. Cuando un fragmento aparece en dos
  índices, `fusionar` une los dos conjuntos de documentos. Esa corrección del desplazamiento y la fusión se ejecutan en
  un solo hilo y son trabajo que la versión secuencial no tiene.
- **`detectarDirectoPar`** combina `huellasPar` y `similitudesPar` sobre todas las parejas.
- **`detectarConIndicePar`** combina `huellasPar`, `indiceInvertidoPar` y `similitudesPar` aplicada solo a las parejas
  candidatas.

**Lo que no paralelizamos:**

- `parejas`, `parejasCandidatas` y `ranking`. Se ejecutan una sola vez sobre estructuras ya construidas y su costo es
  pequeño frente al de las demás etapas (tabla 7 del anexo). Paralelizarlas añadiría sobrecarga sin una ganancia clara.
- La normalización y la construcción de fragmentos dentro de un documento. Cada documento ya es una unidad pequeña de
  trabajo; lo que repartimos es el conjunto de documentos o de parejas.
- `huellasPar` e `indiceInvertidoPar` parten el trabajo en solo dos tareas (una por mitad del corpus). No lo hicimos
  recursivo, así que esas dos etapas no pueden usar más de dos núcleos. Esto limita lo que se puede ganar y lo retomamos
  en el análisis de Amdahl.

## Condiciones de la medición

| Parámetro                             | Valor                                   | 
|---------------------------------------|-----------------------------------------|
| Palabras por documento, `t`           | 500                                     |
| Vocabulario, `v`                      | 40                                      |
| Tamaño de fragmento, `k`              | 4                                       |
| Corte                                 | 128                                     |
| Equipo                                | MacBook Air M5, 16 GB de memoria        |
| Sistema operativo                     | macOS 27.2.1                            |
| Procesadores disponibles según la JVM | 10 (4 de rendimiento y 6 de eficiencia) |
| Java                                  | OpenJDK 17.0.20.1                       |
| Memoria de la JVM                     | `-Xms4g -Xmx4g`                         |

Otros parámetros fijos: umbral 0,05 y `p` = 20. 
Herramienta: ScalaMeter 0.21, con `withWarmer(new Warmer.Default) measure`. Las mediciones adicionales (otros valores de `t`,
de corte, de `v` y `k`) están en el anexo, al final.

**Método.**
Cada punto se mide con ScalaMeter después de dejar que la JVM se caliente con `Warmer.Default`, para no medir la
compilación inicial. Hicimos tres corridas completas, con cinco minutos de pausa entre ellas, y cada tabla reporta la
mediana de las tres. Donde hace falta, damos también el rango (mínimo y máximo). Cada corrida genera sus corpus con 
`corpusAlAzar`, así que el número de parejas candidatas cambia un poco de una corrida a otra, y filas distintas usan
corpus distintos aunque tengan los mismos parámetros. Las tres corridas se hicieron con el equipo conectado a la 
corriente y sin otros programas abiertos; el sistema no registró avisos térmicos ni de rendimiento. 

**Alcance.**
Los tiempos dependen de la máquina: cuántos núcleos reales tiene, su frecuencia y su memoria cambian las cifras.
En otros computadores los tiempos absolutos serán distintos. Lo que debería mantenerse es la forma de las tablas y el
sentido de las tendencias.

## Tabla 1: la solución directa contra su versión paralela

| Docs `n` | Secuencial (ms) | Paralela (ms) | Aceleración (%) | Veces | Rango de veces |
|----------|-----------------|---------------|-----------------|-------|----------------|
| 50       | 22,0            | 5,9           | 73,3            | 3,8   | 3,7 a 3,8      |
| 100      | 79,3            | 17,3          | 78,3            | 4,6   | 4,5 a 4,7      |
| 200      | 291,0           | 52,3          | 82,0            | 5,6   | 5,5 a 5,6      |
| 400      | 1141,2          | 209,0         | 81,7            | 5,5   | 5,5 a 5,7      |

La aceleración es (secuencial - paralela) / secuencial. "Veces" = secuencial / paralela, y es la mediana de las tres 
razones, una por corrida; por eso puede no coincidir exactamente con el cociente de las dos columnas de tiempos.

## Tabla 2: los dos algoritmos secuenciales, y cuántas parejas sobreviven

| Docs `n` | Parejas totales | Candidatas | Directo (ms) | Con índice (ms) |
|----------|-----------------|------------|--------------|-----------------|
| 50       | 1225            | 113        | 22,0         | 23,2            |
| 100      | 4950            | 439        | 79,3         | 53,7            |
| 200      | 19900           | 1743       | 291,0        | 133,8           |
| 400      | 79800           | 7019       | 1141,2       | 367,4           |

Las candidatas son la mediana de las tres corridas; cambian porque cada corrida genera corpus nuevos. 

## Tabla 3: la solución con índice, secuencial contra paralela

| Docs `n` | Con índice (ms) | Con índice paralela (ms) | Aceleración (%) | Veces | Rango de veces |
|----------|-----------------|--------------------------|-----------------|-------|----------------|
| 50       | 23,2            | 18,8                     | 19,0            | 1,2   | 1,2 a 1,3      |
| 100      | 53,7            | 39,4                     | 28,0            | 1,4   | 1,4 a 1,4      |
| 200      | 133,8           | 95,1                     | 28,9            | 1,4   | 1,4 a 1,4      |
| 400      | 367,4           | 212,9                    | 45,7            | 1,8   | 1,7 a 2,0      |

## Análisis

### 1. Tamaños en los que el paralelismo gana y tamaños en los que la sobrecarga pesa

**Solución directa.** El paralelismo gana en todos los tamaños medidos y la ganancia crece con n: de 3,8 veces con n = 50 a 5,6 veces con n = 200 y 5,5 veces con n = 400 (tabla 1). Con pocos documentos hay poco trabajo que repartir y el costo fijo de crear y esperar tareas pesa proporcionalmente más; a medida que n crece, el trabajo de comparar parejas crece con $n^2$ y ese costo queda diluido. Desde n = 200 la ganancia se estabiliza (5,6 y 5,5 veces, con rangos que se solapan). Queda por debajo de los 10 procesadores que reporta la JVM. El equipo tiene 4 procesadores de rendimiento y 6 de eficiencia, y una explicación posible,
que no medimos, es que no todos aportan lo mismo.
Por etapa (tabla 4 del anexo), `similitudesPar` alcanza entre 4,6 y 6,1 veces, `huellasPar` entre 1,8 y 2,0 veces (solo parte en dos tareas) e `indiceInvertidoPar` entre 1,2 y 1,5 veces.

**Solución con índice.** La ganancia es menor, entre 1,2 y 1,8 veces, y crece con n (tabla 3). Con n = 400 el paralelismo ahorra unos 155 ms de 367. En ninguno de los tamaños medidos el paralelismo pierde; donde menos rinde es con n = 50 (1,2 veces), porque hay poco trabajo que repartir.

**Largo de los documentos.** Con la solución directa la ganancia no depende de `t`: 5,4, 5,5 y 5,4 veces con t = 300, 500 y 1000 (tabla 5 del anexo). Con el índice sí crece: 1,3, 1,5 y 2,1 veces. Probablemente porque con documentos largos comparar las parejas candidatas pesa más (63,1 ms con t = 300 contra 509,2 ms con t = 1000) y esa es la parte que se reparte. Con n = 200 y t = 500, el directo tarda 293,3 ms en la tabla 5 y 291,0 ms en la tabla 1: las dos mediciones coinciden.

### 2. Valor de `corte` que mejor funciona

La tabla 6 del anexo reporta siete valores separados por un factor de cuatro, de 4 a 16384, con n = 200 y t = 500.
Cada celda es la mediana de las tres corridas y entre paréntesis va el rango.

- **Directo.** Entre 4 y 256 la curva es casi plana (53,7 a 56,4 ms): la diferencia entre el menor y el mayor es de unos 3 ms, alrededor del 5%, y no la interpretamos. Sube desde 1024 (59,3 ms) y con 4096 llega a 65,6 ms. Con 16384 el tiempo es 157,9 ms, apenas 1,8 veces mejor que el secuencial (290,2 ms): n = 200 tiene 19900 parejas, así que ese corte parte el trabajo una sola vez en dos hojas. No sirve como control.

- **Con índice.** Va de 91,7 ms con corte 4 a 99,7 ms con 1024. Con 4096 y 16384, que superan las 1743 parejas candidatas, `similitudesPar` no se parte y esa etapa corre de forma secuencial (115,4 y 112,0 ms; el secuencial de esa corrida es 134,0 ms).

El criterio es el esperado del enfoque dividir y vencer: un corte demasiado grande deja núcleos sin trabajo. Un corte pequeño no mostró penalización en nuestras mediciones. Se usó 128, que está dentro del tramo plano; entre 64 y 256 la diferencia medida fue de 1,4 ms con el directo.

**Control y estimación (tabla 8 del anexo).**
Para ver el efecto del corte en tres tamaños se midió la aceleración de `similitudesPar` contra `similitudes` con cinco cortes y se comparó con la estimada $W / (D + W / P)$, donde $W$ es el número de parejas, $D$ la profundidad de la recursión (los niveles de partición más el tamaño de la hoja más grande) y $P = 10$. Entre paréntesis va la estimada.

- **Control.** Con el corte igual al número de parejas no se reparte nada. La aceleración medida es 1,00 (rango de 1,00 a 1,03) en los tres tamaños, así que la versión paralela sin partir no gana ni pierde y la ganancia de las otras columnas viene del reparto. La estimación da 0,91 porque el modelo suma $W / P$ aunque no haya reparto; es un límite del modelo.

- **Medido contra estimado.** La estimación siempre da más que lo medido: con n = 400 va de 9,27 a 9,98 veces y lo medido de 5,37 a 5,63. Las dos suben al bajar el corte, pero lo medido sube mucho menos: con n = 400 va de 5,37 con corte 1024 a 5,63 con corte 4, y con n = 100 de 4,61 a 5,99. Lo que no explica el modelo es el tope de unas 5,5 veces; una hipótesis, que no medimos, son los 4 procesadores de rendimiento y 6 de eficiencia.

- **Costo de crear tareas.** Medimos $c = 5,85\ \mu s$ por llamada a `parallel` (rango de 5,83 a 5,95), llamándola 10000 veces con tareas vacías y dividiendo. Con n = 400 y corte 4 son 30647 llamadas, unos 179 ms de sobrecarga sumada frente a 1103 ms de tiempo secuencial; con corte 1024 son 127 llamadas y 0,7 ms. Aun así, la aceleración medida no cae con el corte pequeño. $c$ se midió desde el hilo principal y con tareas vacías, así que puede sobrestimar el costo dentro del grupo de hilos; no lo comprobamos. 

### 3. Efecto de `v` y `k` sobre las parejas candidatas

Dos documentos comparten un fragmento de `k` palabras con una probabilidad que cae rápidamente al aumentar `k` o `v`, y el índice solo conserva las parejas que comparten al menos un fragmento. La tabla de supervivencia del anexo lo confirma (n = 100, t = 500, mediana de tres corridas):

- Con `v = 40`, pasar de `k = 3` a `k = 4` baja la fracción de 97,7% a 8,7%, y con `k = 5` queda en 0,2%.
- Con `k = 4`, subir `v` de 20 a 40 la baja de 76,5% a 8,7%, y con `v = 100` queda en 0,3%.

En los extremos el experimento deja de ser informativo: con `v = 20` y `k = 3` sobreviven todas las parejas y el índice no descarta nada, y con `v = 400` casi ninguna sobrevive, de modo que no hay qué comparar. Por eso se trabajó en `v = 40` y `k = 4`, dentro del rango del 5% al 80% que plantea el enunciado.

En las instancias de las tablas, la fracción medida fue 9,2% con n = 50, 8,9% con n = 100 y 8,8% con n = 200 y n = 400 (113 de 1225, 439 de 4950, 1743 de 19900 y 7019 de 79800 parejas). Es estable respecto de n, como corresponde a una cantidad que depende de `v`, `k` y `t` y no del número de documentos.

### 4. Índice invertido o paralelismo: cuál rinde más

En nuestras mediciones rinde más el paralelismo. Con n = 400, el índice secuencial baja el tiempo de 1141,2 a 367,4 ms (3,1 veces), mientras que el paralelismo aplicado a la solución directa lo baja a 209,0 ms (5,5 veces). Con n = 200 son 5,6 veces contra 2,2, y con n = 100, 4,6 contra 1,5. Con n = 50 el índice ni siquiera gana: 23,2 ms contra 22,0 ms del directo, porque construirlo tiene un costo fijo.

La diferencia de fondo es que el índice disminuye el trabajo total (descarta alrededor del 91% de las parejas: 7019 candidatas de 79800), pero construirlo cuesta (`indiceInvertido` toma 184,8 ms con n = 400, tabla 7 del anexo) y es una etapa que apenas se reparte. En cambio comparar parejas es justo lo que el paralelismo reparte mejor: `similitudesPar` alcanza 5,9 veces con n = 400. La tabla de ejemplo del enunciado tiene el mismo orden con n = 400: 249 ms para el directo paralelo y 333 ms con índice.

### 5. ¿Se acumulan las dos ganancias?

No. Con n = 400, aplicar el paralelismo a la solución con índice la baja de 367,4 a 212,9 ms (1,8 veces, tabla 3; el rango de las tres corridas va de 1,7 a 2,0), mientras que sobre la solución directa daba 5,5 veces. El producto de las dos ganancias individuales sería 3,1 x 5,5, cerca de 17 veces, y pasar de la directa secuencial (1141,2 ms) a la de índice paralela (212,9 ms) da 5,4 veces. Aplicar las dos a la vez queda prácticamente igual que solo paralelizar la directa (209,0 ms contra 212,9 ms), y con n = 200 es peor (95,1 ms contra 52,3 ms).

**A dónde se fue el trabajo.** El paralelismo ganaba en la solución directa porque casi todo el tiempo estaba en `similitudes` sobre 79800 parejas (1115,1 ms con n = 400, tabla 4), que es justamente lo que `similitudesPar` reparte bien. El índice descarta la mayoría de esas parejas, y `similitudes` pasa a ocupar solo 108,5 ms (tabla 7 del anexo).
Una vez hecho eso, el tiempo lo dominan otras etapas:

- `indiceInvertido` (184,8 ms, el 56,4% de la suma de etapas), que `indiceInvertidoPar` solo parte en dos mitades. Esa versión paralela gana poco por sí misma: 1,2 veces con n = 50, 1,3 con n = 200 y 1,5 con n = 400 (tabla 4).
- `desplazar` y `fusionar` (35,6 ms), que son trabajo extra de la versión paralela y se ejecutan en un solo hilo.
- `parejasCandidatas` (15,7 ms), que no se reparte.

En resumen: la parte que sabíamos repartir bien se encogió con el índice, y las partes que quedaron o se reparten en solo dos tareas o no se reparten.

### 6. Techo de aceleración según la ley de Amdahl, y comparación con lo medido

**Modelo.** Con `P` núcleos, la aceleración es `S_P = 1 / (f + (1 - f)/P)`, donde `f` es la fracción del tiempo que no
se reparte, y con infinitos núcleos el techo es `1/f`. La fracción `f` no se supuso: se midió para la solución con
índice con n = 400, a partir de las etapas de la tabla 7 (mediana de las tres corridas; entre corchetes, el rango).

**Fracción que no se reparte.** No se reparten `parejasCandidatas` (15,7 ms), `ranking` (0,011 ms) y, en la versión
paralela, `desplazar` más `fusionar` (35,6 ms). Frente a la suma de las etapas secuenciales (327,5 ms):
`f = (15,7 + 0,011 + 35,6) / 327,5 ≈ 15,7 %` [15,0 a 16,1]. El techo clásico es `1/f ≈ 6,4` veces [6,2 a 6,7].

**Techo con las etapas que solo se parten en dos.** Ese 6,4 es optimista: supone que todo lo demás se reparte entre los
10 procesadores. Pero `huellas` (19,1 ms) e `indiceInvertido` (184,8 ms) se parten solo en dos tareas, así que, con
cualquier número de núcleos, tardan como mínimo la mitad. Solo `similitudes` (108,5 ms) se reparte entre todos. Con
P = 10: `T ≈ 51,3 + (19,1 + 184,8) / 2 + 108,5 / 10 ≈ 164 ms`, es decir `S ≈ 327,5 / 164 ≈ 2,0` veces. Con infinitos
núcleos sube solo a unas 2,1 veces (2,1 a 2,2 según la corrida).

**Lo medido.** En esta misma medición, la solución con índice tardó 365,8 ms en secuencial y 220,4 ms en paralelo:
1,7 veces [1,7 a 1,9]. Es una medición aparte de la tabla 3 (367,4 y 212,9 ms, 1,8 veces) y las dos coinciden.

**Comparación.** Lo medido (1,7) queda cerca del techo del modelo con las etapas en dos tareas (2,0) y lejos del techo
clásico (6,4). El modelo no incluye el costo de crear y esperar tareas (`c` = 5,85 µs por llamada a `parallel`, sección
2) ni que no todos los procesadores rindan igual; son causas posibles de la diferencia entre 1,7 y 2,0, que no medimos
   por separado.

**Conclusión.** Para esta implementación, en esta máquina, el techo realista de la solución con índice paralela es de
unas 2 veces, y agregar núcleos casi no lo sube. Lo que limita es `indiceInvertido`, que es el 56,4 % de la suma de
etapas y solo se parte en dos. Si se repartiera entre los 10 procesadores como `similitudes`, el mismo modelo daría
unas 3,6 veces (`51,3 + 19,1 / 2 + 184,8 / 10 + 108,5 / 10 ≈ 90 ms`); es una estimación, no una medición. Esto coincide
con lo visto en clase: reducir la parte que no se reparte rinde más que aumentar el número de núcleos.

## Anexo: mediciones adicionales

Son las mediciones que usa el análisis además de las tres tablas principales.

### Fracción de parejas que sobreviven al índice (%)

Se midió con n = 100 y t = 500.

| v \ k  | k = 3  | k = 4 | k = 5 |
|---------|--------|-------|-------|
| v = 20 | 100,0| 76,5 | 7,0  |
| v = 40 | 97,7 | 8,7  | 0,2  |
| v = 100 | 21,7  | 0,3  | 0,0  |
| v = 400 | 0,4  | 0,0  | 0,0  |

### Tabla 4: cada etapa por separado (ms)

| Docs `n` | huellas | huellasPar | similitudes (todas las parejas) | similitudesPar | indiceInvertido | indiceInvertidoPar |
|----------|---------|------------|---------------------------------|----------------|-----------------|--------------------|
| 50       | 3,2     | 1,8       | 18,4                           | 4,0        | 16,1            | 13,2               |
| 100      | 5,0    | 2,6        | 73,2                           | 13,6          | 32,0          | 24,1               |
| 200      | 9,8    | 5,0       | 272,1                          | 44,5          | 71,8           | 55,5              |
| 400      | 20,2    | 10,2       | 1115,1                        | 190,6         | 199,2           | 131,8            |

### Tabla 5: efecto del largo `t`, con n = 200 (ms)

| t    | Directo | Directo par | Veces | Con índice | Con índice par. | Veces |
|------|---------|-------------|-------|------------|-----------------|-------|
| 300  | 154,6 | 28,7      | 5,4  | 63,1     | 46,4         | 1,3   |
| 500  | 293,3  | 53,7      | 5,5   | 138,5    | 95,5         | 1,5   |
| 1000 | 736,5  | 135,0    | 5,4  | 509,2   | 241,0     | 2,1   |

### Tabla 6: efecto del corte, con n = 200 y t = 500 (ms)

| Corte | Directo par. | Con índice par. | 
|-------|------------------------------|---------------------------------|
| 4     | 53,7 (52,7 a 53,8) | 91,7 (90,2 a 93,2)           | 
| 16    | 55,3 (54,0 a 55,6)      | 92,0 (91,0 a 93,1)         |
| 64    | 55,0 (53,5 a 55,3)      | 93,4 (90,5 a 95,7)          | 
| 256   | 56,4 (56,4 a 56,8)        | 96,9 (92,0 a 97,2)        | 
| 1024  | 59,3 (56,8 a 59,9)       | 99,7 (98,6 a 101,2)          | 
| 4096  | 65,6 (63,1 a 66,8)       | 115,4 (113,9 a 116,8)           | 
| 16384 | 157,9 (154,8 a 160,3)        | 112,0 (111,7 a 115,7)         | 

Cada celda es la mediana de las tres corridas y entre paréntesis va el rango. 
Referencia secuencial con n = 200: directo 290,2 ms, con índice 134,0 ms (medianas).

### Tabla 7: desglose de la solución con índice (n = 400, ms)

| Etapa                                              | Tiempo (ms) | Parte de la suma (%) | Cómo se reparte |
|---------------------------------------------------------|-------------|--------------------------|-----------------|
| huellas                                            | 19,1      | 5,8                 | 2 tareas        |
| indiceInvertido                                    | 184,8     | 56,4                 | 2 tareas        |
| parejasCandidatas                                  | 15,7         | 4,7                 | no se reparte   |
| similitudes (sobre las candidatas)                      | 108,5       | 33,1                 | hasta el corte  |
| ranking                                            | 0,011        | 0,003                 | no se reparte   |
| **Suma de las etapas (secuencial)**                | **327,5**   | 100,0                  |                 |
| desplazar + fusionar (solo en la versión paralela) | 35,6       | 10,9                     | no se reparte   |

### Tabla 8: aceleración de `similitudesPar` por tamaño y corte

| Docs `n` | Parejas | Secuencial (ms) | corte = 4 | corte = 16 | corte = 64 | corte = 256 | corte = 1024 | control (corte = parejas) | 
|----------|--------|-----------------|-----------|------------|--------------|-------------|--------------|---------------------------|
| 100 | 4950 | 70,0 | 5,99 (9,72) | 5,72 (9,63)| 5,70 (9,15)  | 5,21 (7,56)  | 4,61 (4,43) | 1,00 (0,91)| 
| 200 | 19900 | 278,4 | 5,89 (9,92) | 5,60 (9,90) | 5,64 (9,76) | 5,45 (9,24) | 5,01 (7,60) | 1,00 (0,91) |
| 400 | 79800 | 1103,2| 5,63 (9,98) | 5,50 (9,97) | 5,50 (9,94) | 5,40 (9,80) | 5,37 (9,27) | 1,00 (0,91) |

Medida contra `similitudes`, con t = 500, v = 40 y k = 4. Entre paréntesis va la aceleración estimada $W / (D + W / P)$ con $P = 10$. La última columna es el control: corte igual al número de parejas.
Cada celda es la mediana de las tres corridas. El rango del control es de 1,00 a 1,03.

## Limitaciones y trabajo pendiente

- **Una sola máquina.** Todo se midió en un MacBook Air M5. Los tiempos absolutos y el tope de aceleración dependen de
 los núcleos del equipo; en otro computador las cifras serán otras. 
- **Tres corridas.** Cada tabla es la mediana de tres corridas, con el rango donde hace falta. Tres corridas muestran la 
 variación, pero no bastan para separar con rigor diferencias pequeñas, por ejemplo entre cortes de 4 a 256 (tabla 6).
- **Hipótesis sin medir.** El tope de unas 5,5 veces con 10 procesadores podría deberse a que 4 son de rendimiento y 6 de eficiencia; no lo comprobamos. 
- **Diferencia sin explicar.** La suma de las etapas medidas por separado (327,5 ms) es unos 40 ms menor que la ejecución
 completa de la solución con índice (365,8 ms). No identificamos de dónde sale esa diferencia. 
- **Trabajo pendiente.** Paralelizar de forma recursiva `huellasPar` e `indiceInvertidoPar`, que hoy usan solo dos tareas. 