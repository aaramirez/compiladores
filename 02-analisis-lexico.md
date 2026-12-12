---
titulo: "Análisis léxico: de expresiones regulares a autómatas"
curso: "Compiladores"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/compiladores/02-analisis-lexico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Análisis léxico: de expresiones regulares a autómatas

*Antes de buscar estructura hay que cortar el texto en palabras. Este capítulo convierte las expresiones regulares de los tokens de Ceiba en un autómata finito determinista que las reconoce todas a la vez: la construcción de Thompson, la de subconjuntos y la minimización de Hopcroft, cada una con su demostración, y la regla del lexema más largo que decide cuando dos patrones compiten. Termina con lo que hacen lex, flex y re2c, y con el mensaje de error que señala la columna exacta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/02-analisis-lexico.html.

El material de Computación está en proceso de curado: puede tener errores.

## Tokens, lexemas y patrones

> **Imagínalo así.** Al leer una frase no ves letras sueltas: ves palabras. Tu ojo corta el texto en pedazos y a cada pedazo le pone una etiqueta, «verbo», «número», «puntuación», sin pensar en lo que la frase significa. Los espacios y las tildes de la sangría no cuentan: son el aire entre palabras. El **análisis léxico** (*lexical analysis*, o *scanning*) hace exactamente eso con el programa: lo corta en **tokens** y descarta lo que no importa.

Tres palabras, tres cosas distintas. Un **lexema** (*lexeme*) es el pedazo de texto concreto: `sin_divisor`, `42`, `->`. Un **token** (o ficha, *token*) es el lexema ya clasificado, con su clase, su texto y su posición. Un **patrón** (*pattern*) es la regla que describe todos los lexemas de una clase. Ceiba, el lenguaje de [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html), tiene siete clases de ficha: `ENTERO`, `NOMBRE`, `CONSTRUCTOR`, `RESERVADA`, `SIMBOLO`, `SEP` y `FIN`. Los comentarios y los espacios se reconocen y se tiran.

*Diagrama: **De texto a fichas.** La línea `let rec sin_divisor d =` de `primos.ceiba` produce cinco tokens, cada uno con su clase y su posición. Abajo, la tabla de patrones: una fila por clase. Las palabras reservadas no tienen patrón propio: se leen como `NOMBRE` y se buscan en una tabla de 25 palabras. El comentario y los espacios se reconocen y se descartan.* ([ver el diagrama](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-diagrama-1))

Dos razones explican por qué esta fase existe aparte. La primera es de ingeniería: separar «qué es una palabra» de «cómo se combinan» hace que el analizador sintáctico del [capítulo siguiente](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html) trabaje con 103 tokens y no con 409 caracteres. En `primos.ceiba` hay 103 tokens visibles (24 reservadas, 40 nombres, 32 símbolos y 7 enteros) más 3 separadores `SEP` y el `FIN`: 107. La segunda es de teoría: lo que se escribe con letras sueltas es un lenguaje **regular** (*regular language*), y los lenguajes regulares se reconocen con una máquina sin memoria, rápida y generable. Que ese reparto sea posible es el hilo de todo el capítulo.

## Las expresiones regulares y los autómatas están en Teoría de la computación; aquí se implementan

Este capítulo no repite la teoría. La equivalencia entre expresiones regulares y autómatas, y por qué los AFN y los AFD reconocen los mismos lenguajes, está en [no determinismo](https://aaramirez.github.io/teoria-de-la-computacion/03-no-determinismo.html) y en [expresiones regulares](https://aaramirez.github.io/teoria-de-la-computacion/04-expresiones-regulares.html). Aquí se supone que ya sabes qué es un **autómata finito no determinista** (**AFN**, *nondeterministic finite automaton*) con transiciones $\varepsilon$ y un **autómata finito determinista** (**AFD**, *deterministic finite automaton*, `DFA` en la biblioteca de la práctica), y se hace lo que la teoría no hace: construirlos con un programa, medirlos y usarlos.

La notación de los patrones es la de las herramientas: `a | b` (unión), `a b` (concatenación), `a*` (cero o más), `a+` (una o más), `a?` (opcional), `[a-z]` (un carácter de un rango), `[^x]` (cualquiera menos $x$) y `"->"` (texto literal). Los de Ceiba, en orden de prioridad:

```
ESPACIO     = [ \t\r\n]+
COMENTARIO  = "--" [^\n]*
ENTERO      = [0-9]+
NOMBRE      = [a-z_] [A-Za-z0-9_']*
CONSTRUCTOR = [A-Z] [A-Za-z0-9_']*
VARTIPO     = "'" [A-Za-z] [A-Za-z0-9_]*
CADENA      = "\"" ( [^"\\] | "\\" . )* "\""
SIMBOLO     = "->" | "::" | ":=" | "==" | "!=" | "<=" | ">=" | "&&" | "||" | [+\-*/%<>^!;,.()\[\]{}=|:]
```

(Las clases reales aceptan también letras con tilde; aquí se omiten para que quepan.) Son ocho patrones y no siete clases: `ESPACIO` y `COMENTARIO` se descartan, `RESERVADA` sale de una tabla, `SEP` y `FIN` las agrega el escáner, y `CADENA` y `VARTIPO` se reconocen solo para rechazarlas o para las anotaciones de tipo. Las preguntas son: ¿cómo se convierten en una sola máquina?, ¿qué tamaño tiene? y ¿cómo decide cuando dos aceptan el mismo texto? Con los números que salen de construir la máquina de verdad: el AFN tiene 73 estados, el AFD de subconjuntos 35 y el AFD mínimo 17, sobre 41 clases de caracteres. La tabla del AFD mínimo es de $17 \times 41 = 697$ celdas, de las cuales 195 tienen una transición. Eso es todo el analizador léxico de Ceiba: una tabla de 17 filas.

## La construcción de Thompson: de expresión regular a AFN

> **Imagínalo así.** Una expresión regular es una instrucción de armado hecha de piezas de lego. Un carácter es una pieza con una entrada y una salida; unir dos piezas en fila es la concatenación; ponerlas en paralelo con un desvío al principio y otro al final es la unión; y un lazo que vuelve atrás es la estrella. La construcción de **Thompson** (*Thompson's construction*, 1968) es el manual que dice cómo armar cada operador a partir de las piezas de sus operandos, sin mirar adentro de ellas.

*Diagrama: **Las seis piezas.** Cada operador arma el autómata de la expresión a partir del autómata de sus partes, que se dibujan como cajas $N(s)$ con un solo estado de entrada $i$ y uno de salida $f$. Las flechas punteadas son transiciones $\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-diagrama-2))

