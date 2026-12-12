---
titulo: "Análisis de flujo de datos"
curso: "Compiladores"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Análisis de flujo de datos

*Para optimizar hay que saber cosas del programa que no se ven en una sola línea: si una variable se va a volver a leer, qué asignación alcanza a un uso, qué cuenta ya está hecha. Este capítulo muestra que todas esas preguntas son la misma máquina: un punto fijo sobre un retículo. Calculamos tres análisis clásicos sobre `sin_divisor`, demostramos con el algoritmo de Kildall que el cálculo siempre termina y da la respuesta más precisa posible, y vemos por qué toda aproximación debe caer del lado seguro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html.

El material de Computación está en proceso de curado: puede tener errores.

> **Imagínalo así.** Un inventario de almacén se arma mirando cada estante y cada guía de despacho, no esperando a que pase un camión. Si un estante recibe mercancía de dos pasillos, su inventario tiene que valer para **cualquiera** de los dos. Un análisis de flujo de datos hace lo mismo con un programa: anota en cada bloque lo que se puede afirmar con seguridad sin ejecutarlo, junta la información donde se juntan los caminos, y repite hasta que ningún estante cambia.

## Qué se puede saber de un programa sin ejecutarlo, y el límite del teorema de Rice

Un compilador necesita respuestas a preguntas como estas: ¿esta variable se va a leer de nuevo, o su asignación es inútil? ¿Qué asignaciones pueden haber producido el valor que lee esta línea? ¿`d * d` ya se calculó en todos los caminos hasta aquí? Con las respuestas, el [capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html) borra código, reutiliza cuentas y reemplaza constantes.

