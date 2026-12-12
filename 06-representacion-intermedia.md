---
titulo: "Representación intermedia: código de tres direcciones y grafos de flujo"
curso: "Compiladores"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/compiladores/06-representacion-intermedia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Representación intermedia: código de tres direcciones y grafos de flujo

*Hasta aquí el compilador entiende el programa, pero lo guarda como un árbol, que es cómodo para leer y incómodo para optimizar o para convertir en código de máquina. Este capítulo baja el árbol a una representación intermedia: instrucciones simples de tres direcciones agrupadas en bloques básicos y un grafo de flujo de control. Muestra cómo se traducen las expresiones, los condicionales y los ciclos (que en Ceiba nacen de la recursión de cola), cómo se bajan las clausuras con la elevación de lambdas y la conversión de clausuras, cómo la coincidencia de patrones se vuelve un árbol de decisión y qué es un registro de activación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/06-representacion-intermedia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué una representación intermedia: un frente y un fondo independientes

> **Imagínalo así.** Una editorial que publica en tres idiomas y tiene tres imprentas distintas podría contratar un traductor por cada pareja de idioma e imprenta: nueve traductores. O puede pedir que todo se traduzca primero a un idioma de trabajo, y que cada imprenta sepa leer solo ese idioma: seis personas, y si llega un idioma nuevo, se suma uno solo. La representación intermedia es el idioma de trabajo del compilador.

El árbol de sintaxis abstracta del capítulo anterior tiene tantos tipos de nodo como construcciones tiene el lenguaje fuente, y cada nodo puede estar anidado dentro de otro. Para escribir en código de máquina un nodo `Match` o un `Let` anidado dentro de un argumento hay que haber resuelto antes qué va primero y dónde se guarda cada resultado intermedio. Eso es lo que hace un **compilador por fases**: separa el trabajo en un **frente** (*front end*) que conoce el lenguaje fuente, un **fondo** (*back end*) que conoce la máquina, y en medio una **representación intermedia** (*intermediate representation*, RI) que no conoce ni a uno ni a la otra.

*Diagrama: **Por qué una RI: $m + n$ en vez de $m \times n$.** Sin RI, tres lenguajes y tres máquinas necesitan 9 traductores. Con una RI en el centro hacen falta 3 frentes y 3 fondos: 6. Abajo, las tres etapas del compilador de Ceiba: el frente conoce Ceiba, el medio no conoce ninguno de los dos extremos, y el fondo conoce la máquina.* ([ver el diagrama](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-diagrama-1))

Ese es el argumento económico; hay otro técnico. Las **optimizaciones** (capítulo 9) se escriben una sola vez sobre la RI, y valen para todos los lenguajes que llegan a ella y para todas las máquinas a las que se baja. Por eso el mundo real está lleno de RI compartidas: **LLVM IR** (*intermediate representation* de LLVM, *low level virtual machine*) es la de `clang`, de `rustc`, de Swift y de muchos más; **GIMPLE** es la de `gcc`; el *bytecode* de la JVM (*Java virtual machine*) y **WebAssembly** son a la vez RI y formato de distribución. Un compilador serio tiene varias RI, de más abstracta (parecida al fuente) a más cercana a la máquina (con registros).

La RI de Ceiba, con la que trabajan los capítulos 6 a 9, es de nivel medio. Tiene una propiedad que la hace buena, que es la **idea clave** del capítulo: debe ser **lo bastante simple para analizarla** (pocas formas de instrucción, un orden de evaluación explícito) y **lo bastante rica para no perder información** (que una función es de cola, que un valor es una lista, que una llamada es directa).

## Código de tres direcciones y temporales

> **Imagínalo así.** Si le dictas a alguien una cuenta, «multiplica 3 por 4, súmale 5 y divide por 2», no hace falta un paréntesis: lo hace paso a paso, y apunta cada resultado intermedio en un papelito. El código de tres direcciones es ese dictado: una operación por línea, y un papelito (un temporal) para cada resultado.

**Definición 6.1** (código de tres direcciones). En el **código de tres direcciones** (*three-address code*) cada instrucción tiene a lo sumo **un operador**, **dos operandos** y **un destino**: `t = a op b`. Los operandos son variables, temporales o constantes. Una expresión anidada se **aplana**: cada subexpresión recibe un **temporal** (*temporary*) que guarda su resultado, y el orden de las instrucciones es el orden de evaluación, que en el árbol estaba implícito.

Se llama de «tres direcciones» por las tres posiciones de memoria que nombra cada instrucción: el destino y los dos operandos. La condición `d * d > n` de `sin_divisor` se aplana en tres instrucciones: la multiplicación, la comparación y el salto que consume su resultado:

```
t1 = d * d
t2 = t1 > n
si t2 ir B2 sino B3
```

*Diagrama: **El formato de la RI de Ceiba.** La condición `d * d > n` se aplana en un árbol de cinco nodos y tres instrucciones. Abajo, las formas de instrucción: operaciones binarias y primitivas, `campo` (leer una celda), `cons` (armarla), las llamadas directas (`llamar`) y por clausura (`llamar_clo`), `clausura` y los terminadores `ir`, `si` y `ret`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-diagrama-2))

