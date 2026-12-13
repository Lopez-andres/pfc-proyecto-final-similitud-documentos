# Informe de proceso: Proyecto final, detección de similitud entre documentos

Dado un conjunto de documentos, se quiere saber cuáles se parecen entre sí. Cada documento
se resume por su **huella**: el conjunto de sus fragmentos de `k` palabras consecutivas. Dos
documentos se comparan con el **índice de Jaccard** de sus huellas, y un **índice invertido**
evita comparar las parejas que no comparten ningún fragmento. 

Este informe muestra cómo se ejecuta cada función: qué llamadas hace, qué queda en la pila 
y cómo se llega al resultado. Cada función tiene su sección, con la misma estructura. 

## Tipos de datos

```Scala
type Fragmento = Vector[String]
type Documento = (String, Vector[String])
type Corpus = Vector[Documento]
type Huella = Set[Fragmento]
type Indice = Map[Fragmento, Set[Int]]
type Pareja = (Int, Int)
type Medicion = (Int, Int, Double)
```

## Corpus de ejemplo 

Las trazas usan el ejemplo 1 del enunciado, con `k = 3`, salvo donde la sección indica otro ejemplo.

| Documento | Texto                           | Palabras | 
|-----------|---------------------------------|----------|
| `d0`      | `el gato duerme en el sofa`     | 6        |
| `d1`      | `el gato duerme en la alfombra` | 6        |
| `d2`      | `la lluvia moja el parque`      | 5        |

Sus huellas con `k = 3` son: 

| Documento | Fragmentos de la huella                                                         | Tamaño |
|-----------|---------------------------------------------------------------------------------|--------|
| `d0`      | `(el, gato, duerme)`, `(gato, duerme, en)`, `(duerme, en, el)`, `(en, el, sofa)` | 4      |
| `d1`      | `(el, gato, duerme)`, `(gato, duerme, en)`, `(duerme, en, la)`, `(en, la, alfombra)` | 4  |
| `d2`      | `(la, lluvia, moja)`, `(lluvia, moja, el)`, `(moja, el, parque)`                | 3      |

# `normalizar`

## Definición del algoritmo 

```Scala
def normalizar(texto: String): Vector[String] = {
    @tailrec
    def recorrer(cs: List[Char], actual: String, acc: Vector[String]) : Vector[String] = cs match {
      case Nil => if (actual.isEmpty) acc else acc :+ actual
      case c :: resto =>
        if (c.isLetterOrDigit) recorrer(resto, actual + c, acc)
        else if (actual.isEmpty) recorrer(resto, "", acc)
        else recorrer(resto, "", acc :+ actual)
    }
    recorrer(texto.toLowerCase.toList, "", Vector())
  }
```

* `normalizar` recibe un texto y devuelve el vector de sus palabras en minúsculas, sin signos
  de puntuación y sin cadenas vacías.

* El trabajo lo hace la función interna `recorrer`, que revisa el texto carácter por carácter.
  Recibe tres parámetros:
    * `cs`: los caracteres que faltan por revisar. 
    * `actual`: la palabra que se está armando.
    * `acc`: el acumulador con las palabras ya terminadas.
* `@tailrec` comprueba que `recorrer` sea recursión de cola.

## Explicación paso a paso

### Caso base

```Scala
case Nil => if (actual.isEmpty) acc else acc :+ actual
```

Cuando no quedan caracteres, se devuelve el acumulador. Si había una palabra a medio armar 
se agrega primero: así no se pierde la última palabra de un texto que termina en letra. 

### Caso recursivo 

```Scala
case c :: resto =>
```

Se toma el primer carácter `c` y hay tres posibilidades:

* **`c` es letra o dígito:** se pega a `actual` y se sigue con el resto. 
* **`c` es separador y `actual` está vacía:** no hay palabra que cerrar, se salta. Esto evita
  las cadenas vacías cuando hay dos separadores seguidos. 
* **`c` es separador y `actual` tiene letras:** la palabra terminó. Se agrega a `acc` y
  `actual` vuelve a quedar vacía. 

En los tres casos la llamada a `recorrer` es la última operación: no queda nada pendiente. 

## Llamados de pila en recursión de cola 

Ejemplo:

```Scala
normalizar("El, gato")
```

Primero `toLowerCase` deja `"el, gato"` y `toList` lo convierte en una lista de caracteres. 
En la tabla, `cs` se escribe como texto para abreviar. 

| Paso | `cs`         | `c`     | `actual` | `acc`          | Qué pasa                                  |
|------|--------------|---------|----------|----------------|-------------------------------------------|
| 1    | `"el, gato"` | `e`     | `""`     | `Vector()`     | letra: se pega a `actual`                 |
| 2    | `"l, gato"`  | `l`     | `"e"`    | `Vector()`     | letra: se pega a `actual`                 |
| 3    | `", gato"`   | `,`     | `"el"`   | `Vector()`     | separador: se cierra la palabra `"el"`    |
| 4    | `" gato"`    | espacio | `""`     | `Vector("el")` | separador con `actual` vacía: se salta    |
| 5    | `"gato"`     | `g`     | `""`     | `Vector("el")` | letra: se pega a `actual`                 |
| 6    | `"ato"`      | `a`     | `"g"`    | `Vector("el")` | letra: se pega a `actual`                 |
| 7    | `"to"`       | `t`     | `"ga"`   | `Vector("el")` | letra: se pega a `actual`                 |
| 8    | `"o"`        | `o`     | `"gat"`  | `Vector("el")` | letra: se pega a `actual`                 |
| 9    | `Nil`        | —       | `"gato"` | `Vector("el")` | caso base: se agrega `"gato"` y se devuelve |

Resultado: `Vector("el", "gato")`.

## Comportamiento de la pila

Son 9 llamadas a `recorrer`, pero nunca hay 9 marcos en la pila. Como la llamada recursiva es
lo último que se hace, el marco actual se **reemplaza** por el siguiente: lo único que cambia
son los valores de `cs`, `actual` y `acc`. La pila se mantiene de tamaño constante sin importar 
el largo del texto, y el resultado se devuelve una sola vez, desde el caso base. 

## Ejemplo de uso 

```Scala
println(normalizar("El, gato"))           // Vector(el, gato)
println(normalizar("¡Hola, Mundo 2026!")) // Vector(hola, mundo, 2026)
println(normalizar(" ,.;! "))             // Vector()
```

## Diagrama de llamados de pila con recursión de cola 

```mermaid
sequenceDiagram
    participant U as Programa
    participant N as normalizar("El, gato")
    participant R as recorrer (un solo marco)

    U->>N: llamada inicial
    N->>R: cs = "el, gato", actual = "", acc = Vector()
    R->>R: 'e' y 'l' son letras, actual = "el"
    R->>R: ',' cierra la palabra, acc = Vector("el")
    R->>R: el espacio se salta, actual sigue vacía
    R->>R: 'g', 'a', 't', 'o' son letras, actual = "gato"
    R->>R: cs = Nil, se agrega "gato"
    R-->>N: Vector("el", "gato")
    N-->>U: Vector("el", "gato")
```

## Conclusión 

`normalizar` recorre el texto una sola vez con recursión de cola. El estado completo viaja en 
los parámetros `actual` y `acc`, por eso no quedan operaciones pendientes y la pila no crece. 

# `fragmentos`

## Definición del algoritmo

```Scala
def fragmentos(ts: Vector[String], k: Int): Vector[Fragmento] = {
    if (ts.length < k) Vector()
    else ts.take(k) +: fragmentos(ts.tail, k)
}
```

* `fragmentos` recibe las palabras `ts` de un documento y un entero `k`, y devuelve todos los 
  fragmentos de `k` palabras consecutivas, en el orden en que aparecen. 
* Con `t` palabras hay $t - k + 1$ fragmentos cuando $t \geq k$, y ninguno cuando $t < k$.
* Es recursión lineal: cada llamada toma un fragmento y se vuelve a llamar con el resto. 

## Explicación paso a paso 

### Caso base

```Scala
if (ts.length < k ) Vector()
```

Si quedan menos de `k` palabras ya no se puede formar ningún fragmento, y se devuelve el 
vector vacío sin hacer más llamados. 

### Caso recursivo

```Scala 
ts.take(k) +: fragmentos(ts.tail, k)
```

En cada llamada:

* `ts.take(k)` toma las primeras `k` palabras: ese es el fragmento que empieza en la posición actual. 
* `ts.tail` quita la primera palabra, de modo que la ventana se corre una posición.
* `+:` pone el fragmento al frente del resultado de la llamada recursiva. 
* Como falta hacer `+:` después de que la llamada recursiva responda, cada llamada deja una 
  operación pendiente en la pila. 

## Llamados de pila en recursión lineal 

Ejemplo, con las palabras de `d2`:

```scala
fragmentos(Vector("la", "lluvia", "moja", "el", "parque"), 3)
```

### Paso 1: Llamada inicial

```Scala
fragmentos(Vector(la, lluvia, moja, el, parque), 3)
// 5 >= 3 -> Vector(la, lluvia, moja) +: fragmentos(Vector(lluvia, moja, el, parque), 3)
```
### Paso 2: Primera iteración

```Scala
fragmentos(Vector(lluvia, moja, el, parque), 3)
// 4 >= 3 -> Vector(lluvia, moja, el) +: fragmentos(Vector(moja, el, parque), 3)
```

### Paso 3: Segunda iteración 

```Scala
fragmentos(Vector(moja, el, parque), 3)
// 3 >= 3 -> Vector(moja, el, parque) +: fragmentos(Vector(el, parque), 3)
```

### Paso 4: Caso base

```Scala
fragmentos(Vector(el, parque), 3)
// 2 < 3 -> Vector()
```

### Paso 5: Se desenvuelve lo pendiente 

```Scala
fragmentos(Vector(el, parque), 3)               // Vector()
fragmentos(Vector(moja, el, parque), 3)         // Vector((moja, el, parque))
fragmentos(Vector(lluvia, moja, el, parque), 3) // Vector((lluvia, moja, el), (moja, el, parque))
fragmentos(Vector(la, lluvia, moja, el, parque), 3)
// Vector((la, lluvia, moja), (lluvia, moja, el), (moja, el, parque))
```

En el punto más profundo hay 4 llamadas en la pila: 3 esperando su `+:` y el caso base.
Salen $5 - 3 + 1 = 3$ fragmentos, los mismos de la huella de `d2`.

## Diferencia con recursión de cola 

* En `fragmentos` cada llamada espera el resultado de la siguiente para ponerle su fragmento
  al frente. Por eso la pila crece con el documento: con `t >= k` palabras se apilan $t - k + 2$ llamadas, y con `t < k` hay una sola.
* En `normalizar` el resultado parcial viaja en el acumulador y la pila no crece. 

## Ejemplo de uso

```Scala
println(fragmentos(Vector("la", "lluvia", "moja", "el", "parque"), 3))
// Vector(Vector(la, lluvia, moja), Vector(lluvia, moja, el), Vector(moja, el, parque))
println(fragmentos(Vector("el", "parque"), 3)) // Vector()
```

## Diagrama de llamados de pila con recursión lineal

```mermaid
sequenceDiagram
    participant U as Programa
    participant L0 as fragmentos(5 palabras, 3)
    participant L1 as fragmentos(4 palabras, 3)
    participant L2 as fragmentos(3 palabras, 3)
    participant L3 as fragmentos(2 palabras, 3)

    U->>L0: llamada inicial
    L0->>L1: (la, lluvia, moja) pendiente
    L1->>L2: (lluvia, moja, el) pendiente
    L2->>L3: (moja, el, parque) pendiente, caso base

    L3-->>L2: retorna Vector()
    L2-->>L1: retorna 1 fragmento
    L1-->>L0: retorna 2 fragmentos
    L0-->>U: retorna 3 fragmentos
```

## Conclusión 

`fragmentos` desliza una ventana de `k` palabras con recursión lineal. Cada llamada deja un 
`+:` pendiente, así que la pila crece con el número de palabras y el resultado se arma de atrás hacia adelante. 

# `jaccard`

## Definición del algoritmo

```Scala
def jaccard(h1: Huella, h2: Huella): Double = {
    val comunes = (h1 intersect h2).size
    val total = h1.size + h2.size - comunes
    if (total == 0) 0.0 else comunes.toDouble / total
  }
```

* `jaccard` recibe dos huellas y devuelve qué tanto se parecen, con un número entre 0 y 1:


$$J(A, B) = \frac{|A \cap B|}{|A \cup B|}, \qquad J(\emptyset, \emptyset) = 0$$

* No es recursiva: son tres operaciones seguidas y no hay llamadas esperando en la pila. 

## Explicación paso a paso 