Todas son preguntas sobre **lo que ocurre en todas las ejecuciones posibles**, y ahí hay un límite exacto. El **teorema de Rice** (*Rice's theorem*) dice que cualquier propiedad *no trivial* de lo que un programa calcula (no de su texto) es indecidible. Las que hablan de la ejecución, como «alguna vez divide por cero» o «esta rama se ejecuta», lo son por reducción al problema de la parada: un algoritmo que las decidiera para todo programa decidiría si un programa termina. La demostración y su contexto están en [Teoría de la computación, capítulo 9](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html); aquí basta lo que implica: **un análisis exacto es imposible, así que todo análisis aproxima**.

Aproximar sin romper nada es posible si la aproximación se equivoca siempre hacia el mismo lado: el análisis puede decir «no sé» (y perder una optimización), pero nunca afirmar algo falso (y producir un programa incorrecto). Los análisis de este capítulo hacen exactamente eso. Su plan es el mismo:

1. Sobre el grafo de flujo del [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html), cada bloque $B$ guarda un valor de entrada $\mathrm{IN}(B)$ (*in*) y uno de salida $\mathrm{OUT}(B)$ (*out*), que describen lo que se sabe antes y después de $B$.
2. Una **función de transferencia** (*transfer function*) dice cómo $B$ transforma lo que se sabe: de $\mathrm{IN}$ a $\mathrm{OUT}$ (o al revés).
3. Un **operador de reunión** (*meet*) junta lo que dicen los vecinos donde se juntan los caminos.
4. Se resuelve el sistema de ecuaciones resultante, iterando hasta que nada cambie: un **punto fijo** (*fixed point*).

El ejemplo es el de todo el curso: `sin_divisor`, el grafo de seis bloques del capítulo anterior, con su ciclo `B1 → B3 → B5 → B1`. Las instrucciones, con los nombres sin versionar que usa el análisis, son:

```
B1: t1 = d * d      B3: t3 = n % d      B5: d = d + 1
    t2 = t1 > n         t4 = t3 == 0        ir B1
    si t2 ir B2 sino B3 si t4 ir B4 sino B5
```

(`B0` entra y salta a `B1`; `B2` devuelve 1 y `B4` devuelve 0.) Hay seis nombres: `n`, `d`, `t1`, `t2`, `t3`, `t4`.

## Variables vivas: un análisis hacia atrás

Una variable está **viva** en un punto si su valor actual podría leerse más adelante por algún camino antes de que se la vuelva a asignar. Es lo que decide si una asignación es útil, y lo que la asignación de registros ([capítulo 12](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html)) necesita para saber qué variables compiten por un registro. Es también la poda de las φ de SSA (asignación única estática), la forma del capítulo anterior.

La información viaja **contra** las aristas (análisis **hacia atrás**, *backward*): lo que se lee después decide lo que está vivo antes. Para un bloque $B$ sea $\mathrm{gen}(B)$ (*generate*) el conjunto de variables que $B$ **lee antes de asignarlas** y $\mathrm{kill}(B)$ (*kill*, «matar») las que **asigna**. Entonces:

$$
\mathrm{OUT}(B) = \bigcup_{S \in \mathrm{suc}(B)} \mathrm{IN}(S) \qquad \mathrm{IN}(B) = \mathrm{gen}(B) \cup \big(\mathrm{OUT}(B) \setminus \mathrm{kill}(B)\big)
$$

La reunión es la unión: basta que **algún** camino siguiente lea la variable para que esté viva. Y lo que se asigna en $B$ deja de estar vivo hacia atrás, porque ese valor se pisa; lo que $B$ lee queda vivo aunque se reasigne más adelante, porque la lectura ocurre antes.

En `sin_divisor`:

| Bloque | gen | kill | IN | OUT |
|---|---|---|---|---|
| `B0` | ∅ | ∅ | {n, d} | {n, d} |
| `B1` | {d, n} | {t1, t2} | {n, d} | {n, d} |
| `B2` | ∅ | ∅ | ∅ | ∅ |
| `B3` | {n, d} | {t3, t4} | {n, d} | {n, d} |
| `B4` | ∅ | ∅ | ∅ | ∅ |
| `B5` | {d} | {d} | {n, d} | {n, d} |

Dos cosas para fijarse. Primero, `d` está viva a la entrada de `B5` aunque `B5` la reasigne, porque `B5` **lee** `d` para calcular `d + 1`; y `n` también lo está (no la usa `B5`, pero `B5` vuelve a `B1`, que sí la lee). Segundo, `B2` y `B4`, que salen de la función, no tienen nada vivo: nadie lee después de ellos.

Cómo se llega a esa tabla importa tanto como la tabla. Se visita en orden inverso, `B5, B4, B3, B2, B1, B0` (en el lab, «Inverso»), porque la información viaja hacia atrás. No es el posorden exacto (*postorder*: el orden en que un recorrido en profundidad termina cada bloque), `B2, B4, B5, B3, B1, B0`, que el lab usa con «El mejor»; con los dos son 3 pasadas:

*Diagrama: **Variables vivas de `sin_divisor`, pasada por pasada.** Tres pasadas de seis bloques. En la pasada 1, `B5` se visita primero, cuando `B1` todavía está vacío: obtiene {d}. La pasada 2 corrige a `B5`, que ahora ve el {n, d} de `B1`. La pasada 3 no cambia nada y termina: punto fijo, tras 18 evaluaciones de bloque.* ([ver el diagrama](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-diagrama-1))

> **Laboratorio interactivo: Variables vivas en el grafo de flujo: itera el análisis y mira los conjuntos cambiar hasta el punto fijo**
>
> Elige una función (`sin_divisor`, `suma_pares`, los pasos de Collatz, `perm`, un grafo con dos ciclos). Avanza de a un bloque, de a una pasada o hasta el punto fijo, y mira cómo `IN` y `OUT` de cada bloque cambian. Cambia el análisis a definiciones que llegan o a expresiones disponibles para ver los otros dos de este capítulo sobre el mismo grafo.
>
> Cada bloque guarda dos conjuntos, IN y OUT. Un paso recalcula un bloque con su ecuación; en naranja, lo que acaba de cambiar. Con «variables vivas» el análisis va hacia atrás: sale de B2 y B4 (los bloques que retornan) y sube por las aristas contra su sentido. Fíjate en la barra de abajo: la suma de los tamaños solo sube (o, en expresiones disponibles, solo baja) y en algún momento se detiene. Eso es lo que demuestra el capítulo.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-lab-1

## Definiciones que llegan y expresiones disponibles: análisis hacia adelante

Los otros dos análisis clásicos miran en el sentido de la ejecución (**hacia adelante**, *forward*): la información viaja **con** las aristas, de los predecesores al bloque.

**Definiciones que llegan** (*reaching definitions*). Una definición, una asignación concreta a una variable, **llega** a un punto si hay un camino desde ella hasta ese punto por el que la variable no se reasigna. Es exactamente la cadena uso-definición del capítulo anterior, calculada sin SSA. La reunión es la unión (basta un camino); $\mathrm{gen}(B)$ son las definiciones de $B$ y $\mathrm{kill}(B)$ las demás definiciones de las mismas variables:

$$
\mathrm{IN}(B) = \bigcup_{P \in \mathrm{pred}(B)} \mathrm{OUT}(P) \qquad \mathrm{OUT}(B) = \mathrm{gen}(B) \cup \big(\mathrm{IN}(B) \setminus \mathrm{kill}(B)\big)
$$

En `sin_divisor` hay siete definiciones: `n` y `d` de la entrada (los parámetros, `n@ent`, `d@ent`), `t1` y `t2` de `B1`, `t3` y `t4` de `B3`, y `d` de `B5` (`d@B5`). A la entrada de `B0` llegan las dos de los parámetros. A la entrada de `B1`, **las siete**: `d@ent` por la arista desde `B0` y `d@B5` por la arista de retroceso. Como a `B1` y a todo lo que le sigue llegan dos definiciones distintas de `d`, ningún análisis puede asegurar que `d` valga siempre lo mismo allí: no hay propagación de constantes que hacer sobre `d`. La salida de `B5` sí es más pequeña: `d@ent` murió ahí.

**Expresiones disponibles** (*available expressions*). Una expresión como `n % d` está **disponible** en un punto si por **todos** los caminos que llegan ya se calculó y ni `n` ni `d` cambiaron después. Si lo está, se puede reutilizar el resultado en vez de recalcularlo: es la base de la eliminación de subexpresiones comunes. La reunión es ahora la **intersección**, porque la expresión debe estar disponible por todos los caminos, no por alguno:

$$
\mathrm{IN}(B) = \bigcap_{P \in \mathrm{pred}(B)} \mathrm{OUT}(P) \qquad \mathrm{OUT}(B) = \mathrm{gen}(B) \cup \big(\mathrm{IN}(B) \setminus \mathrm{kill}(B)\big)
$$

La entrada de la función no tiene nada disponible: $\mathrm{IN}(B_0) = \varnothing$. Sobre `sin_divisor` el análisis da, a la entrada de cada bloque: `B0` y `B1`, nada; `B2` y `B3`, {d * d, t1 > n}; `B4` y `B5`, además `n % d` y `t3 == 0`. Es decir: `d * d` está disponible en `B2` hasta `B5` pero **no** en `B1`, porque `B1` se alcanza también desde `B5`, donde `d` cambia y mata la expresión, y por `B0`, donde todavía no se calculó. Un solo camino malo basta para que la intersección la elimine.

*Diagrama: **Dos análisis hacia adelante sobre `sin_divisor`.** A la izquierda, definiciones que llegan: a `B0` llegan los parámetros; a `B1` y a todos los demás, las siete definiciones, entre ellas las dos de `d`. A la derecha, expresiones disponibles: `d * d` está disponible a la entrada de `B2`, `B3`, `B4` y `B5`, pero no de `B1`; `n % d` y `t3 == 0` solo en `B4` y `B5`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-diagrama-2))

Los cuatro análisis clásicos se resumen en dos decisiones: la **dirección** (hacia adelante o hacia atrás) y el **operador de reunión** (unión o intersección). La unión es para preguntas de «**puede**» (*may*: ¿puede esta variable leerse? ¿puede esta definición llegar?); la intersección para las de «**debe**» (*must*: ¿se calculó esto **siempre**?).

