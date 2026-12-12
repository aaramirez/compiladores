---
titulo: "Análisis sintáctico descendente: LL(1) y descenso recursivo"
curso: "Compiladores"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Análisis sintáctico descendente: LL(1) y descenso recursivo

*Con los tokens en la mano, falta la estructura. El análisis descendente construye el árbol desde la raíz y decide qué regla usar mirando un solo token adelante. Este capítulo lo hace de tres maneras: a mano con una función por no terminal, con una tabla LL(1) que se calcula con los conjuntos FIRST y FOLLOW, y con el análisis de Pratt, que resuelve los operadores con una tabla de potencias sin reescribir la gramática. Demuestra cuándo una gramática es LL(1), por qué la recursión por la izquierda la rompe y cómo se recupera el analizador de un error.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html.

El material de Computación está en proceso de curado: puede tener errores.

## Del token al árbol: derivaciones por la izquierda

> **Imagínalo así.** Armas un mueble siguiendo el manual. La primera página dice «mueble = base + cuerpo + puerta»; la segunda, «base = cuatro patas + tablero». Vas de lo general a lo particular, y en cada paso miras la pieza que sigue en tu pila de piezas para saber qué página abrir: si es una pata, la de las patas. El **análisis descendente** (*top-down parsing*) hace lo mismo: parte del símbolo inicial, la raíz del árbol, y va reemplazando cada no terminal por el lado derecho de una regla, mirando el siguiente token para elegirla.

Una **gramática libre de contexto** (*context-free grammar*, el tema de [gramáticas](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html)) es un conjunto de reglas $A \to \alpha$ con **no terminales** a la izquierda y símbolos de ambos tipos a la derecha. Una **derivación** (*derivation*) es una cadena de reemplazos desde el símbolo inicial. Es **por la izquierda** (*leftmost derivation*) si en cada paso se reemplaza el no terminal más a la izquierda: justo lo que hace un analizador descendente, que va leyendo los tokens de izquierda a derecha.

El capítulo usa la gramática de las expresiones, en la forma que el análisis descendente puede usar:

```
E  → T E′          E′ → + T E′ | ε
T  → F T′          T′ → * F T′ | ε
F  → ( E ) | id
```

*Diagrama: **Una derivación por la izquierda.** Los 11 pasos con que la gramática produce `id + id * id`, con la regla usada en cada uno y, a la derecha, el árbol de derivación. El no terminal más a la izquierda, en rojo, es el que se reemplaza en el paso siguiente. Las hojas, leídas de izquierda a derecha, son los tokens de la entrada, más tres hojas $\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-diagrama-1))

La figura parte de `E` y llega a `id + id * id` sin elegir nunca mal, pero para eso, en cada paso, alguien tuvo que saber qué regla usar. Ese es el problema del análisis descendente, y su solución más simple es mirar **un token adelante** (*lookahead*). La **L** de **LL(1)** es *left-to-right* (se leen los tokens de izquierda a derecha), la segunda **L**, *leftmost* (la derivación es por la izquierda), y el **1** es el único token de anticipo. Un análisis así **no retrocede** jamás: es predictivo, y por eso es tan simple.

## Descenso recursivo: una función por no terminal

> **Imagínalo así.** Cada pregunta de un formulario lleva a otro formulario más pequeño: «¿tiene vehículo?» te manda a una hoja con sus propias preguntas, y al terminar vuelves a donde estabas. La **pila de hojas pendientes** es la que recuerda dónde seguir. El **descenso recursivo** (*recursive descent*) usa el mismo truco: cada no terminal es una función que lee su parte del texto, y la pila de llamadas del lenguaje de programación hace de pila del analizador.

La receta es mecánica. Para cada no terminal se escribe una función. Cada terminal del lado derecho es una llamada a `casa(t)` (*match*), que avanza si el token actual es $t$ y falla si no; cada no terminal, una llamada a su función. Si hay varias reglas, un `if` sobre el token actual elige cuál. Con la gramática de arriba:

```
class Analizador {
  private p = 0;
  constructor(private fichas: Ficha[]) {}
  private get actual() { return this.fichas[this.p]; }
  private error(mensaje: string): never {
    const f = this.actual;
    throw new Error(`Error de sintaxis: ${mensaje} (línea ${f.linea}, columna ${f.columna})`);
  }
  private casa(esperado: string) {        // `id` se casa por clase; los demás, por texto
    const f = this.actual;
    const ok = esperado === 'id' ? f.clase === 'NOMBRE' : f.texto === esperado;
    if (!ok) this.error(`se esperaba «${esperado}»`);
    this.p++;
  }
  E()  { this.T(); this.Ep(); }
  Ep() { if (this.actual.texto === '+') { this.casa('+'); this.T(); this.Ep(); } }   // si no, ε
  T()  { this.F(); this.Tp(); }
  Tp() { if (this.actual.texto === '*') { this.casa('*'); this.F(); this.Tp(); } }
  F()  {
    if (this.actual.texto === '(') { this.casa('('); this.E(); this.casa(')'); }
    else this.casa('id');
  }
}
```

La regla $\varepsilon$ no tiene código: es el `if` que no se cumple. Cuando `Ep` ve cualquier token que no sea `+`, vuelve sin hacer nada, y de eso se encargará quien la llamó (o falla con el token sobrante). Que esto sea correcto es lo que garantiza la sección de la tabla LL(1).

*Diagrama: **Una función por no terminal.** A la izquierda, el código de las cinco funciones. A la derecha, el árbol de llamadas al analizar `id + id`: es el árbol de derivación, nodo por nodo. Cada llamada es un nodo, y `casa` es una hoja.* ([ver el diagrama](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-diagrama-2))