Los temporales `t1`, `t2`… casi siempre se escriben **una sola vez** y se leen después; la excepción es el temporal que une las ramas de un `if`, que se escribe en cada rama (sección 3). Las variables del programa (`d`, `n`, `x`) pueden reasignarse: `d = d + 1`. Saber que un nombre vale lo mismo en todos sus usos es lo que más facilita analizar. El capítulo 7 lo consigue para **todas** las variables con la forma SSA (*static single assignment*, asignación única estática), y ahí el temporal de la unión necesita una $\varphi$.

Las primitivas que pueden fallar llevan su comprobación **explícita**: `cabeza xs` es una comparación, una rama a un `error "cabeza de la lista vacía"` y un `campo xs, 0`. Así el análisis ve la rama, y una optimización puede quitarla.

> **Laboratorio interactivo: `primos.ceiba` en código de tres direcciones, con cada instrucción enlazada al nodo del árbol de donde salió**
>
> Se muestra el programa y, al lado, su RI función por función. Al hacer clic en una instrucción se resalta el fragmento del texto del que salió, y se sombrean las otras instrucciones nacidas del mismo nodo. Un botón ejecuta la RI y cuenta las instrucciones. Cambia el programa o elige un ejemplo (una clausura que captura una variable, una aplicación parcial, un `match`, `mcd`) y mira cómo cambia la forma de lo que sale.
>
> Cada instrucción se enlaza con el nodo del árbol elevado que la generó, y ese nodo con su trozo de código fuente. Mira cómo un solo nodo grande (un `match`, una llamada) genera varias instrucciones, y cómo las que el compilador inserta por su cuenta (la entrada de un ciclo, la rama `false` de un `&&`) no tienen un trozo de texto. Al elegir una instrucción, las demás que salen del mismo nodo quedan sombreadas. Con **Ejecutar la RI** el código se corre y se cuentan las entradas a cada función y las vueltas de ciclo.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-lab-1

La RI completa de `primos.ceiba` tiene 5 funciones: `filter` (13 instrucciones en 6 bloques), `rango` (7 en 3), `es_primo` (5 en 3), `sin_divisor` (11 en 6) y `principal` (4 en 1). Son 40 instrucciones, **21** si no se cuentan los terminadores (`ir`, `si`, `ret` y `error`), repartidas en 19 bloques. Al ejecutarla, el programa devuelve `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]` tras 980 instrucciones de RI. La versión 0.3 del lenguaje, sin `match`, daba una `filter` de 26 instrucciones en 14 bloques; con `match` y su árbol de decisión (sección 6) quedan 13 en 6.

## Bloques básicos y el grafo de flujo de control

> **Imagínalo así.** Un recorrido de transporte público tiene tramos sin paradas intermedias: subes en una estación y no hay forma de bajarte hasta la siguiente, ni de cambiar de línea a mitad del tramo. Los cambios solo ocurren en las estaciones. Un bloque básico es uno de esos tramos; el grafo es el mapa de las estaciones y los tramos que las unen.

**Definición 6.2** (bloque básico y grafo de flujo de control). Un **bloque básico** (*basic block*) es una secuencia máxima de instrucciones consecutivas a la que se **entra solo por la primera** y de la que se **sale solo por la última**: dentro no hay saltos ni destinos de salto. El **grafo de flujo de control** (*control flow graph*, CFG) tiene un nodo por cada bloque y una arista $B \to C$ si, tras $B$, la ejecución puede continuar en $C$.

Si las instrucciones están en una lista plana (como en un archivo ensamblador o en *bytecode*), hay que **encontrar** los bloques. El algoritmo marca los **líderes** (*leaders*), las instrucciones donde empieza un bloque, con tres reglas:

1. La **primera** instrucción es líder.
2. El **destino** de un salto es líder.
3. La instrucción que **sigue** a un salto o a un terminador es líder.

Cada bloque va de un líder hasta justo antes del siguiente. La figura lo hace con `sin_divisor`: de 11 instrucciones salen 6 líderes y 6 bloques.

*Diagrama: **Bloques básicos de `sin_divisor`.** Las 11 instrucciones aplanadas, numeradas, con los líderes marcados con un triángulo: 1, 2, 5, 6, 9 y 10. Cada bloque va de un líder hasta justo antes del siguiente: B0, B1, B2, B3, B4 y B5. A la derecha, las tres reglas.* ([ver el diagrama](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-diagrama-3))

**Teorema 6.3** (corrección del algoritmo de líderes). Sea $L$ el conjunto de líderes de una lista de instrucciones, definido por las tres reglas. Los trozos que van de cada líder hasta justo antes del siguiente **particionan** la lista, y cada trozo cumple las dos condiciones de un bloque básico: solo se entra por su primera instrucción y solo se sale por la última. Además, $L$ es mínimo: si se quita un líder, alguna de las dos condiciones deja de cumplirse.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#c6-teo-lideres).** **Partición.** Por la regla 1 la primera instrucción es líder, así que todo trozo empieza en un líder y los trozos cubren la lista sin solaparse. **Entrada.** Una instrucción $i$ que no sea la primera de su trozo no es líder. Se llega a ella por un salto o por avance desde la anterior. Si fuera por un salto, $i$ sería destino de salto y, por la regla 2, líder: contradicción. Entonces solo se entra a ella desde la anterior, que está en el mismo trozo. **Salida.** Si una instrucción de salto o terminador no fuera la última de su trozo, la que la sigue no sería líder, y la regla 3 dice que lo es: contradicción. **Mínimo.** Cada líder lo exige una regla: sin la 1, la primera instrucción quedaría pegada a una anterior que no existe; sin la 2, un salto entraría por la mitad de un trozo; sin la 3, un salto estaría en la mitad de un trozo. $\square$

