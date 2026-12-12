---
titulo: "Análisis sintáctico ascendente: LR, SLR y LALR"
curso: "Compiladores"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Análisis sintáctico ascendente: LR, SLR y LALR

*El análisis descendente adivina qué regla usar antes de ver sus hojas; el ascendente espera a haberlas visto todas. Este capítulo arma el árbol desde las hojas con una pila y una tabla, construye el autómata de ítems LR(0), lo refina en SLR, LR(1) y LALR, demuestra por qué LALR puede inventar conflictos reducir-reducir pero nunca desplazar-reducir, y enseña a leer un conflicto de bison como un diagnóstico y no como un castigo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html.

El material de Computación está en proceso de curado: puede tener errores.

## Desplazar y reducir: construir el árbol desde las hojas

> **Imagínalo así.** Tienes un mazo de cartas y quieres formar tríos. Pones cartas sobre la mesa, de a una, en el orden en que salen. Cada vez que las últimas cartas forman un trío, las recoges y pones en su lugar una sola carta «trío». Nunca decides de antemano qué trío formarás: esperas a ver las tres cartas. El analizador ascendente hace lo mismo con los tokens: los apila hasta que los de arriba forman el lado derecho de una regla, y entonces los reemplaza por su lado izquierdo.

El [capítulo anterior](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html) construía el árbol de arriba hacia abajo: partía del símbolo inicial y, mirando un token, **adivinaba** qué regla expandir. El **análisis ascendente** (*bottom-up parsing*) parte de los tokens, las hojas, y los agrupa hasta llegar a la raíz. No apuesta: decide qué regla aplicar **después** de haber visto todo su lado derecho. Por eso reconoce más gramáticas, entre ellas las de recursión por la izquierda, que son las naturales para `1 - 2 - 3`.

El analizador tiene una **pila** (*stack*) con lo que ya leyó, la **entrada** (*input*) con lo que falta, y cuatro acciones: **desplazar** (*shift*), pasar el siguiente token a la pila; **reducir** (*reduce*), reemplazar lo que hay arriba, si es el lado derecho de una regla $A \to \beta$, por $A$; **aceptar**, cuando la pila tiene solo el símbolo inicial y la entrada se acabó; y **error**.

El capítulo usa una gramática de juguete, la de las expresiones con suma, producto, paréntesis e identificadores, que es el esqueleto de los niveles `adit`, `mult` y `atomo` de la [gramática B de Ceiba](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html):

```
(1) E → E + T      (2) E → T
(3) T → T * F      (4) T → F
(5) F → ( E )      (6) F → id
```

La figura analiza `id + id * id`. La pila guarda **estados** (números) y símbolos. Mira el paso 9: la pila tiene `E + T` y llega un `*`. Reducir `E + T` sería un error, porque entonces el `*` multiplicaría la suma entera. El analizador desplaza, y por eso el producto queda debajo de la suma.

*Diagrama: **Desplazar y reducir.** Los 14 pasos que analizan `id + id * id`: 5 desplazamientos (azul), 8 reducciones (rojo) y 1 aceptación. La pila alterna símbolos y los estados del autómata de la sección siguiente. A la derecha, el árbol que va quedando: cada reducción crea un nodo encima de los que sacó de la pila.* ([ver el diagrama](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-diagrama-1))

### Qué se reduce: el asa

¿Cuándo reducir? Un análisis ascendente recorre al revés una **derivación por la derecha** (*rightmost derivation*), la que reemplaza siempre el no terminal más a la derecha: $E \Rightarrow E + T \Rightarrow E + T * F \Rightarrow \cdots \Rightarrow \mathtt{id} + \mathtt{id} * \mathtt{id}$. Cada reducción deshace un paso de esa cadena, y lo que se reduce tiene nombre.

**Definición 4.1** (asa y prefijo viable). Si $S \Rightarrow^*_{rm} \alpha A w \Rightarrow_{rm} \alpha \beta w$, con $w$ formada solo por terminales, el **asa** (*handle*) de $\alpha\beta w$ es la regla $A \to \beta$ junto con la posición donde empieza $\beta$. Un **prefijo viable** (*viable prefix*) es un prefijo de una forma sentencial derecha que no pasa del extremo derecho de su asa. Lo que hay en la pila de un analizador LR, sin los estados, es siempre un prefijo viable.

La dificultad es saber **dónde está el asa**; el resto del capítulo es cómo la encuentra una máquina con una tabla finita.

### Por qué LR

La **L** de **LR** es *left-to-right* (la entrada se lee de izquierda a derecha) y la **R**, *rightmost* (la derivación es por la derecha, al revés). El número de `LR(k)` es cuántos tokens de **anticipo** (*lookahead*) se miran. Knuth presentó la familia en 1965:

**Teorema 4.2** (de Knuth, 1965). Un lenguaje libre de contexto es **determinista** (lo reconoce un [autómata de pila determinista](https://aaramirez.github.io/teoria-de-la-computacion/07-automatas-de-pila.html)) si y solo si tiene una gramática LR(1). Con $k > 1$ no se reconocen más lenguajes.

La demostración está en el artículo original y aquí no se repite. Importa la consecuencia: con un token de anticipo, LR(1) llega tan lejos como cualquier analizador de pila determinista. Toda gramática LL(1) es LR(1), y no al revés: la gramática de arriba es recursiva por la izquierda, no es LL(1) sin reescribirla, y a un analizador LR no le molesta. La contrapartida es que la tabla no se construye a mano: se usa un generador de analizadores: `yacc` (*Yet Another Compiler-Compiler*), su descendiente `bison` o `menhir`, el de OCaml. Hay que saber leer lo que dicen.

## Ítems LR(0) y el autómata canónico

Para saber dónde está el asa hay que recordar **cuánto de una regla** se ha visto.

**Definición 4.3** (ítem LR(0)). Un **ítem LR(0)** (*LR(0) item*) es una regla con un punto en el lado derecho: $[A \to \alpha \bullet \beta]$, que se lee «estoy dentro de $A$, ya vi $\alpha$ y espero $\beta$». De $E \to E + T$ salen cuatro ítems, desde $E \to \bullet E + T$ hasta $E \to E + T \bullet$. El último, con el punto al final, es **completo**: el asa está en la cima y se puede reducir.

Un estado del analizador es un **conjunto de ítems**: las posibilidades que siguen abiertas con lo que hay en la pila. Si en la cima está `E +`, el ítem es $E \to E + \bullet T$; pero como sigue una $T$, también están abiertos los que empiezan una $T$ y los que empiezan una $F$. Agregar esos ítems es la **cerradura**. Se parte de una gramática **aumentada** (*augmented grammar*) con $S' \to S$, para tener un solo punto de aceptación, y dos funciones lo construyen todo:

- **Cerradura** (*closure*) de $I$: mientras algún ítem $A \to \alpha \bullet B \beta$ esté en $I$, se agregan los $B \to \bullet \gamma$ de cada regla de $B$. Si espero una $B$, espero lo que empieza una $B$.
- **ir_a** (*goto*) de $I$ con $X$: la cerradura de los ítems $A \to \alpha X \bullet \beta$ tales que $A \to \alpha \bullet X \beta \in I$. Es mover el punto sobre $X$.

```
type Item = { regla: number; punto: number };

function cerradura(g: Gramatica, I: Item[]): Item[] {
  const res = [...I];
  for (let i = 0; i < res.length; i++) {            // res crece mientras se recorre
    const { regla, punto } = res[i];
    const sig = g.reglas[regla].der[punto];        // el símbolo después del punto
    if (sig !== undefined && g.esNoTerminal(sig))
      for (const r of g.reglasDe(sig))
        if (!res.some(x => x.regla === r && x.punto === 0)) res.push({ regla: r, punto: 0 });
  }
  return res;
}

function irA(g: Gramatica, I: Item[], X: string): Item[] {
  const mover = I.filter(it => g.reglas[it.regla].der[it.punto] === X)
                 .map(it => ({ regla: it.regla, punto: it.punto + 1 }));
  return cerradura(g, mover);
}
```

El **autómata canónico LR(0)** tiene como estado inicial la cerradura de $\{S' \to \bullet S\}$ y como transiciones $I \xrightarrow{X} \text{ir\_a}(I, X)$; se agregan estados hasta que no salgan nuevos. Cada estado se identifica por su **núcleo** (*kernel*), los ítems con el punto no al inicio (más $S' \to \bullet S$), porque la cerradura queda determinada por él. Con la gramática de expresiones salen **12 estados**.

*Diagrama: **El autómata canónico LR(0) de la gramática de expresiones.** Cada caja es un estado: en negrita su núcleo, en gris lo que agrega la cerradura. Las flechas se rotulan con el símbolo que se lee o se acaba de reducir. Con fondo azul, los estados con algún ítem completo, donde se puede reducir. La nota de abajo dice qué flechas no se dibujaron para no cruzar líneas.* ([ver el diagrama](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-diagrama-2))

### Por qué el autómata encuentra las asas

Un ítem $[A \to \alpha \bullet \beta]$ es **válido** para un prefijo viable $\gamma = \delta\alpha$ si existe una derivación por la derecha $S' \Rightarrow^*_{rm} \delta A w \Rightarrow_{rm} \delta \alpha \beta w$: una posibilidad cierta de que esa regla se esté formando.

**Teorema 4.4** (el autómata LR(0) reconoce los prefijos viables). Sea $G$ una gramática aumentada en la que todo símbolo deriva una cadena de terminales. Para toda cadena $\gamma$, el estado al que llega el autómata leyendo $\gamma$ desde el inicial es el conjunto de los ítems válidos para $\gamma$. En particular, llega a un estado si y solo si $\gamma$ es un prefijo viable.

**Demostración · [Teorema 4.4](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#c4-teo-prefijos).** Se prueba que todo ítem del estado es válido, por inducción sobre $|\gamma|$. El sentido contrario se demuestra por inducción sobre el largo de la derivación y sigue el mismo razonamiento al revés; está en el libro del dragón (Aho, Lam, Sethi y Ullman, secciones 4.5 a 4.8). **Cerradura**: sea válido $[B \to \delta' \bullet C \eta]$ para $\gamma$, es decir, $S' \Rightarrow^*_{rm} \delta B w \Rightarrow_{rm} \delta \delta' C \eta w$ con $\gamma = \delta\delta'$, y sea $C \to \zeta$ una regla. Como $\eta$ deriva una cadena $x$ de terminales, $\delta \delta' C \eta w \Rightarrow^* \delta \delta' C\, x w \Rightarrow \delta \delta' \zeta\, x w$, que hace válido $[C \to \bullet \zeta]$ para $\gamma$. **Base**, $\gamma = \varepsilon$: $[S' \to \bullet S]$ es válido (cero pasos) y el estado inicial es su cerradura. **Paso**: si $[A \to \alpha \bullet X \beta]$ es válido para $\gamma$, la misma derivación hace válido $[A \to \alpha X \bullet \beta]$ para $\gamma X$, y la cerradura agrega solo ítems válidos. $\blacksquare$

∎

La consecuencia es de ingeniería: **la pila de un analizador LR se resume en un número**, el estado de la cima, que ya contiene todo lo que se puede saber de ella. Y el conjunto de los prefijos viables, que parece infinito y recursivo, es un lenguaje **regular**: lo reconoce el autómata finito de la figura.

> **Laboratorio interactivo: Construye el autómata LR(0) de una gramática pequeña y mira los estados con sus ítems**
>
> Parte con la gramática de expresiones (12 estados). Cámbiala a «L = R» o escribe la tuya, una regla por línea. Elige LR(0), LALR o LR(1) canónico y compara el número de estados que aparece arriba. Haz clic en un estado para resaltar de dónde viene y a dónde va.
>
> Haz clic en un estado para ver de dónde viene y a dónde va. Los estados con fondo azul tienen un ítem completo (el punto al final): ahí se reduce. Los ítems en negrita son el núcleo; los grises, los que agrega la cerradura. Cambia a «LR(1) canónico» con la gramática de expresiones y cuenta: 22 estados en lugar de 12.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-lab-1

## SLR, LR(1) canónico y LALR (DeRemer, 1969): potencia frente a tamaño

El autómata dice **dónde** está el analizador; falta decidir **qué hacer**. La **tabla** tiene una fila por estado: la **acción** (*action*), por estado y terminal que viene, y el **ir_a** (*goto*), por estado y no terminal. Con $A \to \alpha \bullet a \beta$ y $a$ terminal, se **desplaza** (`dN`: pasar al estado $N$). Con un ítem completo $A \to \alpha \bullet$ se **reduce** (`rN`: sacar $|\alpha|$ estados y consultar el ir_a de $A$ en el estado que queda). Con $S' \to S \bullet$ y fin de entrada, se **acepta**. La única decisión pendiente es **en qué columnas** va cada `rN`, y de ahí salen los métodos.

**LR(0)** reduce en todas. Con las expresiones, el estado 2 tiene $E \to T \bullet$ y $T \to T \bullet * F$, y con `*` la tabla dice reducir y desplazar a la vez: hay dos conflictos, en los estados 2 y 9. **SLR** (*Simple LR*, DeRemer, 1971) reduce $A \to \alpha \bullet$ solo con los terminales de $\text{FOLLOW}(A)$, los que pueden aparecer justo después de $A$ (se calculan como en el [capítulo anterior](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html)). Como $\text{FOLLOW}(E) = \{\mathtt{fin}, +, )\}$, la reducción $E \to T$ no se escribe en la columna `*`, y los conflictos desaparecen.

*Diagrama: **La tabla SLR de la gramática de expresiones.** Una fila por estado; las columnas de acción llevan `dN`, `rN` o `acc`; las de ir_a, el estado nuevo después de reducir. Una celda vacía es un error. Las reducciones solo aparecen en las columnas de FOLLOW de la cabeza de su regla.* ([ver el diagrama](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-diagrama-3))

El analizador consulta la celda $[t, a]$ (estado de la cima, terminal) y obra. Es siempre el mismo programa, y lo único que cambia entre un lenguaje y otro son las tablas:

```
function analizar(tabla: Tabla, fichas: string[]) {
  const pila = [0];                                   // pila de estados
  let i = 0;
  while (true) {
    const a = tabla.accion[pila[pila.length - 1]][fichas[i] ?? "$"];
    if (!a) throw new Error("error de sintaxis");
    if (a.tipo === "d") { pila.push(a.estado); i++; }            // desplazar
    else if (a.tipo === "r") {                                    // reducir
      pila.length -= tabla.reglas[a.regla].der.length;
      pila.push(tabla.irA[pila[pila.length - 1]][tabla.reglas[a.regla].izq]);
    } else return;                                                // aceptar
  }
}
```

### Donde SLR se queda corto

SLR usa **un** conjunto por no terminal, sin importar el contexto. A veces es demasiado generoso. La gramática clásica de las asignaciones con punteros,

```
S → L = R | R        L → * R | id        R → L
```

tiene 10 estados LR(0). En el estado 2 conviven $S \to L \bullet = R$ y $R \to L \bullet$. Como $\text{FOLLOW}(R) = \{\mathtt{fin}, =\}$ (por `*id = id`), SLR reduce con `=` y también desplaza `=`: conflicto. Pero en **ese** estado, al principio de la frase, reducir a $R$ con `=` no puede ser correcto. $\text{FOLLOW}(R)$ resume todos los contextos de $R$ y no sabe en cuál está.

### LR(1): llevar el contexto en el ítem

Un **ítem LR(1)** es un par $[A \to \alpha \bullet \beta,\ a]$, donde $a$ es el terminal que debe seguir a $A$ **en este contexto**. En la cerradura, si $[A \to \alpha \bullet B \beta,\ a]$ está en el conjunto, para cada regla $B \to \gamma$ y cada $b \in \text{FIRST}(\beta a)$ (los terminales con que puede empezar $\beta a$, como en el capítulo anterior) se agrega $[B \to \bullet \gamma,\ b]$. Se reduce con $[A \to \alpha \bullet, a]$ **solo** si viene $a$. En el estado 2 de «L = R» el ítem es $[R \to L \bullet,\ \mathtt{fin}]$ y el conflicto desaparece. El precio es el tamaño: dos estados con el mismo núcleo y anticipos distintos son dos estados. Para las expresiones, el **LR(1) canónico tiene 22 estados**, contra 12; para «L = R», 14 contra 10. Se consideró impráctico durante años.

### LALR: unir los estados que solo difieren en el anticipo

**LALR** (*Look-Ahead LR*, de la tesis de Frank DeRemer, 1969) toma el autómata LR(1) y **funde** los estados con el mismo núcleo, uniendo los anticipos de cada ítem. Queda con la forma del LR(0), con **el mismo número de estados**: 22 pasan a 12 en las expresiones, y 14 a 10 en «L = R», donde el estado 2 sigue con $[R \to L \bullet, \mathtt{fin}]$ porque ningún otro comparte su núcleo. El libro del dragón cuenta que, en un lenguaje real, LALR y SLR tienen cientos de estados donde el LR(1) canónico tiene miles. Un generador no funde después de construir todo: calcula los anticipos sobre el autómata LR(0) (DeRemer y Pennello, 1982). Variantes como el algoritmo de Pager (1977), que usa Menhir, o `IELR` en bison, conservan la potencia de LR(1) con un tamaño cercano.

**Teorema 4.5** (jerarquía de los métodos LR). Si la tabla SLR de una gramática no tiene conflictos, tampoco la LALR; y si la LALR no los tiene, tampoco la LR(1). Las cuatro tablas desplazan igual y difieren solo en dónde reducen.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#c4-teo-jerarquia).** Si $[A \to \alpha \bullet,\ a]$ está en un estado LR(1), una derivación por la derecha deja una $A$ seguida de $a$, así que $a \in \text{FOLLOW}(A)$. Luego los anticipos de un ítem completo en LALR (unión de los de LR(1)) están dentro de $\text{FOLLOW}(A)$: LALR reduce en menos columnas que SLR; y tiene, para cada ítem, al menos los anticipos de cada estado LR(1) fundido: reduce en más columnas que LR(1). Si LR(1) tiene dos acciones en una celda, el estado LALR que lo contiene tiene el mismo núcleo y más reducciones, así que esa celda las conserva. Si LALR tiene un conflicto, SLR, que reduce en un conjunto mayor, también. $\blacksquare$

∎

*Diagrama: **Potencia frente a tamaño.** Cinco gramáticas contra los cuatro métodos, con estados y conflictos (celdas con más de una acción). En las expresiones falla solo LR(0); en «L = R», LR(0) y SLR; en «A y B con c», LR(0), SLR y LALR; en las dos ambiguas fallan todos. Abajo, los métodos como rectángulos anidados.* ([ver el diagrama](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-diagrama-4))

> **Laboratorio interactivo: El analizador LALR en marcha: la pila de estados, cada desplazamiento y cada reducción**
>
> Elige una gramática y una entrada (o escribe las tuyas) y recorre el análisis con «Siguiente» o con el deslizador: ves la entrada, la pila de estados, los subárboles ya construidos, la tabla con la celda consultada y el historial. Cambia el método de la tabla y declara precedencia. Con «A y B con c» y la entrada `b c d`, mira qué hace LALR.
>
> Prueba la gramática «A y B con c» con el método LALR y la entrada `b c d`: la tabla tiene un conflicto reducir-reducir y la regla por defecto reduce con la primera, así que rechaza una frase válida. Cambia a LR(1) y la acepta. Con «E + E y E * E» sin precedencia, `id * id + id` se acepta, pero con el árbol equivocado; declara la precedencia y se corrige.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-lab-2

## Conflictos desplazar-reducir y reducir-reducir, y cómo leerlos

Un **conflicto** es una celda de la tabla con dos acciones. En un **desplazar-reducir** (*shift/reduce*) hay un ítem con el punto antes de un terminal $a$ y un ítem completo que reduce con $a$. En un **reducir-reducir** (*reduce/reduce*), dos ítems completos reducen con el mismo terminal. Cuando una herramienta avisa «1 shift/reduce conflict», no dice que la gramática esté mal escrita: dice que **la tabla no es determinista** en un punto. Se lee con cinco preguntas (figura): en qué estado, qué dos ítems chocan, con qué terminal, qué frase mínima lleva a ese estado y si el problema es de la **gramática** (ambigua) o del **método** (otro la aceptaría).

*Diagrama: **Dos conflictos y de dónde salen.** A la izquierda, el desplazar-reducir del `else` colgante: en el estado 6, $S \to \text{if c then } S \bullet$ reduce con `else` (porque $\text{FOLLOW}(S) = \{\mathtt{fin}, \text{else}\}$) y $S \to \text{if c then } S \bullet \text{else } S$ lo desplaza. A la derecha, el reducir-reducir que inventa LALR al fundir dos estados de LR(1).* ([ver el diagrama](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-diagrama-5))

### Desplazar-reducir: la gramática es ambigua

El `else` colgante de [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html) aparece aquí como conflicto. Con la variante de juguete donde el `if` puede no llevar `else`,

```
S → if c then S | if c then S else S | x
```

el autómata LR(0) tiene 9 estados y en el 6 chocan los dos ítems de la figura. Ningún método lo arregla: con LR(1) canónico, de 16 estados, el conflicto sigue. La razón es de fondo.

**Teorema 4.6** (una gramática ambigua no es LR(k)). Ninguna gramática ambigua es LR(k), para ningún $k$.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#c4-teo-ambigua).** Supón una gramática LR(1) con tabla sin conflictos y una frase $w$ con dos árboles distintos. Cada árbol da una derivación por la derecha distinta, y su reverso es una sucesión de reducciones de asas. Como la tabla es correcta, cada una de esas sucesiones es un cómputo del analizador: en cada paso, su acción está en la celda consultada. Los dos cómputos parten del mismo estado con la misma entrada y son distintos, así que difieren en algún paso: esa celda tiene dos acciones, un conflicto. Contradicción. $\blacksquare$

∎

Si un conflicto desplazar-reducir sobrevive a LR(1) canónico, la gramática es ambigua o pide más de un token de anticipo. Con ambigüedad hay tres salidas: **cambiar el lenguaje** (en Ceiba el `if` siempre lleva `else` y no existe este conflicto), **reescribir la gramática** o **declarar precedencia**. Reescribirla separa los `if` cerrados de los abiertos:

```
S → M | U
M → if c then M else M | x                 (cerrado: nadie espera un else)
U → if c then S | if c then M else U       (abierto: puede faltar un else)
```

El `else` solo puede ir con un `if` cuya rama `then` ya está cerrada: la regla de C y Java. Es no ambigua y su tabla SLR no tiene conflictos (13 estados; 20 en LR(1) canónico), pero la gramática es más grande y menos legible; por eso se prefiere la precedencia, en la sección siguiente.

### Reducir-reducir: lo que LALR inventa

Un reducir-reducir dice que el analizador no sabe **qué regla** completó, y suele ser un defecto real. Pero LALR puede inventarlo, la sorpresa más famosa del método:

```
S → a A d | b B d | a B e | b A e        A → c        B → c
```

La gramática es no ambigua y LR(1) la analiza sin conflictos: tras `a c` y `b c` hay dos estados distintos, porque los contextos piden cosas distintas. Son

$$
\{[A \to c \bullet,\ d],\ [B \to c \bullet,\ e]\} \quad\text{y}\quad \{[B \to c \bullet,\ d],\ [A \to c \bullet,\ e]\}.
$$

Tienen el mismo núcleo y LALR los funde en $\{[A \to c \bullet,\ d/e],\ [B \to c \bullet,\ d/e]\}$: con `d` o con `e` hay dos reducciones posibles. LR(1) tiene 14 estados y LALR 13: se fundió justo este par. Lo que **nunca** pasa al fundir es un desplazar-reducir nuevo.

**Teorema 4.7** (LALR no crea conflictos desplazar-reducir). Si la tabla LR(1) de una gramática no tiene conflictos desplazar-reducir, la LALR(1) tampoco. La LALR(1) sí puede tener reducir-reducir que la LR(1) no tiene.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#c4-teo-lalr).** Sea $I$ un estado de LALR, fusión de los estados LR(1) $I_1, \dots, I_n$ de un mismo núcleo, con un conflicto desplazar-reducir en el terminal $a$: un ítem $[A \to \alpha \bullet,\ a]$ y un ítem $[B \to \beta \bullet a \gamma,\ b]$. El anticipo $a$ de $[A \to \alpha \bullet]$ viene de la unión: existe un $I_k$ donde $[A \to \alpha \bullet,\ a]$ está. Pero $B \to \beta \bullet a \gamma$ está, como núcleo, en todos los estados fundidos (los ítems sin anticipo son los mismos), también en $I_k$, con algún anticipo $b'$. Entonces $I_k$ ya tenía el mismo conflicto desplazar-reducir en LR(1). Contradicción. La segunda afirmación la prueba el ejemplo de arriba. $\blacksquare$

∎

Desplazar depende solo del núcleo, y fundir cambia solo los anticipos, que son lo único que decide **reducir**. Dos reducciones que el contexto distinguía se disputan ahora el mismo terminal. Por eso, cuando bison dice «reduce/reduce» en una gramática que parecía sana, la sospecha es que dos contextos distintos comparten núcleo, y suele arreglarse agregando o separando un no terminal que los distinga.

### Práctica (en la terminal): Un reducir-reducir que inventa LALR, con una biblioteca de Python

Vas a pasarle a Lark, una biblioteca de Python que construye analizadores LALR(1) y analizadores generales de Earley (*Earley parser*, de Jay Earley, 1970), la gramática de «A y B con c». También instala `ply` (*Python Lex-Yacc*), que usa la práctica siguiente. Necesitas Python 3.8 o más reciente; el entorno virtual aísla la instalación. En Debian y Ubuntu, si `venv` falla, instala antes `python3-venv` (`sudo apt install python3-venv`).

```
# Windows (PowerShell)
mkdir compi
cd compi
python -m venv entorno
entorno\Scripts\python -m pip install lark ply

# macOS y Linux
mkdir compi
cd compi
python3 -m venv entorno
entorno/bin/python -m pip install lark ply
```

1. Guarda este programa como `conflicto_rr.py`:

```
from lark import Lark

# S -> a A d | b B d | a B e | b A e ;  A -> c ;  B -> c
gramatica = """
s: "a" a "d" | "b" b "d" | "a" b "e" | "b" a "e"
a: "c"
b: "c"
"""

try:
    Lark(gramatica, start="s", parser="lalr")
except Exception as e:
    print(type(e).__name__)
    print(e)

# Un analizador general (Earley) acepta la misma gramática
general = Lark(gramatica, start="s", parser="earley")
print(general.parse("bcd").pretty())
```

2. Corre el programa.

```
# Windows (PowerShell)
entorno\Scripts\python conflicto_rr.py

# macOS y Linux
entorno/bin/python conflicto_rr.py
```

**Qué observar:** el intento LALR falla con un `GrammarError`: «Reduce/Reduce collision» en los terminales `D` y `E` entre las reglas `a : C` y `b : C`, que son los ítems $A \to c \bullet$ y $B \to c \bullet$ del estado fundido (Lark escribe los terminales en mayúscula y puede listarlos en cualquier orden). La gramática es no ambigua y LR(1) la aceptaría, pero Lark ofrece LALR, Earley y CYK (*Cocke-Younger-Kasami*, otro algoritmo general); esta práctica usa los dos primeros, y Earley sí la acepta: no construye una tabla determinista, explora las dos lecturas, y el hijo `b` del árbol es la regla $B \to c$.

## yacc, bison y la precedencia declarada

La herramienta que popularizó LALR es **yacc**, de Stephen Johnson, en los Laboratorios Bell, hacia 1975. Recibe una gramática con acciones y produce un analizador en C. **bison** es el descendiente de GNU (*GNU's Not Unix*, el proyecto de software libre) y sigue siendo la herramienta estándar: PostgreSQL y PHP (*PHP: Hypertext Preprocessor*) lo usan, entre muchos. Otros lenguajes tienen los suyos: `ply` y `lark` en Python, `menhir` en OCaml, `happy` en Haskell, `lalrpop` en Rust. La figura muestra el flujo: de la gramática salen las tablas y una función `yyparse`, que pide tokens a `yylex`, el analizador léxico del [capítulo 2](https://aaramirez.github.io/compiladores/02-analisis-lexico.html), más un informe de conflictos. El analizador generado es siempre el programa de la sección anterior.

*Diagrama: **Del archivo `.y` al analizador.** Bison lee la gramática, con sus declaraciones de tokens y de precedencia, construye el autómata LALR(1) y escribe un archivo en C con las tablas y `yyparse`, que usa la función `yylex` del programa; con `-v` escribe además un informe del autómata. Abajo, cómo resuelven las precedencias un conflicto desplazar-reducir, y a la derecha un ejemplo de declaraciones.* ([ver el diagrama](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-diagrama-6))

Un fragmento de la gramática de expresiones en bison (`$1`, `$2` y `$3` son los valores de los símbolos del lado derecho; `$$`, el de la cabeza):

```
%token NUM
%left '+' '-'
%left '*' '/'
%right NEG
%%
expr : expr '+' expr   { $$ = $1 + $3; }
     | expr '*' expr   { $$ = $1 * $3; }
     | '-' expr %prec NEG { $$ = -$2; }
     | '(' expr ')'    { $$ = $2; }
     | NUM
     ;
```

Esta gramática es **ambigua** y tendría conflictos sin las líneas `%left` y `%right`, las **declaraciones de precedencia** (*precedence declarations*): se escriben de **menor a mayor** y dan a cada terminal un nivel y una asociatividad. Con un conflicto desplazar-reducir entre el ítem completo $A \to \alpha \bullet$ y el terminal $t$, bison compara la **precedencia de la regla** (la de su último terminal, o la de `%prec`) con la de $t$. Si la de la regla es **mayor**, **reduce**; si es **menor**, **desplaza**; si son **iguales**, decide la asociatividad: `%left` reduce, `%right` desplaza y `%nonassoc` da error de sintaxis. Si la regla o el terminal no tienen precedencia, el conflicto **sigue** y bison lo avisa y desplaza (o, entre dos reducciones, elige la regla que aparece primero).

Con `id + id * id`, en $E \to E + E \bullet$ cuando viene `*`, la regla tiene el nivel de `+`, menor, y se **desplaza**: el producto queda debajo. Con `id + id + id`, los dos niveles coinciden y `%left` reduce: la suma agrupa a la izquierda. `%prec NEG` da al menos unario un nivel propio, el de un terminal que no existe, para que ate más que `*`.

**ceibac no usa esto**: su analizador es de descenso recursivo y Pratt (capítulo 3), que dan mejores mensajes de error y no necesitan generador. Pero la tabla de Ceiba se escribiría con las mismas declaraciones, en el orden de las potencias de enlace del capítulo 3:

```
%right ';'
%nonassoc ASIGNA            /* := */
%right O                    /* || */
%right Y                    /* && */
%nonassoc IGUAL DIST MENOR MENORIG MAYOR MAYORIG
%right CONS                 /* :: */
%left '+' '-' '^'
%left '*' '/' '%'
%right NEG NO               /* prefijos */
```

### El `else` colgante con precedencia

La regla $S \to \text{if c then } S$ tiene como último terminal a `then`, y el terminal en conflicto es `else`. Con

```
%nonassoc THEN
%nonassoc ELSE
```

`ELSE` queda con un nivel **mayor**; la regla es menor y se **desplaza**: el `else` va con el `if` más cercano, la convención usual. Si se invierte el orden, la regla corta gana siempre y un `else` ya no se acepta tras un `then` completo: el lenguaje pierde el `if-else`. Con los dos en el mismo nivel y `%nonassoc`, el analizador da error. El laboratorio explora todo esto.

> **Laboratorio interactivo: Provoca el conflicto del `else` colgante y resuélvelo con una declaración de precedencia**
>
> Parte sin declaraciones: el informe avisa un conflicto desplazar-reducir en el estado 6 y el `else` se une al `if` más cercano por la regla por defecto. Prueba los preajustes o escribe los tuyos (`%left`, `%right` o `%nonassoc`, uno por nivel, de menor a mayor) y mira, para tres entradas, si el analizador las acepta y a qué `if` queda unido el `else`.
>
> Sin declaraciones, el generador avisa «1 conflicto desplazar-reducir» y desplaza (el else va al if más cercano). Prueba cada preajuste: con `then` por debajo de `else` el conflicto desaparece con el mismo resultado; con `else` por debajo, la regla corta gana siempre y el lenguaje deja de aceptar un else en cualquier parte; con el mismo nivel y `%nonassoc` el analizador rechaza el texto. Si declaras solo `else`, la regla no tiene precedencia (su último terminal, `then`, no la tiene) y el conflicto sigue.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html#04-lab-3

### Práctica (en la terminal): El `else` colgante en PLY, un yacc de Python

PLY construye una tabla LALR(1), escribe un informe con los estados y obedece las declaraciones de precedencia. Usa el entorno de la práctica anterior, que ya instaló `ply`.

1. Guarda este programa como `else_ply.py`:

```
import ply.lex as lex
import ply.yacc as yacc

tokens = ("IF", "C", "THEN", "ELSE", "X")
t_IF, t_C, t_THEN, t_ELSE, t_X = "if", "c", "then", "else", "x"
t_ignore = " "

def t_error(t):
    raise SystemExit("carácter inesperado")

lex.lex()

# Quita el comentario de la línea siguiente para declarar la precedencia:
# precedence = (("nonassoc", "THEN"), ("nonassoc", "ELSE"))

def p_si(p):
    "s : IF C THEN s"
    p[0] = ("if", p[4])

def p_si_sino(p):
    "s : IF C THEN s ELSE s"
    p[0] = ("if-else", p[4], p[6])

def p_x(p):
    "s : X"
    p[0] = "x"

def p_error(p):
    print("error de sintaxis")

parser = yacc.yacc(debug=True, write_tables=False, outputdir=".")
print(parser.parse("if c then if c then x else x"))
```

2. Corre el programa y busca la palabra `conflict` en el archivo `parser.out`.

```
# Windows (PowerShell)
entorno\Scripts\python else_ply.py
findstr conflict parser.out

# macOS y Linux
entorno/bin/python else_ply.py
grep conflict parser.out
```

3. Quita el `#` de la línea `precedence`, borra `parser.out` y vuelve a correrlo.

**Qué observar:** la primera vez PLY avisa `WARNING: 1 shift/reduce conflict` y `parser.out` dice, en el estado 6, `! shift/reduce conflict for ELSE resolved as shift`, con las dos acciones: reducir con la regla 1 o desplazar y pasar al estado 7 (los números coinciden con los del capítulo). El resultado, `('if', ('if-else', 'x', 'x'))`, une el `else` al `if` de adentro. Con la precedencia declarada, el aviso desaparece y `parser.out` ya no contiene `conflict`: el mismo resultado, pero ahora por decisión del programador y no por la regla por defecto del generador.

> **Un caso real.** Un operador FTTH (fibra hasta el hogar, *fiber to the home*) de la región escribió un lenguaje pequeño de reglas para su sistema de aprovisionamiento. Con un generador LALR obtuvo una lista larga de conflictos desplazar-reducir. No los silenció uno por uno: leyó el informe, vio que casi todos salían de la falta de precedencia entre `y` y `o`, los resolvió con dos líneas de `%left` y reescribió un `si` sin `sino`. Quedó en cero conflictos, que es la única forma de que un conflicto nuevo se note.

## Más allá de LR: GLR, PEG, combinadores de analizadores y tree-sitter

Estos métodos resuelven lo que LR deja abierto: qué hacer cuando la gramática **no es** LR(1).

- **GLR** (*Generalized LR*, Tomita, 1985) usa la misma tabla, pero ante un conflicto **bifurca**: sigue las dos acciones con una pila compartida en forma de grafo y descarta las ramas que mueren. Si la frase es ambigua, entrega todos los árboles. Admite cualquier gramática libre de contexto, en tiempo cúbico en el peor caso y casi lineal con pocos conflictos. Bison lo ofrece con `%glr-parser`; es el recurso de C++, donde `a * b;` es una declaración o una multiplicación según lo que `a` sea.
- **PEG** (*Parsing Expression Grammar*, Ford, 2004) no es generativa sino una receta de reconocimiento: la **elección ordenada** (`/`) prueba la primera opción y solo si falla, la segunda. Por eso **no puede ser ambigua**, y el análisis *packrat*, con resultados guardados, es lineal. No admite recursión por la izquierda sin trucos, y el orden de las alternativas cambia el lenguaje. CPython la adoptó en la versión 3.9 (PEP 617, *Python Enhancement Proposal*, la propuesta de mejora que lo describe).
- Los **combinadores de analizadores** (*parser combinators*), como `Parsec` en Haskell o `nom` en Rust, arman un analizador componiendo funciones: es descenso recursivo con una biblioteca, con sus mismos límites.
- **tree-sitter** (Max Brunsfeld) genera analizadores incrementales en C, de la familia LR con GLR para los conflictos. Al editar, reutiliza el árbol anterior y reanaliza solo lo cambiado, y se recupera de los errores para seguir dando un árbol. Por eso los editores lo usan para resaltar y navegar el código aunque no compile.

| Método | Cómo decide | Dónde se ve |
|---|---|---|
| Descenso recursivo (y Pratt en ceibac) | Una función por regla | `ceibac`, `gcc`, `clang`, Go |
| LALR(1) | Tabla de estados | `yacc`, `bison`, PostgreSQL |
| GLR | Tabla con bifurcación | `bison %glr-parser`, tree-sitter |
| PEG | Elección ordenada | CPython 3.9 y posteriores |
| Combinadores | Funciones que se componen | `nom`, `Parsec` |

ceibac eligió descenso recursivo y Pratt: un analizador a mano da mensajes que apuntan a la causa, deja que el análisis dependa del contexto y no suma una herramienta a la compilación. LALR es la respuesta cuando la gramática está **fija** y se quiere comprobar mecánicamente que no es ambigua.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Con la tabla SLR de la figura, analiza `id * id`. ¿Cuántos desplazamientos y reducciones hay?

**Pista.** Un `id` desplaza al estado 5; con `*` en la entrada, el estado 5 reduce con la regla 6.

**Solución.** Son 9 pasos: 3 desplazamientos, 5 reducciones ($F \to \mathtt{id}$, $T \to F$, $F \to \mathtt{id}$, $T \to T * F$, $E \to T$) y la aceptación. La pila pasa por `0`, `0 5 id`, `0 3 F`, `0 2 T`, `0 2 T 7 *`, `0 2 T 7 * 5 id`, `0 2 T 7 * 10 F`, `0 2 T`, `0 1 E`.

**Ejercicio 4.2** ★☆☆. Calcula la cerradura de $\{F \to ( \bullet E )\}$. ¿Qué estado de la figura sale?

**Pista.** Después del punto hay una $E$: agrega sus reglas y repite con el primer símbolo de cada ítem nuevo.

**Solución.** Se agregan $E \to \bullet E + T$ y $E \to \bullet T$; después $T \to \bullet T * F$ y $T \to \bullet F$; después $F \to \bullet ( E )$ y $F \to \bullet \mathtt{id}$. Con el ítem inicial son 7: es el estado 4.

**Ejercicio 4.3** ★★☆. Demuestra que «L = R» no es SLR(1): da el estado, los dos ítems, el terminal y el cálculo de FOLLOW. ¿Cómo lo resuelve LALR?

**Pista.** Calcula $\text{FOLLOW}(L)$ y $\text{FOLLOW}(R)$ con $L \to * R$ y $R \to L$.

**Solución.** De $S \to L = R$ sale $= \in \text{FOLLOW}(L)$; de $R \to L$, $\text{FOLLOW}(R) \subseteq \text{FOLLOW}(L)$; de $L \to * R$, $\text{FOLLOW}(L) \subseteq \text{FOLLOW}(R)$. Entonces ambos valen $\{\mathtt{fin}, =\}$. El estado 2 (una $L$ desde el inicial) tiene $S \to L \bullet = R$ y $R \to L \bullet$: con `=`, desplazar o reducir con $R \to L$. Con anticipos, el segundo ítem es $[R \to L \bullet,\ \mathtt{fin}]$ y la celda de `=` solo tiene el desplazamiento. LALR no funde el estado 2 con ningún otro.

**Ejercicio 4.4** ★★☆. En la gramática ambigua $E \to E + E \mid E * E \mid ( E ) \mid \mathtt{id}$, declara `+` por debajo de `*`, ambos `%left`, y analiza `id * id + id` y `id + id * id` en el laboratorio 2. Explica cada árbol con la regla de comparar precedencias. ¿Qué pasa sin declaraciones?

**Pista.** Mira el estado con $E \to E * E \bullet$ y el terminal `+`: ¿qué nivel tiene la regla y cuál el terminal?

**Solución**

`id * id + id`: en $E \to E * E \bullet$ con `+`, la regla tiene el nivel de `*`, mayor, y se reduce: $(\mathtt{id} * \mathtt{id}) + \mathtt{id}$. `id + id * id`: en $E \to E + E \bullet$ con `*`, la regla es menor y se desplaza: $\mathtt{id} + (\mathtt{id} * \mathtt{id})$. Sin declaraciones, el generador desplaza siempre y `id * id + id` se agrupa mal, como $\mathtt{id} * (\mathtt{id} + \mathtt{id})$.

**Ejercicio 4.5** ★★★. Analiza $S \to A\,a \mid b\,A\,c \mid d\,c \mid b\,d\,a$, $A \to d$ con los cuatro métodos. ¿Cuántos estados LR(0) tiene? ¿Es SLR(1)? ¿LALR(1)? Señala los estados en conflicto y los anticipos que los resuelven.

**Pista.** Calcula $\text{FOLLOW}(A)$ y busca los estados con $A \to d \bullet$ junto a otro ítem.

**Solución.** Tiene 11 estados LR(0) y $\text{FOLLOW}(A) = \{a, c\}$. El estado tras leer `d` al inicio tiene $S \to d \bullet c$ y $A \to d \bullet$: SLR desplaza y reduce con `c`. El estado tras `b d` tiene $S \to b\,d \bullet a$ y $A \to d \bullet$: conflicto con `a`. No es SLR(1) (2 conflictos). En LALR (y LR(1), también de 11 estados) los anticipos de $A \to d \bullet$ son $\{a\}$ en el primero y $\{c\}$ en el segundo, distintos del terminal que se desplaza: sin conflictos, es LALR(1).

**Ejercicio 4.6** ★★★. Sea $S \to a\,A\,d \mid b\,B\,d \mid a\,B\,e \mid b\,A\,e$, $A \to c$, $B \to c$. Cambia la gramática, sin cambiar el lenguaje, para que sea LALR(1). ¿Qué se pierde?

**Pista.** $A$ y $B$ derivan lo mismo. ¿Hace falta distinguirlas?

**Solución.** El lenguaje es $\{acd, bcd, ace, bce\}$. Unificar $A$ y $B$ en $X \to c$ da $S \to a\,X\,d \mid b\,X\,d \mid a\,X\,e \mid b\,X\,e$, sin dos reglas que reduzcan el mismo `c`. Se pierde la distinción entre $A$ y $B$ en el árbol; si importa (acciones semánticas distintas), hay que usar LR(1) canónico o GLR, que conservan la gramática original.

## La idea clave

Un analizador ascendente apila los tokens y reduce cuando lo de arriba es el lado derecho de una regla: construye el árbol de las hojas a la raíz y no tiene que adivinar. Un ítem LR(0) marca cuánto de una regla se ha visto; sus conjuntos forman un autómata finito que reconoce los prefijos viables, y el estado de la cima resume toda la pila. SLR reduce con FOLLOW, LR(1) con el anticipo exacto del contexto, y LALR funde los estados de LR(1) con el mismo núcleo para tener el tamaño de LR(0): nunca inventa un conflicto desplazar-reducir, pero puede inventar uno reducir-reducir. Un conflicto es un diagnóstico, casi siempre de ambigüedad, y se resuelve con la gramática, con la precedencia declarada o con otro método.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre desplazar y reducir?**
  Respuesta: Desplazar pasa el siguiente token a la pila; reducir reemplaza el lado derecho de una regla que está en la cima por su cabeza, y arma un nodo del árbol.
- **¿Qué es un ítem LR(0) y qué representa un estado del autómata?**
  Respuesta: Un ítem es una regla con un punto que marca cuánto se ha visto; un estado es el conjunto de ítems que siguen posibles con lo que hay en la pila.
- **¿Cuántos estados tienen LR(0), LALR y LR(1) canónico para la gramática de expresiones?**
  Respuesta: 12, 12 y 22: LALR funde los estados de LR(1) con el mismo núcleo.
- **¿Por qué LALR puede crear un reducir-reducir pero no un desplazar-reducir?**
  Respuesta: Al fundir se unen los anticipos, que solo deciden dónde reducir; desplazar depende del núcleo, igual en todos los estados fundidos.
- **¿Cómo se resuelve un desplazar-reducir con precedencia?**
  Respuesta: Se compara la precedencia de la regla (la de su último terminal) con la del terminal que viene: mayor la regla, reducir; menor, desplazar; igual, decide la asociatividad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de Earley y en qué se diferencia de GLR y de CYK?
   Pista: busca «Earley parser complexity».
2. ¿Cómo hacen bison o menhir la recuperación de errores con el token especial `error`?
   Pista: busca «bison error recovery error token».
3. ¿Qué conserva un árbol de sintaxis concreta (*concrete syntax tree*, CST) que el árbol de sintaxis abstracta (*abstract syntax tree*, AST) descarta, y por qué lo necesitan los formateadores de código?
   Pista: busca «concrete syntax tree vs abstract syntax tree formatter».
4. ¿Qué es una gramática de operadores y el análisis de precedencia de operadores de Floyd, el predecesor de LR?
   Pista: busca «operator precedence grammar Floyd 1963».

## Para saber más

### Para saber más

- [Grammophone](https://mdaines.github.io/grammophone/) · herramienta en el navegador que analiza una gramática y construye sus conjuntos FIRST y FOLLOW y sus tablas LR(0), SLR(1), LALR(1) y LR(1), en inglés
- [PLY (Python Lex-Yacc)](https://github.com/dabeaz/ply) · el yacc de Python que usa la práctica, de David Beazley, en inglés
- [Lark, una biblioteca de análisis para Python](https://lark-parser.readthedocs.io/en/latest/) · LALR(1), Earley y CYK con la misma gramática, en inglés
- [LALR parser en Wikipedia](https://en.wikipedia.org/wiki/LALR_parser) · la construcción y su relación con LR(1), en inglés
- [PEP 617: nuevo analizador PEG para CPython](https://peps.python.org/pep-0617/) · cómo y por qué Python reemplazó su analizador LL(1), en inglés
- [Parsing Expression Grammars (Ford, 2004)](https://pdos.csail.mit.edu/~baford/packrat/popl04/peg-popl04.pdf) · el artículo que define las PEG y el análisis packrat, en inglés
- [tree-sitter](https://tree-sitter.github.io/tree-sitter/) · la biblioteca de análisis incremental de los editores modernos, en inglés