| Análisis | Dirección | Reunión | Pregunta |
|---|---|---|---|
| Variables vivas | hacia atrás | unión | ¿podría leerse después? |
| Definiciones que llegan | hacia adelante | unión | ¿puede llegar esta asignación? |
| Expresiones disponibles | hacia adelante | intersección | ¿ya se calculó en todos los caminos? |
| Expresiones muy ocupadas (*very busy*) | hacia atrás | intersección | ¿se calculará en todos los caminos siguientes? |

## Retículos y funciones de transferencia monótonas

Cada análisis parece una receta aparte. Un modelo común explica **por qué terminan**: los valores de IN y OUT viven en un conjunto ordenado con una estructura especial. El orden parcial y el retículo se estudian con todo detalle en [Matemáticas discretas, capítulo 7](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html); aquí van las dos ideas que se necesitan.

**Definición 8.1** (retículo y altura). Un **retículo** (*lattice*) es un conjunto ordenado $(L, \sqsubseteq)$ donde cada par de elementos tiene un **supremo** (la menor cota superior, $x \sqcup y$) y un **ínfimo** (la mayor cota inferior, $x \sqcap y$). Los retículos de este capítulo tienen un elemento mínimo $\bot$ y uno máximo $\top$. Una **cadena** es una secuencia $x_0 \sqsubset x_1 \sqsubset \cdots$ estrictamente creciente. La **altura** $h$ del retículo es la longitud de la cadena más larga (contando escalones, no elementos).

El retículo de los análisis de este capítulo es el de los **subconjuntos** de un universo finito $U$, ordenados por inclusión. El supremo es la unión, el ínfimo la intersección, $\bot = \varnothing$ y $\top = U$. Su altura es $|U|$: una cadena más larga agrega un elemento por escalón, de $\varnothing$ a $U$. Para variables vivas, $U$ son las seis variables de `sin_divisor`: altura 6; para definiciones que llegan, las siete definiciones: altura 7.

Los valores de **todos** los bloques a la vez forman un retículo producto: el estado completo del análisis es un vector con un conjunto por bloque, ordenado componente a componente. Su altura es la suma de las alturas: con $N$ bloques, $N \cdot h$.

*Diagrama: **Dos piezas del marco.** A la izquierda, el retículo de los subconjuntos de {a, b, c}: ocho elementos en cuatro niveles; la cadena más larga tiene cuatro elementos, así que la altura es 3. A la derecha, una función de transferencia: la de `B5` en variables vivas, $f(x) = \{d\} \cup (x \setminus \{d\})$, que lleva ∅ y {d} a {d}, y {n} y {n, d} a {n, d}; conserva el orden.* ([ver el diagrama](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-diagrama-3))

**Definición 8.2** (función monótona). Una función $f: L \to L$ es **monótona** si conserva el orden: $x \sqsubseteq y \Rightarrow f(x) \sqsubseteq f(y)$. Más información de entrada no puede producir menos información de salida.

Las funciones de transferencia de los tres análisis tienen todas la forma $f(x) = \mathrm{gen} \cup (x \setminus \mathrm{kill})$, y esa forma es monótona. Es una demostración de una línea: si $x \subseteq y$ entonces $x \setminus \mathrm{kill} \subseteq y \setminus \mathrm{kill}$, y unir el mismo $\mathrm{gen}$ a los dos lados conserva la inclusión (ejercicio 5). La unión y la intersección, que son los operadores de reunión, también son monótonas, y la composición de funciones monótonas es monótona. Con eso el sistema de ecuaciones completo, visto como una función $F$ sobre el vector de valores, es monótono.

Las expresiones disponibles son un análisis de intersección: la respuesta es «la mayor posible». Se acomodan al mismo marco **invirtiendo el orden**: se usa $\supseteq$ en lugar de $\subseteq$, de modo que $\bot$ es el conjunto de todas las expresiones y $\top$ es ∅. La intersección es el supremo de ese orden invertido, y todo lo que sigue vale igual.

## El algoritmo iterativo de Kildall y por qué termina

Con el modelo anterior, resolver el sistema es lo más sencillo posible: partir del valor $\bot$ en todos los bloques y recalcular cada uno a partir de sus vecinos, una y otra vez, hasta que ninguno cambie. Es el algoritmo de **Kildall** (1973), el mismo Gary Kildall que escribió CP/M (*Control Program for Microcomputers*, uno de los primeros sistemas operativos de computadoras personales).

```
// Iteración por pasadas hasta el punto fijo. Devuelve el valor de cada bloque y las pasadas dadas.
function kildall(p: Problema): { valor: Map<Id, Conj>; pasadas: number } {
  const valor = new Map<Id, Conj>(p.bloques.map(b => [b, p.inicial()] as [Id, Conj]));
  let pasadas = 0;
  for (let cambio = true; cambio; ) {
    cambio = false;
    pasadas++;
    for (const b of p.bloques) {
      const nuevo = p.transfiere(b, p.reune(p.vecinos(b).map(v => valor.get(v)!)));
      if (!igual(nuevo, valor.get(b)!)) { valor.set(b, nuevo); cambio = true; }
    }
  }
  return { valor, pasadas };
}
```

El problema (`Problema`) concentra todo lo que cambia de un análisis a otro: el **orden** de los bloques, de dónde viene la información (`vecinos`: predecesores o sucesores), el valor inicial, la reunión y la función de transferencia. Variables vivas son una instancia: `vecinos` son los sucesores, la reunión es la unión y el orden es el inverso. Con él, el programa de la práctica 2 imprime exactamente la tabla de la sección anterior en 3 pasadas.

Hay dos preguntas que contestar, y las dos tienen demostración.

**Teorema 8.3** (terminación y corrección de Kildall). Sea $(L, \sqsubseteq)$ un retículo de altura finita $h$, con $N$ bloques, y $F$ el sistema de ecuaciones monótono. El algoritmo, partiendo de $\bot$ en todos los bloques:

1. **termina** tras a lo sumo $N \cdot h + 1$ pasadas completas;
2. el valor con el que termina es un **punto fijo** de $F$: satisface todas las ecuaciones;
3. es el **menor punto fijo**: está por debajo de cualquier otra solución de las ecuaciones.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#c8-teo-kildall).** Sea $x$ el vector de valores en un instante cualquiera. **Invariante:** $x \sqsubseteq F(x)$ (cada bloque vale a lo sumo lo que sus vecinos dicen que debe valer). Al empezar, $x = \bot \sqsubseteq F(x)$ porque $\bot$ es el mínimo. Supongamos que el invariante vale y se recalcula el bloque $i$: el valor nuevo es $x'_i = F_i(x) \sqsupseteq x_i$ (por el invariante), y los demás no cambian: $x' \sqsupseteq x$. Como $F$ es monótona, $F(x') \sqsupseteq F(x) \sqsupseteq x$. Además, en el bloque $i$, $x'_i = F_i(x) \sqsubseteq F_i(x')$ (monotonía otra vez), y en los otros $x'_j = x_j \sqsubseteq F_j(x) \sqsubseteq F_j(x')$. Entonces $x' \sqsubseteq F(x')$: el invariante se conserva.

**Terminación.** Cada vez que el algoritmo cambia un bloque, su valor sube estrictamente (por el invariante nunca baja). El estado completo, entonces, recorre una cadena ascendente en el retículo producto, que tiene altura $N \cdot h$. Cada cambio sube al menos un escalón, así que hay a lo sumo $N \cdot h$ cambios. Una pasada que no cambia nada termina el algoritmo; todas las anteriores cambian algo, y cada una al menos un escalón: son a lo sumo $N \cdot h$ pasadas con cambio, más la última que lo confirma, $N \cdot h + 1$.

**Es un punto fijo.** Al terminar, la última pasada no cambió nada: $x_i = F_i(x)$ para todo $i$. Es $x = F(x)$.

**Es el menor.** Sea $y$ cualquier punto fijo, $F(y) = y$. Se muestra que $x \sqsubseteq y$ en todo momento. Al empezar, $x = \bot \sqsubseteq y$. Si $x \sqsubseteq y$ y se recalcula el bloque $i$, el valor nuevo es $F_i(x) \sqsubseteq F_i(y) = y_i$ por monotonía. Al terminar, $x \sqsubseteq y$ para todo punto fijo $y$. $\blacksquare$

∎

**Qué dice la demostración, con números.** Para variables vivas de `sin_divisor`, $N = 6$ bloques y $h = 6$ variables: a lo sumo $6 \cdot 6 = 36$ cambios y 37 pasadas. El algoritmo hizo 3. La suma de los tamaños de los `IN` tras cada una de las 18 evaluaciones sube de 0 a 8 y no pasa de ahí: la cota es una garantía para el peor caso, no una predicción.

*Diagrama: **El algoritmo y su demostración.** A la izquierda, el seudocódigo: recorrer los bloques en un orden, recalcular cada uno y repetir hasta que nada cambie. A la derecha, la suma de los tamaños de los `IN` de variables vivas tras cada una de las 18 evaluaciones: sube de 0 a 8 y se queda. La cota de la demostración es $6 \times 6 = 36$. Abajo, las tres piezas: el estado nunca baja, cada cambio sube un escalón, la altura es finita.* ([ver el diagrama](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-diagrama-4))

Las dos hipótesis son necesarias. Sin **altura finita**, no hay cota: sobre los enteros con el orden usual, una asignación `x = x + 1` en un ciclo sube la información sin fin (es el problema que resuelve la interpretación abstracta (*abstract interpretation*) con el ensanchamiento, al final del capítulo). Sin **monotonía**, el invariante se rompe, el estado puede subir y bajar, y el algoritmo puede no terminar. Las dos hipótesis son el contenido del marco monótono, y por eso los análisis se diseñan como retículos de altura finita y funciones monótonas.

**El orden de visita.** El teorema vale para cualquier orden, pero el número de pasadas depende de él. Para un análisis **hacia adelante** conviene el **orden inverso del posorden** (*reverse postorder*), que visita casi siempre un bloque después de sus predecesores; para uno **hacia atrás**, el posorden. Para problemas de forma $\mathrm{gen} \cup (x \setminus \mathrm{kill})$ hay una cota mucho mejor que $N \cdot h$ (Aho, Sethi y Ullman): con ese orden, en grafos **reducibles** (todo ciclo tiene una sola entrada, como en los `if` y ciclos de Ceiba), se necesitan a lo sumo $d + 2$ pasadas, donde $d$ es la **profundidad de los ciclos**: el mayor número de aristas de retroceso en un camino simple del grafo. `sin_divisor` tiene $d = 1$ (la arista `B5 → B1`), así que se esperan a lo sumo 3 pasadas, y son 3 (las definiciones que llegan también; las disponibles, 2). La cota depende de cuán anidados están los ciclos, no del tamaño del programa.

El caso extremo es una cadena de bloques $B_0 \to B_1 \to \cdots \to B_{N-1}$ donde solo el último lee `x`. Para variables vivas, en el orden inverso la información de `x` llega a todos en una pasada (más una para confirmar): **2 pasadas**. En el orden natural cada pasada solo puede avanzar un bloque hacia atrás: $N + 1$ pasadas. Con $N = 4, 8, 16, 32$, la práctica 1 mide 5, 9, 17 y 33 pasadas contra 2.

> **Laboratorio interactivo: Cambia el orden en que se visitan los bloques y cuenta cuántas iteraciones hacen falta**
>
> Elige una función y un análisis. Compara el orden natural, el inverso y el que escribas tú. Con la estrategia «lista de trabajo» (solo se reevalúan los bloques cuyos vecinos cambiaron) mira cuántas evaluaciones de bloque se ahorran frente a las pasadas completas.
>
> Todos los órdenes llegan al mismo resultado (el punto fijo no depende del camino), pero no cuestan lo mismo. Un análisis hacia adelante, como las definiciones que llegan, prefiere el orden inverso del posorden (RPO): cada bloque se visita después de sus predecesores, y la información avanza por todo un camino en una sola pasada. Uno hacia atrás, como las variables vivas, prefiere el posorden. Con el orden contrario, cada pasada hace avanzar la información una arista. Prueba «dos ciclos anidados» y escribe un orden a mano.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-lab-2