* **`comunes`:** `h1 intersect h2` deja los fragmentos que están en las dos huellas, y `.size`
  los cuenta. 
* **`total`:** es el tamaño de la unión. No hace falta construirla, porque 
  $|A \cup B| = |A| + |B| - |A \cap B|$: al sumar los dos tamaños los comunes se cuentan dos 
  veces, y por eso se restan una vez.
* **`total == 0`:** solo pasa cuando las dos huellas están vacías. Ahí se devuelve `0.0` y se
  evita dividir por cero. 
* **`toDouble`:** `comunes` y `total` son enteros. Sin la conversión, la división sería entera 
  y el resultado solo podría ser 0 o 1.

## Seguimiento de la ejecución

Se evalúa `jaccard` con las huellas del corpus de ejemplo. 

| Pareja     | `comunes` | `total`       | Resultado       |
|------------|-----------|---------------|-----------------|
| `d0`, `d1` | 2         | 4 + 4 - 2 = 6 | 2 / 6 = 0.333   |
| `d0`, `d2` | 0         | 4 + 3 - 0 = 7 | 0 / 7 = 0.0     |
| `d1`, `d2` | 0         | 4 + 3 - 0 = 7 | 0 / 7 = 0.0     |

`d0` y `d1` comparten `(el, gato, duerme)` y `(gato, duerme, en)`. `d2` no comparte ningún 
fragmento con los otros dos. 

## Ejemplo de uso

```Scala
val h0 = huella(d0, 3)
val h1 = huella(d1, 3)
println(jaccard(h0, h1))        // 0.3333333333333333
println(jaccard(h0, h0))        // 1.0
println(jaccard(Set(), Set()))  // 0.0
```

## Diagrama de flujo 

```mermaid
flowchart TD
    A["Recibir h1 y h2"] --> B["comunes = tamaño de la intersección"]
    B --> C["total = tamaño de h1 + tamaño de h2 - comunes"]
    C --> D{"¿total es 0?"}
    D -- Sí --> E["Devolver 0.0"]
    D -- No --> F["Devolver comunes.toDouble / total"]
```

## Conclusión 

`jaccard` calcula la similitud con una intersección y una resta, sin construir la unión. El
caso de las dos huellas vacías se resuelve aparte para no dividir por cero. 

# `parejas`

## Definición del algoritmo

```Scala
def parejas(n: Int): Vector[Pareja] = 
  (for {
    i <- 0 until n
    j <- (i + 1) until n
  } yield (i, j)).toVector
```

* `parejas` recibe el número de documentos `n` y devuelve todas las parejas `(i, j)` con
  `i < j`, en orden. 
* Son $n(n-1)/2$ parejas: cada documento se empareja con los que están después de él.
* No es recursiva. Usa una expresión `for`, que el compilador convierte en llamadas a 
  funciones de alto orden. 

## Cómo traduce Scala una expresión `for`

Una expresión `for` con `yield` no es un ciclo: el compilador la reescribe como llamadas a 
`map`, `flatMap` y `withFilter`, que reciben una función como parámetro. 

| Forma del `for`                  | Se traduce a                       |
|----------------------------------|------------------------------------|
| `for (x <- e) yield f`           | `e.map(x => f)`                    |
| `for (x <- e if p) yield f`      | `e.withFilter(x => p).map(x => f)` |
| `for (x <- e1; y <- e2) yield f` | `e1.flatMap(x => e2.map(y => f))`  |

El **último** generador se traduce a `map` y todos los anteriores a `flatMap`.

## Traducción del `for`

```Scala
(0 until n).flatMap(i => ((i + 1) until n).map(j => (i, j))).toVector
```

* `i <- 0 until n` es el generador exterior, por eso es `flatMap`: para cada `i` produce una 
  colección de parejas y las concatena. 
* `j <- (i + 1) until n` es el último generador, por eso es `map`.
* `toVector` hace falta porque un `for` sobre un rango produce una `IndexedSeq`, y la firma
  pide un `Vector`.

## Seguimiento de la ejecución 

Se evalúa `parejas(3)`, porque el corpus de ejemplo tiene 3 documentos.

| `i` | Rango de `j`  | Parejas que aporta |
|-----|---------------|--------------------|
| 0   | `1 until 3`   | `(0, 1)`, `(0, 2)` |
| 1   | `2 until 3`   | `(1, 2)`           |
| 2   | `3 until 3`   | ninguna: rango vacío |


`flatMap` concatena lo que aportó cada `i`. Resultado: `Vector((0, 1), (0, 2), (1, 2))`, que 
son $3 \cdot 2 / 2 = 3$ parejas. 

Como `j` empieza en `i + 1`, nunca sale una pareja `(i, i)` ni una pareja repetida al revés.

## Ejemplo de uso

```Scala
println(parejas(3)) // Vector((0,1), (0,2), (1,2))
println(parejas(1)) // Vector()
println(parejas(0)) // Vector()
```

## Diagrama

```mermaid
flowchart TD
    R["parejas(3)"] --> I0["i = 0"]
    R --> I1["i = 1"]
    R --> I2["i = 2"]
    I0 --> A0["j = 1 y j = 2: aporta (0, 1) y (0, 2)"]
    I1 --> A1["j = 2: aporta (1, 2)"]
    I2 --> A2["rango vacío: no aporta"]
    A0 --> F["flatMap concatena y toVector"]
    A1 --> F
    A2 --> F
```

## Conclusión 

`parejas` es un `flatMap` con un `map` adentro. El rango `(i + 1) until n` garantiza que cada pareja
salga una sola vez y en orden. 

# `parejasCandidatas`

## Definición del algoritmo

```Scala
def parejasCandidatas(idx: Indice): Vector[Pareja] = {
    val cand = (for {
      ds <- idx.values.toList
      i <- ds
      j <- ds
      if i < j
    } yield (i, j)).toSet
    if (cand.isEmpty) Vector()
    else parejas(cand.map(par => par._2).max + 1).filter(par => cand.contains(par))
  }
```

* `parejasCandidatas` recibe el índice invertido y devuelve, sin repetir y en orden, las 
  parejas de documentos que comparten al menos un fragmento. 
* No es recursiva: combina una expresión `for` con las funciones de alto orden `map` y `filter`.

## Explicación paso a paso 

* **`idx.values.toList`:** toma los conjuntos de documentos del índice, uno por fragmento.
* **`i <- ds` y `j <- ds` con `if i < j`:** de cada conjunto saca todas las parejas de
  documentos, dejando solo las que tienen `i < j`.
* **`toSet`:** una pareja puede salir de varios fragmentos. Al pasar a conjunto queda una sola vez.
* **`cand.isEmpty`:** si ningún fragmento está en dos documentos no hay candidatas, y se
  devuelve el vector vacío. Además evita aplicar `max` a un conjunto vacío.
* **`cand.map(par => par._2).max + 1`:** como `i < j`, el mayor `j` es la posición más alta
  que aparece en alguna candidata. Sumarle 1 da cuántos documentos hay que considerar.
* **`parejas(...).filter(par => cand.contains(par))`:** `parejas` genera todas las parejas ya
  ordenadas, y `filter` deja solo las candidatas. Así el resultado sale ordenado sin escribir
  un ordenamiento.

## Traducción del `for`

```Scala
idx.values.toList.flatMap(ds =>
  ds.flatMap(i =>
    ds.withFilter(j => i < j).map(j => (i, j))))
```

Hay tres generadores: los dos primeros se vuelven `flatMap` y el último `map`. El `if` queda 
como `withFilter` pegado a `j`, y descarta sin construir una colección intermedia. 

## Seguimiento de la ejecución 

El índice invertido del corpus de ejemplo tiene 9 fragmentos:

| Fragmento                                       | Documentos | Parejas con `i < j` |
|-------------------------------------------------|------------|---------------------|
| `(el, gato, duerme)`                            | `Set(0, 1)` | `(0, 1)`           |
| `(gato, duerme, en)`                            | `Set(0, 1)` | `(0, 1)`           |
| `(duerme, en, el)`, `(en, el, sofa)`            | `Set(0)`    | ninguna            |
| `(duerme, en, la)`, `(en, la, alfombra)`        | `Set(1)`    | ninguna            |
| los tres fragmentos de `d2`                     | `Set(2)`    | ninguna            |

En un conjunto de un solo documento `i` y `j` son iguales, y `i < j` lo descarta. 


| Paso | Operación                               | Resultado                |
|------|-----------------------------------------|--------------------------|
| 1    | el `for` junta las parejas              | `List((0, 1), (0, 1))`   |
| 2    | `toSet` quita la repetida               | `Set((0, 1))`            |
| 3    | `cand.map(par => par._2).max + 1`       | `1 + 1 = 2`              |
| 4    | `parejas(2)`                            | `Vector((0, 1))`         |
| 5    | `filter(par => cand.contains(par))`     | `Vector((0, 1))`         |

Resultado: `Vector((0, 1))`. De las 3 parejas posibles solo hay que comparar una como dice el enunciado. 

## Ejemplo de uso

```Scala
val idx = indiceInvertido(huellas(c1, 3))
println(parejasCandidatas(idx))                    // Vector((0,1))
println(parejasCandidatas(Map(Vector("a") -> Set(2, 0, 1))))
// Vector((0,1), (0,2), (1,2))
println(parejasCandidatas(Map()))                  // Vector()
```

## Diagrama de flujo

```mermaid
flowchart TD
    A["Recibir el índice"] --> B["for: parejas de cada conjunto con i menor que j"]
    B --> C["toSet: quita las repetidas"]
    C --> D{"¿cand está vacío?"}
    D -- Sí --> E["Devolver Vector()"]
    D -- No --> F["parejas hasta el mayor j"]
    F --> G["filter: deja las que están en cand"]
    G --> H["Devolver las candidatas en orden"]
```

## Conclusión 

`parejasCandidatas` saca las parejas de cada entrada del índice con un `for` de tres
generadores, quita las repetidas con `toSet` y las ordena filtrando el resultado de `parejas`.

# `ranking`

## Definición del algoritmo

```Scala
def ranking(ss: Vector[Medicion], umbral: Double, p: Int): Vector[Medicion] = {
    // m1 va antes que m2: mayor similitud, y si empatan, menor posición (i, j).
    def vaAntes(m1: Medicion, m2: Medicion): Boolean = {
      m1._3 > m2._3 ||
        (m1._3 == m2._3 && (m1._1 < m2._1 || (m1._1 == m2._1 && m1._2 < m2._2)))
    }

    @tailrec
    def mezclar(xs: List[Medicion], ys: List[Medicion],
                acc: List[Medicion]): List[Medicion] = (xs, ys) match {
      case (Nil, _) => acc.reverse ++ ys
      case (_, Nil) => acc.reverse ++ xs
      case (x :: xs1, y :: ys1) =>
        if(vaAntes(x, y)) mezclar(xs1, ys, x :: acc)
        else mezclar(xs, ys1, y :: acc)
    }

    def msort(xs: List[Medicion]) : List[Medicion] = {
      val n = xs.length / 2
      if (n == 0) xs
      else {
        val (l1, l2) = xs.splitAt(n)
        mezclar(msort(l1), msort(l2), Nil)
      }
    }

    msort(ss.filter(m => m._3 >= umbral).toList).toVector.take(p)
  }
```

* `ranking` recibe las mediciones, un `umbral` y un tope `p`. Devuelve las que alcanzan el 
  umbral, de mayor a menor similitud y truncadas a `p`. 
* Tiene tres funciones internas:
    * `vaAntes`: decide cuál de dos mediciones va primero.
    * `mezclar`: junta dos listas ya ordenadas en una sola. Es recursión de cola. 
    * `msort`: ordena partiendo la lista en dos mitades. Hace dos llamadas recursivas. 

## Explicación paso a paso

### `vaAntes`

`m1` va antes que `m2` si tiene mayor similitud. Si empatan, va antes la de menor `i`, y si
también empatan en `i`, la de menor `j`. Así dos mediciones distintas nunca quedan indecisas y el resultado
no depende del orden en que llegaron. 

### `mezclar`

* **Casos base:** si una de las dos listas se acabó, se devuelve lo acumulado seguido de lo que queda de la otra.
`acc` se arma al revés, porque `x :: acc` agrega al frente; por eso se le aplica `reverse`.
* **Caso recursivo:** se comparan las cabezas `x` e `y` con `vaAntes`. La que va primero pasa al acumulador y se sigue con el resto. La 
llamada recursiva es lo último que se hace.

### `msort`

* **Caso base:** `n == 0` pasa cuando la lista tiene cero o un elemento. Ya está ordenada y se devuelve tal cual. 
* **Caso recursivo:** `splitAt(n)` parte la lista en dos mitades, cada una se ordena con su 
  propia llamada a `msort` y `mezclar` las junta. No es recursión de cola: después de las dos
  llamadas todavía falta mezclar. 