La construcción pide poco, y por eso funciona.

**Definición 2.1** (construcción de Thompson). Para cada expresión regular $r$ se construye un AFN $N(r)$ con un estado inicial $i$ sin transiciones entrantes y un estado final $f$ sin transiciones salientes. **Un carácter** $a$ da dos estados y una transición $i \xrightarrow{a} f$. **Concatenación** $st$: se identifica $f_s$ con $i_t$. **Unión** $s \mid t$: estado nuevo $i$ con $\varepsilon$ hacia $i_s$ e $i_t$, estado nuevo $f$ con $\varepsilon$ desde $f_s$ y $f_t$. **Estrella** $s^*$: $i$ nuevo con $\varepsilon$ hacia $i_s$ y hacia $f$ nuevo, y $\varepsilon$ de $f_s$ hacia $i_s$ y hacia $f$. **Más** $s^+$ es $s^*$ sin el salto $i \to f$, y **opcional** $s?$ es $s^*$ sin el lazo de regreso.

**Teorema 2.2** (tamaño y forma del AFN de Thompson). Sea $r$ una expresión con $m$ apariciones de caracteres y operadores `|`, `*`, `+`, `?` (la concatenación no cuenta). Entonces $N(r)$ reconoce $L(r)$, tiene a lo más $2m$ estados y cada estado tiene o una sola transición con un carácter y ninguna $\varepsilon$, o a lo más dos transiciones $\varepsilon$ y ningún carácter.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#c2-teo-thompson).** Por inducción sobre la estructura de $r$. **Caso base**: un carácter tiene $m = 1$ y 2 estados, $i$ con una transición de carácter y $f$ sin salidas. **Concatenación**: $|N(st)| = |N(s)| + |N(t)| - 1 \le 2m_s + 2m_t - 1 \le 2(m_s + m_t)$. Los estados son los de $N(s)$ y $N(t)$, y el que se identifica, $f_s = i_t$, tenía en $N(s)$ cero salidas y en $N(t)$ las de $i_t$, así que conserva la forma. **Unión**: $|N(s \mid t)| = |N(s)| + |N(t)| + 2 \le 2(m_s + m_t + 1)$; los dos estados nuevos tienen exactamente dos $\varepsilon$ el primero y ninguna el último. **Estrella**: $|N(s^*)| = |N(s)| + 2 \le 2(m_s + 1)$, con $i$ y $f_s$ con dos $\varepsilon$. En los tres casos $i$ no recibe flechas y $f$ no emite. **Corrección**: un camino de $i$ a $f$ en $N(s \mid t)$ pasa por exactamente una de las dos ramas, y su etiqueta está en $L(s) \cup L(t)$; en $N(s^*)$ pasa $k \ge 0$ veces por $N(s)$ y su etiqueta está en $L(s)^k$; y la concatenación pega un camino de $N(s)$ con uno de $N(t)$. Los lenguajes coinciden con las definiciones de $\cup$, $\cdot$ y $^*$. $\blacksquare$

∎

Los ocho patrones de Ceiba se unen con un estado inicial global y una transición $\varepsilon$ hacia el inicial de cada uno, y cada estado final recuerda de qué patrón vino. Por patrón, el AFN tiene 4 estados (`ESPACIO`), 6 (`COMENTARIO`), 4 (`ENTERO`), 5 (`NOMBRE`), 5 (`CONSTRUCTOR`), 6 (`VARTIPO`), 11 (`CADENA`) y 31 (`SIMBOLO`, con sus 9 símbolos dobles y una clase para los de un carácter): 72 más el inicial global, 73. El tamaño es lineal en la expresión, y eso es lo único que se pide a un AFN: que sea barato de construir. Ejecutarlo es otra historia, porque en cada carácter habría que seguir varios caminos a la vez.

## La construcción de subconjuntos: de AFN a AFD

> **Imagínalo así.** Persigues a un sospechoso en una ciudad donde, en cada esquina, puede haber tomado cualquiera de varias calles. No sabes por cuál fue, así que no sigues un camino: llevas la lista de todas las esquinas donde podría estar ahora. Con cada nueva pista (un carácter), tachas las que no encajan y agregas las que siguen. Esa lista **es** el estado. Si las listas posibles son pocas, puedes numerarlas y tienes un autómata determinista: la **construcción de subconjuntos** (*subset construction*, *powerset construction*).