El descenso recursivo se escribe a mano, y por eso es el método de los compiladores reales: `gcc`, `clang`, el compilador de Go y el de Rust, entre otros, tienen analizadores descendentes escritos a mano. Los mensajes de error salen mejores, no hay herramientas intermedias y cada función puede hacer cosas extra, como construir el **árbol de sintaxis abstracta** (*abstract syntax tree*, AST) o mirar más de un token cuando hace falta. `ceibac` lo usa para las construcciones con palabra clave, `let`, `fun`, `if` y `match`, para los patrones y para los tipos; los operadores, que son lo que complica una gramática, los resuelve con el análisis de Pratt de la sección 6.

## Recursión por la izquierda y factorización: preparar la gramática

La gramática que más se escribe primero para las expresiones es $E \to E + T \mid T$. Es clara, y es la que el capítulo 4 usa tal cual. Pero un analizador descendente no la puede usar.

**Teorema 3.1** (la recursión por la izquierda rompe el análisis descendente). Si una gramática tiene una regla $A \to A\alpha$ y una regla $A \to \beta$ distinta, y $\beta$ no deriva $\varepsilon$, no es LL(1).

**Demostración · [Teorema 3.1](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#c3-teo-recizq).** Todo lo que $\beta$ puede empezar también lo puede empezar $A\alpha$, porque $A \Rightarrow \beta$ y entonces $A\alpha \Rightarrow \beta\alpha$: $\text{FIRST}(\beta) \subseteq \text{FIRST}(A\alpha)$, y como $\beta$ no deriva $\varepsilon$, $\text{FIRST}(\beta) \neq \varnothing$. Para cualquier terminal $a$ de $\text{FIRST}(\beta)$, la fila $A$ y la columna $a$ de la tabla recibirían las dos reglas, $A \to A\alpha$ y $A \to \beta$. Una tabla con una celda de dos reglas no es una tabla LL(1). Dicho como programa: la función de $A$ empezaría llamándose a sí misma sin consumir nada, y no terminaría nunca. $\blacksquare$

∎

La solución es reescribir la gramática sin cambiar el lenguaje. Para $A \to A\alpha_1 \mid \dots \mid A\alpha_m \mid \beta_1 \mid \dots \mid \beta_n$ (con ninguna $\beta_j$ que empiece por $A$), se usa un no terminal nuevo $A'$:

$$
A \to \beta_1 A' \mid \dots \mid \beta_n A' \qquad A' \to \alpha_1 A' \mid \dots \mid \alpha_m A' \mid \varepsilon
$$

**Teorema 3.2** (la eliminación de la recursión por la izquierda conserva el lenguaje). Las dos gramáticas generan las mismas cadenas.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#c3-teo-quita).** En la original, toda derivación de $A$ es $A \Rightarrow A\alpha_{i_k} \Rightarrow \dots \Rightarrow A\alpha_{i_1}\cdots\alpha_{i_k}$ ($k$ veces) seguida de $A \Rightarrow \beta_j$, así que $L(A) = (\beta_1 | \dots | \beta_n)(\alpha_1 | \dots | \alpha_m)^*$. En la transformada, $A \Rightarrow \beta_j A' \Rightarrow^* \beta_j \alpha_{i_1} \cdots \alpha_{i_k} A' \Rightarrow \beta_j \alpha_{i_1} \cdots \alpha_{i_k}$ con las mismas $k$ vueltas, por la regla $A' \to \varepsilon$, y el lenguaje es el mismo, $\beta\,\alpha^*$. $\blacksquare$

∎

La recursión por la izquierda puede ser **indirecta** ($S \to Aa$, $A \to Sd$): se elimina ordenando los no terminales y sustituyendo los ciclos hasta dejar solo la inmediata (el algoritmo 4.19 del libro del dragón). En el laboratorio, `S → A a | b` y `A → A c | S d | e` se vuelve `A → b d A′ | e A′` y `A′ → c A′ | a d A′ | ε`.

El precio está en el árbol. El árbol de `id + id + id` con $E \to E + T$ crece a la izquierda, refleja $(\mathtt{id} + \mathtt{id}) + \mathtt{id}$; con la gramática transformada crece a la derecha, y la **asociatividad** (*associativity*: cómo se agrupa `a - b - c`) por la izquierda ya no se ve en la forma. Hay que reponerla en las acciones de cada función, acumulando el resultado en un bucle, y eso es una de las razones por las que los operadores se tratan aparte, con Pratt.

*Diagrama: **Preparar la gramática.** Arriba, quitar la recursión por la izquierda de $E \to E + T \mid T$ y los dos árboles de `id + id + id`: el de antes crece hacia la izquierda y el de después hacia la derecha. Abajo, la factorización por la izquierda de las dos reglas del `if`, y el conflicto del `else` colgante que ninguna transformación quita.* ([ver el diagrama](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-diagrama-3))

El segundo problema es de **prefijo común**. Con $S \to \texttt{if } c \texttt{ then } S \mid \texttt{if } c \texttt{ then } S \texttt{ else } S$ el analizador ve `if` y no sabe qué regla usar, aunque mire un token. La **factorización por la izquierda** (*left factoring*) saca el prefijo común: $A \to \alpha\beta_1 \mid \alpha\beta_2$ se vuelve $A \to \alpha A'$ y $A' \to \beta_1 \mid \beta_2$. Conserva el lenguaje por lo evidente: $\alpha(\beta_1 | \beta_2) = \alpha\beta_1 | \alpha\beta_2$. Con el `if`, queda $S \to \texttt{if } c \texttt{ then } S\ S' \mid x$ y $S' \to \texttt{else } S \mid \varepsilon$.

Y aquí aparece algo que la factorización no puede arreglar: el `else` está en $\text{FIRST}(S')$ (los terminales con que puede empezar $S'$) y, como $S'$ puede desaparecer, también en $\text{FOLLOW}(S')$ (los que pueden venir justo después), porque un `if` puede estar dentro de otro. La celda $M[S', \texttt{else}]$ tiene dos reglas. Es el **`else` colgante** (*dangling else*), una ambigüedad del lenguaje, no del método, y el [capítulo de sintaxis de Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html) ya la mostraba. Hay que elegir a mano: o se prefiere la regla que consume el `else` (el `else` va con el `if` más cercano), o se exige que el `if` siempre lleve `else`, como Ceiba, que responde `Error de sintaxis: en Ceiba el «if» siempre lleva «else» (línea N)` si falta.

## Conjuntos FIRST y FOLLOW

Para elegir la regla hay que saber con qué token puede empezar cada lado derecho. Eso es $\text{FIRST}$, y cuando el lado derecho puede desaparecer, hay que saber qué token puede venir **después**: es $\text{FOLLOW}$.

**Definición 3.3** (anulable, FIRST y FOLLOW). Un símbolo $X$ es **anulable** (*nullable*) si $X \Rightarrow^* \varepsilon$. $\text{FIRST}(\alpha)$ es el conjunto de terminales con que puede empezar una cadena derivada de $\alpha$. $\text{FOLLOW}(A)$ es el conjunto de terminales que pueden aparecer **justo después** de $A$ en alguna forma sentencial, con `$` (el fin de la entrada, que en las fórmulas se escribe $\mathrm{fin}$) en el de $S$.

Se calculan con un punto fijo. Primero, $A$ es anulable si tiene una regla cuyo lado derecho son solo anulables. $\text{FIRST}(A)$ incluye $\text{FIRST}(X_1)$ de cada regla $A \to X_1 X_2 \cdots$, y $\text{FIRST}(X_2)$ si $X_1$ es anulable, y así hasta el primero que no lo es. Para $\text{FOLLOW}$, en una regla $A \to \alpha B \beta$: $\text{FOLLOW}(B)$ incluye $\text{FIRST}(\beta)$, y, si $\beta$ es anulable o vacía, también $\text{FOLLOW}(A)$. Se repite hasta que nada cambie.

**Teorema 3.4** (el cálculo de FIRST y FOLLOW termina y es correcto). El algoritmo que aplica las reglas anteriores hasta que ningún conjunto crece termina, y los conjuntos finales son exactamente los de la definición.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#c3-teo-punto-fijo).** **Terminación**: cada paso solo agrega elementos, y cada conjunto está contenido en los terminales de la gramática, un conjunto finito; el número de agregados posibles es a lo más $|N| \cdot |T|$ y cada pasada sin cambios termina el algoritmo. **Seguridad**: cada elemento que se agrega está justificado por una derivación. Por inducción, un terminal $a$ agregado a $\text{FIRST}(A)$ por la regla $A \to X_1 \cdots X_k$ viene de un $\text{FIRST}(X_i)$ con $X_1 \cdots X_{i-1}$ anulables, luego $A \Rightarrow^* X_i \cdots \Rightarrow^* a \cdots$. Lo mismo vale para $\text{FOLLOW}$. **Completitud**: si $a \in \text{FIRST}(A)$ por una derivación de $k$ pasos, a la $k$-ésima pasada el algoritmo ya lo agregó (inducción sobre $k$); y análogamente en $\text{FOLLOW}$ con la derivación que pone $a$ junto a $B$. $\blacksquare$

∎

Para la gramática de este capítulo salen estos conjuntos, con $E'$ y $T'$ anulables:

|  | anulable | FIRST | FOLLOW |
|---|---|---|---|
| $E$ | no | $\{\texttt{(}, \texttt{id}\}$ | $\{ \mathrm{fin}, \texttt{)}\}$ |
| $E'$ | sí | $\{+\}$ | $\{ \mathrm{fin}, \texttt{)}\}$ |
| $T$ | no | $\{\texttt{(}, \texttt{id}\}$ | $\{+, \mathrm{fin}, \texttt{)}\}$ |
| $T'$ | sí | $\{*\}$ | $\{+, \mathrm{fin}, \texttt{)}\}$ |
| $F$ | no | $\{\texttt{(}, \texttt{id}\}$ | $\{*, +, \mathrm{fin}, \texttt{)}\}$ |

## La tabla LL(1) y sus conflictos

La **tabla LL(1)** $M[A, a]$ dice qué regla usar cuando la cima de la pila es $A$ y el token actual $a$. Se llena así: para cada regla $A \to \alpha$, se pone la regla en la columna de cada terminal de $\text{FIRST}(\alpha)$ y, si $\alpha$ es anulable, también en la de cada terminal de $\text{FOLLOW}(A)$. Una celda vacía es un error.

*Diagrama: **FIRST, FOLLOW y la tabla.** A la izquierda, los conjuntos de la gramática. A la derecha, la tabla $M[A, a]$: 13 de las 30 celdas tienen una regla y ninguna tiene dos. Abajo, cómo se llena.* ([ver el diagrama](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-diagrama-4))

**Teorema 3.5** (caracterización de LL(1)). Una gramática es LL(1) si y solo si, para cada par de reglas distintas $A \to \alpha \mid \beta$: (1) $\text{FIRST}(\alpha) \cap \text{FIRST}(\beta) = \varnothing$; (2) a lo más una de las dos es anulable; y (3) si $\beta$ es anulable, $\text{FIRST}(\alpha) \cap \text{FOLLOW}(A) = \varnothing$.

**Demostración · [Teorema 3.5](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#c3-teo-ll1).** Una gramática es LL(1) si y solo si la tabla no tiene celdas con dos reglas. Una celda $M[A, a]$ recibe $A \to \alpha$ si $a \in \text{FIRST}(\alpha)$ o ($\alpha$ anulable y $a \in \text{FOLLOW}(A)$), y recibe $A \to \beta$ de la misma manera. Hay conflicto en la celda si y solo si ocurre alguno de estos casos: ambas por FIRST ($a \in \text{FIRST}(\alpha) \cap \text{FIRST}(\beta)$: condición 1); ambas por FOLLOW ($\alpha$ y $\beta$ anulables y $a \in \text{FOLLOW}(A)$, que existe si $A$ es alcanzable: condición 2); o una por FIRST y otra por FOLLOW ($\beta$ anulable y $a \in \text{FIRST}(\alpha) \cap \text{FOLLOW}(A)$: condición 3). Que el analizador sea correcto cuando no hay conflicto se sigue de que, en cada paso, la pila contiene lo que falta de la derivación por la izquierda: si la tabla da una sola regla, la derivación no tiene alternativa. $\blacksquare$

∎

Con el $E \to E + T \mid T$ de la sección anterior, la tabla tiene cuatro celdas con conflicto FIRST/FIRST, $M[E, \texttt{(}]$, $M[E, \texttt{id}]$, $M[T, \texttt{(}]$ y $M[T, \texttt{id}]$, y es exactamente lo que dice el teorema de la recursión por la izquierda. El laboratorio muestra las dos gramáticas y pinta de rojo los conflictos; también ofrece los dos botones que aplican las transformaciones y muestran en qué se convierte la gramática.

> **Laboratorio interactivo: Escribe una gramática y mira los conjuntos FIRST y FOLLOW y la tabla LL(1), con los conflictos en rojo**
>
> Elige una gramática del menú o escribe la tuya, una regla por línea. La primera es la recursiva por la izquierda, con sus cuatro conflictos en rojo. Pulsa «Quitar la recursión por la izquierda» o «Factorizar por la izquierda» y mira en qué se convierte. Prueba también el `if` con `else` opcional, cuyo conflicto no desaparece, y la recursión indirecta.
>
> Empieza con la gramática de expresiones recursiva por la izquierda: la tabla tiene conflictos rojos en las columnas «(» e «id». Pulsa «Quitar la recursión por la izquierda» y los conflictos desaparecen. Después prueba el `if` con `else` opcional: «Factorizar por la izquierda» elimina el conflicto de los dos `if`, pero queda uno, el del `else` colgante, que ninguna transformación mecánica quita (hay que decidir a qué `if` se une). Cada celda en rojo es un lugar donde el analizador tendría que adivinar.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-lab-1

### El analizador de pila

Con la tabla, el analizador no necesita recursión: usa una **pila** explícita. Empieza con `$` y el símbolo inicial. Mientras la pila no esté vacía: si la cima es un terminal y es el token actual, se saca y se avanza; si es un no terminal $A$, se busca $M[A, a]$ y se reemplaza $A$ por el lado derecho de la regla, con el primer símbolo en la cima. Si la cima es `$` y el token es `$`, se acepta.

*Diagrama: **La traza completa.** El analizador LL(1) sobre `id + id * id`: 17 acciones, 11 expansiones, 5 coincidencias y la aceptación. La pila crece cuando se expande un no terminal y se vacía al casar terminales; cada expansión dice qué celda de la tabla usó.* ([ver el diagrama](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-diagrama-5))

El analizador de pila y el descenso recursivo son lo mismo: en uno la pila es explícita, en el otro es la del lenguaje. La tabla se puede calcular con un programa, y el programa es corto; es lo que hace la práctica.

> **Laboratorio interactivo: El analizador LL(1) con su pila: avanza token por token sobre una expresión de Ceiba**
>
> Avanza con Paso, Atrás o Todo y mira la pila, la entrada, el árbol que se va armando y la celda de la tabla que se usó. Elige la gramática ampliada, con resta, división y resto, y los ejemplos con error, como `a + * b` o `(a + b`. Marca el modo pánico y mira cómo sigue el análisis.
>
> El analizador mira solo la cima de la pila y el token que viene. Si la cima es un no terminal, la tabla dice qué regla poner en su lugar; si es un terminal, tiene que coincidir con el token. Prueba `n % d == 0` con la gramática ampliada: `==` no está en el lenguaje de estas expresiones y el analizador se detiene con un mensaje que lista lo que esperaba. Marca «modo pánico» y mira cómo se salta tokens hasta uno que pueda seguir: es la técnica de FOLLOW como conjunto de sincronización.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-lab-2

### Práctica (en la terminal): Calcula FIRST, FOLLOW y la tabla LL(1) con un programa propio

Vas a escribir en Python un calculador de FIRST, FOLLOW y de la tabla de la gramática de expresiones, primero con la recursión por la izquierda y después sin ella. Solo se necesita Python 3.8 o más reciente, sin instalar nada.

1. Guarda este programa como `ll1.py`:

```
reglas = [
    ("E", ["E", "+", "T"]), ("E", ["T"]),
    ("T", ["T", "*", "F"]), ("T", ["F"]),
    ("F", ["(", "E", ")"]), ("F", ["id"]),
]
nts = {a for a, _ in reglas}

first = {a: set() for a in nts}
anulable = set()
cambio = True
while cambio:
    cambio = False
    for a, cuerpo in reglas:
        antes = (len(first[a]), a in anulable)
        todos = True
        for x in cuerpo:
            if x in nts:
                first[a] |= first[x]
                if x not in anulable:
                    todos = False
                    break
            else:
                first[a].add(x)
                todos = False
                break
        if todos:
            anulable.add(a)
        if (len(first[a]), a in anulable) != antes:
            cambio = True

follow = {a: set() for a in nts}
follow["E"].add("$")
cambio = True
while cambio:
    cambio = False
    for a, cuerpo in reglas:
        for i, x in enumerate(cuerpo):
            if x not in nts:
                continue
            antes = len(follow[x])
            resto_anulable = True
            for y in cuerpo[i + 1:]:
                if y in nts:
                    follow[x] |= first[y]
                    if y not in anulable:
                        resto_anulable = False
                        break
                else:
                    follow[x].add(y)
                    resto_anulable = False
                    break
            if resto_anulable:
                follow[x] |= follow[a]
            if len(follow[x]) != antes:
                cambio = True

def primero_cuerpo(cuerpo):
    s = set()
    for x in cuerpo:
        if x in nts:
            s |= first[x]
            if x not in anulable:
                return s, False
        else:
            s.add(x)
            return s, False
    return s, True

tabla = {}
for n, (a, cuerpo) in enumerate(reglas, 1):
    f, anul = primero_cuerpo(cuerpo)
    for t in f | (follow[a] if anul else set()):
        tabla.setdefault((a, t), []).append(n)

for a in sorted(nts):
    print(a, "FIRST", sorted(first[a]), "FOLLOW", sorted(follow[a]))
conflictos = {k: v for k, v in tabla.items() if len(v) > 1}
print("celdas:", len(tabla), "conflictos:", len(conflictos))
for k, v in sorted(conflictos.items()):
    print("M[%s, %s] = reglas %s" % (k[0], k[1], v))
print("es LL(1):", not conflictos)
```

2. Corre el programa.

```
# Windows (PowerShell)
python ll1.py

# macOS y Linux
python3 ll1.py
```

3. Cambia la lista `reglas` por la gramática transformada y vuelve a correrlo (una regla con lista vacía es $\varepsilon$; `Ep` y `Tp` son $E'$ y $T'$):

```
reglas = [
    ("E", ["T", "Ep"]), ("Ep", ["+", "T", "Ep"]), ("Ep", []),
    ("T", ["F", "Tp"]), ("Tp", ["*", "F", "Tp"]), ("Tp", []),
    ("F", ["(", "E", ")"]), ("F", ["id"]),
]
```

**Qué observar:** con la gramática recursiva por la izquierda el programa informa 4 conflictos, `M[E, (]`, `M[E, id]`, `M[T, (]` y `M[T, id]`, y termina con `es LL(1): False`. Con la transformada, los conjuntos son los de la tabla del capítulo (por ejemplo `Ep FIRST ['+'] FOLLOW ['$', ')']`), la tabla tiene 13 celdas y ninguna con dos reglas: `es LL(1): True`.

## El análisis de Pratt: precedencia de operadores sin reescribir la gramática

Con la gramática de arriba, cada nivel de precedencia es un no terminal y una función: `E` para la suma, `T` para el producto, `F` para los átomos. Ceiba tiene diez niveles de operadores, de `;` a la aplicación, y escribir diez funciones casi idénticas es lo que la técnica de **Pratt** (*Pratt parsing*, o *top-down operator precedence*, de Vaughan Pratt, 1973) evita. Se reemplaza la cascada por **una función** y **una tabla**.

> **Imagínalo así.** Dos personas jalan un mismo objeto con cuerdas: el que jala más fuerte se lo queda. En una expresión, cada operador es una cuerda con su **potencia de enlace** (*binding power*): en `2 + 3 * 4`, el `3` está entre dos operadores, y se lo queda el que lo jala más fuerte, el `*`. Si empatan, decide la asociatividad.

Cada operador tiene una potencia izquierda y una derecha. Los de Ceiba, de menor a mayor: `;` 20, `:=` 30, `||` 40, `&&` 50, las comparaciones 60, `::` 70, `+ - ^` 80, `* / %` 90, los prefijos (`not`, `-`) 100 y la aplicación de función 110. Un operador asociativo por la izquierda tiene la potencia derecha igual a la izquierda; uno asociativo por la derecha (`;`, `||`, `&&`, `::`) la tiene **una menos**, así que un operador igual que viene después queda dentro; y los no asociativos (`:=` y las comparaciones) se rechazan si se encadenan: las comparaciones, con `Error de sintaxis: los operadores de comparación no se encadenan: usa &&`, y `:=`, con `Error de sintaxis: el operador := no se encadena: usa paréntesis`.

La función cabe en doce líneas, y es la de `ceibac`, sin las construcciones con palabra clave:

```
const POTENCIA: Record<string, number> = { '+': 80, '-': 80, '*': 90, '/': 90, '%': 90 /* … */ };
const ASOC_DERECHA = new Set([';', '||', '&&', '::']);

function parseBp(minBp: number): Expr {
  let izq = nud();                                  // un operando o un prefijo
  for (;;) {
    const t = actual();
    if (t.clase !== 'SIMBOLO' || POTENCIA[t.texto] === undefined) break;
    const lbp = POTENCIA[t.texto];
    if (lbp <= minBp) break;                        // el que me llamó se lo queda
    avanza();
    const rbp = ASOC_DERECHA.has(t.texto) ? lbp - 1 : lbp;
    izq = { op: t.texto, izq, der: parseBp(rbp) };
  }
  return izq;
}
```

*Diagrama: **Pratt en marcha.** A la izquierda, la escalera de potencias de enlace de Ceiba. A la derecha, la traza de `1 - 2 * 3 - 4`: cada llamada a `parseBp` con su potencia mínima, qué operador ve, si lo consume o se detiene, y el árbol final, que vale $-9$.* ([ver el diagrama](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-diagrama-6))

La traza de la figura es el mejor argumento. `parseBp(0)` toma el `1`; ve `-` (80 > 0), lo consume y llama a `parseBp(80)` para el operando derecho; este toma el `2`, ve `*` (90 > 80), lo consume y llama a `parseBp(90)`, que toma el `3` y se detiene ante el segundo `-` (80 ≤ 90). Devuelve `2 * 3`; de vuelta en `parseBp(80)`, el segundo `-` también se detiene (80 ≤ 80). El nivel superior arma `1 - (2 * 3)`, consume el segundo `-` y arma `(1 - (2 * 3)) - 4`: 7 nodos, altura 4, valor $-9$.

**Lema 3.6** (corrección del análisis de Pratt). Sea $t = a_0\, o_1\, a_1 \cdots o_n\, a_n$ una secuencia de operandos y operadores infijos. `parseBp(m)` consume el tramo hasta el primer operador $o_j$ con potencia izquierda $\le m$, y devuelve el árbol en que el operando derecho de cada operador $o$ es la secuencia más larga que le sigue cuyos operadores tienen todos potencia izquierda **mayor** que la potencia derecha de $o$.

**Demostración · [Lema 3.6](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#c3-lema-pratt).** Por inducción sobre el número de operadores del tramo. Sin operadores devuelve $a_0$. Con operadores, el bucle toma $a_0$ y mira $o_1$. Si $\text{lbp}(o_1) \le m$, el tramo termina ahí. Si no, lo consume y llama a `parseBp` con la potencia derecha de $o_1$. Por hipótesis de inducción (el tramo tiene menos operadores), esa llamada devuelve el operando derecho que dice el lema: lo más largo que sigue con potencias mayores que la derecha de $o_1$. De vuelta, el árbol es $(a_0\ o_1\ R)$, y el siguiente operador $o'$ no se absorbió, es decir, $\text{lbp}(o') \le \text{rbp}(o_1)$. Entonces $o'$ **no** pertenece al operando derecho de $o_1$, sino que toma como operando izquierdo todo lo anterior, que es lo que hace el bucle al repetir con `izq` ya armado. Para operadores iguales, la asociatividad sale de la potencia derecha: si es igual a la izquierda, el operador siguiente igual no la supera y se detiene (asociativo por la izquierda: $1-2-3 = (1-2)-3 = -4$); si es una menos, la supera y queda dentro (por la derecha). $\blacksquare$

∎

Un ejemplo del efecto de la tabla: con `-` a 80, `1 - 2 * 3 - 4` vale $-9$; si `-` sube a 95, el `-` se une antes que el `*` y sale $(1-2)*(3-4) = 1$, con 7 nodos y altura 3. Si la resta fuera asociativa por la derecha, saldría $1 - (2*3 - 4) = -1$. El laboratorio permite cambiar esas potencias, que son la gramática entera:

> **Laboratorio interactivo: El análisis de Pratt: cambia la potencia de enlace de un operador y mira cómo se reorganiza el árbol**
>
> Escribe una expresión o elige un ejemplo, y mira el árbol, la forma con paréntesis y el valor. Elige una variante de la tabla («`-` asocia a la derecha», «`-` ata más que `*`»…) o cambia la potencia y la asociatividad (izquierda, derecha, no asociativo) de cada operador, y mira cómo cambia el árbol. El laboratorio lo compara con la tabla del curso.
>
> Cada operador tiene una potencia de enlace: el analizador sigue leyendo operandos hacia la derecha mientras el siguiente operador ate más que el que está abierto. Con la tabla del curso, `1 - 2 * 3 - 4` vale −9. Sube el `-` a 95: ata más que `*` y el árbol cambia (vale 1). Pon el `-` a la derecha: agrupa como `1 - ((2 * 3) - 4)` y vale −1. Los operadores marcados «no» (comparaciones y `:=`) no se encadenan: `1 < 2 < 3` es un error. Todo esto lo hace el `analizar` de ceibac, sin tocar la gramática.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#03-lab-3

### Práctica (en la terminal): Mira el árbol que arma el analizador de Python para tres expresiones

El analizador sintáctico de Python es público y se puede inspeccionar con el módulo `ast`, sin instalar nada. Necesitas Python 3.9 o más reciente.

1. Guarda este programa como `arbol.py`:

```
import ast
for src in ["1 - 2 * 3 - 4", "2 ** 3 ** 2", "1 < 2 < 3"]:
    print(src)
    print(ast.dump(ast.parse(src, mode="eval").body))
```

2. Córrelo.

```
# Windows (PowerShell)
python arbol.py

# macOS y Linux
python3 arbol.py
```

**Qué observar:** para `1 - 2 * 3 - 4` el árbol es `BinOp(left=BinOp(left=Constant(value=1), op=Sub(), right=BinOp(left=Constant(value=2), op=Mult(), right=Constant(value=3))), op=Sub(), right=Constant(value=4))`: el mismo `(1 - (2 * 3)) - 4` de la traza, con la resta asociada por la izquierda. Con `2 ** 3 ** 2` el `**` es asociativo por la derecha: `Pow` con el 2 a la izquierda y otro `Pow` a la derecha. Con `1 < 2 < 3`, Python **no** arma un árbol binario: una sola `Compare` con dos operadores. Ceiba hace otra cosa: rechaza la cadena con `Error de sintaxis: los operadores de comparación no se encadenan: usa &&`.

## Recuperación de errores: modo pánico y tokens de sincronización

Un analizador que se detiene en el primer error obliga a corregir y volver a correr por cada falla. Para mostrar **varios** errores de una vez, hay que seguir después del primero, sin inventar errores que no existen.

> **Imagínalo así.** Estás leyendo en voz alta y te trabas en una frase rara. No te quedas callado: saltas palabras hasta encontrar un punto o una coma y retomas desde ahí. El **modo pánico** (*panic mode*) hace lo mismo: ante un error, descarta tokens hasta uno que sirva de punto de reanudación, un **token de sincronización** (*synchronizing token*), y continúa.

El analizador LL(1) usa $\text{FOLLOW}$ como conjunto de sincronización. Cuando la cima es un no terminal $A$ y la celda $M[A, a]$ está vacía: si $a \in \text{FOLLOW}(A)$ se **saca** $A$ de la pila (se supone que $A$ está ausente y $a$ es lo que sigue) y se sigue; si no, se **salta** $a$. Y si la cima es un terminal que no coincide con el token, se saca el terminal de la pila, como si lo hubiera visto. Con `id + * id ) id`, la gramática de expresiones recupera con tres errores: el `*` sobrante (la celda $M[T, *]$ está vacía y `*` no está en $\text{FOLLOW}(T)$, así que se salta), el `)` que no abre y el `id` final, que sobran cuando la pila solo tiene `$`.

**Teorema 3.7** (el modo pánico termina). Para una gramática LL(1), el analizador con modo pánico consume toda la entrada y se detiene en a lo más un número finito de pasos: no entra en ciclos.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html#c3-teo-panico).** Hay tres clases de pasos. Los que **consumen un token** (casar o saltar) reducen la entrada restante, que es finita. Los que **sacan un símbolo sin consumir** (sincronizar, o expandir con $\varepsilon$) reducen la pila. Los que **expanden** un no terminal agregan símbolos, pero solo un número finito de veces seguidas: una cadena de expansiones sin consumir un token sería $A_0 \Rightarrow A_1 \cdots \Rightarrow A_0 \cdots$, es decir, una recursión por la izquierda, que una gramática LL(1) no tiene (teorema de la sección 3, que se prueba igual para la indirecta). Entre dos pasos que consumen un token hay entonces a lo más $|N|$ expansiones más las sacadas de la pila, y el total de pasos es finito. $\blacksquare$

∎

El descenso recursivo hace lo mismo con una función: cada función conoce su $\text{FOLLOW}$ y, ante un error, avanza hasta un token que lo cumpla. Los compiladores de producción agregan tokens de sincronización conocidos, como `;` o `}`, que cierran una declaración. Aquí `ceibac` se detiene en el primer error, con mensajes que dicen qué esperaba y qué encontró.

> **Un caso real.** Un operador FTTH (fibra hasta el hogar, *fiber to the home*) de la región escribió a mano un analizador para su lenguaje de reglas de aprovisionamiento. Al principio se detenía en el primer error, y quien escribía una regla de veinte líneas tenía que corregir de a una. Agregó recuperación: ante un error, avanzar hasta el `;` siguiente y seguir. Fue una mejora enorme, hasta que apareció un error en cascada: una llave faltante hacía fallar todo lo que seguía. La regla que fijó se parece a la de los tokens de sincronización: informar solo el primer error por declaración y reanudar en el comienzo de la siguiente.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Escribe la derivación por la izquierda de `id * id` con la gramática del capítulo.

**Pista.** Reemplaza siempre el no terminal más a la izquierda y mira cuál regla produce el token que falta.

**Solución.** $E \Rightarrow T E' \Rightarrow F T' E' \Rightarrow \mathtt{id}\, T' E' \Rightarrow \mathtt{id} * F T' E' \Rightarrow \mathtt{id} * \mathtt{id}\, T' E' \Rightarrow \mathtt{id} * \mathtt{id}\, E' \Rightarrow \mathtt{id} * \mathtt{id}$. Son 7 pasos; los dos últimos usan $T' \to \varepsilon$ y $E' \to \varepsilon$.

**Ejercicio 3.2** ★☆☆. Calcula $\text{FIRST}$ y $\text{FOLLOW}$ de $S \to a S b \mid \varepsilon$.

**Pista.** $S$ es anulable, así que $\text{FOLLOW}(S)$ incluye `$` y lo que sigue a $S$ en $aSb$.

**Solución.** $\text{FIRST}(S) = \{a\}$ y $S$ es anulable. $\text{FOLLOW}(S) = \{ \mathrm{fin}, b\}$: `$` por ser el símbolo inicial y $b$ porque sigue a $S$ en $a S b$. La tabla tiene $M[S, a] = S \to aSb$ y $M[S, b] = M[S, \mathrm{fin}] = S \to \varepsilon$: es LL(1).

**Ejercicio 3.3** ★★☆. Analiza `id * id` con la tabla del capítulo. ¿Cuántas acciones hay y cuántas de ellas son expansiones?

**Pista.** Cada token se casa una vez; cada expansión usa una celda de la tabla; al final hay una aceptación.

**Solución.** La pila pasa por `E $`, `T E′ $`, `F T′ E′ $`, `id T′ E′ $`, `T′ E′ $` (tras casar `id`), `* F T′ E′ $`, `F T′ E′ $` (tras casar `*`), `id T′ E′ $`, `T′ E′ $` (tras casar `id`), `E′ $`, `$`. Son 3 casamientos, 7 expansiones ($E$, $T$, $F$, $T'$ con `*`, $F$, $T'$ con $\varepsilon$ y $E'$ con $\varepsilon$) y la aceptación: 11 acciones.

**Ejercicio 3.4** ★★☆. Elimina la recursión por la izquierda de $A \to A c \mid A a d \mid b \mid e$ y calcula $\text{FIRST}(A')$.

**Pista.** Las alternativas $\alpha$ son $c$ y $ad$; las $\beta$ son $b$ y $e$.

**Solución.** $A \to b A' \mid e A'$ y $A' \to c A' \mid a d A' \mid \varepsilon$. $\text{FIRST}(A') = \{c, a\}$ y es anulable. El lenguaje es $(b|e)(c|ad)^*$ en las dos gramáticas.

**Ejercicio 3.5** ★★★. Con Pratt y las potencias de Ceiba, ¿cómo se agrupa `a :: b :: c`? ¿Y `x := y := z`? Justifica con las potencias.

**Pista**

`::` es asociativo por la derecha con potencia izquierda 70; `:=` no es asociativo, con 30.

**Solución**

`::` tiene potencia izquierda 70 y derecha 69. Tras `a`, `parseBp(0)` consume el primer `::` y llama a `parseBp(69)`; este toma `b`, ve el segundo `::` (70 > 69), lo consume: `a :: (b :: c)`. Para `x := y := z`, `:=` no es asociativo: tras armar `x := y` el analizador ve otro `:=` con la misma potencia 30 y responde `Error de sintaxis: el operador := no se encadena: usa paréntesis`.

**Ejercicio 3.6** ★★★. Demuestra que si una gramática tiene dos reglas $A \to \alpha \mid \beta$ con $\alpha$ y $\beta$ anulables, no es LL(1).

**Pista.** Usa la caracterización con FOLLOW: ¿qué terminales ponen las dos reglas en la tabla?

**Solución.** Si $\alpha$ y $\beta$ son anulables, las dos reglas se ponen en la columna de cada terminal $a \in \text{FOLLOW}(A)$ (condición 2). Como $A$ es alcanzable, $\text{FOLLOW}(A)$ no está vacío (al menos tiene `$` o algún terminal), y la celda $M[A, a]$ recibe dos reglas. Por el teorema de caracterización, la gramática no es LL(1). Dicho de otro modo: ante el siguiente token, el analizador no podría decidir cuál de las dos formas de desaparecer elegir.

## La idea clave

Mirar un token adelante para decidir qué regla usar: el analizador más simple que se puede escribir a mano. Es una función por no terminal (o, igual, una pila y una tabla) y funciona sin retroceder cuando la gramática es LL(1): los conjuntos FIRST de las alternativas no se cruzan y, si una puede desaparecer, tampoco con FOLLOW. La recursión por la izquierda y los prefijos comunes lo impiden, y se quitan reescribiendo; el `else` colgante no, porque es una ambigüedad. Los operadores se resuelven mejor con una tabla de potencias de enlace y una sola función, la de Pratt, y los errores se sobrellevan descartando tokens hasta uno de FOLLOW.

## Pruébate

### Pruébate

- **¿Qué significan las dos L y el 1 de LL(1)?**
  Respuesta: Los tokens se leen de izquierda a derecha, la derivación es por la izquierda y se mira un solo token de anticipo.
- **¿Por qué una gramática con $E \to E + T$ no es LL(1)?**
  Respuesta: La regla recursiva empieza con lo mismo que las demás reglas de $E$: la celda de la tabla recibe dos reglas, y la función se llamaría a sí misma sin consumir nada.
- **¿Cuándo una regla de lado derecho anulable va en la tabla?**
  Respuesta: En las columnas de FOLLOW del no terminal de su lado izquierdo, además de las de su FIRST.
- **¿Por qué hace falta una potencia derecha distinta de la izquierda en los operadores asociativos por la derecha?**
  Respuesta: Con una menos, el operador igual que viene después sí supera la potencia y queda dentro del operando derecho.
- **¿Qué hace el modo pánico cuando la celda de la tabla está vacía?**
  Respuesta: Si el token está en FOLLOW del no terminal de la cima, lo saca de la pila y sigue; si no, salta el token.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un analizador LL(k) y por qué ANTLR (*ANother Tool for Language Recognition*) usa LL(*) con anticipo adaptable?
   Pista: busca «ANTLR ALL(*) adaptive LL parsing».
2. ¿Qué es el análisis con derivadas y cómo reconoce una gramática libre de contexto derivando como Brzozowski con las expresiones regulares?
   Pista: busca «parsing with derivatives Might Darais Spiewak».
3. ¿Qué es el análisis GLL (*Generalized LL*) y cómo mantiene todas las derivaciones posibles de una gramática ambigua sin retroceder?
   Pista: busca «GLL parsing Scott Johnstone».
4. ¿Cómo se generan entradas válidas a partir de una gramática para probar un analizador (*grammar-based fuzzing*)?
   Pista: busca «grammar-based fuzzing context-free grammar test generation».
5. ¿Qué es la reparación de errores local de los compiladores, como la de Rust o la de clang con sugerencias («quisiste decir…»)?
   Pista: busca «error recovery recursive descent fix-it».

## Para saber más

### Para saber más

- [Simple but Powerful Pratt Parsing (matklad)](https://matklad.github.io/2020/04/13/simple-but-powerful-pratt-parsing.html) · el análisis de Pratt con potencias de enlace izquierda y derecha, en Rust, en inglés
- [Top-Down operator precedence parsing (Eli Bendersky)](https://eli.thegreenplace.net/2010/01/02/top-down-operator-precedence-parsing) · el artículo de Pratt de 1973 explicado paso a paso en Python, en inglés
- [LL parser en Wikipedia](https://en.wikipedia.org/wiki/LL_parser) · la tabla, FIRST, FOLLOW y los conflictos, en inglés
- [Operator-precedence parser en Wikipedia](https://en.wikipedia.org/wiki/Operator-precedence_parser) · las variantes: Pratt, Dijkstra (shunting yard) y escalada de precedencia, en inglés
- [Grammophone](https://mdaines.github.io/grammophone/) · herramienta en el navegador que calcula FIRST, FOLLOW y las tablas de una gramática, en inglés
- [El módulo ast de Python](https://docs.python.org/3/library/ast.html) · el árbol que usa la práctica
