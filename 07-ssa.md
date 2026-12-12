---
titulo: "La forma SSA"
curso: "Compiladores"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/compiladores/07-ssa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La forma SSA

*Casi todo lo que un optimizador quiere saber de una variable empieza por «¿qué definición alcanza este uso?». La forma SSA la contesta de antemano: cada nombre se asigna una sola vez, y donde dos caminos se juntan una función φ elige. Este capítulo la construye como ceibac: dominadores, fronteras de dominancia, el algoritmo de Cytron y colegas, el renombre, la propiedad de dominancia y el camino de vuelta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/07-ssa.html.

El material de Computación está en proceso de curado: puede tener errores.

## La idea: una asignación por nombre, y las cadenas uso-definición gratis

> **Imagínalo así.** En un libro de contabilidad no se borra un renglón: si el saldo cambia, se agrega otro, y quien lee «el saldo del renglón 3» sabe quién lo escribió. Aquí se hace lo mismo con las variables: cada asignación crea un renglón nuevo, `d0`, `d1`, `d2`, y cada uso dice de cuál lee.

El [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html) dejó a `sin_divisor` como un grafo de seis bloques con instrucciones de tres direcciones. En `B5`, `d = d + 1` usa un `d` y define otro con el mismo nombre. Para saber de dónde viene el `d` de `t3 = n % d`, una optimización tiene que averiguar si es el parámetro, el de `B5` o los dos según el camino. Lo que averigua se llama **cadena uso-definición** (*use-def chain*): para cada uso, el conjunto de definiciones que pueden llegarle. Calcularlas es el análisis de «definiciones que llegan» del [capítulo 8](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html).

La **forma de asignación única estática**, SSA (*static single assignment*), cambia la representación para que esa pregunta tenga respuesta inmediata. Nació en 1988 (Alpern, Wegman y Zadeck; Rosen, Wegman y Zadeck) y todavía se construye con el algoritmo de Cytron, Ferrante, Rosen, Wegman y Zadeck, de 1991.

**Definición 7.1** (forma SSA). Una función está en **forma SSA** si cada nombre de variable tiene **exactamente una definición** en el texto del programa. «Estática» quiere decir en el texto: una definición dentro de un ciclo se ejecuta muchas veces, pero sigue siendo una sola línea. Una función está en **SSA estricta** (*strict SSA*) si además la definición de cada uso **domina** al uso, propiedad que se define y se demuestra más abajo.

La conversión más sencilla es la de un trozo de código sin ramas: cada asignación nueva de un nombre recibe un número, y cada uso toma el número de la última asignación.