### La última línea

* `ss.filter(m => m._3 >= umbral)`: función de alto orden que deja las mediciones que 
  alcanzan el umbral. La comparación es `>=`, así que una medición igual al umbral entra. 
* `toList`: `mezclar` y `msort` trabajan con listas para usar los patrones `Nil` y `x :: xs`. 
* `toVector.take(p)`: vuelve al tipo de la firma y deja las primeras `p`.

## Seguimiento de las llamadas recursivas

En el corpus de ejemplo solo una pareja supera cero, y con una sola medición no hay nada que ordenar.
Por eso se usa este vector de cinco mediciones:

```Scala
val ss = Vector((0, 1, 0.4), (0, 2, 0.1), (1, 2, 0.9), (0, 3, 0.4), (1, 3, 0.7))
ranking(ss, 0.3, 3)
```

### Paso 1: Filtrar por el umbral

`(0, 2, 0.1)` no alcanza `0.3` y sale. Quedan cuatro, que se nombran para abreviar:

| Nombre | Medición      |
|--------|---------------|
| `A`    | `(0, 1, 0.4)` |
| `B`    | `(1, 2, 0.9)` |
| `C`    | `(0, 3, 0.4)` |
| `D`    | `(1, 3, 0.7)` |

### Paso 2: Bajan las llamadas de `msort`

```Scala
msort(List(A, B, C, D))   // n = 2 -> mezclar(msort(List(A, B)), msort(List(C, D)), Nil)
msort(List(A, B))         // n = 1 -> mezclar(msort(List(A)), msort(List(B)), Nil)
msort(List(A))            // n = 0 -> List(A), caso base
msort(List(B))            // n = 0 -> List(B), caso base
```

### Paso 3: Suben los resultados 

```Scala
mezclar(List(A), List(B), Nil)   // B tiene mayor similitud -> List(B, A)
msort(List(C, D))                // igual que la otra mitad -> List(D, C)
mezclar(List(B, A), List(D, C), Nil)
```

### Paso 4: La mezcla final

| Paso | `xs`         | `ys`         | `acc`           | Comparación                           |
|------|--------------|--------------|-----------------|---------------------------------------|
| 1    | `List(B, A)` | `List(D, C)` | `Nil`           | `B` (0.9) va antes que `D` (0.7)      |
| 2    | `List(A)`    | `List(D, C)` | `List(B)`       | `D` (0.7) va antes que `A` (0.4)      |
| 3    | `List(A)`    | `List(C)`    | `List(D, B)`    | empate en 0.4: `A` gana por `j` menor |
| 4    | `Nil`        | `List(C)`    | `List(A, D, B)` | caso base: `acc.reverse ++ ys`        |

Resultado de la mezcla: `List(B, D, A, C)`.

En el paso 3, `A = (0, 1, 0.4)` y `C = (0, 3, 0.4)` tienen la misma similitud y el mismo `i`.
Decide `j`: como `1 < 3`, `A` va primero.

### Paso 5: Truncar

`take(3)` deja las tres primeras:

```Scala
Vector((1, 2, 0.9), (1, 3, 0.7), (0, 1, 0.4))
```

## Comportamiento de la pila 

Con las cuatro mediciones `A`, `B`, `C` y `D` que quedan tras el filtro, así cambia la pila de 
llamadas (de abajo hacia arriba):

| Momento | pila | Qué pasa |
|---------|------|----------| 
| 1 | `msort(A,B,C,D)` | `n = 2`: parte en `(A,B)` y `(C,D)` |
| 2 | `msort(A,B,C,D)`, `msort(A,B)` | `n = 1`: parte en `(A)` y `(B)` |
| 3 | `msort(A,B,C,D)`, `msort(A,B)`, `msort(A)` | `n = 0`: devuelve `List(A)` y sale de la pila |
| 4 | `msort(A,B,C,D)`, `msort(A,B)`, `msort(B)` | devuelve `List(B)` y sale de la pila |
| 5 | `msort(A,B,C,D)`, `msort(A,B)`, `mezclar(List(A), List(B), Nil)` | devuelve `List(B, A)`; salen `mezclar` y `msort(A,B)` |
| 6 | `msort(A,B,C,D)`, `msort(C,D)` |  repite los momentos 2 a 5 con `C` y `D`: `List(D, C)` | 
| 7 | `msort(A,B,C,D)`, `mezclar(List(B, A), List(D, C), Nil)` | cuatro vueltas; devuelve `List(B, D, A, C)` |

* **`msort`:** hace 7 llamadas en total, y la pila llega como máximo a 3 `msort` al mismo tiempo
  (momentos 3 y 4). Cada llamada parte la lista por la mitad, así que la profundidad crece con el 
  logaritmo del tamaño. 
* **`mezclar`:** es de cola, así que el compilador la convierte en un ciclo. Las cuatro vueltas
  del momento 7 usan un solo marco, y por eso la pila no crece sin importar el largo de las listas. 

## Ejemplo de uso

```Scala
val ss = Vector((0, 1, 0.4), (0, 2, 0.1), (1, 2, 0.9), (0, 3, 0.4), (1, 3, 0.7))
println(ranking(ss, 0.3, 3))  // Vector((1,2,0.9), (1,3,0.7), (0,1,0.4))
println(ranking(ss, 0.95, 3)) // Vector()
println(ranking(ss, 0.0, 1))  // Vector((1,2,0.9))
```

## Diagrama de llamados de `msort`

```mermaid
flowchart TD
    M0["msort(A, B, C, D)"] --> M1["msort(A, B)"]
    M0 --> M2["msort(C, D)"]
    M1 --> M3["msort(A): caso base"]
    M1 --> M4["msort(B): caso base"]
    M2 --> M5["msort(C): caso base"]
    M2 --> M6["msort(D): caso base"]
    M3 --> Z1["mezclar: B, A"]
    M4 --> Z1
    M5 --> Z2["mezclar: D, C"]
    M6 --> Z2
    Z1 --> Z3["mezclar: B, D, A, C"]
    Z2 --> Z3
```

## Conclusión 

`ranking` filtra con una función de alto orden, ordena con un ordenamiento por mezcla y trunca a `p`. `msort` divide el problema con 
dos llamadas recursivas, `mezclar` junta las mitades con recursión de cola, y `vaAntes` fija un orden que no depende de cómo llegaron las mediciones. 



# Corpus adicionales

```Scala
val letras: Corpus = Vector(
  ("L0", normalizar("a b c")),
  ("L1", normalizar("b c d")),
  ("L2", normalizar("x y z")))


val corpus2: Corpus = Vector(
  ("e0", normalizar("la funcion recursiva termina cuando llega al caso base")),
  ("e1", normalizar("toda funcion recursiva termina cuando llega al caso base")),
  ("e2", normalizar("el paralelismo divide el trabajo en tareas independientes")),
  ("e3", normalizar("el paralelismo divide el trabajo en hilos independientes")))
```
Cada una de estas funciones tiene su propio ejemplo principal y uno adicional; `letras` y `corpus2` se reutilizan en varias secciones.

# `huella`

## Definición del algoritmo

```Scala
 def huella(d: Documento, k: Int): Huella =
    fragmentos(palabrasDoc(d), k).toSet
```

`huella` recibe un documento `d` y un tamaño de fragmento `k`, y devuelve el conjunto de los fragmentos de `k` palabras consecutivas de `d`. Si un fragmento aparece varias veces en el documento, el conjunto lo guarda una sola vez.

## Explicación paso a paso

1. **`palabrasDoc(d)`:** `d` es una pareja: el nombre del documento y su vector de palabras. Esta función extrae solo el vector de palabras; el nombre no participa en el cálculo.
2. **`fragmentos(..., k)`:** `k` es cuántas palabras tiene **cada fragmento**; no es cuántos fragmentos se generan. Se forma un fragmento por cada posición `i` donde caben `k` palabras, de la 0 a la `t - k` (con `t` el número de palabras), avanzando una palabra cada vez. El resultado es un `Vector[Fragmento]`: conserva el orden y puede tener fragmentos repetidos.

3. **`.toSet`:** convierte ese vector en un `Set[Fragmento]` (agrupa los elementos sin repetir): elimina las repeticiones y deja de tener orden. Por eso el resultado es una huella y no una lista.

Con `t` palabras salen `t - k + 1` fragmentos (ninguno si `t < k`); la huella tiene a lo sumo `max(0, t - k + 1)` fragmentos, porque los repetidos se unen.

## Seguimiento de la ejecución

**Ejemplo 1.** Documento `a b c d` con `k = 2`:

|Paso | Expresión | Valor |
|---|---|---|
| 1 | `palabrasDoc(d)` | `Vector(a, b, c, d)`|
| 2 | fragmento en la posición 0 | `Vector(a, b)` |
| 3 | fragmento en la posición 1 | `Vector(b, c)` |
| 4 | fragmento en la posición 2 | `Vector(c, d)` |
| 5 | posición 3 | no caben 2 palabras: termina |
| 6 | `.toSet` | `Set((a b), (b c), (c d))` |

**Ejemplo 2.** Documento `la luna brilla y la luna cae` con `k = 2`. Tiene 7 palabras, así que salen `7 - 2 + 1 = 6` fragmentos.

|Posición de inicio | Fragmento generado | ¿Ya estaba?|
|---|---|---|
| 0| `Vector(la, luna)`| no|
| 1| `Vector(luna, brilla)` | no|
| 2 | `Vector(brilla, y)` | no|
| 3 | `Vector(y, la)`| no|
| 4 | `Vector(la, luna)`| **sí**, es el de la posición 0 |
| 5 | `Vector(luna, cae)`| no |
| 6 | no caben 2 palabras | termina|

`fragmentos` entrega 6 elementos y `.toSet` junta el repetido: la huella tiene 5 fragmentos, `Set(Vector(la, luna), Vector(luna, brilla), Vector(brilla, y), Vector(y, la), Vector(luna, cae))`.

## Ejemplo con repeticiones

Documento con repetición, `d = ("R", Vector("sol","luna","sol", "luna"))` y `k = 2`:

| Posición de inicio | Fragmento generado |
|---|---|
| 0 | `Vector(sol, luna)`| 
| 1 | `Vector(luna, sol)`| 
| 2 | `Vector(sol, luna)`| 

`fragmentos` genera tres elementos, pero `huella` devuelve un conjunto de dos: `Set(Vector(sol, luna), Vector(luna, sol))`. Con un documento corto, `Vector("sol")` y `k = 2`, no cabe ningún fragmento y el resultado es `Set()`. Con un documento sin palabras el resultado también es `Set()`, y con `Vector("a", "b")` y `k = 2` hay un solo fragmento: `Set(Vector(a, b))`.

## Ejemplo de uso 1

```Scala
huella(("a", normalizar("a b a b a b")), 2)
  // Set(Vector(a, b), Vector(b, a))
```
## Ejemplo de uso 2

```Scala
huella(("R", normalizar("la luna brilla y la luna cae")), 2)
  //Set(Vector(la, luna), Vector(luna, brilla), Vector(brilla, y),
  //    Vector(y, la), Vector(luna, cae))
  
huella(("S", Vector("sol")), 2)
  // Set()
```

## Diagrama 

```mermaid
flowchart LR
    A["documento d"] --> B["palabrasDoc: vector de palabras"]
    B --> C["fragmentos con k: vector con repetidos"]
    C --> D["toSet: conjunto sin repetidos"]
    D --> E["huella"]
```

## Conclusión
  `huella` compone `palabrasDoc`, `fragmentos` y `toSet`: el resultado es el conjunto de los fragmentos de `k` palabras del documento, sin repetidos.

# `huellas`

## Definición del algoritmo


```Scala
  def huellas(c: Corpus, k: Int): Vector[Huella] =
    c.map(documento => huella(documento, k))

```  

`huellas` recibe el corpus `c` y devuelve un vector con la huella de cada documento, en el mismo orden. `map` es una función de alto orden: recibe como argumento la función `documento => huella(documento, k)` y la aplica a cada elemento del vector.

## Explicación paso a paso 

1. `map` toma el primer documento y calcula su `huella`.
2. Repite con cada documento siguiente hasta el último.
3. Devuelve un vector del mismo largo que `c`: en la posición `i` queda la huella del documento `i`.

Un documento con menos de `k` palabras deja `Set()` **en su propia posición**; no se omite, para que las posiciones sigan coincidiendo con las del corpus. Esa correspondencia es esencial: más adelante el índice invertido guarda posiciones de documento, no nombres. Por eso se usa `map` y no `filter`: `map` transforma cada documento en una huella; `filter` descartaría documentos y desordenaría las posiciones. 