El algoritmo es corto. Dado un conjunto de estados del AFN $D$ y un carácter $c$, **mover** (*move*) $(D, c)$ es el conjunto de estados a los que se llega con $c$ desde algún estado de $D$, y la **cerradura** $\varepsilon$ (*$\varepsilon$-closure*) de un conjunto es todo lo que se alcanza solo con $\varepsilon$. El estado inicial es la cerradura de $\{q_0\}$, y de cada conjunto nuevo $D$ y cada carácter $c$ sale el conjunto cerradura$(\text{mover}(D, c))$. Se numera cada conjunto distinto y se repite hasta que no aparezcan nuevos.

*Diagrama: **De AFN a AFD.** El AFN de Thompson de tres patrones (`RESTA = "-"`, `FLECHA = "->"` y `ENTERO = [0-9]+`, 10 estados), la tabla de subconjuntos y el AFD de 4 estados que resulta. $D_0 = \{q_0, q_1, q_3, q_6, q_7\}$; con `-` se llega a $D_1$, que acepta `RESTA` porque contiene $q_2$; con `>` desde $D_1$, a $D_3 = \{q_5\}$, que acepta `FLECHA`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-diagrama-3))

Dos detalles de implementación importan más de lo que parece. El primero es que los caracteres no se tratan uno por uno: se agrupan en **clases de caracteres** (*character classes*) que se comportan igual en todos los patrones. En el léxico de Ceiba los 128 caracteres ASCII (*American Standard Code for Information Interchange*), más las letras con tilde, caen en 41 clases (los dígitos juntos, las letras minúsculas juntas, cada símbolo con significado propio…), y la tabla tiene 41 columnas, no cientos. El segundo es la **prioridad**: cuando un conjunto contiene estados finales de más de un patrón, el estado del AFD acepta el patrón **que aparece primero en la lista**. Esa es la regla que decide que `if` sea una palabra reservada y no un nombre cuando ambos patrones lo aceptan.

**Teorema 2.3** (corrección de la construcción de subconjuntos con prioridad). Sea $A$ el AFN de $p$ patrones $P_1, \dots, P_p$ unidos por un inicial global y sea $B$ el AFD que construye el algoritmo, con prioridad al patrón de menor índice. Para toda cadena $w$: $B$ llega, leyendo $w$, a un estado que acepta el patrón $k$ si y solo si $w \in L(P_k)$ y $w \notin L(P_j)$ para todo $j < k$.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#c2-teo-subconjuntos).** **Afirmación**: tras leer $w$ desde el inicial, el estado de $B$ es el conjunto $S(w)$ de **todos** los estados de $A$ que se alcanzan desde $q_0$ con la etiqueta $w$ (mezclando $\varepsilon$). Por inducción sobre $|w|$. Para $w = \varepsilon$, $S(\varepsilon)$ es la cerradura $\varepsilon$ de $\{q_0\}$, el inicial de $B$. Si es cierto para $w$, un estado de $A$ se alcanza con $wc$ si y solo si es alcanzable por $\varepsilon$ desde un estado $q$ con una transición $c$ desde otro $q' \in S(w)$, que es la cerradura de $\text{mover}(S(w), c)$, la definición del paso. Con la afirmación, $w \in L(P_k)$ si y solo si $S(w)$ contiene el estado final de $P_k$, y el AFD acepta con el índice mínimo de los finales contenidos, que es el pedido. $\blacksquare$

∎

El precio de esta construcción es el único peligro del capítulo: un AFN de $n$ estados puede dar un AFD de hasta $2^n$. No es un detalle teórico. La expresión «el $n$-ésimo carácter desde el final es `a`», `(a|b)* a (a|b)^{n-1}`, tiene un AFN de $5n + 5$ estados y el AFD mínimo de $2^n$: para $n = 2, 3, 4, 5$ salen 4, 8, 16 y 32 estados. Los léxicos de los lenguajes reales no tienen esa forma, y el de Ceiba pasa de 73 a 35 estados, no a miles; pero es una buena razón para que los generadores midan.

## Minimización de Hopcroft y la tabla de transiciones

El AFD de subconjuntos suele tener estados repetidos. En el ejemplo del diagrama anterior no hay ninguno, pero en `SIMBOLO = "<" | "<=" | ">" | ">="` sí: los estados que aceptan después de un carácter, y los que aceptan después de dos, se comportan igual entre sí. Dos estados **equivalentes** (*equivalent states*) son los que, desde ellos, el autómata acepta exactamente las mismas cadenas. Fundirlos no cambia el lenguaje y deja el AFD más pequeño; el algoritmo de **Hopcroft** (1971) lo hace sin mirar pares de estados uno por uno.

*Diagrama: **Hopcroft en acción.** A la izquierda el AFD de las cuatro comparaciones, bajo el mismo nombre `SIMBOLO`: 5 estados. A la derecha el mínimo, de 3. Abajo, la partición que va quedando: primero se separa lo que acepta de lo que no; luego `<` separa el inicio del estado muerto $\varnothing$; luego `=` separa los estados que aceptan después de un carácter de los que aceptan después de dos.* ([ver el diagrama](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-diagrama-4))