### Práctica (en la terminal): Cuántas pasadas hacen falta: orden natural contra orden inverso

Vas a escribir en Python el análisis de variables vivas sobre una cadena de bloques y a contar las pasadas con dos órdenes de visita. Necesitas Python 3, nada más.

1. Guarda este programa como `vivas.py`:

```
# Variables vivas en una cadena B0 -> B1 -> ... -> B(n-1); x se usa solo en el último bloque
def vivas(n, orden):
    bloques = ["B%d" % i for i in range(n)]
    sucesores = {b: ([bloques[i + 1]] if i + 1 < n else []) for i, b in enumerate(bloques)}
    usa = {b: set() for b in bloques}
    usa[bloques[-1]] = {"x"}
    entrada = {b: set() for b in bloques}
    pasadas = 0
    cambio = True
    while cambio:
        cambio = False
        pasadas += 1
        for b in (bloques if orden == "natural" else reversed(bloques)):
            salida = set().union(*[entrada[s] for s in sucesores[b]])
            nueva = usa[b] | salida
            if nueva != entrada[b]:
                entrada[b] = nueva
                cambio = True
    return pasadas

for n in (4, 8, 16, 32):
    print(n, "bloques: natural", vivas(n, "natural"), "pasadas, inverso", vivas(n, "inverso"), "pasadas")
```

2. Córrelo:

```
# Windows
python vivas.py

# macOS y Linux
python3 vivas.py
```

3. Cambia `usa[bloques[-1]] = {"x"}` por `usa[bloques[0]] = {"x"}` (ahora `x` se lee en el primer bloque) y corre de nuevo.

**Qué observar:** con `x` leída al final, el orden natural necesita $N + 1$ pasadas (5, 9, 17, 33) y el inverso siempre 2: la información va contra las aristas y el orden inverso la lleva en una sola pasada. Con la lectura en el primer bloque no hay nada que propagar hacia atrás y los dos órdenes dan 2: el mejor orden depende del problema.

### Práctica (en la terminal): El algoritmo de Kildall completo sobre `sin_divisor`

Vas a correr, con Node, la versión genérica del algoritmo de arriba aplicada a las variables vivas de `sin_divisor`. Necesitas Node 22.18 o posterior (ejecuta TypeScript directamente); la prueba se hizo con Node 24.

1. Guarda este archivo como `kildall.ts`:

```
type Id = string;
type Conj = Set<string>;
type Problema = {
  bloques: Id[];                       // en el orden de visita elegido
  vecinos: (b: Id) => Id[];            // de dónde viene la información (predecesores o sucesores)
  inicial: () => Conj;                 // el valor con el que parte cada bloque
  reune: (xs: Conj[]) => Conj;         // unión o intersección
  transfiere: (b: Id, x: Conj) => Conj;
};

const igual = (a: Conj, b: Conj) => a.size === b.size && [...a].every(x => b.has(x));

function kildall(p: Problema): { valor: Map<Id, Conj>; pasadas: number } {
  const valor = new Map<Id, Conj>(p.bloques.map(b => [b, p.inicial()] as [Id, Conj]));
  let pasadas = 0;
  for (let cambio = true; cambio; ) {
    cambio = false;
    pasadas++;
    for (const b of p.bloques) {
      const nuevo = p.transfiere(b, p.reune(p.vecinos(b).map(v => valor.get(v)!)));
      if (!igual(nuevo, valor.get(b)!)) { valor.set(b, nuevo); cambio = true; }
    }
  }
  return { valor, pasadas };
}

// Variables vivas de sin_divisor: hacia atrás, reunión = unión. valor[B] = IN(B)
const sucs: Record<Id, Id[]> = { B0: ["B1"], B1: ["B2", "B3"], B2: [], B3: ["B4", "B5"], B4: [], B5: ["B1"] };
const usa: Record<Id, string[]> = { B0: [], B1: ["d", "n"], B2: [], B3: ["n", "d"], B4: [], B5: ["d"] };
const asigna: Record<Id, string[]> = { B0: [], B1: ["t1", "t2"], B2: [], B3: ["t3", "t4"], B4: [], B5: ["d"] };
const vivas: Problema = {
  bloques: ["B5", "B4", "B3", "B2", "B1", "B0"],
  vecinos: b => sucs[b],
  inicial: () => new Set(),
  reune: xs => new Set(xs.flatMap(x => [...x])),
  transfiere: (b, salida) => new Set([...usa[b], ...[...salida].filter(v => !asigna[b].includes(v))]),
};
const r = kildall(vivas);
console.log(r.pasadas, [...r.valor].map(([b, v]) => `${b}:{${[...v]}}`).join(" "));
```

2. Córrelo:

```
node kildall.ts
```

3. Cambia el orden de `bloques` a `["B0", "B1", "B2", "B3", "B4", "B5"]` y corre de nuevo.
4. Vuelve al orden original, declara `const U = ["n", "d", "t1", "t2", "t3", "t4"];` antes de `vivas` y cambia `reune` por `xs => new Set(U.filter(v => xs.every(x => x.has(v))))` (la intersección, que da `U` si no hay vecinos) y `inicial` por `() => new Set(U)`. Comprueba que ya no es el análisis de variables vivas.

**Qué observar:** la salida es `3 B5:{d,n} B4:{} B3:{n,d} B2:{} B1:{d,n} B0:{d,n}`: 3 pasadas y la misma tabla de IN que la sección de variables vivas. Con el orden natural también son 3: `sin_divisor` es pequeño y tiene un solo ciclo; la cadena de la práctica 1 sí muestra la diferencia. Con intersección es otro análisis, de «debe»: el algoritmo es el mismo y lo que cambia es el problema.