## Seguimiento de la ejecución

**Ejemplo principal.** Corpus `animales` con `k = 2`. El documento `A1` tiene una sola palabra.

```Scala
val animales: Corpus = Vector(
  ("A0", normalizar("perro come hueso")),
  ("A1", normalizar("gato")),
  ("A2", normalizar("gato come pescado fresco")))
```  

| Posición | Documento | Huella | Tamaño |
|---|---|---|---|
| 0 | `perro come hueso` | `Set((perro come), (come hueso))` | 2 |
| 1 | `gato` | `Set()` | 0 | 
| 2 | `gato come pescado fresco` | `Set((gato come), (come pescado), (pescado fresco))` | 3 |

La huella vacía del documento 1 queda en la posición 1, y el documento 2 conserva la posición 2.

**Ejemplo adicional.** Si `c` es `Vector()`, `map` no tiene nada que transformar y devuelve `Vector()`.

## Ejemplo de uso

```Scala
huellas(animales, 2).map(huella => huella.size)
// Vector(2, 0, 3)

huellas(Vector(), 2)
// Vector()
```  
## Diagrama

```mermaid
flowchart TD
    A["animales: A0, A1, A2"] --> M["map aplica huella a cada documento"]
    M --> H0["posición 0: 2 fragmentos"]
    M --> H1["posición 1: Set vacío"]
    M --> H2["posición 2: 3 fragmentos"]
    H0 --> R["Vector de tres huellas, en el mismo orden"]
    H1 --> R
    H2 --> R
```

## Conclusión 
`huellas` aplica `huella` a cada documento con `map` y conserva el orden del corpus, incluso cuando una huella queda vacía.

# `huellasPar`

## Definición del algoritmo

```Scala
 def huellasPar(c: Corpus, k: Int): Vector[Huella] = {

    val (corpusIzq, corpusDer) = c.splitAt(c.length / 2)
    val (huellasIzq, huellasDer) = parallel(huellas(corpusIzq, k), huellas(corpusDer, k))
    huellasIzq ++ huellasDer
  }
```  

`huellasPar` calcula lo mismo que `huellas`, pero parte el corpus en dos mitades y calcula las huellas de cada mitad **en paralelo**, es decir, al mismo tiempo.

* `c.length / 2` es la división entera: la mitad del número de documentos, redondeada hacia abajo.
* `c.splitAt(m)` devuelve la pareja formada por los primeros `m` documentos y el resto.
* `parallel(a, b)` evalúa `a` y `b` a la vez y devuelve la pareja de resultados, en el mismo orden en que se escribieron.
* `++` concatena los dos vectores de huellas, el izquierdo primero.

## Explicación paso a paso

1. Se calcula `c.length / 2`.
2. `splitAt` separa `corpusIzq` (los primeros documentos) y `corpusDer` (los demás). Si el número de documentos es impar, la mitad derecha tiene uno más.
3. `parallel` calcula `huellas(corpusIzq, k)` y `huellas(corpusDer, k)` al mismo tiempo.
4. `huellasIzq ++ huellasDer` reúne los resultados en el orden original.

Las dos ramas solo **leen** datos que no cambian, así que pueden trabajar a la vez sin estorbarse. Una rama puede terminar antes que la otra, pero eso no altera el resultado: `parallel` siempre entrega primero el resultado de la izquierda y después el de la derecha.

## Seguimiento de la ejecución
**Ejemplo principal.** Corpus `cadena`, con 5 documentos y `k = 2`. Cada documento comparte palabras con el siguiente.

```Scala
val cadena: Corpus = Vector(
  ("C0", normalizar("a b c")),
  ("C1", normalizar("b c d")),
  ("C2", normalizar("c d e")),
  ("C3", normalizar("d e f")), 
  ("C4", normalizar("e f g")))
```
Aquí `c.length / 2 = 5 / 2 = 2`.



```mermaid
flowchart TD
    A["Corpus cadena: C0 C1 C2 C3 C4<br/>5 / 2 = 2: se parte en 2 y 3"]
    A --> B["corpusIzq: C0 C1"]
    A --> C["corpusDer: C2 C3 C4"]
    B --> D["huellas de la izquierda<br/>Set((a b), (b c))<br/>Set((b c), (c d))"]
    C --> E["huellas de la derecha<br/>Set((c d), (d e))<br/>Set((d e), (e f))<br/>Set((e f), (f g))"]
    D --> F["huellasIzq ++ huellasDer<br/>las cinco huellas en el orden C0 C1 C2 C3 C4"]
    E --> F
```  

**Ejemplo adicional.** Cómo se parte el corpus según el número de documentos `n`:

| `n` | `n / 2` |Mitad izquierda | Mitad derecha |
|---|---|---|---|
| 0 | 0 | vacía | vacía|
| 1 | 0 | vacía | `D0` |
| 2 | 1 | `D0` | `D1` |
| 3 | 1 | `D0`| `D1, D2` |
| 4 | 2 | `D0, D1` | `D2, D3` |

## Ejemplo de uso 

```Scala
huellasPar(cadena, 2).map(huella => huella.size)
//Vector(2, 2, 2, 2, 2)

huellasPar(Vector(), 2)
//Vector()
```

## Diagrama
```mermaid
sequenceDiagram
participant H as huellasPar
participant A as rama izquierda
participant B as rama derecha

    H->>H: splitAt parte el corpus en C0 C1 y C2 C3 C4
    H->>A: huellas de C0 y C1
    H->>B: huellas de C2 C3 y C4
    A-->>H: dos huellas
    B-->>H: tres huellas
    H->>H: concatena y devuelve cinco huellas
```

`huellasPar` no se llama a sí misma: divide una sola vez y entrega cada mitad a `huellas`, que es secuencial. Por eso no hay pila de llamados recursivos ni condición de parada; lo que se muestra es la división y la reunión de resultados.

## Conclusión
`huellasPar` divide el corpus con `splitAt`, calcula las dos mitades con `parallel` y las junta con `++`. El resultado es el mismo de `huellas`; solo cambia la forma de ejecutarse.


# `similitudes` 

## Definición del algoritmo

```Scala
def similitudes(hs: Vector[Huella], ps: Vector[Pareja]): Vector[Medicion] = {
    ps.map { case (primerDocumento, segundoDocumento) =>
      (primerDocumento, segundoDocumento,
      jaccard(hs(primerDocumento), hs(segundoDocumento)))
    }
}
       
```

`similitudes` recibe el vector de huellas `hs` y un vector de parejas `ps` y devuelve una medición por pareja: las dos posiciones y la similitud de Jaccard de sus huellas.

* `case (primerDocumento, segundoDocumento) =>` descompone cada pareja en sus dos posiciones.
* `hs(primerDocumento)` y `hs(segundoDocumento)` son las huellas de esos documentos.
* `jaccard` calcula la similitud: tamaño de la intersección entre tamaño de la unión. Si las dos huellas están vacías devuelve `0.0` y no divide por cero.

## Explicación paso a paso
1. `map` toma la primera pareja de `ps`.
2. Busca las dos huellas en `hs` por posición.
3. Calcula `jaccard` y arma la medición `(primerDocumento, segundoDocumento, similitud)`.
4. Repite con las demás parejas; el vector resultante conserva el orden de `ps`.

La función no elige parejas, no las ordena y no aplica ningún umbral: mide exactamente las que recibe. El umbral y el orden los resuelve `ranking`.

## Seguimiento de la ejecución

**Ejemplo principal.** `similitudes(huellas(letras, 2), Vector((0, 1), (0, 2), (1, 2)))`. Las huellas son:


| Posición  | Documento | Huella|
|---|---|---|
| 0| `a b c`| `Set((a b), (b c))` |
| 1| `b c d` | `Set((b c), (c d))`|
| 2 | `x y z` | `Set((x y), (y z))`|

Cómo se procesa la primera pareja, `(0, 1)`:

1. `ps.map` recibe `(0, 1)`.
2. `case (primerDocumento, segundoDocumento)` asigna `primerDocumento = 0` y `segundoDocumento = 1`. No compara números: descompone la pareja.
3. `hs(0)` es `Set((a b), (b c))` y `hs(1)` es `Set((b c), (c d))`.
4. `jaccard` las compara: la intersección es `Set((b c))` (tamaño 1) y la unión es `Set((a b), (b c), (c d))` (tamaño 3). Devuelve `1.0 / 3.0`.
5. Se construye la terna `(0, 1, 0.3333333333333333)`.

Con las tres parejas:

|Pareja  | Intersección | Unión| Similitud |
|---|---|---|---|
| `(0, 1)` | `(b c)`: 1| `(a b)`, `(b c)`, `(c d)`: 3 | 1 / 3 |
| `(0, 2)`| 0| 4| 0 |
| `(1, 2)`| 0| 4| 0 |

**Ejemplo adicional.** `corpus2` con `k = 3` y las parejas `(0, 1)`, `(2, 3)` y `(0, 2)`. Las huellas tienen tamaños 7, 7, 6 y 6.

| Pareja | Intersección | Unión| Similitud |
|---|---|---|---|
| `(0, 1)` | 6| 8| 0.75|
| `(2, 3)`| 4| 8| 0.5|
| `(0, 2)`| 0| 13| 0.0|

La unión se calcula como el tamaño de la primera huella más el de la segunda menos la intersección; por ejemplo, 7 + 7 - 6 = 8.

## Ejemplo de uso 

```Scala
similitudes(huellas(letras, 2), Vector((0, 1), (0, 2), (1, 2)))
// Vector((0,1,0.3333333333333333), (0,2,0.0), (1,2,0.0))

similitudes(huellas(corpus2, 3), Vector((0, 1), (2, 3), (0, 2)))
// Vector((0,1,0.75), (2,3,0.5), (0,2,0.0))

similitudes(huellas(letras, 2), Vector())
// Vector()
                                         
```

## Diagrama

```mermaid
flowchart TD
    P["ps: parejas 0-1, 0-2, 1-2"] --> M["map recorre cada pareja"]
    M --> A["pareja 0-1: jaccard de hs 0 y hs 1"]
    M --> B["pareja 0-2: jaccard de hs 0 y hs 2"]
    M --> C["pareja 1-2: jaccard de hs 1 y hs 2"]
    A --> R["Vector de tres mediciones, en el orden de ps"]
    B --> R
    C --> R
```

## Conclusión 
`similitudes` convierte cada pareja en una medición con `map`, sin alterar el orden de `ps`. Con `ps` vacío devuelve un vector vacío.

# `indiceInvertido`

## Definición del algoritmo

```Scala
  def indiceInvertido(hs: Vector[Huella]): Indice = {
    //Una entrada (fragmento, documento) por cada fragmento de cada huella
    val entradas =  for {
      documento <- 0 until hs.length
      fragmento <- hs(documento)
    } yield (fragmento, documento)
    // Se agrupa por fragmento y de cada grupo se queda con los documentos
      entradas.groupBy(entrada => entrada._1)
        .map { case (fragmento, grupo) =>
          (fragmento, grupo.map(entrada => entrada._2).toSet)}
  }
```  
`indiceInvertido` recibe el vector de huellas y devuelve un `Map` que asocia cada fragmento con el conjunto de posiciones de los documentos cuya huella lo contiene. Sirve para saber qué documentos comparten fragmentos sin comparar todas las parejas.

La estructura es la de agrupar con `for`: el `for` produce parejas `(fragmento, documento)`, `groupBy` las agrupa por la primera componente y `map` transforma el contenido de cada grupo.

## Traducción del `for`

El `for` con dos generadores y `yield` equivale a `flatMap` sobre el primero y `map` sobre el segundo:

```Scala
 (0 until hs.length).flatMap(documento =>
    hs(documento).map(fragmento => (fragmento, documento))) 
```
Las dos expresiones producen las mismas entradas.

* `documento <- 0 until hs.length` recorre las posiciones válidas de `hs`.
* `fragmento <- hs(documento)` recorre todos los fragmentos de esa huella.
* `yield (fragmento, documento)` produce una entrada por cada relación "el documento contiene el fragmento".
* `entrada._1` es el primer elemento de la pareja (el fragmento) y sirve de clave para `groupBy`.
* `case (fragmento, grupo)` descompone cada entrada del mapa agrupado.
* `entrada._2` es el segundo elemento: la posición del documento.
* `.toSet` convierte esas posiciones en conjunto, que es el tipo que exige `Indice` (`Set[Int]`).

En orden:

1. **Entradas:** el primer generador recorre las posiciones `0, 1, ..., n - 1` y el segundo recorre los fragmentos de la huella de cada posición. Se guarda una entrada por cada fragmento de cada huella.
2. **Agrupación:** `groupBy(entrada => entrada._1)` reúne las entradas con el mismo fragmento.
3. **Conjuntos de documentos:** el `map` final deja, para cada fragmento, los documentos de su grupo como conjunto.