El algoritmo mantiene una **partición** (*partition*) de los estados en bloques y una lista de trabajo $W$. Empieza con los estados que aceptan (separados por token) y los que no. Toma un bloque $A$ de $W$ y un carácter $c$, y para cada bloque $Y$ de la partición separa los estados de $Y$ cuya transición con $c$ cae en $A$ de los que no. Si $Y$ se divide en $Y_1$ y $Y_2$ y $Y$ estaba en $W$, se reemplaza por los dos; si no, se agrega el **más pequeño**. Termina cuando $W$ está vacío, y cada bloque es un estado del mínimo. Para que las transiciones estén completas se agrega un **estado muerto** $\varnothing$ (*sink state*) al que van las que faltan.

**Teorema 2.4** (corrección y costo de Hopcroft). El algoritmo termina con la partición de los estados en clases de equivalencia, y para un AFD de $n$ estados sobre $k$ clases de caracteres cuesta $O(k\,n \log n)$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#c2-teo-hopcroft).** **Invariante 1: dos estados equivalentes nunca se separan.** Inicialmente solo se separan estados que aceptan distinto token o que no aceptan, que no son equivalentes. Una división por $(A, c)$ separa $p$ de $q$ solo si uno va a $A$ con $c$ y el otro no; por inducción $A$ es unión de clases de equivalencia, luego $\delta(p, c)$ y $\delta(q, c)$ no son equivalentes, y $p$ y $q$ tampoco. **Invariante 2: lo que se omite de $W$ no se pierde.** Si $Y$ no está en $W$, es porque ya está estable respecto de $Y$: para todo $c$ y todo bloque $Z$, los estados de $Z$ van todos a $Y$ o ninguno. Al dividir $Y$ en $Y_1 \cup Y_2$ basta procesar $Y_1$, el más pequeño: si un bloque $Z$ es estable respecto de $Y$ y de $Y_1$, también lo es respecto de $Y_2 = Y \setminus Y_1$, porque ir a $Y_2$ es ir a $Y$ y no ir a $Y_1$. **Terminación y resultado.** Cada paso con división aumenta el número de bloques, acotado por $n + 1$. Al terminar todos los bloques son estables respecto de todos los bloques y caracteres: dos estados del mismo bloque aceptan el mismo token y van, con cada carácter, a un mismo bloque. Entonces «ser del mismo bloque» es una relación que respeta la aceptación y las transiciones, y por inducción sobre la longitud de la cadena, los dos estados aceptan lo mismo. Con el invariante 1, los bloques son exactamente las clases. **Costo.** Un estado $q$ entra a $W$ con un bloque a lo más una vez por cada vez que el bloque que lo contiene se reduce a la mitad o menos (solo se agrega el más pequeño), es decir, $O(\log n)$ veces, y cada entrada cuesta lo que tarda recorrer las transiciones que llegan a él, una por clase de carácter. En total $O(k\,n \log n)$. $\blacksquare$

∎

Para el léxico completo de Ceiba, de los 35 estados quedan 17, y la tabla $17 \times 41$ es el código: una matriz de enteros y un bucle de cuatro líneas. El AFD sin minimizar, de 35 filas, reconoce el mismo lenguaje con el doble de memoria.

> **Laboratorio interactivo: Escribe los patrones de los tokens de Ceiba y mira el AFN, el AFD y el AFD mínimo que resultan**
>
> Elige un ejemplo del menú (la mini Ceiba, las cuatro comparaciones, `(a|b)*abb`, `IF` frente a `NOMBRE` o los ocho patrones completos de ceibac) o escribe los tuyos, una línea por patrón. Cambia entre las cuatro vistas: el AFN de Thompson, el AFD de subconjuntos, el mínimo y la tabla de transiciones; los contadores dicen cuántos estados tiene cada uno. Escribe una cadena de prueba y mira qué token acepta. En el ejemplo de `IF`, sube la línea `NOMBRE` por encima de `IF` y mira qué token acepta `if`.
>
> Sintaxis: `ab` concatena, `a|b` elige, `a*` `a+` `a?` repiten, `( )` agrupa, `[a-z_]` y `[^\n]` son clases, `"->"` es texto literal, `\d` es un dígito y `\n` un salto de línea. Los espacios entre piezas se ignoran. Prueba «un solo SIMBOLO» frente a «mini Ceiba»: con un nombre por símbolo el AFD mínimo no puede fundir los estados que aceptan fichas distintas; con un solo nombre sí, y la diferencia es el trabajo de Hopcroft. En «if frente a NOMBRE» sube la línea `NOMBRE` por encima de `IF` y prueba `if`.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-lab-1

### Práctica (en la terminal): Construye un AFN, un AFD y un mínimo con una biblioteca de Python

Vas a pasarle a `automata-lib` la expresión `(a|b)*abb` y a contar los estados de cada autómata. Necesitas Python 3.8 o más reciente; el entorno virtual aísla la instalación. En Debian y Ubuntu, si `venv` falla, instala antes `python3-venv` (`sudo apt install python3-venv`).

```
# Windows (PowerShell)
mkdir lexico
cd lexico
python -m venv entorno
entorno\Scripts\python -m pip install automata-lib==9.2.0

# macOS y Linux
mkdir lexico
cd lexico
python3 -m venv entorno
entorno/bin/python -m pip install automata-lib==9.2.0
```

1. Guarda este programa como `afd.py`:

```
from automata.fa.nfa import NFA
from automata.fa.dfa import DFA

regex = "(a|b)*abb"
afn = NFA.from_regex(regex)
afd = DFA.from_nfa(afn, minify=False)
minimo = afd.minify()
print("expresion:", regex)
print("AFN:", len(afn.states), "estados")
print("AFD:", len(afd.states), "estados")
print("AFD minimo:", len(minimo.states), "estados")
for cadena in ["abb", "aabb", "abab", "babb", "ab"]:
    print(cadena, minimo.accepts_input(cadena))
```

2. Corre el programa.

```
# Windows (PowerShell)
entorno\Scripts\python afd.py

# macOS y Linux
entorno/bin/python afd.py
```

**Qué observar:** con la versión 9.2.0 salen 12 estados en el AFN, 5 en el AFD de subconjuntos y 4 en el mínimo: son los mismos números que da el laboratorio con ese patrón. Las cadenas `abb`, `aabb` y `babb` se aceptan y `abab` y `ab` no. El AFN respeta la cota del teorema de Thompson (la expresión tiene $m = 7$ apariciones y $N(r)$ tiene 11 estados, menos que $2m = 14$; el estado 12 es el inicial global que la biblioteca y el laboratorio suman), y el paso de 5 a 4 es Hopcroft fundiendo los dos estados que, con `a`, van al mismo lugar y, con `b`, a un estado equivalente al otro.

## La regla del lexema más largo, las palabras reservadas y la prioridad entre patrones

El AFD sabe aceptar una cadena entera, pero un programa no es una cadena: es una cola de lexemas pegados sin separador. En `a<=b`, ¿el texto es `a`, `<` y `=b`? ¿O `a`, `<=` y `b`? La **regla del lexema más largo** (*longest match*, o *maximal munch*) dice que se toma el prefijo más largo del texto restante que acepte algún patrón. Si hay empate de largo, gana el patrón escrito primero.

El **escáner** (*scanner*) la implementa con una marca. Parte del estado inicial; en cada carácter avanza, y cada vez que llega a un estado de aceptación anota la posición y el token. Cuando no hay transición para el carácter siguiente, emite lo último que anotó y **retrocede** hasta esa posición, pues los caracteres que leyó de más pertenecen al token siguiente. Si no anotó nada, es un error léxico.

*Diagrama: **El lexema más largo.** El escáner lee `12.x` con cuatro patrones (`ENTERO`, `REAL`, `PUNTO` y `NOMBRE`): lee `12` y anota `ENTERO`, lee el punto, que puede ser el comienzo de un `REAL`, y al llegar a `x` no hay transición. Emite `ENTERO` `12`, retrocede un carácter y sigue con el punto. Abajo, la prioridad: si `IF` está antes que `NOMBRE`, `if` es `IF` e `iff` es `NOMBRE`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-diagrama-5))

**Teorema 2.5** (el escáner devuelve el lexema más largo). Sea $B$ el AFD mínimo con estado muerto implícito. El escáner que lee mientras haya transición y recuerda el último estado de aceptación emite, desde la posición $i$, el prefijo $w$ más largo de $t[i:]$ que acepta algún patrón, con el token de menor índice entre los que lo aceptan; y si no hay ninguno, informa un error.