∎

`ceibac` no lo necesita al generar la RI, porque la construye ya cortada en bloques; sí hace falta con código plano, y es lo que hace el laboratorio.

### El grafo de `sin_divisor`

Las aristas salen de los terminadores: un `ir B` da una arista, un `si t ir B sino C` da dos, un `ret` ninguna. El grafo de `sin_divisor` tiene 6 nodos y 6 aristas:

```
B0 → B1     B1 → B2     B1 → B3     B3 → B4     B3 → B5     B5 → B1
```

*Diagrama: **El grafo de flujo de `sin_divisor`.** B0 entra al ciclo; B1 pregunta si `d * d > n` y bifurca a B2 (`ret true`) o a B3; B3 pregunta si `n % d == 0` y bifurca a B4 (`ret false`) o a B5; B5 suma 1 a `d` y vuelve a B1 con la **arista de retorno** punteada. B1 es la cabecera del ciclo: la alcanzan B0 y B5.* ([ver el diagrama](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-diagrama-4))

Qué se lee en él. **B1 tiene dos predecesores** (B0 y B5): es donde el ciclo se junta. **B5 → B1** es una **arista de retorno** (*back edge*): apunta a un bloque que ya estaba en el camino de la entrada hasta B5; en un recorrido en profundidad ([capítulo 8 de Algoritmos](https://aaramirez.github.io/algoritmos/08-recorrer-grafos.html)) es la arista que vuelve a un ancestro, y delata un ciclo. **B2 y B4 no tienen sucesores**: son las salidas. Este grafo es el ejemplo de los capítulos siguientes: el 7 pondrá una $\varphi$ en B1, el 8 calculará qué variables están vivas en cada bloque y el 12 les asignará registros.

El grafo también responde preguntas simples: un bloque sin predecesores (salvo la entrada) es **código inalcanzable**, y un ciclo es lo que hay que optimizar con más cuidado.

> **Laboratorio interactivo: Dibuja el grafo de flujo de control de una función con un ciclo y un condicional, bloque por bloque**
>
> Elige una función (por defecto `sin_divisor`) o escribe la tuya. Se muestra aplanada, con los saltos por número de línea y los líderes marcados. Con «Agregar bloque» el grafo se construye de a un bloque, con sus aristas y su nombre; con «Todo» aparece completo, con la arista de retorno punteada. A un lado, para cada bloque: su papel (entrada, salida, cabecera de ciclo), sus predecesores y sus sucesores.
>
> A la izquierda, la función aplanada con los saltos escritos como números de línea. Un **líder** es la primera instrucción, el destino de un salto o la instrucción que sigue a un salto; cada bloque va de un líder hasta antes del siguiente. A la derecha, un nodo por bloque y una flecha por cada salto posible; la flecha punteada que rodea el grafo por la derecha es una **arista de retroceso**, la que cierra un ciclo. Agrega los bloques de uno en uno. Con `mcd` mira un ciclo de una sola salida; con `sin_divisor`, un ciclo con dos salidas. Escribe tus propias funciones: un `if` sin ciclo da un diamante, y un `match` da un árbol de decisión.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-lab-2

### Práctica (en la terminal): Los bloques básicos de una función de Python, con su desensamblador

Python compila a *bytecode* de máquina de pila, y el módulo `dis` lo muestra. Una lista plana de instrucciones con saltos es justo el caso donde se necesita el algoritmo de líderes. Vas a aplicarlo a una versión de `sin_divisor` escrita en Python. Necesitas Python 3.8 o más reciente (probado con 3.12).

```
# Windows (PowerShell)
mkdir compi
cd compi

# macOS y Linux
mkdir compi
cd compi
```

1. Guarda este programa como `bloques.py`:

```
import dis

def sin_divisor(n, d):
    while True:
        if d * d > n:
            return True
        if n % d == 0:
            return False
        d = d + 1

ocultas = ("RESUME", "CACHE", "NOP")
instrucciones = [i for i in dis.get_instructions(sin_divisor) if i.opname not in ocultas]
saltos = {i.offset for i in instrucciones if i.opname.startswith(("POP_JUMP", "JUMP"))}
destinos = {i.argval for i in instrucciones if i.offset in saltos}
retornos = {i.offset for i in instrucciones if i.opname.startswith("RETURN")}

lideres = {instrucciones[0].offset} | destinos
for k, ins in enumerate(instrucciones[:-1]):
    if ins.offset in saltos or ins.offset in retornos:
        lideres.add(instrucciones[k + 1].offset)

bloque = -1
for ins in instrucciones:
    if ins.offset in lideres:
        bloque += 1
        print(f"--- bloque B{bloque}")
    print(f"  {ins.offset:3} {ins.opname:20} {ins.argrepr}")
print("lideres:", len(lideres), " bloques:", bloque + 1)
```

2. Corre `python bloques.py` (Windows) o `python3 bloques.py` (macOS y Linux).

**Qué observar:** con Python 3.12 salen 5 bloques (en otras versiones cambian los nombres y los desplazamientos, no la estructura). El primero acaba en un `POP_JUMP_IF_FALSE`; los dos `return` forman bloques de una instrucción; y el último termina en un `JUMP_BACKWARD` al primer bloque: la arista de retorno. Falta el B0 de `ceibac` (el `ir B1` de entrada) porque Python salta directo al cuerpo del ciclo: por eso son 5 bloques y no 6.

## Traducir expresiones, condicionales y ciclos

El traductor es una **recursión sobre el árbol**: una función `gen(e)` que emite las instrucciones de `e` y devuelve el **operando** donde queda su valor (una constante, una variable o un temporal nuevo). Para `Op(+, a, b)`, se genera `a`, se genera `b`, se emite `t = oa + ob` y se devuelve `t`. El orden en que se llama a `gen` **es** el orden de evaluación. Una constante o una variable no emiten nada: ya son operandos.

**Condicionales.** Un `if` abre tres bloques: el de la rama `then`, el de la rama `else` y el de la **unión** (*join*). Cuando el `if` está en posición de cola de una función, cada rama termina con su propio `ret` y no hay unión; si no, las dos ramas guardan su resultado en el mismo temporal y saltan a la unión. Con `(if x > 0 then 1 else 2) + 3` sale:

```
B0:
  t1 = x > 0
  si t1 ir B1 sino B2
B1:
  t2 = 1
  ir B3
B2:
  t2 = 2
  ir B3
B3:
  t3 = t2 + 3
  ret t3
```

Aquí `t2` se escribe en dos bloques distintos, y B3 lo lee sin saber cuál lo escribió. Es el problema que resuelve la $\varphi$ del capítulo 7. Los operadores `&&` y `||` se bajan de la misma manera: `n >= 2 && sin_divisor 2` es `if n >= 2 then sin_divisor 2 else false`, y el segundo operando **no se evalúa** si el primero es falso (evaluación en cortocircuito, *short-circuit evaluation*). En `es_primo` son los 3 bloques de `B0` (la comparación), `B1` (la llamada) y `B2` (`ret false`).

**Ciclos.** Ceiba no tiene `while`: sus ciclos nacen de la **recursión de cola**. Una **llamada de cola** (*tail call*) es la última acción de una función: su resultado es el de la función. Una llamada de cola a sí misma se baja a un **salto**: se reasignan los parámetros y se vuelve al principio. No hay marco nuevo, y el ciclo es una arista de retorno en el grafo. La función genera un bloque de cabecera, `B1`, al que salta la entrada (por eso `sin_divisor` empieza con `ir B1`) y al que vuelve cada llamada de cola:

```
let rec suma n acc = if n == 0 then acc else suma (n - 1) (acc + n)

B0:
  ir B1
B1:
  t1 = n == 0
  si t1 ir B2 sino B3
B2:
  ret acc
B3:
  t2 = n - 1
  acc = acc + n
  n = t2
  ir B1
```

Reasignar los parámetros pide cuidado. La llamada `suma (n - 1) (acc + n)` calcula **dos** valores nuevos con los **dos** viejos. Si se escribiera `n = n - 1` primero, la suma `acc + n` usaría el `n` nuevo y daría un resultado distinto. Por eso el traductor guarda en un temporal (`t2`) el argumento que se pisaría antes de que lo use otro (la reasignación en paralelo de `mcd a b` → `mcd b (a % b)` genera `t2 = b; b = a % b; a = t2`). Cuando ningún argumento posterior usa un parámetro anterior, se asigna directo, como en `filter` (`xs = resto`; `p` no cambia y no se reasigna).

*Diagrama: **Dos bajadas: `match` y llamada de cola.** A la izquierda, un `match` sobre tres constructores se baja a un árbol de decisión (sección 6): se lee la etiqueta una vez y se bifurca. A la derecha, la llamada de cola de `filter` se vuelve `xs = resto; ir B1`, y `mcd` muestra el temporal que hace falta cuando un argumento usa un parámetro que se va a reasignar.* ([ver el diagrama](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-diagrama-5))

En `primos.ceiba` hay dos ciclos así: el de `filter`, con 20 vueltas, y el de `sin_divisor`, con 26. Por eso `filter` se llama 31 veces según el intérprete de árboles pero la RI tiene solo 11 entradas reales, y las 55 activaciones de `sin_divisor` son 29 entradas más 26 vueltas. Las vueltas no empujan marco: la recursión de cola no desborda la pila.

## Bajar las clausuras de Ceiba: conversión de clausuras y elevación de lambdas

Ceiba permite definir una función dentro de otra y devolverla. Para que esas funciones lleguen a una RI plana, donde cada función está al nivel del programa, hay que quitar el anidamiento. Una función interna puede mencionar variables del ámbito de afuera, sus **variables libres**: el compilador tiene que **llevarlas** de alguna manera. Hay dos técnicas, y se elige según la función **escape** (*escaping*: sale de donde nació porque se devuelve, se guarda o se pasa como argumento) o no.

**Elevación de lambdas** (*lambda lifting*). Si la función interna **no escapa** (solo se llama, y por su nombre), se **sube** al nivel del programa y sus variables libres pasan a ser **parámetros extra**, al principio. Cada llamada las pasa. No hay ningún objeto nuevo:

```
let f k = let paso v = v * k in let aplica2 w = paso (paso w) in aplica2 1

fun paso(k, v):         fun aplica2(k, w):
    t1 = v * k              t1 = llamar paso(k, w)
    ret t1                  t2 = llamar paso(k, t1)
                            ret t2
```

**Conversión de clausuras** (*closure conversion*). Si la función **escapa**, no se sabe en qué contexto se llamará, y las variables libres tienen que viajar con ella. Se arma una **clausura**: una celda en el montículo (*heap*, la memoria de lo que vive más que una llamada) con el código y los valores de las variables libres. La función recibe esa celda como primer parámetro, `clo`, y lee de ella sus libres (el ejemplo supone `map` ya definido):

```
let suma_k k xs = map (fun x -> x + k) xs

fun suma_k(k, xs):                  fun lambda1(clo, x):
    t1 = clausura lambda1, [k]          k = campo clo, 2
    t2 = llamar map(t1, xs)             t1 = x + k
    ret t2                              ret t1
```

La clausura es una celda cuyos campos 0 y 1 guardan el índice de la función y su **aridad** (*arity*, cuántos argumentos espera), y las variables libres empiezan en el campo 2 (`campo clo, 2`). Es el «objeto función» de [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html): ahí era una abstracción, aquí es una celda concreta.

*Diagrama: **Elevar o convertir.** Si la función no escapa, se eleva y las libres se pasan como parámetros; si escapa, se arma una clausura. A la derecha, qué instrucción de llamada se emite según se conozca la función y su aridad, y abajo, el ejemplo de `sumador`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#06-diagrama-6))

**Teorema 6.4** (las variables libres se calculan con un punto fijo). Sea un programa con funciones locales que se elevan. Las variables libres de cada una se obtienen como el menor conjunto que contiene las que ella menciona y las de **cada** función elevada a la que llama. El cálculo iterativo (repetir hasta que ningún conjunto cambie) termina y da ese conjunto.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html#c6-teo-libres).** Llámese $\ell_i$ al conjunto de libres de la función $i$ en la iteración actual. Parte de las variables que $i$ menciona y que no declara ella, y en cada vuelta se le agrega $\ell_g$ de cada función elevada $g$ que $i$ llama (menos lo que $i$ declara). Cada paso solo **agrega** elementos, nunca quita: la secuencia es creciente. Todos los conjuntos están contenidos en el conjunto finito de variables del programa. Una secuencia creciente y acotada en un conjunto finito se estabiliza en un número finito de pasos, y en el punto en que ninguna cambia, todas cumplen la ecuación. Es el menor conjunto que la cumple porque nunca se agregó nada que no fuera obligado. $\square$

∎

Por qué hace falta el punto fijo: en el ejemplo, `aplica2` no menciona `k`, pero llama a `paso`, que sí. Una pasada deja `paso = {k}` y `aplica2 = {}`; la segunda ve que `aplica2` llama a `paso` y agrega `k`; la tercera no cambia nada y termina. Por eso los dos reciben `k`.

**La aridad decide cómo se llama.** Una función de Ceiba como `sumador n = fun x -> x + n` tiene **aridad 2**: el compilador aplana `n` y `x` en una sola función `sumador(n, x)`. Si se la llama con dos argumentos, `sumador 3 4`, es una llamada directa, `llamar sumador(3, 4)`, sin clausura. Si se la llama con menos, es una **aplicación parcial** (*partial application*) y se emite `aplicar`: se arma una clausura que guarda los argumentos dados y espera los que faltan. Son tres instrucciones, como las de `caml_applyN` en OCaml:

- `llamar f(a, b)`: se conoce `f` y se dan al menos tantos argumentos como su aridad.
- `llamar_clo g(a)`: `g` es un valor desconocido en tiempo de compilación (por ejemplo, el `p` de `filter`). La instrucción compara la aridad de la clausura con los argumentos dados en tiempo de ejecución: con los justos, llama; con menos, construye una clausura parcial; con más, llama y aplica el resultado a los que sobran.
- `aplicar t(a)`: igual que la anterior, pero el compilador sabe de antemano que faltan argumentos.

```
let suma a b = a + b
let inc = suma 1
inc 5

t1 = clausura suma, []          // suma escapa: se usa como valor
inc = aplicar t1(1)             // faltan argumentos: clausura parcial
t2 = llamar_clo inc(5)          // inc es desconocido: se resuelve al ejecutar
```

En `primos.ceiba`, `es_primo` se pasa a `filter`, así que escapa y recibe el parámetro `clo` (`fun es_primo(clo, n)`), aunque no lo use. `sin_divisor`, que solo se llama por su nombre, se eleva y recibe a `n`: es `sin_divisor(n, d)`. Y `principal` arma la clausura: `t1 = clausura es_primo, []`, sin variables libres.

### Práctica (en la terminal): Una clausura de Python por dentro

Python implementa las clausuras con **celdas**: una variable capturada vive en una celda compartida entre la función que la declara y la interna. Vas a ver la celda y la instrucción que la lee. Necesitas Python 3.8 o más reciente.

```
# Windows (PowerShell)
mkdir compi
cd compi

# macOS y Linux
mkdir compi
cd compi
```

1. Guarda este programa como `cierre.py`:

```
import dis

def sumador(n):
    def suma(x):
        return x + n
    return suma

tres = sumador(3)
print("variables libres:", tres.__code__.co_freevars)
print("celda:", tres.__closure__[0].cell_contents)
print("sumador(3)(4) =", tres(4))
print()
dis.dis(sumador)
```

2. Corre `python cierre.py` (Windows) o `python3 cierre.py` (macOS y Linux).

**Qué observar:** `co_freevars` es `('n',)` y la celda guarda 3: `tres` lleva consigo su variable libre. En el desensamblado de `sumador` aparecen `LOAD_CLOSURE` (cargar la celda de `n`), `BUILD_TUPLE` (juntar las celdas) y `MAKE_FUNCTION` con la marca `closure`: el equivalente de `t1 = clausura lambda1, [k]`. Desde Python 3.11 se ve además `MAKE_CELL`, que mete el parámetro `n` en una celda. En la función interna, `n` se lee con `LOAD_DEREF`: es el `campo clo, 2`.

## Bajar la coincidencia de patrones a árboles de decisión

Un `match` se escribe como una lista de casos, pero ejecutarlo caso por caso repite pruebas: con tres formas posibles, probar la etiqueta contra el primer patrón, luego contra el segundo y luego contra el tercero mira tres veces el mismo dato. La alternativa es compilar los patrones a un **árbol de decisión** (*decision tree*), donde cada nodo examina una parte del valor **una sola vez** y bifurca. Es la técnica de Maranget (2008); el mismo algoritmo de matrices de patrones de la sección de exhaustividad del [capítulo anterior](https://aaramirez.github.io/compiladores/05-analisis-semantico.html) se usa aquí para decidir qué parte mirar primero.

Con `type forma = Punto | Circulo of int | Rect of int * int` y `area f = match f with Punto -> 0 | Circulo r -> r * r * 3 | Rect (a, b) -> a * b`, ceibac emite:

```
fun area(f):
  B0:
    t1 = etiqueta f
    t2 = t1 == 0
    si t2 ir B1 sino B2
  B1:
    ret 0
  B2:
    t3 = t1 == 1
    si t3 ir B3 sino B4
  B3:
    r = campo f, 0
    t4 = r * r
    t5 = t4 * 3
    ret t5
  B4:
    t6 = campo f, 0
    a = campo t6, 0
    b = campo t6, 1
    t7 = a * b
    ret t7
```

La etiqueta del constructor se lee **una vez** (`etiqueta f`) y se compara con 0 y con 1; el último caso no necesita comparación, porque es el único que queda. Las variables del patrón (`r`, `a`, `b`) se ligan leyendo los **campos** del valor: `Circulo r` lee su campo 0, y `Rect (a, b)` guarda su argumento, una tupla, en el campo 0, y de la tupla se leen los campos 0 y 1. Para las listas, el patrón `[]` se prueba con `es_vacia` y `x :: resto` lee `campo xs, 0` y `campo xs, 1`, como se ve en `filter`.

Esto tiene dos consecuencias medibles. La primera: el `match` de `filter` ahorra instrucciones, 13 contra las 26 de la versión sin `match`, porque no repite la prueba `es_vacia` ni la lectura de la cabeza y la cola. La segunda: si el compilador ya probó que el `match` es exhaustivo, no hace falta rama de falla; si no, la última rama termina en un `error`.

## Registros de activación y la convención de llamada

La RI dice `llamar sin_divisor(n, 2)` sin explicar dónde viven `n` y `d` mientras la función corre. Eso lo decide el fondo del compilador, pero la RI tiene que dejar las cosas preparadas. Cada llamada a una función crea un **registro de activación** (*activation record*, o marco de pila, *stack frame*): el espacio donde viven sus parámetros, sus variables locales y sus temporales mientras está activa, y que desaparece al volver. Si el tema de la pila y de cómo se organiza la memoria de un programa es nuevo, [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html) lo explica con más detalle.

| Contenido del marco | Para qué sirve |
|---|---|
| Dirección de retorno | A dónde volver cuando la función termina |
| Enlace al marco del llamador | Para restaurar el marco anterior (`fp` guardado) |
| Parámetros | Los valores que recibió; si caben, van en registros |
| Variables locales y temporales | Lo que no cabe en registros (se «derrama», *spill*) |
| Registros guardados | Los que la función promete devolver intactos |

Los marcos se apilan: una llamada empuja uno, el retorno lo saca. Como cada función puede llamarse a sí misma, o a otra que la llame, hace falta un marco por **activación** y no por función. En `primos.ceiba`, las 55 activaciones de `sin_divisor` se reparten así: 29 llamadas reales a la función y 26 vueltas de ciclo, que no empujan marco alguno. Por eso la recursión de cola es barata: la RI la convirtió en una arista del grafo.

La **convención de llamada** (*calling convention*) es el contrato entre quien llama y quien es llamado: dónde van los argumentos (en RISC-V (*reduced instruction set computer*, versión 5, un conjunto de instrucciones abierto), los primeros ocho en los registros `a0` a `a7` y el resto en la pila), dónde se devuelve el resultado (`a0`) y quién guarda qué. Los registros **guardados por el llamado** (*callee-saved*) los conserva la función que corre; los **guardados por el llamador** (*caller-saved*) puede romperlos cualquier función, y si quien llama los necesita, él los guarda. Cada plataforma tiene la suya, y dos funciones compiladas por separado solo se pueden llamar si respetan la misma.

La RI no conoce esos detalles: mantiene las llamadas como una sola instrucción y deja los registros y las posiciones de pila al fondo (capítulos 10 y 12), pero marca lo que este necesita saber: qué llamadas son de cola (ya son saltos), cuáles son por clausura (llamada indirecta) y qué funciones reciben `clo`.

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región tenía un compilador pequeño para su lenguaje de reglas, con tres destinos: un intérprete, un generador de código para un procesador embebido y una versión para el navegador. Cada destino nuevo obligaba a reescribir las optimizaciones. Con una representación intermedia de tres direcciones, las optimizaciones se escribieron una vez y cada fondo quedó en un traductor de instrucciones simples.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Encuentra los líderes y los bloques de esta lista, y dibuja el grafo:

```
1  i = 0
2  t1 = i < 10
3  si t1 ir 4 sino 6
4  i = i + 1
5  ir 2
6  ret i
```

**Pista.** Aplica las tres reglas: la primera instrucción, los destinos de salto y las que siguen a un salto.

**Solución.** Líderes: 1 (la primera); 2, 4 y 6 (destinos de salto, de las líneas 5 y 3); y 4 y 6 de nuevo por seguir a un salto (las líneas 3 y 5). Hay cuatro bloques: B0 = {1}, B1 = {2, 3}, B2 = {4, 5} y B3 = {6}. Aristas: B0 → B1, B1 → B2, B1 → B3 y B2 → B1. La arista B2 → B1 es la de retorno: B1 es la cabecera del ciclo.

**Ejercicio 6.2** ★★☆. Decide si cada función local se eleva o se convierte en clausura, y escribe su cabecera en la RI: (a) `let f k = let g x = x + k in g 1`; (b) `let f k = fun x -> x + k`.

**Pista.** Una función escapa si se devuelve, se guarda o se pasa como argumento. Si solo se llama por su nombre, no escapa. Recuerda que `let f k = fun x -> ...` se aplana.

**Solución.** (a) `g` solo se llama, no escapa: se eleva, y `k` pasa a ser parámetro delantero: `fun g(k, x)`, y `f` hace `llamar g(k, 1)`. (b) `f` tiene aridad 2: el compilador aplana `k` y `x`, y la cabecera es `fun f(k, x)`. No hay clausura, y `f 1 2` es `llamar f(1, 2)`. Solo `f 1`, una aplicación parcial, arma una clausura (con `aplicar`). Una conversión de clausuras sí aparece si la lambda escapa por otro lado, como en `map (fun x -> x + k) xs` de la sección 5.

**Ejercicio 6.3** ★★☆. Con `let suma a b c = a + b + c`, ¿qué instrucción emite el compilador para `suma 1 2 3` y cuál para `suma 1 2`? ¿Y para aplicar el resultado de `suma 1 2` al `3`?

**Pista.** Compara la cantidad de argumentos con la aridad de `suma`.

**Solución**

`suma 1 2 3` da tantos argumentos como la aridad (3): `llamar suma(1, 2, 3)`. `suma 1 2` da menos: es una aplicación parcial y se emite `aplicar` sobre la clausura de `suma` con los dos argumentos, que arma una clausura parcial que espera uno más. Aplicar ese resultado al `3` es una `llamar_clo` sobre un valor que el compilador no conoce: en tiempo de ejecución se ve que la aridad se completa y se llama a `suma` con los tres argumentos.

**Ejercicio 6.4** ★★☆. En `suma n acc` de la sección 4, ¿qué saldría mal si la RI escribiera `n = n - 1; acc = acc + n; ir B1`, sin el temporal? Calcula el valor de `suma 3 0` en los dos casos.

**Pista.** La suma `acc + n` se calcula después de que `n` ya cambió. Simula tres vueltas.

**Solución.** Con el temporal correcto, `acc` acumula 3 + 2 + 1 y `suma 3 0` vale 6. Sin él, `acc + n` usa el `n` ya decrementado: la primera vuelta suma 2 en lugar de 3, la siguiente 1 y luego 0, y `suma 3 0` vale 3. El error no se vería en el tipo ni en la sintaxis: es una reasignación en paralelo escrita como una secuencia, y el traductor debe detectar cuándo un argumento usa un parámetro que se va a pisar y guardarlo antes.

**Ejercicio 6.5** ★★★. Diseña el árbol de decisión de `match xs with | [] -> 0 | [x] -> 1 | x :: y :: _ -> 2` con `es_vacia` y `campo`. ¿Cuántas veces se mira cada parte de la lista?

**Pista.** Después de saber que `xs` no es vacía, la pregunta siguiente es sobre su cola. ¿Qué rama sobra?

**Solución**

`t1 = es_vacia xs`; si es verdad, `ret 0`. Si no, `t2 = campo xs, 1` (la cola) y `t3 = es_vacia t2`; si es verdad, `ret 1` (con `x = campo xs, 0` si se usa). Si no, `ret 2` (con `x` e `y` ligados si se usan). Son dos niveles de decisión, y cada parte de la lista se mira una sola vez: `xs` una vez y su cola una vez. Probar los casos en orden habría mirado `xs` tres veces. Además, el árbol es exhaustivo: no hace falta rama de error.

**Ejercicio 6.6** ★★★. Con `f k = let paso v = v * k in let aplica2 w = paso (paso w) in aplica2 1`, calcula las variables libres de `paso` y `aplica2` en cada iteración del punto fijo. ¿Por qué se detiene?

**Pista**

`aplica2` no menciona `k`, pero llama a una función que sí.

**Solución.** Iteración 1: `paso = {k}` (la menciona), `aplica2 = {}` (solo menciona `w` y llama a `paso`). Iteración 2: `aplica2` llama a `paso`, y agrega las libres de `paso`: `aplica2 = {k}`. Iteración 3: nada cambia, y se detiene. Se detiene porque los conjuntos solo crecen y están dentro del conjunto finito de variables del programa. Resultado: `paso(k, v)` y `aplica2(k, w)`.

## La idea clave

Una buena representación intermedia es lo bastante simple para analizarla y lo bastante rica para no perder información. La RI de Ceiba son instrucciones de tres direcciones, con temporales y un orden de evaluación explícito, agrupadas en bloques básicos que forman un grafo de flujo de control. Se llega a ella desde el árbol con una recursión que devuelve el operando de cada expresión; los condicionales abren bloques y los ciclos nacen de las llamadas de cola a sí mismas. Las funciones internas se aplanan: se elevan si no escapan, y si escapan se convierten en clausuras con su entorno, y la aridad decide qué instrucción de llamada se emite. La coincidencia de patrones se compila a un árbol de decisión que mira cada dato una vez. Con esto, el capítulo siguiente puede analizar el programa sin conocer ni el lenguaje fuente ni la máquina.

## Pruébate

### Pruébate

- **¿Qué problema resuelve una representación intermedia entre el frente y el fondo?**
  Respuesta: Que $m$ lenguajes y $n$ máquinas necesiten $m + n$ traductores y no $m \times n$, y que las optimizaciones se escriban una sola vez.
- **¿Qué aristas tiene el grafo de `sin_divisor`?**
  Respuesta: B0→B1, B1→B2, B1→B3, B3→B4, B3→B5 y B5→B1; la última es la de retorno, y B1 es la cabecera del ciclo.
- **¿En qué se diferencian la elevación de lambdas y la conversión de clausuras?**
  Respuesta: Si la función no escapa, se eleva y sus variables libres pasan como parámetros; si escapa, se arma una clausura (una celda con el código y las libres) que la función recibe como `clo`.
- **¿Cómo se baja una llamada de cola a sí misma?**
  Respuesta: A un salto al principio de la función, reasignando los parámetros (con un temporal si un argumento usa un parámetro que se va a pisar): el ciclo es una arista de retorno y no crece la pila.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo es LLVM IR por dentro y en qué se parece y se diferencia de la RI de este capítulo?
   Pista: busca «LLVM IR language reference basic blocks phi».
2. ¿Qué es la conversión A-normal (ANF, *A-normal form*) y qué ventajas tiene frente al código de tres direcciones?
   Pista: busca «A-normal form Flanagan».
3. ¿Qué lenguajes garantizan las llamadas de cola y qué hace `return_call` en WebAssembly?
   Pista: busca «proper tail calls Scheme R7RS WebAssembly tail call».

## Para saber más

### Para saber más

- [Compiler Explorer](https://godbolt.org/) · compila un programa en C, Rust o Go y muestra su RI de LLVM o su ensamblador, línea por línea, en inglés
- [LLVM Language Reference](https://llvm.org/docs/LangRef.html) · la referencia de LLVM IR, con sus bloques básicos y sus funciones, en inglés
- [Compiling Pattern Matching to Good Decision Trees](http://moscova.inria.fr/~maranget/papers/ml05e-maranget.pdf) · el artículo de Luc Maranget sobre la bajada del match, en inglés
- [El módulo dis de Python](https://docs.python.org/3/library/dis.html) · el desensamblador de bytecode de CPython, en inglés
- [Funciones y clausuras](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html) · la teoría de las clausuras, del curso Lenguajes de programación