**MOP y MFP: lo que se pierde al juntar.** Hay una solución más precisa que el punto fijo: calcular la información **por separado en cada camino** desde la entrada hasta el bloque y reunir al final. Es la solución de **todos los caminos** (*meet over all paths*, MOP). El punto fijo de Kildall reúne antes, en cada unión; la literatura lo llama MFP (*maximal fixed point*) por razones históricas (parte de $\top$ en el retículo con el orden al revés), y es el mismo menor punto fijo de este capítulo. MOP es tan o más preciso que MFP: el punto fijo puede perder precisión, pero es seguro. Kam y Ullman (1977) demostraron que las dos coinciden cuando las funciones son **distributivas**, $f(x \sqcup y) = f(x) \sqcup f(y)$, y las de la forma $\mathrm{gen} \cup (x \setminus \mathrm{kill})$ lo son (ejercicio 7); por eso en los tres análisis de este capítulo el punto fijo es la solución más precisa posible. En la propagación de constantes, no. Si por un camino `a = 1; b = 2` y por otro `a = 2; b = 1`, y después `c = a + b`: por cada camino `c` vale 3 (MOP), pero al reunir antes, `a` y `b` dejan de ser constantes y `c` también (MFP).

## Seguridad: aproximar hacia el lado que no rompe el programa

La solución del análisis dice algo del programa; ¿es verdad? Es la pregunta de la **seguridad** (*soundness*), y la respuesta depende de qué se hace con la información.

**Definición 8.4** (análisis seguro). Un análisis es **seguro** (*sound*) si cada optimización que justifica produce un programa que calcula lo mismo que el original, para toda entrada. Se garantiza aproximando siempre en la dirección que **solo pierde optimizaciones**, nunca las inventa.

- **Variables vivas (unión, «puede»).** El conjunto calculado **contiene** al conjunto real de variables vivas: puede incluir de más (un camino que en la práctica nunca se toma, pero que el análisis no puede descartar). Si una variable **no** está en el conjunto calculado, de verdad no está viva, y su asignación se puede borrar sin cambiar nada. Equivocarse de más solo deja asignaciones inútiles sin borrar.
- **Expresiones disponibles (intersección, «debe»).** El conjunto calculado está **dentro** del real: puede faltar alguna expresión que de verdad está disponible. Si una expresión **está** en el conjunto calculado, de verdad está disponible, y se puede reutilizar su resultado. Equivocarse de menos solo deja cuentas sin reutilizar.

En los dos casos, el error cae del lado en que lo único que se pierde es una optimización. Si el análisis se equivocara al revés, se borraría una asignación que alguien lee o se reutilizaría una cuenta que ya cambió: un programa incorrecto. Esa dirección es lo que decide qué reunión usar: «puede» une, «debe» intersecta, y el valor inicial es el elemento que **no afirma nada** de más ($\varnothing$ para unión, el conjunto de todas para intersección).

*Diagrama: **Aproximar hacia el lado seguro.** A la izquierda, un análisis de unión (variables vivas): lo calculado contiene a lo real; si una variable no sale, de verdad no está viva. A la derecha, uno de intersección (expresiones disponibles): lo calculado está dentro de lo real; si una expresión sale, de verdad está disponible. Abajo, los cuatro análisis clásicos por dirección y reunión.* ([ver el diagrama](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-diagrama-5))

## Interpretación abstracta en una sección (Cousot y Cousot, 1977)

El marco de este capítulo trabaja con conjuntos finitos de nombres. Muchas preguntas importantes, como «¿esta división puede dividir por cero?» o «¿este índice cae dentro del arreglo?», necesitan información sobre **valores**: de qué rango son. Los valores forman un conjunto infinito, y ahí el marco necesita una idea más. La **interpretación abstracta**, de Patrick y Radhia Cousot (1977), la da.

La idea: en vez de ejecutar el programa con valores concretos, se ejecuta con **descripciones** de conjuntos de valores. Cada **dominio abstracto** (*abstract domain*) se conecta con el concreto por dos funciones: $\alpha$ (**abstracción**: lleva un conjunto de valores a su descripción más pequeña) y $\gamma$ (**concreción**: lleva una descripción al conjunto de todos los valores que cubre), tales que $S \subseteq \gamma(\alpha(S))$: describir nunca pierde valores, solo puede agregar. Eso es seguridad.

El dominio de los **intervalos** describe un conjunto de enteros por su mínimo y su máximo: $\alpha(\{3, 7, 5\}) = [3, 7]$ y $\gamma([3, 7]) = \{3, 4, 5, 6, 7\}$. Es un retículo, pero **de altura infinita**: $[2,2] \sqsubset [2,3] \sqsubset [2,4] \sqsubset \cdots$ es una cadena que no termina, y el teorema de Kildall no aplica.

La solución es el **ensanchamiento** (*widening*, $\nabla$): un operador que, en las uniones de un ciclo, **extrapola** en vez de seguir paso a paso. Si el intervalo crece en una pasada, se salta de una vez al extremo: $[2,2] \nabla [2,3] = [2,+\infty)$. Cualquier cadena queda cortada en un número finito de pasos y el análisis termina. Pierde precisión, pero siempre del lado seguro; una fase posterior de **estrechamiento** (*narrowing*) puede recuperar parte de lo perdido.

En `sin_divisor` entra `d` con 2 (la función se llama `sin_divisor 2`) y cada vuelta suma 1. Sin ensanchamiento, el intervalo de `d` en `B1` va $[2,2]$, $[2,3]$, $[2,4]$, y no se detiene. Con ensanchamiento, en la segunda vuelta pasa a $[2,+\infty)$ y el análisis se detiene. La conclusión: **$d \ge 2$ siempre**, de modo que `n % d` nunca divide por cero. Es una propiedad de la ejecución: no se puede decidir en general, pero un análisis seguro puede **probarla en este programa**; lo que no puede es probar todas las verdaderas.