## Seguimiento de la ejecución

Corpus `colores` con `k = 2`. Los tres documentos usan las mismas palabras en distinto orden.

```Scala
val colores: Corpus = Vector(
  ("K0", normalizar("rojo verde azul")),
  ("K1", normalizar("verde azul rojo")),
  ("K2", normalizar("rojo verde azul rojo")))
```

| Posición | Documento              | Huella                                         |
|----------|------------------------|------------------------------------------------|
| 0        | `rojo verde azul`      | `Set((rojo verde), (verde azul))`              |
| 1        | `verde azul rojo`      | `Set((verde azul), (azul rojo))`               |
| 2        | `rojo verde azul rojo` | `Set((rojo verde), (verde azul), (azul rojo))` |

| Paso                 | Valor                                                                                                                                    |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `entradas` (7 pares) | `((rojo verde),0)`, `((verde azul),0)`, `((verde azul),1)`, `((azul rojo),1)`, `((rojo verde),2)`, `((verde azul),2)`, `((azul rojo),2)` |
| `groupBy`            | 3 grupos, uno por cada fragmento distinto                                                                                                |
| resultado            | `(rojo verde) -> Set(0, 2)`, `(verde azul) -> Set(0, 1, 2)`, `(azul rojo) -> Set(1, 2)`                                                  |

Detalle del fragmento `Vector(verde, azul)`: el `for` produce `(Vector(verde, azul), 0)`, `(Vector(verde, azul), 1)` y `(Vector(verde, azul), 2)`. `groupBy` los reúne bajo una sola clave. El `map` interior extrae `0`, `1` y `2`, y `toSet` obtiene `Set(0, 1, 2)`. Así se construye la asociación `Vector(verde, azul) -> Set(0, 1, 2)`.

Ni `Map` ni `Set` garantizan un orden; el problema solo necesita las asociaciones.

**Ejemplo adicional.** Si `hs` es `Vector()`, el `for` no produce entradas, `groupBy` devuelve un mapa vacío y el resultado es `Map()`.

## Ejemplo de uso 

```Scala
indiceInvertido(huellas(colores, 2))
// Map(Vector(rojo, verde) -> Set(0, 2),
//     Vector(verde, azul) -> Set(0, 1, 2),
//     Vector(azul, rojo) -> Set(1, 2))

indiceInvertido(Vector())
// Map()                                         
```

## Diagrama

```mermaid
flowchart TD
    A["huellas de K0, K1 y K2"] --> B["for y yield: un par fragmento y documento por cada fragmento, 7 pares"]
    B --> C["groupBy: agrupa los pares por fragmento, 3 grupos"]
    C --> D["map: de cada grupo deja el conjunto de documentos"]
    D --> E["indice: fragmento a conjunto de documentos"]
```
## Conclusión 
`indiceInvertido` genera una entrada por cada fragmento de cada huella, las agrupa por fragmento y deja el conjunto de documentos de cada grupo. Sin huellas devuelve el mapa vacío.

# `detectarDirectoPar`

## Definición del algoritmo

```Scala
def detectarDirectoPar(c: Corpus, k: Int, umbral: Double, p: Int,
                         corte: Int): Vector[Medicion] = {
    val huellasCorpus = huellasPar(c, k)
    val todasLasParejas = parejas(huellasCorpus.length)
    ranking(similitudesPar(huellasCorpus, todasLasParejas, corte), umbral, p)
  }
```
`detectarDirectoPar` recibe el corpus `c`, el tamaño de fragmento `k`, el `umbral` mínimo de similitud, el máximo `p` de resultados y el tamaño `corte` por debajo del cual `similitudesPar` ya no divide el trabajo. Devuelve las parejas más parecidas, de mayor a menor similitud. Es "directo" porque compara **todas** las parejas, sin usar el índice invertido.
 
## Explicación paso a paso

1. `huellasPar(c, k)` calcula las huellas del corpus.
2. `parejas(n)` genera todas las parejas `(i, j)` con `i < j`: para tres documentos hay 3·2/2 = 3 parejas y para cuatro, 4·3/2 = 6.
3.  `similitudesPar` mide la similitud de cada pareja repartiendo el trabajo en paralelo. No se descarta ninguna pareja. Su funcionamiento se resume más abajo.
4. `ranking` conserva las mediciones con similitud mayor o igual a `umbral`, las ordena de mayor a menor y toma como máximo las primeras `p`. Los empates se resuelven por posición `(i, j)`.

Qué aporta cada parámetro: `c` son los documentos, `k` define los fragmentos, `umbral` es la similitud mínima aceptada, `p` limita cuántos resultados se devuelven y `corte` controla el reparto paralelo de las comparaciones.

## Seguimiento de la ejecución

`detectarDirectoPar(corpus2, 3, 0.4, 5, 2)`.

| Paso | Valor |
|---|---|
| `huellasCorpus`| cuatro huellas con tamaños `Vector(7, 7, 6, 6)`|
| `todasLasParejas` | `(0,1)`, `(0,2)`, `(0,3)`, `(1,2)`, `(1,3)`, `(2,3)` |
| `similitudesPar(...)`| `(0,1)` 0.75, `(2,3)` 0.5 y las otras cuatro 0.0|
| `ranking(..., 0.4, 5)` | `Vector((0,1,0.75), (2,3,0.5))` | 

`similitudesPar` aplica dividir y vencer sobre el vector de parejas: si el tramo tiene `corte` parejas o menos lo mide directamente con `similitudes`, y si no lo parte por la mitad y mide las dos mitades en paralelo. Con `corte = 2`, las seis parejas se reparten
como en este árbol. Cada nodo muestra el tramo de parejas que recibe; en las hojas se ven las similitudes que se miden.

```mermaid
flowchart TD
    A["Tramo 1: las 6 parejas<br/>(0,1) (0,2) (0,3) (1,2) (1,3) (2,3)<br/>6 es mayor que 2: se parte en 3 y 3 "]
    A --> B["Tramo 2: (0,1) (0,2) (0,3)<br/>3 es mayor que 2: se parte en 1 y 2 "]
    A --> C["Tramo 5: (1,2) (1,3) (2,3)<br/>3 es mayor que 2: se parte en 1 y 2 "]
    B --> D["Tramo 3: (0,1)<br/>Se mide: 0.75"]
    B --> E["Tramo 4: (0,2) (0,3)<br/>2 no supera 2: se miden 0.0 y 0.0 "]
    C --> F["Tramo 6: (1,2)<br/>Se mide: 0.0"]
    C --> G["Tramo 7: (1,3) (2,3)<br/>2 no supera 2: se miden 0.0 y 0.5"]
```
Los resultados suben por el árbol en el mismo orden de las parejas. Cada tramo junta lo que devolvieron sus dos mitades, la izquierda primero:

```mermaid
flowchart BT
    D["Tramo 3 devuelve<br/>(0,1,0.75)"] --> B["Tramo 2 junta 3 y 4<br/>(0,1,0.75) (0,2,0.0) (0,3,0.0)"]
    E["Tramo 4 devuelve<br/>(0,2,0.0) (0,3,0.0)"] --> B
    F["Tramo 6 devuelve<br/>(1,2,0.0)"] --> C["Tramo 5 junta 6 y 7<br/>(1,2,0.0) (1,3,0.0) (2,3,0.5)"]
    G["Tramo 7 devuelve<br/>(1,3,0.0) (2,3,0.5)"] --> C
    B --> A["Tramo 1 junta 2 y 5<br/>(0,1,0.75) (0,2,0.0) (0,3,0.0) (1,2,0.0) (1,3,0.0) (2,3,0.5)"]
    C --> A
```
Esta forma de partir por la mitad una y otra vez se parece a la del ordenamiento por mezcla (`sort`), pero aquí no se ordena nada: cada tramo se mide y las mediciones se juntan con `++` sin cambiar el orden de las parejas.

## Ejemplo de uso

```Scala
detectarDirectoPar(corpus2, 3, 0.4, 5, 2)
// Vector((0,1,0.75), (2,3,0.5)) 
         
```
## Diagrama

```mermaid
sequenceDiagram
    participant D as detectarDirectoPar
    participant H as huellasPar
    participant S as similitudesPar
    participant R as ranking
   
 

    D->>H: corpus y k 
    H-->>D: huellas
    D->>D: parejas de las posiciones
    D->>S: huellas, parejas y corte
    S-->>D: mediciones de todas las parejas
    D->>R: mediciones, umbral y p 
    R-->>D: las que llegan al umbral, ordenadas
```

## Conclusión 

`detectarDirectoPar` encadena `huellasPar`, `parejas`, `similitudesPar` y `ranking`. Calcula las huellas,
mide todas las parejas, y se queda con las que llegan al umbral, ordenadas y limitadas a `p`. 
Frente a `detectarDirecto` cambian dos piezas, `huellasPar` en lugar de `huellas` y `similitudesPar` en lugar
de `similitudes`, y se agrega el parámetro `corte`. Las dos piezas dan el mismo resultado que sus versiones secuenciales;
solo cambia cómo se reparte el trabajo. 


# `detectarDirecto` 

## Definición del algoritmo

```scala
def detectarDirecto(c: Corpus, k: Int, umbral: Double,
                   p: Int): Vector[Medicion] = {
  val hs = huellas(c, k)
  ranking(similitudes(hs, parejas(hs.length)), umbral, p)
}
```

## Tipo de proceso

`detectarDirecto` no se llama asi mismo, por lo tanto, no es una función recursiva. Su proceso es secuencial 
primero calcula las huellas con `huellas`, después genera las parejas con `parejas`, calcula sus similitudes con 
`similitudes` y finalmente organiza los resultados con `ranking`. Esto se conoce como composición de funciones, 
porque el resultado de una función sirve como entrada de otra. El corpus (documento) original no se modifica

Las funciones de alto orden permiten trabajar con las colecciones sin recorrerlas mediante ciclos imperativos.
`map` transforma cada documento en su huella o cada pareja en su medición. El `for` con `yield` de `parejas` usa
`flatMap` y `map` para generar las combinaciones. En `ranking`, `filter` conserva las mediciones que cumplen el 
umbral, la ordenación por mezcla organiza los resultados y `take` selecciona hasta $p$ mediciones

## Aplicación a un ejemplo

Sea el siguiente corpus de cuatro documentos, con $k = 2$, $\tau = 0.3$ y $p = 5$

```scala
val c: Corpus = Vector(
  ("D0", Vector("a", "b", "c")),
  ("D1", Vector("a", "b", "d")),
  ("D2", Vector("x", "y", "z")),
  ("D3", Vector("a", "b", "c"))
)
```

Al calcular las huellas de los documentos se obtienen los siguientes conjuntos:

| Documento | Palabras | Huella                     |
|-----------|----------|----------------------------|
| $d_0$     | `a b c`  | $H_0 = \{(a, b), (b, c)\}$ |
| $d_1$     | `a b d`  | $H_1 = \{(a, b), (b, d)\}$ |
| $d_2$     | `x y z`  | $H_2 = \{(x, y), (y, z)\}$ |
| $d_3$     | `a b c`  | $H_3 = \{(a, b), (b, c)\}$ |

Cada fragmento, por ejemplo $(a, b)$, representa un `Vector[String]`. Las fracciones de similitud se muestran como 
valores exactos para facilitar el seguimiento, siendo calculados como `Double`

```mermaid
graph TD
    A["detectarDirecto(c, 2, 0.3, 5)"]
    A --> B["huellas(c, 2): 4 huellas"]
    B --> C["parejas(4): 6 parejas"]
    B --> D["similitudes(hs, ps): 6 mediciones"]
    C --> D
    D --> E["ranking(ss, 0.3, 5)"]
    E --> F["Vector de 3 mediciones ordenadas"]
```

### Paso 1: Cálculo de las huellas

`huellas(c, 2)` genera el vector $hs = \langle H_0, H_1, H_2, H_3\rangle$. El `map` conserva las posiciones del 
corpus

### Paso 2: Generación de parejas

Para $n = 4$, `parejas(4)` genera $N = \frac{4(4 - 1)}{2} = 6$ parejas. Los bloques que produce el `flatMap` son:

| Valor de $i$ | Resultado del `map` interior  |
|--------------|-------------------------------|
| 0            | `Vector((0,1), (0,2), (0,3))` |
| 1            | `Vector((1,2), (1,3))`        |
| 2            | `Vector((2,3))`               |
| 3            | `Vector()`                    |

Al concatenar los bloques se obtiene:

```scala
Vector((0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3))
```

### Paso 3: Cálculo de similitudes

`similitudes` recorre el vector mediante `map`. Para cada pareja recupera las dos huellas y ejecuta `jaccard` 