**Demostración · [Teorema 2.5](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#c2-teo-largo).** El escáner recorre $t[i:]$ por el único camino que fija el AFD y se detiene en el primer carácter sin transición, es decir, cuando el autómata caería en el estado muerto. Desde el estado muerto ningún estado de aceptación es alcanzable, así que ningún prefijo más largo que ese punto es aceptado. Entre los prefijos que sí recorrió, el escáner conserva el último en que el estado aceptaba, que es el más largo con esa propiedad. Por el teorema de la construcción de subconjuntos, el token de ese estado es el de menor índice entre los patrones que aceptan $w$. Si el estado inicial no acepta y ningún prefijo acepta, no se anotó nada, y el análisis informa un error. $\blacksquare$

∎

Una cosa que el teorema no promete es el costo. En el caso corriente el escáner lee cada carácter una vez, con unas pocas relecturas. En el peor caso es **cuadrático**. Con los patrones `A = "a"` y `B = "a"* "b"` sobre $a^n$, desde cada posición el escáner lee hasta el final del texto, buscando una `b` que no llega, y retrocede para emitir `A`: la posición $i$ cuesta $n - i + 1$ lecturas y el total es $n(n+1)/2$, que son 55 lecturas para $n = 10$, 5050 para $n = 100$ y 500500 para $n = 1000$. Los léxicos reales no son así, y el de Ceiba no retrocede nunca: en `primos.ceiba` hay 409 lecturas, 199 lexemas (103 visibles y 96 descartados: un comentario y 95 grupos de espacios) y cero retrocesos. El caso de `12.x` de la figura sí retrocede una vez, y es un ejemplo de lo que ocurre cuando un patrón largo se queda a medio camino.

### Palabras reservadas y prioridad

Hay dos formas de reconocer `if`. Se puede dar a `IF` su patrón propio, escrito **antes** de `NOMBRE`; el AFD de `IF`, `IN` y `NOMBRE` tiene 5 estados y el mínimo 5. O se puede leer toda palabra como `NOMBRE` y buscarla después en una tabla: es lo que hace ceibac con sus 25 palabras reservadas, y el AFD de `NOMBRE` solo es de 2 estados. La tabla es mejor cuando las reservadas son muchas, porque no multiplica los estados del AFD, y la prioridad es mejor cuando son pocas, porque no necesita código aparte. Con la prioridad entre patrones hay un error clásico: si `NOMBRE` se escribe **antes** de `IF`, el AFD acepta `if` como `NOMBRE`, y `IF` nunca se reconoce. Con la tabla de reservadas no existe, porque la búsqueda ocurre después de leer el lexema completo. El laboratorio muestra el error: sube la línea `NOMBRE` por encima de `IF` y la palabra cambia de clase.

> **Laboratorio interactivo: El analizador léxico en marcha: `primos.ceiba` carácter por carácter, con el estado del autómata y los tokens que salen**
>
> Avanza con Paso, Atrás, Hasta la ficha o Todo. La cinta muestra el carácter que se lee, y abajo el estado del AFD, el último estado de aceptación anotado, la tabla de tokens que va saliendo y, al final, la comparación con el analizador de ceibac. Cambia el texto, por ejemplo con un carácter ilegal como `@`, y mira el error.
>
> Cada paso lee un carácter: el autómata cambia de estado. Cuando no hay transición (o se acaba el texto) el escáner emite el lexema más largo que pasó por un estado de aceptación y vuelve a M0. Las palabras reservadas no tienen estados propios: el autómata las lee como NOMBRE y la tabla las reclasifica. Edita el texto: pon `@` en medio de una línea y mira el error con su columna; escribe `ifx` contra `if`; deja una línea en la columna 1 dentro de un paréntesis y mira que no abre una declaración.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-lab-2

### Práctica (en la terminal): Mira los tokens de Python con su propio analizador léxico

Python trae su analizador léxico como módulo, `tokenize`, y se puede ver sin instalar nada: es el equivalente de lo que hace el laboratorio, para otro lenguaje. Necesitas Python 3.8 o más reciente.

1. Guarda este texto como `ejemplo.py`:

```
def f(x):
    # suma
    return x + 1  # fin
```

2. Corre el analizador sobre el archivo.

```
# Windows (PowerShell)
python -m tokenize ejemplo.py

# macOS y Linux
python3 -m tokenize ejemplo.py
```

**Qué observar:** la primera línea es `ENCODING`, la codificación del archivo, que no es texto del programa. Después, cada línea de la salida es un token con su posición (línea y columna de inicio y fin), su clase (`NAME`, `OP`, `NUMBER`, `COMMENT`…) y su lexema. Los comentarios no se descartan aquí: salen como `COMMENT`, porque este analizador sirve también a herramientas que los necesitan. Hay dos clases de fin de línea: `NEWLINE`, el fin de una línea con código, y `NL`, el de una que solo tiene el comentario. Y hay tokens que no son texto: `INDENT` aparece donde la sangría aumenta, `DEDENT` donde disminuye y `ENDMARKER` al final. Python hace en el analizador léxico un trabajo que Ceiba casi no tiene: la sangría. Ceiba solo mira si una línea empieza en la columna 1, para emitir `SEP`.

## Generadores de analizadores léxicos: lex, flex y re2c

Todo lo anterior es mecánico, y lo mecánico se automatiza. Un **generador de analizadores léxicos** (*lexer generator*) recibe una lista de expresiones regulares con una acción por cada una y escribe el programa del escáner: construye el AFN, lo pasa a AFD, lo minimiza, y emite el código. Es el trabajo de este capítulo hecho por una herramienta.

*Diagrama: **De las reglas al escáner.** El archivo de reglas entra al generador, que escribe un programa en C con la tabla del AFD y la función que devuelve el siguiente token. Abajo, tres generadores y su forma de guardar el AFD: **lex** (Lesk y Schmidt, Laboratorios Bell, hacia 1975) y **flex** (Vern Paxson) guardan tablas; **re2c** (Bumbulis y Cowan, 1993) genera código con un bloque y un `goto` por estado, sin tablas; lo usan PHP (*PHP: Hypertext Preprocessor*, un lenguaje para la web) y Ninja (una herramienta que compila proyectos grandes).* ([ver el diagrama](https://aaramirez.github.io/compiladores/02-analisis-lexico.html#02-diagrama-6))

Para Ceiba un archivo de `flex` tendría cuatro reglas: `[0-9]+ { return ENTERO; }`, una por nombre, una por símbolo y una para los espacios sin acción. Lo que sale es una tabla y un bucle como los de arriba, y por eso la prioridad y el lexema más largo funcionan igual: son las dos reglas con que `flex` resuelve los empates. **re2c** cambia la representación: en lugar de una tabla que recorre un bucle, cada estado es una etiqueta y cada transición un salto, lo que el compilador de C optimiza mejor; lo usan proyectos como los de la figura. Los escáneres de los compiladores de producción, sin embargo, suelen escribirse a mano, porque dan mejores mensajes y permiten trucos como la sangría de Python. `ceibac` lo hace: su `lexico()` es el mismo AFD hecho código, con un bucle `while` por clase. El laboratorio de esta sección lo comprueba con `primos.ceiba`: el AFD del capítulo y la función `lexico()` entregan los mismos 106 tokens, con los separadores.

## Posiciones y errores léxicos: mensajes que señalan la columna exacta

Un analizador léxico que dice «error» sin decir dónde es inútil. Por eso cada token lleva su **línea** y su **columna**, que se calculan contando: cada `\n` suma una línea y reinicia la columna, y cada carácter suma una columna. El token se crea con la posición de su **primer** carácter, que es donde estaba el escáner al arrancar.

El único error que puede cometer el analizador léxico de Ceiba es encontrar un carácter que no abre ningún token. En ese caso el AFD llega al estado muerto sin haber anotado nada, y el mensaje es:

```
Error léxico: carácter inesperado '@' (línea 3, columna 7)
```

Hay dos políticas posibles. La de ceibac es **detenerse** en el primer error, que es lo más simple y evita errores en cascada. La otra es el **modo pánico léxico**: descartar el carácter, avisar y seguir, para que el programador vea varios errores de una vez; es lo que hacen los compiladores de producción. En los dos casos importan dos cosas: que el mensaje cite el carácter (para ver el culpable, como un `@` pegado desde un procesador de texto) y la posición. Los analizadores sintácticos que vienen después hacen lo mismo con una dificultad añadida, que es decidir dónde reanudar: eso es el modo pánico del [capítulo siguiente](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html).

> **Un caso real.** Un operador FTTH (fibra hasta el hogar, *fiber to the home*) de la región tenía un lenguaje pequeño de reglas, con un analizador léxico escrito a mano que probaba las palabras reservadas con «el texto empieza con». Un nombre como `interfaz` se leía como la palabra reservada `in` seguida de `terfaz`. El error no era del autómata sino de la regla: la palabra reservada debía ser el lexema **más largo** y no un prefijo. Lo arregló leyendo toda palabra completa como nombre y buscándola después en la tabla de reservadas, y agregó una prueba por cada palabra reservada.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Clasifica los lexemas de `let x' = 42 -- fin` según los patrones de Ceiba, e indica cuáles se descartan.

**Pista**

`'` puede aparecer dentro de un nombre, pero no al comienzo. El comentario empieza con `--`.

**Solución**

`let` es `NOMBRE` por el patrón y `RESERVADA` por la tabla; `x'` es `NOMBRE` (el apóstrofo es válido después de la primera letra), `=` es `SIMBOLO`, `42` es `ENTERO`. Se descartan los espacios y el comentario `-- fin` completo. Salen cuatro tokens más el `FIN`.

**Ejercicio 2.2** ★☆☆. ¿Cuántos estados tiene el AFN de Thompson, con inicial global, de la expresión `a? b`?

**Pista.** Un carácter vale 2 estados, la opción suma 2 y la concatenación identifica un estado.

**Solución.** $a$ tiene 2; $a?$ tiene $2 + 2 = 4$; $b$ tiene 2; la concatenación tiene $4 + 2 - 1 = 5$; con el inicial global, 6. El teorema de Thompson da una cota de $2m = 2 \cdot 3 = 6$ para $N(r)$, y $5 \le 6$.

**Ejercicio 2.3** ★★☆. Con `SIMBOLO` que incluye `<` y `<=`, ¿en qué tokens se parte `a<=b` y en cuáles `a<-b`? Justifica con la regla del lexema más largo.

**Pista.** El escáner solo se detiene cuando no hay transición; después emite lo último que anotó.

**Solución.** En `a<=b`: `a`; en `<` anota `SIMBOLO` y sigue; con `=` llega a un estado de aceptación más largo y anota `<=`; con `b` no hay transición, emite `<=` y empieza `b`. Tokens: `a`, `<=`, `b`. En `a<-b`: `<` anota `SIMBOLO`, y `-` no tiene transición desde ese estado (`<-` no es un símbolo de Ceiba), así que emite `<`; `-` es un `SIMBOLO` y `b` es un `NOMBRE`. Tokens: `a`, `<`, `-`, `b`.

**Ejercicio 2.4** ★★☆. El AFD de subconjuntos de `(a|b)*abb` tiene 5 estados, $D_0$ a $D_4$, con $D_0 \xrightarrow{a} D_1$, $D_0 \xrightarrow{b} D_2$, $D_1 \xrightarrow{a} D_1$, $D_1 \xrightarrow{b} D_3$, $D_2 \xrightarrow{a} D_1$, $D_2 \xrightarrow{b} D_2$, $D_3 \xrightarrow{a} D_1$, $D_3 \xrightarrow{b} D_4$, $D_4 \xrightarrow{a} D_1$, $D_4 \xrightarrow{b} D_2$, y solo $D_4$ acepta. ¿Qué dos estados funde Hopcroft y por qué?

**Pista.** Parte de $\{D_4\}$ y $\{D_0, D_1, D_2, D_3\}$ y divide con la clase `b`.

**Solución.** Funde $D_0$ y $D_2$. Con `b`, solo $D_3$ va al bloque que acepta, así que se separa $\{D_3\}$; luego, con `b`, $D_1$ va a $D_3$ y $D_0$ y $D_2$ no, y se separa $\{D_1\}$. Queda $\{D_0, D_2\}$, que con `a` va a $D_1$ y con `b` va a un estado del propio bloque: no se puede dividir más. El mínimo tiene 4 estados.

**Ejercicio 2.5** ★★★. Demuestra que el AFD mínimo de «el $n$-ésimo carácter desde el final es `a`» sobre $\{a, b\}$ tiene al menos $2^n$ estados.

**Pista.** Toma dos cadenas distintas de largo $n$. Busca una cola que las distinga.

**Solución.** Sean $u \neq v$ de largo $n$ que difieren en la posición $j$ (de 1 a $n$), digamos $u_j = a$ y $v_j = b$. Con la cola $z = b^{j-1}$, el $n$-ésimo carácter desde el final de $uz$ es $u_j$ (después de $u_j$ vienen $n - j$ caracteres de $u$ y $j - 1$ de $z$, en total $n - 1$, así que $u_j$ queda en la posición $n$ desde el final): $uz$ se acepta y $vz$ no. Entonces el AFD llega a estados distintos tras leer $u$ y $v$. Hay $2^n$ cadenas de largo $n$, así que hay al menos $2^n$ estados. Coincide con lo medido: 4, 8, 16 y 32 para $n = 2, 3, 4, 5$.

**Ejercicio 2.6** ★★★. Con los patrones `A = "a"` y `B = "a"* "b"`, calcula cuántos caracteres lee el escáner sobre $a^n$ y demuestra que es cuadrático. ¿Cuántos son para $n = 100$?

**Pista.** Desde la posición $i$, el escáner solo se detiene al final del texto, porque `B` sigue esperando una `b`.

**Solución.** Desde la posición $i$ (de 1 a $n$) el escáner lee los $n - i + 1$ caracteres restantes, no encuentra `b`, vuelve al último estado de aceptación (que es `A` tras la primera `a`) y emite `A`. El total es $\sum_{i=1}^{n} (n - i + 1) = n(n+1)/2$, que crece como $n^2/2$. Para $n = 100$ son 5050 lecturas para 100 tokens.

## La idea clave

Un analizador léxico es un AFD que se genera solo a partir de expresiones regulares. Cada token es un patrón; la construcción de Thompson los convierte en un AFN de tamaño lineal, la de subconjuntos en un AFD (a costa, en el peor caso, de un salto exponencial que en los lenguajes reales no ocurre) y la de Hopcroft lo reduce a su forma mínima en $O(k\,n\log n)$: el léxico completo de Ceiba pasa de 73 estados a 35 y a 17. El escáner recorre ese autómata con dos reglas: el **lexema más largo** y, si dos patrones empatan, el **primero de la lista**. Lo demás, desde lex hasta el `lexico()` de ceibac, es la misma tabla escrita de otra manera.

## Pruébate

### Pruébate

- **¿Qué es un lexema, un token y un patrón?**
  Respuesta: El lexema es el texto concreto, el token es el lexema clasificado y con su posición, y el patrón es la expresión regular que describe todos los lexemas de una clase.
- **¿Cuántos estados tiene el AFN de Thompson de `a|b`, con inicial global?**
  Respuesta: 7: 2 por cada carácter, 2 de la unión y 1 del inicial global.
- **¿Por qué la construcción de subconjuntos puede producir un AFD enorme y casi nunca lo hace en un lenguaje real?**
  Respuesta: En el peor caso un AFN de $n$ estados da $2^n$, como «el $n$-ésimo desde el final es `a`»; los patrones de un lenguaje (números, nombres, símbolos) no guardan información lejana, y el de Ceiba pasa de 73 a 35.
- **¿Qué hace el escáner cuando llega a un carácter sin transición?**
  Respuesta: Emite el último token anotado y retrocede a esa posición; si no había anotado nada, informa un error léxico.
- **¿Qué pasa si `NOMBRE` se escribe antes que `IF`?**
  Respuesta: Ambos aceptan `if` con el mismo largo, gana el primero, y `IF` nunca se reconoce.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se reconocen los lexemas más largos en tiempo lineal aunque haya retrocesos?
   Pista: busca «maximal munch tokenization in linear time Reps».
2. ¿Cómo genera el analizador léxico de Python los tokens `INDENT` y `DEDENT` con una pila de sangrías?
   Pista: busca «Python lexical analysis indentation INDENT DEDENT».
3. ¿Cómo comprime flex sus tablas, con clases de equivalencia y la tabla de pares?
   Pista: busca «flex table compression yy_nxt yy_base».
4. ¿Qué son los analizadores léxicos con modos (condiciones de arranque) y para qué se usan, por ejemplo con las cadenas?
   Pista: busca «flex start conditions».
5. ¿Qué es un autómata de Brzozowski y la derivada de una expresión regular como alternativa a Thompson?
   Pista: busca «Brzozowski derivatives regular expressions lexer».

## Para saber más

### Para saber más

- [Regular Expression Matching Can Be Simple And Fast (Russ Cox)](https://swtch.com/~rsc/regexp/regexp1.html) · la construcción de Thompson explicada con el código de su origen, en inglés
- [Powerset construction en Wikipedia](https://en.wikipedia.org/wiki/Powerset_construction) · el algoritmo de subconjuntos y su peor caso, en inglés
- [DFA minimization en Wikipedia](https://en.wikipedia.org/wiki/DFA_minimization) · Moore, Hopcroft y Brzozowski, con las complejidades, en inglés
- [El manual de flex](https://westes.github.io/flex/manual/) · el formato de las reglas, el lexema más largo y las tablas, en inglés
- [re2c](https://re2c.org/) · el generador que escribe código en vez de tablas, en inglés
- [regex101](https://regex101.com/) · un probador de expresiones regulares en el navegador, con explicación paso a paso, en inglés
- [El módulo tokenize de Python](https://docs.python.org/3/library/tokenize.html) · el analizador léxico de Python, que usa la práctica
- [automata-lib](https://caleb531.github.io/automata/) · la biblioteca de autómatas de Python que usa la práctica, en inglés