*Diagrama: **Una asignación por nombre.** A la izquierda, un trozo de `sin_divisor` con `d` asignada dos veces: para saber a cuál definición se refiere el uso de la línea 4 hay que mirar el orden del código. A la derecha, el mismo trozo en SSA: `d0`, `d1`. Las flechas van de cada uso a su definición; en SSA no hay nada que decidir, basta leer el nombre.* ([ver el diagrama](https://aaramirez.github.io/compiladores/07-ssa.html#07-diagrama-1))

Lo que se gana son las **cadenas uso-definición gratis**: la definición de un uso es la de su nombre, y los usos de una definición son los de su nombre. Muchas optimizaciones del [capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html) se vuelven casi triviales:

- **Código muerto.** Una definición cuyo nombre no tiene ningún uso se puede borrar.
- **Propagación de constantes.** Si la definición de `x1` es `x1 = 5`, todos los usos de `x1`, y solo ellos, valen 5. Si el valor pasa por una φ, se sigue por las aristas definición-uso con una **lista de trabajo** (*worklist*: la cola de lo pendiente), sin recorrer el grafo entero.
- **Redundancia.** Dos instrucciones `a = b + c` con los mismos operandos calculan lo mismo: los nombres no cambian de valor.

En Ceiba, `let x = e in …` **ya** es de asignación única: las repeticiones de nombre nacen en el compilador, cuando el [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html) convirtió una llamada de cola en un ciclo (`sin_divisor (d + 1)` se volvió `d = d + 1; ir B1`). La φ es el parámetro de esa llamada de cola que quedó escondido (Appel, 1998: «SSA es programación funcional»).

## Las funciones φ en los puntos donde se juntan los caminos

Renombrar funciona mientras el programa es una línea recta; el problema está donde dos caminos se juntan. Mira el rombo de la figura: `B1` asigna `x1 = 1`, `B2` asigna `x2 = 2`, y en `B3` el programa quiere devolver «la `x`». ¿Cuál? Depende de por dónde se llegó, y eso es un dato que solo se conoce al ejecutar. SSA lo resuelve con una instrucción nueva.

**Definición 7.2** (función φ). Una **función φ** (*phi function*) es una instrucción que va al **principio** de un bloque con $k$ predecesores y tiene $k$ argumentos, uno por predecesor: $x_3 = \varphi(B_1\!: x_1,\ B_2\!: x_2)$. Su valor es el argumento del predecesor **por el que se llegó** al bloque. Si un bloque tiene varias φ, se evalúan **todas a la vez** al entrar, como una asignación en paralelo. El uso de un argumento $B_i\!: x$ se cuenta como un uso al **final** del bloque $B_i$, no en el bloque de la φ.

La φ no es una instrucción de la máquina: es una anotación que dice «aquí se juntan estos nombres», y se elimina antes de generar código (sección «Salir de SSA»). ceibac escribe el predecesor delante de cada argumento.

Para una unión dentro de un ciclo hace falta un `si` adentro. `suma_pares` suma los pares de `n` a 1; está escrita a mano en el formato de tres direcciones del capítulo 6 (ceibac no la emite desde Ceiba) y su representación intermedia (RI), sin SSA, es:

```
fun suma_pares(n, acc):
  B0:
    ir B1
  B1:
    t1 = n == 0
    si t1 ir B2 sino B3
  B2:
    ret acc
  B3:
    t2 = n % 2
    t3 = t2 == 0
    si t3 ir B4 sino B5
  B4:
    m = n
    ir B6
  B5:
    m = 0
    ir B6
  B6:
    n = n - 1
    acc = acc + m
    ir B1
```

*Diagrama: **Las φ.** A la izquierda, el rombo mínimo: una φ en `B3`. A la derecha, `suma_pares` en SSA, en el formato de `ceibac --emitir ssa`: `B1` es la cabecera del ciclo y recibe dos φ (`n1` y `acc1`, porque `B6` las reasigna y vuelven por la arista de retroceso); `B6`, donde se juntan las dos ramas del `si`, recibe la φ de `m`. Una φ por variable y por unión.* ([ver el diagrama](https://aaramirez.github.io/compiladores/07-ssa.html#07-diagrama-2))

En `sin_divisor`, la única variable que cambia de valor es `d`, y la única unión donde se encuentran dos nombres de `d` es `B1`: viene de `B0` con el parámetro y de `B5` con el incrementado. Por eso ceibac imprime una sola φ:

```
B1:
  d1 = φ(B0: d0, B5: d2)
  t1 = d1 * d1
  ...
B5:
  d2 = d1 + 1
  ir B1
```

En un ciclo, la φ de la cabecera lee un nombre que se define **más abajo** (`d2`, en `B5`): no rompe nada, porque ese argumento se lee al final de `B5`, cuando `d2` ya está definido.

**Cuántas φ.** No toda variable necesita una φ en cada unión. Hay cuatro variantes, de más a menos φ:

| Variante | Dónde pone φ |
|---|---|
| Máxima | en cada unión, para cada variable |
| Mínima (Cytron) | en cada unión donde se encuentran dos definiciones distintas de la variable |
| Semipodada (*semi-pruned*) | como la mínima, pero solo para las variables **globales** (Briggs): las que se leen antes de asignarse en algún bloque |
| Podada (*pruned*) | como la mínima, pero solo donde la variable está viva a la entrada de la unión |

ceibac construye SSA podada y semipodada a la vez. En `suma_pares`, `m` se asigna en `B4` y `B5` y recibe una φ en `B6`; pero su frontera iterada (se define más abajo) incluye también a `B1`, y ahí `m` no está viva: se vuelve a asignar antes de leerla. La SSA mínima pondría **7** φ: `n`, `acc`, `t1`, `t2` y `t3` en `B1`, y `m` en `B6` y en `B1`. La semipodada, 4: los temporales no son globales. La podada, las 3 de ceibac (ejercicio 3).

## Dominadores y el árbol de dominadores

Para decidir dónde van las φ hace falta la dominancia, una idea de grafos que no habla de variables.

**Definición 7.3** (dominar). En un grafo de flujo con entrada $B_0$, un bloque $a$ **domina** (*dominates*) a $b$, y se escribe $a \operatorname{dom} b$, si **todo camino** desde $B_0$ hasta $b$ pasa por $a$. Todo bloque se domina a sí mismo; $a$ **domina estrictamente** a $b$ si $a \operatorname{dom} b$ y $a \neq b$. El **dominador inmediato** (*immediate dominator*) $\mathrm{idom}(b)$ es el dominador estricto de $b$ más cercano a $b$.

Que exista «el más cercano» se demuestra:

**Lema 7.4** (los dominadores de un bloque forman una cadena). Si $a$ y $a'$ dominan a $b$, entonces $a$ domina a $a'$ o $a'$ domina a $a$. Por tanto los dominadores estrictos de $b$ están totalmente ordenados por dominancia, existe uno más cercano, y $\mathrm{idom}$ define un árbol con raíz $B_0$.

**Demostración · [Lema 7.4](https://aaramirez.github.io/compiladores/07-ssa.html#c7-lema-cadena).** Sea $\pi$ un camino simple (sin repetir bloques) de $B_0$ a $b$. Como $a$ y $a'$ dominan a $b$, los dos están en $\pi$, cada uno una sola vez; digamos que $a$ aparece antes que $a'$. Se afirma que $a$ domina a $a'$. Si no, existe un camino $\rho$ de $B_0$ a $a'$ que evita $a$. Entonces $\rho$ seguido del tramo de $\pi$ que va de $a'$ a $b$ es un camino de $B_0$ a $b$; no pasa por $a$ porque $\rho$ lo evita y el tramo de $\pi$ posterior a $a'$ está después de la única aparición de $a$. Esto contradice que $a$ domina a $b$. Luego $a \operatorname{dom} a'$. La cadena de dominadores estrictos de $b$ tiene un elemento minimal en el orden de dominancia: el que domina a todos los demás es el más lejano de $b$, y el que los demás dominan es $\mathrm{idom}(b)$. $\blacksquare$

∎

Con $\mathrm{idom}$ se arma el **árbol de dominadores** (*dominator tree*): el padre de $b$ es $\mathrm{idom}(b)$, y $a$ domina a $b$ exactamente cuando $a$ es un ancestro de $b$ en el árbol. En `sin_divisor`: $B_0 \to B_1$; $B_1 \to B_2$ y $B_3$; $B_3 \to B_4$ y $B_5$.

**Cómo se calculan.** $\mathrm{Dom}(B_0) = \{B_0\}$ y $\mathrm{Dom}(b) = \{b\} \cup \bigcap_{p \in \mathrm{pred}(b)} \mathrm{Dom}(p)$ es una ecuación de flujo de datos con intersección, del tipo del capítulo 8. Cooper, Harvey y Kennedy (2001) guardan solo el $\mathrm{idom}$ de cada bloque y, para unir dos caminos, suben por el árbol parcial hasta encontrarse, visitando en **orden inverso del posorden** (*reverse postorder*: el orden en que un recorrido en profundidad termina cada bloque, leído al revés).

```
// Cooper, Harvey y Kennedy: dominadores inmediatos
function dominadores(g: Grafo): Map<Id, Id> {
  const post: Id[] = [], visto = new Set<Id>();
  const dfs = (n: Id) => { visto.add(n); for (const s of g.sucs.get(n)!) if (!visto.has(s)) dfs(s); post.push(n); };
  dfs(g.entrada);
  const num = new Map(post.map((n, i) => [n, i] as [Id, number]));     // número de posorden
  const idom = new Map<Id, Id>([[g.entrada, g.entrada]]);
  const interseca = (a: Id, b: Id): Id => {
    while (a !== b) {
      while (num.get(a)! < num.get(b)!) a = idom.get(a)!;              // sube el de número menor
      while (num.get(b)! < num.get(a)!) b = idom.get(b)!;
    }
    return a;
  };
  for (let cambio = true; cambio; ) {
    cambio = false;
    for (const b of [...post].reverse()) {
      if (b === g.entrada) continue;
      let nuevo: Id | null = null;
      for (const p of g.preds.get(b)!) if (idom.has(p)) nuevo = nuevo === null ? p : interseca(p, nuevo);
      if (nuevo !== null && idom.get(b) !== nuevo) { idom.set(b, nuevo); cambio = true; }
    }
  }
  return idom;
}
```

Con `sin_divisor`, los números de posorden son `B2` = 0, `B4` = 1, `B5` = 2, `B3` = 3, `B1` = 4 y `B0` = 5, y el orden inverso es `B0 B1 B3 B5 B4 B2`. En la primera pasada, `B1` solo conoce a su predecesor `B0` (`B5` todavía no tiene `idom`): `idom(B1) = B0`. Después `B3` ← `B1`, `B5` ← `B3`, `B4` ← `B3` y `B2` ← `B1`. En la segunda, `interseca(B5, B0)` sube el de número menor, `B5` (2) → `B3` (3) → `B1` (4) → `B0` (5), y se detiene en `B0`: nada cambia. Son **2 pasadas**, la segunda solo para confirmar.

**Por qué es correcto y termina.** El `idom` de un bloque es una aproximación que solo sube por el árbol parcial: parte de un predecesor ya visto y cada unión lo cambia por un ancestro común; los dominadores que representa solo se encogen. `interseca` termina porque cada paso sube hacia números de posorden mayores y la entrada tiene el mayor. Un bloque solo puede subir hasta la entrada, así que los cambios son finitos; al detenerse, `idom(b)` es el ancestro común de todos sus predecesores, lo que pide la ecuación de $\mathrm{Dom}$.

## Fronteras de dominancia y el algoritmo de Cytron y colegas (1991)

¿Dónde se encuentran dos definiciones distintas? En un bloque $y$ al que una definición hecha en $x$ llega por un camino pero $x$ no controla todos. Eso se mide con una frontera.

**Definición 7.5** (frontera de dominancia). La **frontera de dominancia** (*dominance frontier*) de un bloque $x$ es el conjunto de los bloques $y$ tales que $x$ domina a algún predecesor de $y$ pero **no domina estrictamente** a $y$:

$$
\mathrm{DF}(x) = \{\, y \mid \exists\, p \in \mathrm{pred}(y).\ x \operatorname{dom} p \ \wedge\ \neg(x \operatorname{sdom} y) \,\}
$$

En palabras: el primer lugar, siguiendo las aristas desde la zona que controla $x$, donde $x$ ya no controla todos los caminos de llegada.

*Diagrama: **`sin_divisor`: dominadores, árbol y fronteras.** El grafo de flujo con su arista de retroceso `B5 → B1`; el árbol de dominadores; y la tabla de dominadores inmediatos y fronteras. Tres bloques tienen frontera no vacía, y es la misma: `B1`, el encabezado del ciclo.* ([ver el diagrama](https://aaramirez.github.io/compiladores/07-ssa.html#07-diagrama-3))

`B5` domina a `B5`, que es predecesor de `B1`, y no domina estrictamente a `B1`: por eso $B_1 \in \mathrm{DF}(B_5)$. Con `B3` pasa lo mismo (domina a `B5`) y con `B1` también: domina a `B5`, predecesor de `B1`, y nadie se domina estrictamente a sí mismo. `B2` y `B4` salen de la función y nada se junta después de ellos.

**Cómo se calcula.** La definición pide, para cada $x$, mirar todos los $y$. El algoritmo de Cooper, Harvey y Kennedy lo invierte: parte de cada **unión** $y$ y sube por el árbol desde cada predecesor.

**Lema 7.6** (subir desde los predecesores calcula DF). Para cada bloque $y$ con dos o más predecesores y cada predecesor $p$ de $y$, sea $x_0 = p$, $x_{i+1} = \mathrm{idom}(x_i)$, hasta llegar a $\mathrm{idom}(y)$ (sin incluirlo). Los bloques $x_0, x_1, \dots$ son exactamente los $x$ que dominan a $p$ y no dominan estrictamente a $y$. Por tanto agregar $y$ a $\mathrm{DF}(x_i)$ para cada $i$ calcula las fronteras. Los bloques con un solo predecesor no están en ninguna frontera.

**Demostración · [Lema 7.6](https://aaramirez.github.io/compiladores/07-ssa.html#c7-lema-subir).** Los dominadores de $p$ son $p$ y sus ancestros en el árbol (lema [Lema 7.4](https://aaramirez.github.io/compiladores/07-ssa.html#c7-lema-cadena)), la cadena $x_0, x_1, \dots$ hasta $B_0$. Todo dominador estricto de $y$ domina también a $p$ (un camino hasta $p$ que lo evite, seguido de la arista $p \to y$, evitaría el dominador de $y$), así que los dominadores estrictos de $y$ forman la cola de esa cadena que empieza en $\mathrm{idom}(y)$. Los $x_i$ anteriores a $\mathrm{idom}(y)$ dominan a $p$ y no están en esa cola: no dominan estrictamente a $y$. Los de la cola sí lo dominan. Si $y = x_i$ para algún $i$ (un ciclo donde $y$ domina a su predecesor $p$), $y$ no se domina estrictamente a sí mismo y entra en su propia frontera, como `B1`. Con un solo predecesor $p$, todo dominador de $p$ domina a $y$, y $y$ no domina a $p$ (el único camino hasta $y$ pasa por $p$): ningún $x$ cumple la definición. $\blacksquare$

∎

**Dónde van las φ.** Sea $S$ el conjunto de bloques que asignan una variable $v$, más la entrada (los parámetros se definen ahí). Un bloque $y \in \mathrm{DF}(x)$ con $x \in S$ necesita una φ: ahí llega la definición de $x$ por un camino y otra por otro. Pero esa φ es a su vez una definición de $v$ en $y$, que puede necesitar otra φ en $\mathrm{DF}(y)$. Se itera hasta que no salgan bloques nuevos: es la **frontera de dominancia iterada**, $\mathrm{DF}^+(S)$, el menor conjunto $Z$ con $\mathrm{DF}(S \cup Z) \subseteq Z$. En `suma_pares`, `m` se asigna en $\{B_4, B_5\}$; $\mathrm{DF}(B_4) = \mathrm{DF}(B_5) = \{B_6\}$ y $\mathrm{DF}(B_6) = \{B_1\}$, así que $\mathrm{DF}^+ = \{B_6, B_1\}$ (en `B1`, `m` no está viva y la poda descarta la φ; las φ de las demás variables, en el ejercicio 3).

*Diagrama: **Las cuatro etapas del algoritmo de Cytron y colegas (1991)** aplicadas a `sin_divisor`, y la traza del renombre de `d`: los bloques se visitan en el orden del árbol de dominadores y cada uno deja en la pila de `d` lo que define. Se rellena el argumento de la φ de `B1` cuando se visita cada predecesor.* ([ver el diagrama](https://aaramirez.github.io/compiladores/07-ssa.html#07-diagrama-4))

Falta justificar que las φ en $\mathrm{DF}^+$ **bastan**: que todo uso queda con una única definición que lo alcanza.

**Teorema 7.7** (de Cytron y colegas: las φ en DF⁺ bastan). Sea $S$ el conjunto de bloques que definen $v$ (con la entrada) y $N = S \cup \mathrm{DF}^+(S)$ el conjunto de bloques que, tras insertar una φ en cada bloque de $\mathrm{DF}^+(S)$, definen $v$. Para todo bloque $U \notin \mathrm{DF}^+(S)$ distinto de la entrada, sea $d(U)$ el dominador estricto de $U$ más cercano que está en $N$. Entonces, en **todo** camino desde la entrada hasta el comienzo de $U$, la última definición de $v$ está en $d(U)$: la definición que alcanza un uso de $v$ al principio de $U$ es única, y es la última de $d(U)$.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/compiladores/07-ssa.html#c7-teo-cytron).** Sea $\pi$ un camino de la entrada al comienzo de $U$ y $W$ el último bloque de $N$ en $\pi$ antes de $U$. Sea $W = y_0, \dots, y_k = U$ el tramo final, con $y_1, \dots, y_{k-1} \notin N$. **Paso 1: $W$ domina a todo el tramo.** Si no, sea $y_j$ el primer bloque que $W$ no domina: $W$ domina a su predecesor $y_{j-1}$ pero no a $y_j$, luego $y_j \in \mathrm{DF}(W) \subseteq \mathrm{DF}^+(S)$ (cerrado por $\mathrm{DF}$). Los interiores no están en $N$, así que $y_j = U$ y $U \in \mathrm{DF}^+(S)$, contra la hipótesis. **Paso 2: $W \neq U$.** Si $W = U$, el penúltimo bloque del ciclo está dominado por $U$ y es predecesor de $U$; como $U$ no se domina estrictamente a sí mismo, $U \in \mathrm{DF}(U)$: otra vez contra la hipótesis. **Paso 3: $W = d(U)$.** $W$ domina estrictamente a $U$ y está en $N$, así que domina a $d(U)$ o es $d(U)$. Si $W$ domina estrictamente a $d(U)$, el camino formado por el prefijo de $\pi$ hasta la primera aparición de $W$ y el tramo $W \to \cdots \to U$ llega a $U$ sin pasar por $d(U)$ (no está antes de $W$, y los del tramo no están en $N$ salvo $W$), contra $d(U) \operatorname{dom} U$. Luego $W = d(U)$. $\blacksquare$

∎

> **Laboratorio interactivo: Un grafo de flujo y su árbol de dominadores: elige un nodo y mira su frontera de dominancia**
>
> Elige un grafo (el de `sin_divisor`, un rombo, un ciclo con un rombo adentro, dos ciclos anidados o uno con dos entradas) o escribe el tuyo. Haz clic en un bloque: ves lo que domina y su frontera, con la arista que la justifica. En «¿Dónde van las φ?» marcas los bloques que asignan una variable y ves la frontera iterada.
>
> Elige un bloque: ves lo que domina (su subárbol, en azul) y su frontera de dominancia (en naranja), con la arista que la justifica. Cambia a «¿Dónde van las φ?» y marca los bloques que asignan una variable: las φ aparecen en la frontera de dominancia iterada. Prueba el grafo «dos entradas al ciclo»: ningún bloque del ciclo domina a los demás, y las fronteras cambian.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/07-ssa.html#07-lab-1

### Práctica (en la terminal): Dominadores y fronteras con NetworkX, y la frontera iterada a mano

Vas a pedirle a NetworkX, una biblioteca de grafos de Python, los dominadores y las fronteras de `sin_divisor`, y a programar la lista de trabajo que decide dónde van las φ. Necesitas Python 3 y conexión para instalar NetworkX en un entorno virtual.

```
# Windows (PowerShell)
mkdir ssa
cd ssa
python -m venv entorno
entorno\Scripts\python -m pip install networkx

# macOS y Linux
mkdir ssa
cd ssa
python3 -m venv entorno
entorno/bin/python -m pip install networkx
```

1. Guarda este programa como `dom.py`:

```
import networkx as nx

def frontera_iterada(df, defs):
    phi, trabajo = set(), list(defs)
    while trabajo:
        b = trabajo.pop()
        for y in df[b]:
            if y not in phi:
                phi.add(y)
                if y not in defs:
                    trabajo.append(y)
    return sorted(phi)

def analiza(aristas, defs):
    G = nx.DiGraph(aristas)
    idom = nx.immediate_dominators(G, "B0")
    df = nx.dominance_frontiers(G, "B0")
    print("idom:", {b: idom[b] for b in sorted(idom) if b != "B0"})
    print("DF:", {b: sorted(df[b]) for b in sorted(df)})
    print("phi de la variable en", frontera_iterada(df, defs))

sin_divisor = [("B0", "B1"), ("B1", "B2"), ("B1", "B3"),
               ("B3", "B4"), ("B3", "B5"), ("B5", "B1")]
print("sin_divisor, d se asigna en B0 y B5")
analiza(sin_divisor, {"B0", "B5"})

rombo = [("B0", "B1"), ("B0", "B2"), ("B1", "B3"), ("B2", "B3")]
print("rombo, x se asigna en B1 y B2")
analiza(rombo, {"B1", "B2"})
```

2. Córrelo:

```
# Windows (PowerShell)
entorno\Scripts\python dom.py

# macOS y Linux
entorno/bin/python dom.py
```

3. Agrega a `sin_divisor` la arista `("B4", "B1")` y corre de nuevo.

**Qué observar:** el primer bloque imprime `idom` con `B1: B0, B2: B1, B3: B1, B4: B3, B5: B3` y `DF` con `B1`, `B3` y `B5` apuntando a `B1` y los demás vacíos: es la tabla de la figura. La φ de `d` va solo en `B1`; en el rombo, `DF(B1)` y `DF(B2)` son `B3`. Con la arista nueva, la frontera de `B4` es `B1`.

## Renombrar variables recorriendo el árbol de dominadores

Con las φ colocadas, queda numerar los nombres. Según el teorema anterior, la definición que alcanza un uso es la última del dominador más cercano que define la variable. Recorriendo el árbol de dominadores en profundidad con una **pila de nombres por variable**, al entrar en un bloque la cima de la pila de $v$ es la última definición de $v$ en los dominadores ya visitados.

El recorrido de cada bloque $B$:

1. Para cada φ de $B$: crear un nombre nuevo, apilarlo.
2. Para cada instrucción de $B$, en orden: cada **uso** de $v$ se cambia por la cima de la pila de $v$; cada **definición** de $v$ crea un nombre nuevo y lo apila.
3. Para cada sucesor $S$ de $B$: en cada φ de $S$ para la variable $v$, el argumento del predecesor $B$ es la cima de la pila de $v$ (se rellena ahora, con lo que $B$ deja al salir).
4. Para cada hijo $C$ de $B$ en el árbol de dominadores: visitar $C$.
5. Al terminar, sacar de las pilas todo lo que $B$ apiló.

(Las variables con una sola definición, como `n` o los temporales `t1` … `t4` de `sin_divisor`, no se renombran: `versionadas` solo contiene las que tienen dos o más, y ceibac les agrega el número desde `0`. Un temporal puede tener dos: un `if` usado como valor, como `(if n > 3 then n else 0) + 1`, deja `t2 = n` en una rama y `t2 = 0` en la otra, y la SSA hace `t2_2 = φ(B1: t2_0, B2: t2_1)`. Las φ de ceibac nacen de dos casos: la llamada de cola vuelta ciclo y el `if` usado como valor.) La traza de la figura 4 muestra la pila de `d`: `[d0]` en `B0`; la φ de `B1` apila `d1`; `B3` lee `d1`; `B5` define `d2 = d1 + 1` y la apila, rellena el argumento de `B5` de la φ de `B1` y la saca al volver.

Ahora se puede enunciar la propiedad que justifica el nombre «estricta».

**Teorema 7.8** (propiedad de dominancia de SSA). En la función que produce la construcción anterior, la definición de cada uso **domina** al uso: si el uso está en una instrucción ordinaria del bloque $U$, el bloque que define el nombre domina a $U$ (y, dentro de $U$, la definición va antes); si el uso es el argumento $P\!: x$ de una φ, el bloque que define $x$ domina a $P$.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/compiladores/07-ssa.html#c7-teo-dominancia).** Por el teorema [Teorema 7.7](https://aaramirez.github.io/compiladores/07-ssa.html#c7-teo-cytron), la definición que alcanza el comienzo de un bloque $U \notin \mathrm{DF}^+(S)$ es la última de $d(U)$, que domina a $U$. Si $U \in \mathrm{DF}^+(S)$, tiene una φ al principio y el uso la ve a ella; si hay una definición antes en el mismo bloque, la ve a ella. En los tres casos el renombre da al uso ese nombre, porque al visitar $U$ la pila de $v$ contiene exactamente los nombres definidos por los dominadores de $U$ y por su prefijo. Para el argumento de una φ el razonamiento se aplica al final del predecesor. $\blacksquare$

∎

> **Laboratorio interactivo: Convierte una función de Ceiba a SSA paso a paso: dónde se insertan las φ y cómo se renombran las variables**
>
> Elige una función (`sin_divisor`, `suma_pares`, los pasos de Collatz, `perm`…) o edita su código de tres direcciones. Avanza con «Siguiente»: primero dominadores y fronteras, luego la lista de trabajo de cada variable y por último el renombre bloque por bloque, con las pilas de nombres. El último paso sale de SSA.
>
> Avanza un paso a la vez: primero los dominadores y sus fronteras, luego las φ de cada variable (con la lista de trabajo de Cytron) y por último el renombre, bloque por bloque, recorriendo el árbol de dominadores. En naranja, lo que cambió en ese paso. Elige «perm», avanza hasta el último paso y marca «propagar las copias»: las dos φ de a y b se intercambian y el compilador necesita un temporal.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/07-ssa.html#07-lab-2

## Salir de SSA: copias y el problema de la permutación

Ningún procesador tiene una instrucción φ: antes de generar código hay que **salir de SSA** (*out of SSA*), y la idea es la inversa. La φ $d_1 = \varphi(B_0\!: d_0, B_5\!: d_2)$ dice «`d1` vale `d0` si vienes de `B0` y `d2` si vienes de `B5`»; se emite una copia al final de cada predecesor, `d1 = d0` en `B0` y `d1 = d2` en `B5`, y la φ se borra.

*Diagrama: **Salir de SSA.** Izquierda: la φ de `sin_divisor` se vuelve una copia al final de cada predecesor. Derecha: el problema de la permutación en `perm`. Si dos φ se leen una a otra, copiar en secuencia pisa un valor antes de leerlo; hace falta un temporal.* ([ver el diagrama](https://aaramirez.github.io/compiladores/07-ssa.html#07-diagrama-5))

La salida de ceibac para `sin_divisor` es exactamente eso:

```
B0:
  d1 = d0
  ir B1
...
B5:
  d2 = d1 + 1
  d1 = d2
  ir B1
```

Parece sencillo, pero salir de SSA ocurre **después** de que el optimizador ha movido y fundido nombres, y entonces aparecen tres problemas.

**Aristas críticas.** Una arista de $A$ a $B$ es **crítica** (*critical edge*) si $A$ tiene varios sucesores y $B$ varios predecesores. La copia de una φ de $B$ debe ejecutarse solo por esa arista: no puede ir al final de $A$ (se ejecutaría también hacia el otro sucesor) ni al principio de $B$ (se ejecutaría al llegar por otro predecesor). La solución es **partir la arista** con un bloque nuevo que solo contiene la copia.

**El problema de la copia perdida** (*lost copy problem*; Briggs, Cooper, Harvey y Simpson, 1998). Un bucle de un solo bloque, con la arista de retroceso crítica, y un valor usado después de salir:

```
B1: x1 = φ(B0: x0, B1: x2)
    x2 = x1 + 1
    c  = x2 < 10
    si c ir B1 sino B2
B2: ret x1
```

Copiar `x1 = x2` al final de `B1`, antes del salto, hace que `B2` lea el `x1` ya pisado. Partir la arista de retroceso lo evita. Es el ejercicio 5.

**El problema de la permutación** (*swap problem*). Si una φ lee el resultado de otra del mismo bloque, las copias en secuencia ya no equivalen a evaluarlas **a la vez**. `perm a b n = if n == 0 then a else perm b a (n - 1)` intercambia `a` y `b` en cada vuelta; ceibac la sube a SSA como `a1 = φ(B0: a0, B3: a2)`, `b1 = φ(B0: b0, B3: b2)` y deja en `B3` las copias `t2 = b1`, `b2 = a1`, `a2 = t2`. Hasta ahí, sin problema; pero un optimizador de **propagación de copias** (*copy propagation*: sustituye el destino de una copia por su fuente) reemplaza `a2` por `b1` y `b2` por `a1`, y las φ quedan así (es la figura, a la derecha):

```
B1: a1 = φ(B0: a0, B3: b1)
    b1 = φ(B0: b0, B3: a1)
```

Las dos φ se leen una a otra: ahora `a1` y `b1` se intercambian en cada vuelta. Copiar en secuencia `a1 = b1` y luego `b1 = a1` deja los dos iguales a `b1`: se perdió el valor viejo de `a1`. La salida correcta necesita un **temporal**:

```
perm1 = a1
a1 = b1
b1 = perm1
```

Es lo que ceibac imprime como `perm1` (el lab 2 lo muestra con «propagar las copias»). La regla general es la **copia en paralelo**: las copias de un predecesor ocurren a la vez, y hay que convertirlas en secuencia.

**Lema 7.9** (costo de secuencializar una copia en paralelo). Una copia en paralelo con $n$ copias que no son triviales ($\mathtt{dest} \neq \mathtt{src}$) y destinos distintos se secuencializa con $n + c$ copias, donde $c$ es el número de ciclos del grafo $\mathtt{dest} \leftarrow \mathtt{src}$, y con $c$ temporales.

**Demostración · [Lema 7.9](https://aaramirez.github.io/compiladores/07-ssa.html#c7-lema-copias).** Cada destino tiene una sola fuente, así que cada componente del grafo es un árbol de lecturas o un ciclo con árboles colgando. Emitir una copia cuyo destino ninguna otra pendiente lee es seguro: así se desmontan los árboles, una copia por nodo. Cuando quedan solo ciclos, un temporal guarda un destino (una copia más) y redirige su lectura; el ciclo es entonces una cadena que se desmonta igual. $\blacksquare$

∎

Por último, la asignación de registros ([capítulo 12](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html)) intenta **fundir** (*coalesce*) fuente y destino en el mismo registro para que la copia desaparezca.

## SSA en LLVM, GCC, V8 y la JVM

SSA no es una idea de laboratorio: los compiladores que usas casi a diario la tienen en el centro: LLVM (originalmente *Low Level Virtual Machine*), GCC (*GNU Compiler Collection*), V8 (el motor de JavaScript de Chrome y Node) y la JVM (*Java Virtual Machine*).

*Diagrama: **SSA en los compiladores que usas.** Dónde vive SSA en LLVM, GCC, V8, la JVM y Go, y un detalle de cada uno. Las filas con fondo blanco son formatos que no son SSA.* ([ver el diagrama](https://aaramirez.github.io/compiladores/07-ssa.html#07-diagrama-6))

**LLVM** (Lattner y Adve, 2004) tiene todo su IR (*intermediate representation*, la representación intermedia) en SSA, con `phi` como instrucción de primera clase. `clang` no genera SSA directamente: cada variable local baja como una `alloca` (reserva de espacio en la pila) con `load` y `store`, y `mem2reg` o SROA (*scalar replacement of aggregates*: parte una estructura en variables sueltas) las promueven a registros SSA con el algoritmo de Cytron, con las fronteras de dominancia iteradas de este capítulo. **GCC** tiene SSA en GIMPLE (su IR del medio) desde 2005, **Go** desde la versión 1.7 (2016), y **V8** la usa en TurboFan, Maglev y Turboshaft. En cambio, el *bytecode* de la JVM, el de CPython y WebAssembly no son SSA: son formatos de ejecución o distribución que cada compilador convierte.

### Práctica (en el navegador): Una φ de verdad: `sin_divisor` en C, compilado a LLVM IR sin y con optimización

Vas a ver en Compiler Explorer el mismo programa con las variables en memoria y con SSA. No hay que instalar nada.

1. Abre https://godbolt.org/ y pega este programa en el panel de C:

```
int sin_divisor(int n, int d) {
  while (d * d <= n) {
    if (n % d == 0) return 0;
    d = d + 1;
  }
  return 1;
}
```

2. Elige el compilador `x86-64 clang (trunk)`. En el panel del compilador, abre «Add new» y elige «LLVM IR». En «Compiler options» escribe `-O0 -Xclang -disable-O0-optnone -g0 -fno-discard-value-names`.
3. Cambia las opciones a `-O1 -g0 -fno-discard-value-names` y mira cómo cambia el LLVM IR.

**Qué observar:** con `-O0` hay `alloca` y cada uso de `d` es un `load`: las variables viven en memoria y no hay SSA. Con `-O1` desaparecen las `alloca`, los `load` y los `store`, y en el ciclo aparece algo como `%d.addr.08 = phi i32 [ %add, %while.cond ], [ %d, %entry ]`: la φ `d1 = φ(B0: d0, B5: d2)` de este capítulo (los nombres cambian con la versión).

> **Un caso real.** Un operador de fibra al hogar de la región pasó la representación intermedia de su motor de reglas a SSA. Las preguntas «¿de dónde viene este valor?» se volvieron recorridos de nombres; el costo fue escribir una vez la entrada, la salida y sus pruebas.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Para `suma_pares`, calcula `DF(B4)` y `DF(B6)` con el grafo de la figura 2 y decide en qué bloques van las φ de `m`, que se asigna en `B4` y `B5`.

**Pista**

`B4` y `B5` saltan a `B6`, que tiene dos predecesores. `B6` salta a `B1`, que también tiene dos (`B0` y `B6`).

**Solución**

`DF(B4) = DF(B5) = {B6}`: `B4` es predecesor de `B6` y no domina estrictamente a `B6` (también lo alcanza `B5`). `DF(B6) = {B1}`: `B6` es predecesor de `B1`, que `B6` no domina. La frontera iterada de `{B4, B5}` es `{B6, B1}`; la φ de `B6` es necesaria, y la de `B1` solo existiría en SSA mínima o semipodada, porque `m` no está viva a la entrada de `B1`: se asigna en `B4` o `B5` antes de cualquier uso. En SSA podada solo hay φ en `B6`.

**Ejercicio 7.2** ★☆☆. Escribe en SSA el código de tres direcciones de los pasos de Collatz y cuenta las φ:

```
fun pasos(n, k):
  B0:
    ir B1
  B1:
    t1 = n == 1
    si t1 ir B2 sino B3
  B2:
    ret k
  B3:
    t2 = n % 2
    t3 = t2 == 0
    si t3 ir B4 sino B5
  B4:
    n = n / 2
    k = k + 1
    ir B1
  B5:
    t4 = 3 * n
    n = t4 + 1
    k = k + 1
    ir B1
```

**Pista**

`B1` tiene tres predecesores: `B0`, `B4` y `B5`. Las variables que se reasignan en `B4` y en `B5` son `n` y `k`.

**Solución.** Hay dos φ, las dos en `B1`, con tres argumentos: `n1 = φ(B0: n0, B4: n2, B5: n3)` y `k1 = φ(B0: k0, B4: k2, B5: k3)`. `B3` usa `n1`; `B4` define `n2 = n1 / 2` y `k2 = k1 + 1`; `B5` define `t4 = 3 * n1`, `n3 = t4 + 1` y `k3 = k1 + 1`; `B2` devuelve `k1`.

**Ejercicio 7.3** ★★☆. ¿Cuántas φ lleva `suma_pares` en SSA mínima, en semipodada y en podada? Justifica cada cifra.

**Pista.** Calcula antes `DF(B1)` y `DF(B3)`. Las variables que se leen antes de asignarse en algún bloque son `n`, `acc` y `m`; los temporales `t1`, `t2` y `t3` no cruzan bloques. Para la poda mira si la variable se lee antes de volver a asignarse.

**Solución.** Mínima: 7. Como $\mathrm{DF}(B_1) = \mathrm{DF}(B_3) = \mathrm{DF}(B_6) = \{B_1\}$, `n` y `acc` (definidas en `B0` y `B6`), `t1` (en `B1`) y `t2` y `t3` (en `B3`) reciben una φ en `B1`: cinco; `m` la recibe en `B6` y en `B1`, por $\mathrm{DF}^+ = \{B_6, B_1\}$: dos. Semipodada: 4, porque los temporales no son globales. Podada: 3, porque `m` no está viva a la entrada de `B1`; es la cifra de ceibac. En `sin_divisor` la mínima pone 5 (`d` y los cuatro temporales) y las otras dos una sola, la de `d`.

**Ejercicio 7.4** ★★☆. Secuencializa la copia en paralelo $(a, b, c) \leftarrow (b, c, a)$. ¿Cuántas copias y cuántos temporales hacen falta? ¿Y $(a, b, c) \leftarrow (b, c, d)$?

**Pista.** Dibuja el grafo $\mathtt{dest} \leftarrow \mathtt{src}$ y busca ciclos.

**Solución.** La primera es un ciclo de tres: $a \leftarrow b \leftarrow c \leftarrow a$. Con un temporal: `perm1 = a; a = b; b = c; c = perm1`, 4 copias ($3 + 1$). La segunda es una cadena sin ciclo ($d$ no se escribe): `a = b; b = c; c = d`, 3 copias en ese orden y sin temporal (el orden inverso, `c = d` primero, pisaría `c` antes de leerlo en `b = c`).

**Ejercicio 7.5** ★★★. En el programa de la copia perdida, después de convertir a una sola función con $x_0 = 1$, ¿qué devuelve el original? ¿Y el que copia `x1 = x2` al final de `B1`? Arregla la salida de SSA.

**Pista.** El bucle de `B1` repite mientras `x2 < 10`; `B2` devuelve `x1`, el valor de la última vuelta **antes** del incremento.

**Solución.** El original devuelve 9: la última vuelta tiene $x_1 = 9$ y $x_2 = 10$, y sale con $x_1 = 9$. Con la copia ingenua `x1 = x2` al final de `B1`, `B2` devuelve 10. La arista de retroceso `B1 → B1` es crítica (`B1` tiene dos sucesores y dos predecesores) y la copia se ejecuta también en la arista de salida `B1 → B2`. Se parte la arista de retroceso con un bloque nuevo `B3: x1 = x2; ir B1`, y `B1` salta a `B3` o a `B2`: la salida no copia.

## La idea clave

En SSA cada nombre tiene una sola definición, y «¿qué definición alcanza este uso?» se vuelve leer el nombre. Donde dos caminos se juntan, una φ elige según el predecesor. Las φ de una variable van en la frontera de dominancia iterada de sus asignaciones; el renombre recorre el árbol de dominadores con una pila de nombres por variable, y la definición de cada uso domina al uso. Para generar código se sale de SSA: una copia por φ en cada predecesor, partiendo las aristas críticas y resolviendo con temporales las copias que se leen entre sí.

## Pruébate

### Pruébate

- **¿Qué quiere decir «estática» en asignación única estática?**
  Respuesta: Que cada nombre tiene una sola definición en el texto; dentro de un ciclo se ejecuta muchas veces.
- **¿Qué hace una función φ y dónde va?**
  Respuesta: Elige entre sus argumentos según el predecesor por el que se llegó; va al principio de un bloque con varios predecesores, y las de un bloque se evalúan a la vez.
- **¿Qué es la frontera de dominancia de un bloque?**
  Respuesta: Los bloques que tienen un predecesor dominado por él, sin que él los domine estrictamente.
- **¿Para qué sirve la pila de nombres al renombrar?**
  Respuesta: Para que, al visitar los bloques en el orden del árbol de dominadores, la cima de la pila sea la última definición en los dominadores.
- **¿Por qué hay que partir las aristas críticas al salir de SSA?**
  Respuesta: Porque la copia de una φ debe ejecutarse solo por esa arista, y no cabe al final del origen ni al principio del destino.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo construye SSA el algoritmo de Braun y colegas sin calcular dominadores, y qué paso recuerda al de Cytron?
   Pista: busca «Simple and Efficient Construction of Static Single Assignment Form».
2. ¿Qué es *Memory SSA* en LLVM y por qué la memoria no entra en la SSA de los registros?
   Pista: busca «LLVM MemorySSA».
3. ¿Qué son los argumentos de bloque de MLIR (*Multi-Level IR*) y de SIL (*Swift Intermediate Language*), y en qué se diferencian de una φ?
   Pista: busca «MLIR block arguments phi».

## Para saber más

### Para saber más

- [Static single-assignment form en Wikipedia](https://en.wikipedia.org/wiki/Static_single-assignment_form) · definición y variantes, en inglés
- [A Simple, Fast Dominance Algorithm (Cooper, Harvey y Kennedy)](https://www.cs.tufts.edu/~nr/cs257/archive/keith-cooper/dom14.pdf) · el algoritmo de dominadores que usa ceibac, en inglés
- [Simple and Efficient Construction of SSA Form (Braun y colegas, 2013)](https://c9x.me/compile/bib/braun13cc.pdf) · construir SSA sin dominadores, en inglés
- [SSA is Functional Programming (Appel, 1998)](https://www.cs.princeton.edu/~appel/papers/ssafun.pdf) · φ y argumentos de función, en inglés
- [LLVM: la instrucción phi](https://llvm.org/docs/LangRef.html#phi-instruction) · cómo la define el IR de LLVM, en inglés