| Pareja  | Intersección      | Tamaño de la unión | Medición    |
|---------|-------------------|--------------------|-------------|
| $(0,1)$ | $\{(a,b)\}$       | 3                  | $(0,1,1/3)$ |
| $(0,2)$ | $\emptyset$       | 4                  | $(0,2,0)$   |
| $(0,3)$ | $\{(a,b),(b,c)\}$ | 2                  | $(0,3,1)$   |
| $(1,2)$ | $\emptyset$       | 4                  | $(1,2,0)$   |
| $(1,3)$ | $\{(a,b)\}$       | 3                  | $(1,3,1/3)$ |
| $(2,3)$ | $\emptyset$       | 4                  | $(2,3,0)$   |

#### Paso 4: Construcción del ranking

| Operación                                                            | Resultado                                     |
|----------------------------------------------------------------------|-----------------------------------------------|
| `filter(m => m._3 >= 0.3)`                                           | `Vector((0,1,1.0/3), (0,3,1.0), (1,3,1.0/3))` |
| Ordena por similitud de mayor a menor, en caso de empate por índices | `Vector((0,3,1.0), (0,1,1.0/3), (1,3,1.0/3))` |
| `take(5)`                                                            | Se conservan las tres mediciones              |

### Resultado 

```scala
Vector((0, 3, 1.0), (0, 1, 1.0 / 3.0), (1, 3, 1.0 / 3.0))
```

## Análisis del proceso

Para un corpus de $n$ documentos se calcula $n$ huellas y se realiza $N = n(n - 1) / 2$ comparaciones mediante 
`jaccard`. Esto significa que al aumentar el número de documentos, la cantidad de parejas crece cuadráticamente. 
Por ejemplo, con 4 documentos hay 6 parejas y con 8 hay 28. El tiempo de cada comparación también depende del tamaño 
de las huellas. Si $r$ mediciones cumplen el umbral, el algoritmo de ordenación por mezcla realiza $O(r \ log r)$ 
comparaciones en el caso general, para $r \geq 2$

Como `detectarDirecto` no se llama asi mismo, no genera una pila de llamadas recursivas propia. Sin embargo, 
algunas de las funciones que usa, como `fragmentos` y las funciones internas de `ranking`, si realizan llamadas 
recursivas.

## Conclusión

`detectarDirecto` calcula las huellas y compara todas las parejas de documentos, una etapa después de la otra. 
En el ejemplo se realizan seis comparaciones y tres de ellas cumplen el umbral. Las funciones de alto orden permiten 
realizar estas operaciones sin modificar el corpus. La principal dificultad de esta solución es que el número 
de comparaciones crece rápidamente cuando aumenta la cantidad de documentos


# `similitudesPar`

## Definición del algoritmo

```scala
def similitudesPar(hs: Vector[Huella], ps: Vector[Pareja],
                   corte: Int): Vector[Medicion] = {
  if (ps.length <= corte || ps.length <= 1) {
    similitudes(hs, ps)
  } else {
    val (izq, der) = ps.splitAt(ps.length / 2)
    val (mIzq, mDer) = parallel(
      similitudesPar(hs, izq, corte),
      similitudesPar(hs, der, corte))
    mIzq ++ mDer
  }
}
```

## Tipo de proceso 

`similitudesPar` sí se llama así misma, generando asi un proceso recursivo de árbol porque cuando hay más parejas 
que el valor de `corte` y más de una pareja, divide el vector en dos mitades y realiza una llamada recursiva para 
cada una. Estas dos llamadas se ejecutan mediante `parallel`. Cuando una rama alcanza el caso base, calcula sus 
similitudes de forma secuencial, siendo esta estrategia conocida como **divide y vencerás**  

No es recursión de cola, porque después de que las llamadas recursivas terminan todavía falta realizar una 
operación que es unir los vectores mediante `mIzq ++ mDer`. En el caso base se llama a `similitudes`, que usa `map` 
para calcular una medición por pareja

## Aplicación a un ejemplo

Se tienen cuatro huellas, seis parejas y `corte = 2`

```scala
val hs: Vector[Huella] = Vector(
  Set(Vector("a", "b"), Vector("b", "c")),
  Set(Vector("a", "b"), Vector("b", "d")),
  Set(Vector("x", "y"), Vector("y", "z")),
  Set(Vector("a", "b"), Vector("b", "c"))
)
```

```scala
val ps: Vector[Pareja] = Vector((0, 1), (0, 2), (0, 3),(1, 2), (1, 3), (2, 3))
```

La llamada inicial es `similitudesPar(hs, ps, 2)`

## Desarrollo del proceso

Abreviamos cada llamada por una letra para mostrar la pila con claridad. Todas reciben el mismo `hs` y el 
mismo `corte`

| Llamada | Segmento de parejas                   | Cantidad | Acción          |
|---------|---------------------------------------|----------|-----------------|
| A       | $(0,1),(0,2),(0,3),(1,2),(1,3),(2,3)$ | 6        | Divide en B y C |
| B       | $(0,1),(0,2),(0,3)$                   | 3        | Divide en D y E |
| C       | $(1,2),(1,3),(2,3)$                   | 3        | Divide en F y G |
| D       | $(0,1)$                               | 1        | `similitudes`   |
| E       | $(0,2),(0,3)$                         | 2        | `similitudes`   |
| F       | $(1,2)$                               | 1        | `similitudes`   |
| G       | $(1,3),(2,3)$                         | 2        | `similitudes`   |

```mermaid
graph TD
    A["A: 6 parejas"] -->|parallel| B["B: 3 parejas"]
    A -->|parallel| C["C: 3 parejas"]
    B -->|parallel| D["D: (0,1)"]
    B -->|parallel| E["E: (0,2), (0,3)"]
    C -->|parallel| F["F: (1,2)"]
    C -->|parallel| G["G: (1,3), (2,3)"]
    D --> RD["similitudes: 1/3"]
    E --> RE["similitudes: 0, 1"]
    F --> RF["similitudes: 0"]
    G --> RG["similitudes: 1/3, 0"]
```

### Pila de llamadas en cada paso

Una pila de llamadas permite observar qué funciones están ejecutándose y cuáles esperan un resultado. En un
programa paralelo cada hilo tiene su propia pila. Para explicar el ejemplo la tabla muestra las llamadas de cada 
rama desde la raíz hasta la que se está resolviendo y las operaciones que quedan pendientes. Es una representación 
lógica de un posible recorrido, no una única pila física de todos los hilos. Las ramas pueden ejecutarse al mismo 
tiempo o terminar en otro orden 

| Paso | Pila lógica (base → cima) | Operación o retorno                              | Continuación pendiente   |
|------|---------------------------|--------------------------------------------------|--------------------------|
| 1    | `A`                       | $6>2$: divide en B y C                           | `B ++ C`                 |
| 2    | `A → B`                   | $3>2$: divide en D y E                           | `D ++ E`, luego `B ++ C` |
| 3    | `A → B → D`               | $1\leq2$: caso base                              | `D ++ E`                 |
| 4    | `A → B → D → similitudes` | Calcula `Vector((0,1,1.0/3))`                    | Retorno de D             |
| 5    | `A → B`                   | D devuelve $M_D$                                 | Esperar E y concatenar   |
| 6    | `A → B → E`               | $2\leq2$: caso base                              | `D ++ E`                 |
| 7    | `A → B → E → similitudes` | Calcula `Vector((0,2,0.0),(0,3,1.0))`            | Retorno de E             |
| 8    | `A → B`                   | E devuelve $M_E$; B calcula $M_D\mathbin{++}M_E$ | Retorno de B             |
| 9    | `A`                       | B devuelve $M_B$                                 | Esperar C y concatenar   |
| 10   | `A → C`                   | $3>2$: divide en F y G                           | `F ++ G`, luego `B ++ C` |
| 11   | `A → C → F`               | $1\leq2$: caso base                              | `F ++ G`                 |
| 12   | `A → C → F → similitudes` | Calcula `Vector((1,2,0.0))`                      | Retorno de F             |
| 13   | `A → C`                   | F devuelve $M_F$                                 | Esperar G y concatenar   |
| 14   | `A → C → G`               | $2\leq2$: caso base                              | `F ++ G`                 |
| 15   | `A → C → G → similitudes` | Calcula `Vector((1,3,1.0/3),(2,3,0.0))`          | Retorno de G             |
| 16   | `A → C`                   | G devuelve $M_G$; C calcula $M_F\mathbin{++}M_G$ | Retorno de C             |
| 17   | `A`                       | C devuelve $M_C$; A calcula $M_B\mathbin{++}M_C$ | Retorno de A             |
| 18   | Vacía                     | Se entrega el vector final                       | Ninguna                  |

En la columna de operaciones pendientes `++` significa que todavía falta unir los resultados de las llamadas. 
Por ejemplo, `D ++ E` indica que B necesita los vectores devueltos por D y E para poder continuar. La tabla 
explica las dependencias entre las llamadas, no el orden exacto en que la máquina ejecuta los hilos

### Estado de las ramas y combinación de resultados

```mermaid
graph BT
    D["D: (0,1,1/3)"] --> B["B: D ++ E"]
    E["E: (0,2,0), (0,3,1)"] --> B
    F["F: (1,2,0)"] --> C["C: F ++ G"]
    G["G: (1,3,1/3), (2,3,0)"] --> C
    B --> A["A: B ++ C"]
    C --> A
```

Al finalizar las ramas se obtienen:

```scala
// Resultados de B
Vector((0, 1, 1.0 / 3.0), (0, 2, 0.0), (0, 3, 1.0))

// Resultado de C
Vector((1, 2, 0.0), (1, 3, 1.0 / 3.0), (2, 3, 0.0))
```

### Resultado

La llamada inicial concatena ambos vectores y devuelve:

```scala
Vector(
    (0, 1, 1.0 / 3.0), (0, 2, 0.0), (0, 3, 1.0),
    (1, 2, 0.0), (1, 3, 1.0 / 3.0), (2, 3, 0.0)
)
```

## Análisis del proceso y efecto de `corte`

Sea $m = |ps|$ la cantidad de parejas y $b = \max(1, corte)$ el tamaño máximo de un segmento que se resuelve 
sin dividirlo. Si $m\leq b$, se llama a `similitudes`; de lo contrario, el segmento se divide en dos mitades. 
El total de comparaciones de Jaccard sigue siendo $m$, porque se reparte el trabajo entre las tareas, sin embargo, 
no se elimina ninguna comparación

La altura del árbol indica cuántas divisiones hay en el camino más largo desde la llamada inicial hasta un caso 
base. 
- Si $m\leq b$, la altura es 0 
- Si $m > b$, la altura es $h=\lceil\log_2(m/b)\rceil$ y este camino contiene $h + 1$ llamadas a `similitudesPar`.

Por ejemplo, con seis parejas y corte de dos, el vector se divide primero en dos segmentos de tres parejas y 
después en segmentos de una y dos parejas. Esta medida representa la altura del árbol de llamadas, no el tiempo real
de ejecución ni la memoria usada por todos los hilos

## Aplicación a un ejemplo

| `corte` | Llamadas a `similitudesPar` | Hojas secuenciales | Altura |
|--------:|----------------------------:|-------------------:|-------:|
|       1 |                          11 |                  6 |      3 |
|       2 |                           7 |                  4 |      2 |
|       4 |                           3 |                  2 |      1 |
|       8 |                           1 |                  1 |      0 |

Estos valores se obtienen contando las llamadas del árbol (no mide los tiempos), un corte pequeño genera más 
llamadas y tareas, un corte más grande genera menos divisiones, pero puede dejar menos trabajo para ejecutar en paralelo.
Como las ramas solo leen las huellas y producen sus propios vectores, no modifican los datos de los demás. 

Cualquiera de las dos ramas puede terminar primero. Sin embargo, los resultados se concatenan siempre de izquierda a 
derecha, conservando el orden original de las parejas

Además de calcular las similitudes, el programa debe dividir el vector con `splitAt`, coordina las tareas con 
`parallel` y unir los resultados con `++`. Estas operaciones también consumen tiempo, por eso, generar más tareas 
no garantiza que el programa sea más rápido

## Conclusión

`similitudesPar` reparte las parejas mediante divide y vencerás. En el ejemplo, de seis parejas con corte de dos 
se generan siete llamadas, cuatro de ellas correspondientes a caso base, las ramas calculan sus resultados de 
manera independiente y cuando ambas terminan se unen sus vectores. El corte cambia la cantidad de divisiones, 
pero no el resultado ni el orden de las mediciones. Para conocer si el reparto reduce el tiempo de ejecución se 
deben de realizar mediciones

# `detectarConIndice`

## Implementación