*Diagrama: **Interpretación abstracta.** A la izquierda, la conexión entre conjuntos concretos e intervalos: $\alpha$ lleva un conjunto al intervalo más pequeño que lo contiene, $\gamma$ lleva un intervalo a todos sus enteros, y $S \subseteq \gamma(\alpha(S))$. A la derecha, el análisis de intervalos de `d` en `sin_divisor`: sin ensanchamiento los intervalos crecen sin fin; con ensanchamiento, en la segunda vuelta se llega a $[2,+\infty)$ y se concluye que `d` es al menos 2.* ([ver el diagrama](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html#08-diagrama-6))

Sobre esta idea hay herramientas industriales que prueban la ausencia de errores en programas críticos: **Astrée** (*analyseur statique de logiciels temps-réel embarqués*) analiza el código de control de vuelo de aviones, y **Frama-C** (*framework for modular analysis of C*) ofrece varios analizadores de C basados en interpretación abstracta. Los análisis de este capítulo son el caso más simple del mismo método: dominios finitos, donde no hace falta ensanchar.

> **Un caso real.** Un operador de fibra al hogar de la región tenía un motor de reglas de aprovisionamiento que rechazaba, al cargarlas, las reglas que leían campos que ninguna regla anterior asignaba. La validación era un análisis de definiciones que llegan sobre el grafo de cada regla: si a una lectura no llegaba ninguna definición, se rechazaba al cargar y no en producción a medianoche. Se agregó con poco código porque el algoritmo de punto fijo ya existía para las otras comprobaciones.

> **En la práctica.** Cuando alguien diga «el compilador no pudo probar que…», casi siempre quiere decir: «el análisis tuvo que aproximar y escogió el lado seguro». Pregúntate si la propiedad depende de un valor o de un camino que el análisis juntó y por eso perdió. Y una advertencia de «variable no usada» o «sin inicializar» lee exactamente las variables vivas y las definiciones que llegan de este capítulo.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Un bloque contiene `x = y + 1; z = x * y; ret z`. Calcula $\mathrm{gen}$ y $\mathrm{kill}$ para variables vivas y las variables vivas a la entrada, sabiendo que a la salida no hay ninguna.

**Pista**

`gen` son las variables que el bloque **lee antes de asignarlas**. `x` se asigna en la primera línea y se lee en la segunda.

**Solución.** $\mathrm{gen} = \{y\}$: `y` se lee en la primera línea, antes de cualquier asignación de `y`. `x` y `z` se leen, pero después de asignarse en el mismo bloque, y no cuentan. $\mathrm{kill} = \{x, z\}$. Con $\mathrm{OUT} = \varnothing$: $\mathrm{IN} = \{y\} \cup (\varnothing \setminus \{x, z\}) = \{y\}$.

**Ejercicio 8.2** ★☆☆. En `sin_divisor`, ¿qué variables están vivas a la entrada de `B0`? Si el resultado incluyera una variable que **no** es un parámetro, ¿qué significaría?

**Pista.** Mira la tabla de variables vivas: la fila de `B0`.

**Solución.** {n, d}: las dos son parámetros y la función las usa. Si hubiera una variable que no es parámetro viva a la entrada de la función, significaría que **se lee antes de asignarse**: un uso de una variable sin inicializar. Los compiladores emiten esa advertencia leyendo justo este resultado.

**Ejercicio 8.3** ★☆☆. Según el análisis de definiciones que llegan, ¿cuántas definiciones de `d` alcanzan a `B1`? ¿Se puede reemplazar `d` por una constante en `B1`?

**Pista.** Hay dos aristas hacia `B1`: una desde `B0` y una de retroceso desde `B5`.

**Solución.** Dos: `d@ent` (el parámetro, por `B0`) y `d@B5` (el incremento, por la arista de retroceso). Como llegan dos definiciones distintas, el valor de `d` depende del camino y no hay constante que sustituir. Es la misma razón por la que el capítulo anterior pone allí una φ.

**Ejercicio 8.4** ★★☆. Explica, con las ecuaciones, por qué `d * d` no está disponible a la entrada de `B1` en `sin_divisor`, aunque `B1` la calcula en cada vuelta.

**Pista**

`IN(B1)` es la intersección de `OUT(B0)` y `OUT(B5)`. ¿Qué tiene cada uno?

**Solución.** $\mathrm{IN}(B_1) = \mathrm{OUT}(B_0) \cap \mathrm{OUT}(B_5)$. `B0` no calcula nada: $\mathrm{OUT}(B_0) = \varnothing$, así que la intersección es vacía sin mirar más. Aunque `B0` no fuera un problema, `B5` reasigna `d` y mata `d * d`: $\mathrm{OUT}(B_5)$ no la contiene. Basta que **un** predecesor no la ofrezca para que la intersección la elimine. La expresión está disponible en `B2` a `B5`, después de calcularse en `B1`.

**Ejercicio 8.5** ★★☆. Demuestra que $f(x) = \mathrm{gen} \cup (x \setminus \mathrm{kill})$ es monótona. ¿Lo es también $g(x) = \mathrm{gen} \cup (\mathrm{kill} \setminus x)$?

**Pista.** Para la segunda, toma $x = \varnothing$ y $y = \mathrm{kill}$ y compara $g(x)$ con $g(y)$.

**Solución.** Sea $x \subseteq y$. Todo elemento de $x \setminus \mathrm{kill}$ está en $x$, luego en $y$, y no está en $\mathrm{kill}$: está en $y \setminus \mathrm{kill}$. Unir $\mathrm{gen}$ a ambos lados conserva la inclusión: $f(x) \subseteq f(y)$. La segunda no es monótona: con $x = \varnothing \subseteq y = \mathrm{kill}$ (y $\mathrm{gen} = \varnothing$), $g(x) = \mathrm{kill}$ y $g(y) = \varnothing$, y $\mathrm{kill} \not\subseteq \varnothing$ si $\mathrm{kill}$ no es vacío. Con más entrada produce menos salida: no es una función de transferencia válida.

**Ejercicio 8.6** ★★☆. Una cadena de $N$ bloques con una lectura de `x` en el último: ¿cuántas pasadas de variables vivas hacen falta en orden natural? ¿Por qué ese número y no la cota del teorema?

**Pista.** En cada pasada natural, ¿hasta cuántos bloques hacia atrás avanza `x`?

**Solución.** $N + 1$ pasadas (la práctica 1 da 5, 9, 17 y 33). En una pasada en orden natural, el bloque $B_i$ se evalúa antes que $B_{i+1}$, así que lee el `IN` de $B_{i+1}$ **de la pasada anterior**: la información avanza un solo bloque hacia atrás por pasada, y llegar de $B_{N-1}$ a $B_0$ cuesta $N - 1$ pasadas más una para producirla y otra para confirmar. La cota del teorema, $N \cdot h = N \cdot 1 = N$ cambios aquí, es el peor caso posible; en esta cadena se alcanza (el valor de cada bloque sube exactamente una vez), y el orden inverso lo evita llevándola a 2 pasadas.

**Ejercicio 8.7** ★★★. Demuestra que $f(x) = \mathrm{gen} \cup (x \setminus \mathrm{kill})$ es distributiva, $f(x \cup y) = f(x) \cup f(y)$. Y muestra con la propagación de constantes que una función monótona puede no serlo.

**Pista.** $(x \cup y) \setminus \mathrm{kill} = (x \setminus \mathrm{kill}) \cup (y \setminus \mathrm{kill})$. Para constantes, mira el ejemplo $c = a + b$ del texto.

**Solución.** $f(x \cup y) = \mathrm{gen} \cup ((x \cup y) \setminus \mathrm{kill}) = \mathrm{gen} \cup (x \setminus \mathrm{kill}) \cup (y \setminus \mathrm{kill}) = f(x) \cup f(y)$ (la unión de $\mathrm{gen}$ consigo misma no cambia nada). Por eso MOP y MFP coinciden en los análisis de gen y kill. En propagación de constantes, la transferencia de `c = a + b` no es distributiva: con $x = \{a{=}1, b{=}2\}$ e $y = \{a{=}2, b{=}1\}$, $f(x) = f(y) \ni c{=}3$, así que $f(x) \sqcup f(y)$ dice $c = 3$; pero $x \sqcup y$ pierde que `a` y `b` son constantes (cada una vale dos cosas), y $f(x \sqcup y)$ no puede decir nada de `c`. Es estrictamente menos preciso: $f(x \sqcup y) \sqsubset f(x) \sqcup f(y)$.

## La idea clave

Un análisis estático es un punto fijo sobre un retículo: cada bloque guarda lo que se sabe, una función de transferencia monótona lo transforma, una reunión junta los caminos, y se itera hasta que nada cambia. Como los retículos tienen altura finita y las funciones son monótonas, el algoritmo de Kildall siempre termina, en a lo sumo $N \cdot h + 1$ pasadas, y entrega el menor punto fijo. Rice impide la respuesta exacta, así que cada análisis aproxima siempre del lado que solo pierde optimizaciones: unión para «puede», intersección para «debe». Cuando el retículo es infinito, la interpretación abstracta lo vuelve finito con el ensanchamiento.

## Pruébate

### Pruébate

- **¿Por qué las variables vivas son un análisis hacia atrás?**
  Respuesta: Porque estar viva depende de lo que se lee después: la información viaja contra las aristas.
- **¿Por qué las expresiones disponibles usan la intersección y las vivas la unión?**
  Respuesta: Una expresión debe estar disponible por todos los caminos («debe»); una variable está viva si algún camino la lee («puede»).
- **¿Qué dos propiedades garantizan que el algoritmo de Kildall termina?**
  Respuesta: Retículo de altura finita y funciones de transferencia monótonas: el estado solo sube, un escalón por cambio.
- **¿Qué relación hay entre el teorema de Rice y los análisis aproximados?**
  Respuesta: Rice vuelve imposible el análisis exacto: hay que aproximar, siempre hacia el lado seguro.
- **¿Para qué sirve el ensanchamiento?**
  Respuesta: Para terminar en un dominio de altura infinita, como los intervalos, saltando al extremo cuando una cadena sigue creciendo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un análisis interprocedural y por qué el costo de analizar varias funciones a la vez crece tanto?
   Pista: busca «interprocedural data flow analysis context sensitivity».
2. ¿Qué es un análisis de alias o de punteros (*points-to analysis*) y por qué la memoria complica los análisis de este capítulo?
   Pista: busca «Andersen Steensgaard points-to analysis».
3. ¿Qué es el *program slicing* y cómo usa las definiciones que llegan para quedarse solo con las líneas que afectan a un valor?
   Pista: busca «program slicing Weiser».
4. ¿Qué es un dominio relacional como los poliedros u octágonos, y qué ganan frente a los intervalos?
   Pista: busca «octagon abstract domain Miné».

## Para saber más

### Para saber más

- [Data-flow analysis en Wikipedia](https://en.wikipedia.org/wiki/Data-flow_analysis) · el marco general, las ecuaciones y el algoritmo iterativo, en inglés
- [Kildall's method en Wikipedia](https://en.wikipedia.org/wiki/Kildall%27s_method) · el algoritmo y su origen, en inglés
- [Widening en Wikipedia](https://en.wikipedia.org/wiki/Widening_%28computer_science%29) · el operador que hace terminar a los dominios infinitos, en inglés
- [Abstract interpretation en Wikipedia](https://en.wikipedia.org/wiki/Abstract_interpretation) · alfa, gamma y los dominios, en inglés
- [Cousot y Cousot, POPL 1977](https://www.di.ens.fr/~cousot/COUSOTpapers/POPL77.shtml) · el artículo que fundó la interpretación abstracta, en inglés
- [Astrée](https://www.absint.com/astree/index.htm) · un analizador industrial basado en interpretación abstracta, en inglés