```scala
def detectarConIndice(c: Corpus, k: Int, umbral: Double,
                     p: Int): Vector[Medicion] = {
  val hs = huellas(c, k)
  ranking(similitudes(hs, parejasCandidatas(indiceInvertido(hs))), umbral, p)
}
```

## Tipo de proceso

`detectarConIndice` no se llama a sí misma. Ejecuta sus funciones en orden, calcula las huellas, construye el 
índice invertido, obtiene las parejas candidatas, calcula sus similitudes y organiza el ranking. A diferencia de   
`detectarDirecto`, solo aplica `jaccard` a las parejas que comparten al menos un fragmento.


## Aplicación a un ejemplo

Sea el siguiente corpus de cuatro documentos, con $k = 2$, $\tau = 0.3$ y $p = 5$

```scala
val c: Corpus = Vector(
  ("D0", Vector("a", "b", "c")),
  ("D1", Vector("a", "b", "d")),
  ("D2", Vector("x", "y", "z")),
  ("D3", Vector("a", "b", "c"))
)
```

Al calcular las huellas de los documentos se obtienen los siguientes conjuntos:

| Documento | Palabras | Huella                     |
|-----------|----------|----------------------------|
| $d_0$     | `a b c`  | $H_0 = \{(a, b), (b, c)\}$ |
| $d_1$     | `a b d`  | $H_1 = \{(a, b), (b, d)\}$ |
| $d_2$     | `x y z`  | $H_2 = \{(x, y),(y, z)\}$  |
| $d_3$     | `a b c`  | $H_3 = \{(a, b), (b, c)\}$ |

Cada fragmento ejemplo $(a, b)$, representa un `Vector[String]`. Las fracciones de similitud se muestran como 
valores exactos para facilitar el seguimiento (se calcula como `Double`)  

## Desarrollo del proceso

```mermaid
graph TD
    A["detectarConIndice(c, 2, 0.3, 5)"] --> B["huellas(c, 2)"]
    B --> C["indiceInvertido(hs)"]
    C --> D["parejasCandidatas(idx)"]
    D --> E["similitudes(hs, ps)"]
    B --> E
    E --> F["ranking(ss, 0.3, 5)"]
    F --> G["Vector de 3 mediciones ordenadas"]
```

### Paso 1: Cálculo de huellas

La llamada `huellas(c, 2)` genera el vector $hs = \langle H_0, H_1, H_2, H_3\rangle$, con las
cuatro huellas índicadas en el ejemplo

### Paso 2: Construcción del índice invertido

`for` con `yield` genera una pareja formada por cada fragmento y la posición del documento donde aparece. 
Después, `groupBy` reúne las parejas que tienen el mismo fragmento y `map` obtiene el conjunto de posiciones de cada 
grupo

| Huella | Entradas generadas         |
|--------|----------------------------|
| $H_0$  | $((a, b), 0), ((b, c), 0)$ |
| $H_1$  | $((a, b), 1), ((b, d), 1)$ |
| $H_2$  | $((x, y), 2), ((y, z), 2)$ |
| $H_3$  | $((a, b), 3), ((b, c), 3)$ |

El índice obtenido es:

| Fragmento | Documentos    |
|-----------|---------------|
| $(a, b)$  | $\{0, 1,3 \}$ |
| $(b, c)$  | $\{0, 3\}$    |
| $(b, d)$  | $\{1\}$       |
| $(x, y)$  | $\{2\}$       |
| $(y, z)$  | $\{2\}$       |

### Paso 3: Generación de parejas candidatas

| Fragmento               | Parejas producidas       |
|-------------------------|--------------------------|
| $(a, b)$                | $(0, 1), (0, 3), (1, 3)$ |
| $(b, c)$                | $(0, 3)$                 |
| $(b,d), (x, y), (y, z)$ | Ninguna                  |

`toSet` elimina la repetición de $(0, 3)$. Luego, se obtiene el mayor valor del segundo índice de las parejas 
candidatas, que corresponde a $m = 3$. Después, se ejecuta `parejas(m + 1)` y se  filtran las parejas para 
conservar únicamente las candidatas en orden ascendente según sus índices

```scala
Vector((0, 1), (0, 3), (1, 3))
```

### Paso 4: Similitudes y ranking

| Llamada               | Resultado                                        |
|-----------------------|--------------------------------------------------|
| `similitudes(hs, ps)` | `Vector((0,1, 1.0/3), (0,3, 1.0), (1,3, 1.0/3))` |
| `ranking(ss, 0.3, 5)` | `Vector((0,3, 1.0), (0,1, 1.0/3), (1,3, 1.0/3))` |

## Resultado

```scala
Vector((0, 3, 1.0), (0, 1, 1.0 / 3.0), (1, 3, 1.0 / 3.0))
```

## Análisis del proceso

| Solución   | Parejas evaluadas con `jaccard` | Resultado del ranking   |
|------------|--------------------------------:|-------------------------|
| Directa    |                               6 | 3 mediciones            |
| Con índice |                               3 | Las mismas 3 mediciones |

Si llamamos $q$ al número de parejas candidatas y $N$ al número total de parejas, se realizan $q$ comparaciones 
de Jaccard en lugar de $N$, con $0\leq q\leq N$. En el ejemplo sobreviven 3 de las 6 parejas $q/N = 3 / 6 = 0.5$, 
es decir, el `50%`

Aunque se realizan menos comparaciones de Jaccard, esto no significa que el programa tarde la mitad del tiempo. 
También debe construir el índice, generar las parejas candidatas y eliminar las repetidas. En esta implementación, 
`parejasCandidatas` genera `parejas(m + 1)` antes de filtrar las candidatas, por lo que todavía puede recorrer una 
gran cantidad de parejas a medida que aumenta el número de documentos. Para conocer el ahorro de tiempo real es 
necesario medir ambas soluciones. 

La función no se llama a sí misma. Sin embargo, durante su ejecución se realiza llamadas recursivas en `fragmentos` y 
en las funciones internas de `ranking`.

## Conclusión

`detectarConIndice` usa el índice invertido para evitar comparaciones innecesarias. En el ejemplo de seis parejas 
posibles solo tres comparten fragmentos, por lo que se calcula Jaccard tres veces y se obtiene el mismo ranking que
con la solución directa. 
Sin embargo, para saber si esta solución tarda menos tiempo de ejecución, también se debe tener en cuenta el trabajo 
necesario para construir el índice y generar las parejas candidatas

# `fusionar`

## Implementación

```scala
def fusionar(i1: Indice, i2: Indice): Indice = {
  def docs(idx: Indice, f: Fragmento): Set[Int] = {
    if (idx.contains(f)) {
      idx(f)
    } else {
      Set()
    }
  }

  i2.foldLeft(i1) {
    case (acc, (f, ds)) =>
      acc + (f -> (docs(acc, f) ++ ds))
  }
}
```

## Tipo de proceso

`fusionar` usa la función de alto orden `foldLeft` para recorrer el segundo índice. Comienza con el primer índice como
acumulador (`acc`), es decir, como el resultado parcial que se irá construyendo. Por cada entrada del segundo índice, 
obtiene un nuevo mapa con el fragmento agregado o actualizado. El proceso es secuencial y no modifica los mapas 
originales.

La función auxiliar `docs` busca el fragmento en el mapa. Si existe, devuelve el conjunto de documentos asociados; 
si no existe, devuelve un conjunto vacío. No realiza llamadas recursivas

## Aplicación a un ejemplo

Se usa el mismo ejemplo del informe de corrección, en el cual $a$, $b$ y $c$ representan fragmentos de una palabra

```scala
val  i1: Indice = Map(
  Vector("a") -> Set(0, 1),
  Vector("b") -> Set(0)
)

val i2: Indice = Map(
  Vector("a") -> Set(1, 2),
  Vector("c") -> Set(3)
)
```

## Desarrollo del proceso

La llamada inicial es `fusionar(i1, i2)`. El orden en que se recorren las entradas de un `Map` no está garantizado
en general. Para seguir el ejemplo, primero se procesa el fragmento $a$ y después el fragmento $c$. Si se procesan en 
el orden contrario, se obtiene el mismo mapa final.

| Paso | Entrada procesada  | `docs(acc, f)` | Unión       | Estado del acumulador                                   |
|------|--------------------|----------------|-------------|---------------------------------------------------------|
| 0    | Ninguna            | No aplica      | No aplica   | $\{a\mapsto\{0, 1\}, b\mapsto\{0\}\}$                   |
| 1    | $a\mapsto\{1, 2\}$ | $\{0,1\}$      | $\{0,1,2\}$ | $\{a\mapsto\{0, 1, 2\}, b\mapsto\{0\}\}$                |
| 2    | $c\mapsto\{3\}$    | $\emptyset$    | $\{3\}$     | $\{a\mapsto\{0, 1, 2\}, b\mapsto\{0\}, c\mapsto\{3\}\}$ |

```mermaid
graph TD
    A["Estado inicial: acc = i1"] --> B["docs(acc, a): {0,1}"]
    B --> C["Unión con {1,2}: {0,1,2}"]
    C --> D["Nuevo acc: actualizar a"]
    D --> E["docs(acc, c): vacío"]
    E --> F["Unión con {3}: {3}"]
    F --> G["Nuevo acc: agregar c"]
    G --> H["Retornar índice fusionado"]
```

## Resultado

```scala
Map(
  Vector("a") -> Set(0, 1, 2),
  Vector("b") -> Set(0),
  Vector("c") -> Set(3)
)
```

## Análisis del proceso

Si el segundo índice contiene $r = |\mathrm{dom}(I_2)|$ fragmentos diferentes, `foldLeft` realiza $r$ pasos. 
En cada paso se busca un fragmento, se unen los conjuntos de documentos y se obtiene un mapa actualizado. La cantidad 
de pasos depende del número de fragmentos del segundo índice, pero el tiempo también depende del tamaño de los 
conjuntos que se unen.

## Conclusión

`fusionar` construye el índice final recorriendo las entradas del segundo índice con `foldLeft`. En el ejemplo se 
realizan dos pasos, primero se agregan los documentos del fragmento $a$ y luego se incorpora el fragmento $c$. 
En cada paso se obtiene un nuevo mapa sin modificar los índices originales. Esta función permite unir los resultados 
de las dos tareas de `indiceInvertidoPar`   

# `indiceInvertidoPar`

## Implementación

```scala
def indiceInvertidoPar(hs: Vector[Huella]): Indice = {
  val m = hs.length / 2
  val (izq, der) = hs.splitAt(m)
  val (iIzq, iDer) = parallel(
    indiceInvertido(izq),
    indiceInvertido(der)
  )
  val iDerDesplazado: Indice =
    iDer.map {
      case (f, ds) => (f, ds.map(d => d + m))
    }
  fusionar(iIzq, iDerDesplazado)
}
```

## Tipo de proceso

`indiceInvertidoPar` comienza dividiendo el vector de huellas en dos mitades mediante `splitAt` aplicando así 
paralelismo de datos. Usa `parallel` para construir el índice de cada mitad mediante dos llamadas 
independientes a `indiceInvertido`, lo que corresponde al paralelismo de tareas. 

Una vez finalizadas ambas tareas, se corrigen las posiciones del índice derecho y se fusionan los dos mapas de manera 
secuencial. La función realiza una única división del vector y no se llama a sí misma, por lo que no es recursiva 

## Aplicación a un ejemplo

Sea el vector de huellas: $hs = \langle\{a, b\}, \{b\}, \{a, c\}, \{c\}\rangle$ 

En este ejemplo $a$, $b$ y $c$ representan fragmentos de una palabra. La entrada es:  

```scala
val hs: Vector[Huella] = Vector(
  Set(Vector("a"), Vector("b")),
  Set(Vector("b")),
  Set(Vector("a"), Vector("c")),
  Set(Vector("c"))
)
```

## Desarrollo del proceso

La llamada inicial es `indiceInvertidoPar(hs)`

### Paso 1: División del vector

Como el vector contiene cuatro huellas $n = 4$, se calcula el punto de división $m = 4 / 2$ obteniendose dos mitades
de igual tamaño $m = 2$.

| Segmento | Posiciones locales | Posiciones originales |
|----------|--------------------|-----------------------|
| `izq`    | 0, 1               | 0, 1                  |
| `der`    | 0, 1               | 2, 3                  |

### Paso 2: Ejecución paralela

| Tarea                  | Entradas fragmento-documento | Índice local                          |
|------------------------|------------------------------|---------------------------------------|
| `indiceInvertido(izq)` | $(a, 0), (b, 0), (b, 1)$     | $\{a\mapsto\{0\}, b\mapsto\{0, 1\}\}$ |
| `indiceInvertido(der)` | $(a, 0), (c, 0), (c, 1)$     | $\{a\mapsto\{0\}, c\mapsto\{0, 1\}\}$ |
 
Cada tarea trabaja con su propia mitad del vector y ninguna modifica los datos de la otra. `parallel` espera a que
ambas terminen y devuelve los dos índices en el orden correspondiente (izquierdo y derecho), sin importar cuál terminó
primero

### Paso 3: Desplazamiento de posiciones

El primer `map` recorre los fragmentos del índice derecho (`iDer`). El segundo `map` recorre las posiciones de 
los documentos de cada fragmento y les suma $m$. Así, una posición local $d$ pasa a ser la posición original $d + m$ 
en el corpus

| Fragmento | Conjunto local | Transformación | Conjunto global |
|-----------|----------------|----------------|-----------------|
| $a$       | $\{0\}$        | $0 + 2$        | $\{2\}$         |
| $c$       | $\{0, 1\}$     | $0 + 2, 1 + 2$ | $\{2, 3\}$      |

Así, $iDerDesplazado = \{a\mapsto\{2\}, c\mapsto\{2, 3\}\}$

### Paso 4: Fusión de los índices

| Fragmento | Índice izquierdo | Índice derecho desplazado | Resultado  |
|-----------|------------------|---------------------------|------------|
| $a$       | $\{0\}$          | $\{2\}$                   | $\{0, 2\}$ |
| $b$       | $\{0, 1\}$       | $\emptyset$               | $\{0, 1\}$ |
| $c$       | $\emptyset$      | $\{2, 3\}$                | $\{2, 3\}$ |

```mermaid
graph TD
    A["indiceInvertidoPar: 4 huellas"] --> B["splitAt(2)"]
    B -->|parallel| L["Izquierda: H0, H1"]
    B -->|parallel| R["Derecha: H2, H3"]
    L --> IL["iIzq: a a 0; b a 0,1"]
    R --> IR["iDer local: a a 0; c a 0,1"]
    IL --> J["Ambas tareas terminadas"]
    IR --> J
    J --> S["Desplazar iDer: sumar 2"]
    S --> F["fusionar(iIzq, iDerDesplazado)"]
    F --> G["a a 0,2; b a 0,1; c a 2,3"]
```

## Estado de ejecución de las tareas

| Paso | Llamada o tarea          | Estado                                                                                 |
|------|--------------------------|----------------------------------------------------------------------------------------|
| 1    | `indiceInvertidoPar(hs)` | Calcula `m` y divide                                                                   |
| 2    | `parallel(...)`          | Inicia el reparto de las dos construcciones                                            |
| 3    | `indiceInvertido(izq)`   | Genera y agrupa entradas de la izquierda                                               |
| 4    | `indiceInvertido(der)`   | Genera y agrupa entradas de la derecha; puede ejecutarse simultáneamente con el paso 3 |
| 5    | `parallel(...)`          | Devuelve `(iIzq, iDer)` tras completarse ambas                                         |
| 6    | `iDer.map(...)`          | Convierte posiciones locales en globales                                               |
| 7    | `fusionar(...)`          | Recorre el mapa derecho desplazado mediante `foldLeft`                                 |
| 8    | `indiceInvertidoPar`     | Devuelve el índice completo                                                            |

## Resultado

```scala
Map(
  Vector("a") -> Set(0, 2),
  Vector("b") -> Set(0, 1),
  Vector("c") -> Set(2, 3)
)
```

## Análisis del proceso

El vector de $n$ huellas se divide en dos partes de tamaños $\lfloor n/2\rfloor$ y $n - \lfloor n/2\rfloor$. Aunque
las dos mitades tengan casi la misma cantidad de documentos, pueden contener diferentes cantidades de fragmentos. 
El total de entradas que se procesan es $E = \sum_{i = 0}^{n - 1}|H_i|$, es decir, la suma de los tamaños de todas 
las huellas. Por eso una mitad puede necesitar más trabajo que la otra.

Una vez terminan las dos tareas, se corrigen las posiciones de la derecha y se fusionan los índices. Estas operaciones 
no se reparten entre tareas en esta implementación. Por lo tanto, solo una parte del trabajo se ejecuta en paralelo. 
La función no genera un árbol recursivo, divide una vez, espera ambos resultados y los combina

## Conclusión

`indiceInvertidoPar` reparte la construcción del índice en dos tareas independientes. En el ejemplo, el vector se 
divide en dos mitades de dos huellas cada una. Al sumar dos a las posiciones del índice derecho se recuperan las 
posiciones originales de los documentos. Después se fusionan ambos índices. La construcción se realiza en paralelo, 
mientras que la corrección de posiciones y la fusión son secuenciales 

# `detectarConIndicePar`

## Definición del algoritmo

```scala
def detectarConIndicePar(c: Corpus, k: Int, umbral: Double,
                         p: Int, corte: Int): Vector[Medicion] = {
  val hs = huellasPar(c, k)
  val idx = indiceInvertidoPar(hs)

  ranking(
    similitudesPar(hs, parejasCandidatas(idx), corte),
    umbral,
    p
  )
}
```

## Tipo de proceso

`detectarConIndicePar` combina funciones que realizan trabajos en paralelo con otras que trabajan de forma secuencial. 
No se llama a sí misma, sin embargo, usa `similitudesPar`, que si realiza llamadas recursivas cuando hay más parejas 
que el corte y más de una pareja. Las etapas se ejecutan en orden porque cada una necesita los resultados de las 
anteriores

| Etapa                | Tipo de ejecución                                                               |
|----------------------|---------------------------------------------------------------------------------|
| `huellasPar`         | Dos tareas para calcular las huellas de las mitades                             |
| `indiceInvertidoPar` | Dos tareas para construir índices locales; desplazamiento y fusión secuenciales |
| `parejasCandidatas`  | Secuencial                                                                      |
| `similitudesPar`     | Recursión paralela de árbol con casos base secuenciales                         |
| `ranking`            | Secuencial, con ordenación recursiva                                            |

## Aplicación a un ejemplo

Sea el siguiente corpus de cuatro documentos, con $k = 2$, $\tau = 0.3$, $p = 5$ y `corte = 1`:

```scala
val c: Corpus = Vector(
  ("D0", Vector("a", "b", "c")),
  ("D1", Vector("a", "b", "d")),
  ("D2", Vector("x", "y", "z")),
  ("D3", Vector("a", "b", "c"))
)
```

Cada fragmento, por ejemplo $(a, b)$, representa un `Vector[String]`. Las fracciones de similitud se muestran como 
valores exactos para facilitar el seguimiento (se calcula como `Double`);

## Desarrollo del proceso

Se usa `corte = 1` para observar el reparto recursivo de las parejas candidatas

```mermaid
graph TD
    A["detectarConIndicePar(c, 2, 0.3, 5, 1)"] --> H["huellasPar"]
    H -->|parallel| HL["huellas: D0, D1"]
    H -->|parallel| HR["huellas: D2, D3"]
    HL --> HS["Concatenar huellas"]
    HR --> HS
    HS --> I["indiceInvertidoPar"]
    I -->|parallel| IL["Índice izquierdo"]
    I -->|parallel| IR["Índice derecho local"]
    IL --> IJ["Reunir índices"]
    IR --> IJ
    IJ --> IF["Desplazar derecha y fusionar"]
    IF --> P["parejasCandidatas: 3 parejas"]
    P --> S["similitudesPar: corte = 1"]
    HS --> S
    S -->|parallel| SL["1 pareja"]
    S -->|parallel| SR["2 parejas"]
    SR -->|parallel| S1["1 pareja"]
    SR -->|parallel| S2["1 pareja"]
    S1 --> SC["Concatenar derecha"]
    S2 --> SC
    SL --> M["Concatenar mediciones"]
    SC --> M
    M --> R["ranking: filtrar, ordenar, tomar p"]
    R --> F["Resultado final"]
```

### Paso 1: Generación paralela de huellas

La mitad izquierda produce $\langle H_0, H_1\rangle$ y la derecha $\langle H_2, H_3\rangle$. Al concatenarlas se 
recupera $hs = \langle H_0, H_1, H_2, H_3\rangle$ 

### Paso 2: Construcción paralela del índice

| Fragmento | Índice izquierdo | Índice derecho local | Derecho desplazado ($m=2$) | Índice fusionado |
|-----------|------------------|----------------------|----------------------------|------------------|
| $(a,b)$   | $\{0,1\}$        | $\{1\}$              | $\{3\}$                    | $\{0,1,3\}$      |
| $(b,c)$   | $\{0\}$          | $\{1\}$              | $\{3\}$                    | $\{0,3\}$        |
| $(b,d)$   | $\{1\}$          | $\emptyset$          | $\emptyset$                | $\{1\}$          |
| $(x,y)$   | $\emptyset$      | $\{0\}$              | $\{2\}$                    | $\{2\}$          |
| $(y,z)$   | $\emptyset$      | $\{0\}$              | $\{2\}$                    | $\{2\}$          |

### Paso 3: Generación de parejas candidatas

```scala
Vector((0, 1), (0, 3), (1, 3))
```

### Paso 4: Comparación paralela de parejas

Con corte igual a uno, la llamada inicial de tres parejas genera dos ramas de tamaño uno y dos. La rama de tamaño dos 
se divide nuevamente en dos llamadas de tamaño uno.

```mermaid
graph TD
    A["A: (0,1), (0,3), (1,3)"] -->|parallel| B["B: (0,1)"]
    A -->|parallel| C["C: (0,3), (1,3)"]
    C -->|parallel| D["D: (0,3)"]
    C -->|parallel| E["E: (1,3)"]
    B --> RB["J = 1/3"]
    D --> RD["J = 1"]
    E --> RE["J = 1/3"]
```

La siguiente tabla muestra las llamadas de `similitudesPar` para este ejemplo. Al igual que en su apartado, se 
presenta un recorrido lógico de las ramas, no una única pila física de todos los hilos. Mientras se calculan las 
mediciones, `detectarConIndicePar` espera su resultado para poder ejecutar `ranking` 

| Paso | Pila lógica de `similitudesPar` | Acción                                   |
|------|---------------------------------|------------------------------------------|
| 1    | `A`                             | Divide en B y C                          |
| 2    | `A → B`                         | Caso base                                |
| 3    | `A → B → similitudes`           | Calcula `(0,1,1.0/3)`                    |
| 4    | `A`                             | B retorna; queda pendiente C             |
| 5    | `A → C`                         | Divide en D y E                          |
| 6    | `A → C → D`                     | Caso base                                |
| 7    | `A → C → D → similitudes`       | Calcula `(0,3,1.0)`                      |
| 8    | `A → C`                         | D retorna; queda pendiente E             |
| 9    | `A → C → E`                     | Caso base                                |
| 10   | `A → C → E → similitudes`       | Calcula `(1,3,1.0/3)`                    |
| 11   | `A → C`                         | E retorna; concatena D y E               |
| 12   | `A`                             | C retorna; concatena B y C               |
| 13   | Vacía                           | Devuelve las tres mediciones al detector |

```scala
Vector((0, 1, 1.0 / 3.0), (0, 3, 1.0), (1, 3, 1.0 / 3.0))
```

### Paso 5: Construcción del ranking

`ranking` conserva las tres mediciones porque todas alcanzan el umbral $0.3$, las ordena por similitud descendente y 
desempata por los índices. `take(5)` no descarta ninguna

## Resultado

```scala
Vector(
  (0, 3, 1.0), 
  (0, 1, 1.0 / 3.0),
  (1, 3, 1.0 / 3.0)
)
```
## Análisis del proceso

La solución secuencial con índice y su versión paralela realizan tres comparaciones de Jaccard en este ejemplo. 
La diferencia está en como se reparte el cálculo de las huellas, los índices y las similitudes. No cambia la cantidad 
de parejas candidatas ni la forma de ordenar el ranking.

Las etapas no se pueden ejecutar todas al mismo tiempo, primero se necesita las huellas para construir el índice, 
después el índice para generar las parejas candidatas y finalmente las mediciones para obtener el ranking. El 
paralelismo se aplica dentro de las etapas que permiten dividir su trabajo.

Si el índice descarta muchas parejas, queda menos trabajo para repartir en `similitudesPar`. Entonces, en operaciones 
como generar las candidatas, corregir las posiciones, fusionar los índices y ordenar las mediciones pueden representar 
una parte mayor del tiempo total. 

## Conclusión

`detectarConIndicePar` combina las ventajas del índice invertido con el reparto del trabajo en paralelo. En el ejemplo 
solo se calculan tres similitudes, repartidas en tres casos base con corte de uno, y se obtiene el mismo ranking que con
`detectarConIndice`. Las etapas de generación de candidatas y ranking siguen siendo secuenciales.
