---
titulo: "Selección de instrucciones y asignación de registros"
curso: "Compiladores"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Selección de instrucciones y asignación de registros

*El código intermedio supone infinitas variables y operaciones a la medida; el procesador tiene unas decenas de registros y un repertorio fijo de instrucciones. Este capítulo cubre el árbol con instrucciones de RISC-V (*Reduced Instruction Set Computer*, versión cinco: un repertorio abierto y reducido; maximal munch y programación dinámica), calcula qué variables están vivas a la vez, colorea el grafo de interferencia con Chaitin y Briggs, decide qué se derrama a la pila, compara con el barrido lineal de los JIT (compiladores *just-in-time*, en el momento) y cierra con la planificación y la convención de llamada, siempre sobre el ciclo de sin_divisor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html.

El material de Computación está en proceso de curado: puede tener errores.

## Del código intermedio a una máquina con registros (el conjunto de instrucciones está en Arquitectura del computador)

> **Imagínalo así.** La receta del código intermedio dice «bate esto en un tazón, mezcla aquello en otro tazón» y nunca se queda sin tazones. La cocina real tiene ocho hornallas y una despensa lejana. Alguien tiene que decidir qué hace cada hornalla (qué instrucción de la máquina), en cuál se pone cada olla (qué registro) y qué se guarda en la despensa cuando no cabe todo (qué se derrama a memoria). El fondo del compilador es ese cocinero.

Hasta el [capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html) el programa vivió en una **representación intermedia** (RI) con **temporales ilimitados** (`t1`, `t2`, … y las variables del programa) y operaciones a la medida (`x = y % z`, `x = cons y, z`). El [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) y el [capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html) tradujeron ese código a máquinas de pila, que no tienen registros que asignar. Este capítulo apunta a una **máquina con registros**: RISC-V (*Reduced Instruction Set Computer*, quinta generación) en su versión de 64 bits, **RV64**, la de *Arquitectura del computador* ([conjunto de instrucciones](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html)), con `ld` y `sd` donde RV32I (la base de enteros de 32 bits) tiene `lw` y `sw`. Los registros `t0`, `t1`… del ensamblador son de la máquina y no los temporales `t1`…`t4` de la RI que aparecen en los comentarios: cuatro temporales de la RI terminan compartiendo `t0`. El fondo tiene que resolver tres problemas, que se atacan casi siempre en este orden:

1. **Selección de instrucciones** (*instruction selection*): qué instrucciones de la máquina implementan cada operación de la RI.
2. **Asignación de registros** (*register allocation*): cuál de los 32 registros guarda cada variable en cada momento, y qué va a la pila si no alcanzan.
3. **Planificación** (*instruction scheduling*): en qué orden se emiten, para que el procesador no se detenga esperando resultados.

Más un cuarto asunto que cruza los otros: la **convención de llamada**, el acuerdo sobre dónde van los argumentos y quién conserva qué registro. Se verá en la última sección.

El ejemplo es el ciclo de `sin_divisor`, la función de `primos.ceiba` que prueba divisores. **Un aviso sobre los listados:** para leer mejor el ensamblador, este capítulo muestra los enteros **sin etiqueta** (un entero es él mismo, no `2n + 1`); en `ceibac` cada aritmética lleva la etiqueta de los [capítulos 10 y 11](https://aaramirez.github.io/compiladores/11-webassembly.html), y un ejercicio la agrega. Con esa salvedad, el ensamblador de `sin_divisor` al que se llega es este:

```
sin_divisor:            # a0 = n, a1 = d
.B1:
    mul  t0, a1, a1     # t1 = d * d
    blt  a0, t0, .B2    # t2 = t1 > n; si t2 ir B2
    rem  t0, a0, a1     # t3 = n % d
    bnez t0, .B5        # t4 = t3 == 0; si t4 ir B4 sino B5
    li   a0, 0          # B4: ret false
    ret
.B5:
    addi a1, a1, 1      # d = d + 1
    j    .B1
.B2:
    li   a0, 1          # ret true
    ret
```

Son 10 instrucciones y 6 por vuelta del ciclo (`mul`, `blt`, `rem`, `bnez`, `addi`, `j`). Antes de llegar ahí hay que ver cómo se decide cada línea. La figura muestra los dos pasos principales sobre un trozo del ciclo: seis instrucciones de RI pasan a cuatro de máquina, y los virtuales pasan a registros físicos.

*Diagrama: **De la RI a RISC-V.** El mismo trozo de `sin_divisor` en tres momentos: código intermedio con temporales; después de elegir instrucciones, con registros virtuales (`v1`, `v2`), donde comparar y saltar se fundió en una sola instrucción; y con los registros físicos que decidió la asignación. Abajo, los registros de RV64 por papel: argumentos, temporales, guardados y especiales.* ([ver el diagrama](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-diagrama-1))

La tabla da la traducción habitual de cada instrucción de la RI. `mul`, `div` y `rem` pertenecen a la extensión M (multiplicación y división): vienen en RV64IM y en `rv64gc`, pero no en el RV64I base. Los punteros de Ceiba apuntan al primer campo del bloque (capítulos 10 y 13), así que `campo xs, i` es una carga con desplazamiento `8·i`:

| Instrucción de la RI | RISC-V RV64 |
|---|---|
| `x = y + z`, `x = y - z`, `x = y * z` | `add`, `sub`, `mul` |
| `x = y + 5` | `addi x, y, 5` (el literal cabe en 12 bits) |
| `x = y / z`, `x = y % z` | `div`, `rem` |
| `x = y < z` | `slt x, y, z` |
| `si t ir Bi sino Bj` | `bnez t, Bi` y, si Bj no sigue, `j Bj` |
| `x = campo xs, i` | `ld x, 8*i(xs)` |
| `x = cons y, z` | reservar 24 bytes, escribir cabecera, `sd y`, `sd z` |
| `x = llamar f(a, b)` | argumentos en `a0`, `a1`; `call f`; resultado en `a0` |

## Selección de instrucciones por cobertura de árboles: *maximal munch* y programación dinámica

> **Imagínalo así.** Cubrir un piso con baldosas de varios tamaños y precios. Las grandes salen más baratas por metro, pero a veces una baldosa grande y cara obliga a rellenar un hueco raro con otras tres, y habría salido mejor con baldosas medianas. Elegir la mayor baldosa que cabe, siempre, es un método rápido. Probar las combinaciones para cada rincón y quedarse con la más barata es otro, que cuesta más pero no se equivoca.

Una expresión del programa es un **árbol**: los operadores son nodos internos y las variables y constantes son hojas. Una instrucción de la máquina implementa un **patrón** (*tile*, «baldosa»): un trozo de árbol con un **costo**. `add` cubre un nodo `ADD` con dos hijos en registros; `addi`, un `ADD` cuyo hijo derecho es una constante pequeña; `ld` con desplazamiento cubre tres nodos de una vez, `MEM(ADD(r, c))`. Una **cobertura** (*tiling*) es un conjunto de patrones que cubre cada nodo exactamente una vez, y su costo es la suma de los de sus patrones. En una máquina cuyas instrucciones se pueden cobrar por número o por latencia, la mejor cobertura es la de menor costo.

La figura cubre `M[p + 8] + x * 4` (leer de memoria en `p + 8` y sumarle `x` por cuatro) con una máquina de juguete que tiene una instrucción compuesta cara, `addm`, «suma lo que hay en memoria».

*Diagrama: **Dos coberturas del mismo árbol.** A la izquierda, *maximal munch*: en la raíz elige el patrón que cubre más nodos, `addm` (cuesta 3), y deja la suma y el producto a `addi` y `slli`: costo 5. A la derecha, la programación dinámica: compara y elige `add` en la raíz, `ld` con desplazamiento para la lectura y `slli` para `x * 4`: costo 3. Cada color es una instrucción.* ([ver el diagrama](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-diagrama-2))

### Maximal munch: de arriba abajo, lo más grande

El algoritmo **maximal munch** («el bocado máximo») baja desde la raíz: de todos los patrones que casan en el nodo, **elige el que cubre más nodos** (si empatan, el de menor costo) y repite con los subárboles que queden descubiertos. Es lineal en el tamaño del árbol y fácil de escribir a mano, y por eso lo usan los generadores sencillos, `ceibac` incluido. Casi siempre da buen código: en RISC-V el patrón más grande suele ser también el más barato. Pero es una decisión **local**: no mira cuánto cuesta lo que deja sin cubrir.

### Programación dinámica: de abajo arriba, el mínimo

La alternativa es calcular, para **cada nodo** $v$, el costo $C(v)$ de la mejor cobertura de su subárbol, desde las hojas hacia la raíz. Si un patrón $p$ casa en $v$ y deja los subárboles $v_1, \dots, v_m$ sin cubrir (sus «agujeros»), entonces

$$
C(v) = \min_{p \text{ casa en } v}\Bigl(\text{costo}(p) + \sum_{i=1}^{m} C(v_i)\Bigr), \qquad C(\text{registro}) = 0.
$$

Es la idea de Aho y Johnson (1976), de los generadores `Twig` y `BURG` y de `iburg` (Fraser, Hanson y Proebsting, 1992):

```
function cubrir(n: Nodo, patrones: Patron[]): Cobertura {
  const memo = new Map<Nodo, Cobertura>();
  const mejor = (v: Nodo): Cobertura => {
    if (v.op === "REG") return { costo: 0, patron: null, huecos: [] };
    let res: Cobertura | undefined = memo.get(v);
    if (res) return res;
    for (const p of patrones) {
      const huecos = casar(p, v);                    // subárboles que el patrón deja en registros
      if (!huecos) continue;
      const costo = p.costo + huecos.reduce((s, h) => s + mejor(h).costo, 0);
      if (!res || costo < res.costo) res = { costo, patron: p, huecos };
    }
    memo.set(v, res!);
    return res!;
  };
  return mejor(n);
}
```

**Teorema 12.1** (la programación dinámica da la cobertura óptima de un árbol). Para un árbol y un conjunto de patrones tales que algún patrón casa en cada nodo, el algoritmo anterior devuelve una cobertura de costo mínimo, en tiempo $O(n \cdot |P| \cdot t)$ con $n$ nodos, $|P|$ patrones y $t$ el tamaño máximo de un patrón.

**Demostración · [Teorema 12.1](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#c12-teo-cobertura).** Por inducción sobre la altura de $v$. Una hoja que es un registro cuesta 0 y no hay nada que cubrir. Sea $v$ interno y $\mathcal{T}$ una cobertura óptima de su subárbol. Su patrón en la raíz, $p^*$, casa en $v$ y deja los agujeros $v_1, \dots, v_m$; el resto de $\mathcal{T}$ cubre cada $v_i$ por separado, sin compartir nada entre agujeros distintos, así que su costo es $\text{costo}(p^*) + \sum_i \text{costo}(\mathcal{T}_i)$, con $\mathcal{T}_i$ una cobertura de $v_i$. Por la hipótesis, $C(v_i)$ es el mínimo de esas coberturas, luego $\text{costo}(\mathcal{T}) \ge \text{costo}(p^*) + \sum_i C(v_i)$, que es el valor que el algoritmo considera para $p^*$; el mínimo sobre todos los patrones no puede ser mayor. Y el algoritmo construye una cobertura de ese costo. Cada nodo se calcula una vez y casar un patrón cuesta $O(t)$. $\blacksquare$

∎

La demostración usa que los agujeros son **independientes**: eso solo es cierto en un árbol. Si una subexpresión se comparte (un **DAG**, grafo dirigido sin ciclos: *directed acyclic graph*), cubrirla una vez para dos usos ya no se descompone y el problema de la cobertura óptima es NP-completo (*NP-complete*: no se conoce un algoritmo rápido para todos los casos); los compiladores lo resuelven con heurísticas. LLVM (la infraestructura de compiladores del [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html)) trabaja sobre un DAG por bloque (`SelectionDAG`, con los patrones escritos en `TableGen`, el lenguaje de descripción de máquinas de LLVM) y desde hace años desarrolla una versión por pasos, *GlobalISel* (*global instruction selection*); `gcc` usa descripciones de máquina con patrones. `ceibac` parte el código de tres direcciones en árboles: un temporal que se usa una sola vez se pega como hijo de su único uso, y los que se usan varias veces quedan en un registro.

> **Laboratorio interactivo: Cubre un árbol de expresiones con patrones de instrucciones y compara el costo de *maximal munch* con el óptimo**
>
> Escribe una expresión o elige una de la lista. El laboratorio dibuja el árbol dos veces, pintando con un color cada instrucción que lo cubre, y lista el ensamblador de cada cobertura. Cambia el costo de cada patrón, apaga alguno, o enciende la extensión Zba (*address generation*: instrucciones que desplazan y suman en una) y la instrucción compuesta cara `addm`: con ella, *maximal munch* paga de más en `M[p + 8] + x * 4`.
>
> Cada color es una instrucción: cubre los nodos que pinta. Con el RISC-V de base, *maximal munch* y el óptimo coinciden. Activa la instrucción compuesta cara `addm` y usa `M[p + 8] + x * 4`: el patrón más grande ya no es el más barato. Apaga `slli*` y mira cómo `x * 8` deja de ser un desplazamiento y pasa a `mul`; con `x * 3` no hay desplazamiento posible, y subir el costo de `mul` a 6 solo sube el total.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-lab-2

### Práctica (en el navegador): Mira cómo clang y gcc cubren la misma expresión en RISC-V

Los compiladores de verdad hacen esta cobertura con cientos de patrones. Necesitas un navegador y conexión; no hay que registrarse.

1. Abre `https://godbolt.org/` y elige el lenguaje **C**.
2. Borra el editor y escribe:

```
long f(long *p, long x) {
    return p[1] + x * 4;
}
```

3. En el panel del compilador elige **RISC-V (64-bits) gcc (trunk)** y escribe `-O2` en las opciones.
4. Cambia el compilador por **RISC-V rv64gc clang (trunk)** y mira la salida.
5. Agrega a las opciones de gcc `-march=rv64gc_zba` y vuelve a mirar.
6. Cambia el compilador por **x86-64 gcc (trunk)** con `-O2`.

**Qué observar:** `p[1]` es la lectura de memoria en `p + 8`, y gcc la cubre con **una sola** carga, `ld a0,8(a0)`, que absorbe la suma de la dirección (el patrón de tres nodos del capítulo). `x * 4` no usa `mul`: es un desplazamiento, `slli a1,a1,2`, y después un `add`. Con la extensión `Zba` desaparecen dos instrucciones y aparece `sh2add a0,a1,a0`, que desplaza y suma en una sola: el patrón `ADD(SHL(r, 2), r)`. En x86-64, `leaq (%rax,%rsi,4), %rax` cubre la suma y la multiplicación por cuatro con **un** patrón, porque la dirección efectiva de x86 ya los incluye. Los nombres de los registros pueden variar entre versiones.

## Rangos de vida y el grafo de interferencia

La asignación necesita saber **cuándo** necesita guardarse cada variable. Una variable está **viva** (*live*) en un punto del programa si su valor actual se va a leer más adelante por algún camino; el análisis de variables vivas es el del [capítulo 8](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html) (hacia atrás, hasta el punto fijo). Los puntos donde una variable está viva forman su **rango de vida** (*live range*). En `sin_divisor`, `n` y `d` viven todo el ciclo, porque la arista de retorno de B5 a B1 las lleva a la vuelta siguiente (el análisis converge en 3 pasadas); cada temporal vive solo de su definición a su único uso.

**Definición 12.2** (interferencia). Dos variables **interfieren** (*interfere*) si una se define en un punto donde la otra está viva, salvo que la definición sea una copia entre ellas. El **grafo de interferencia** (*interference graph*) tiene una variable por vértice y una arista por cada par que interfiere. Dos variables que no interfieren pueden compartir un registro.

*Diagrama: **Rangos de vida e interferencia de `sin_divisor`.** A la izquierda, un rango por variable sobre las posiciones lineales de los bloques: `n` y `d` cruzan el ciclo entero y los cuatro temporales viven un instante. A la derecha, el grafo resultante: nueve aristas (`n`–`d` y cada una de las dos con `t1` a `t4`); los temporales no interfieren entre sí, y por eso podrán compartir registro. Con grados `n` 5, `d` 5, cada temporal 2, y costos de derramar 21, 51 y 20.* ([ver el diagrama](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-diagrama-3))

La excepción de las copias importa: en `x = y`, ambas valen lo mismo justo después, y si no interfieren por otros motivos pueden ocupar el mismo registro y la copia desaparece (se llama **coalescencia**, *coalescing*; George y Appel la refinaron en 1996). Tampoco hay que dejar que el grafo se infle con detalles de la máquina: una variable que vive a través de una llamada interfiere con todos los registros que la llamada puede destruir (los `t` y `a` de RISC-V), así que solo cabe en un registro guardado `s` o se derrama; y los parámetros llegan **ya coloreados** (`n` en `a0`, `d` en `a1`). Un asignador completo agrega estas aristas; el laboratorio de esta sección no, y en el ciclo de `sin_divisor`, que no llama a nadie, no hacen falta.

Hay una razón de fondo para no esperar que el problema sea fácil:

**Teorema 12.3** (todo grafo es el grafo de interferencia de algún programa). Para todo grafo $G$ existe un programa cuyo grafo de interferencia es $G$.

**Demostración · [Teorema 12.3](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#c12-teo-chaitin).** Dado $G = (V, E)$, sea una variable por vértice. Para cada arista $\{u, v\} \in E$ se emite `u = 1; v = 2; escribir u, v`: al definir `v`, `u` está viva (se lee después), así que $u$ y $v$ interfieren. Para cada vértice aislado, `u = 1; escribir u, u`. Fuera del trozo de su arista, cada variable se redefine antes de leerse, por lo que está muerta: dos variables que no comparten arista nunca están vivas a la vez. $\blacksquare$

∎

Colorear un grafo con $k$ colores es NP-completo para $k \ge 3$ (la [coloración](https://aaramirez.github.io/matematicas-discretas/11-coloracion-y-planaridad.html) se estudia en *Matemáticas discretas*), así que asignar registros óptimamente lo es también. Pero los programas en forma **SSA** ([capítulo 7](https://aaramirez.github.io/compiladores/07-ssa.html)) tienen grafos de interferencia **cordales** (*chordal*): sin ciclos largos sin cuerda, y esos se colorean en tiempo polinómico con tantos colores como la mayor clique (Hack, Grund y Goos, 2006). Es una de las razones por las que los compiladores modernos asignan registros sobre SSA.

## Asignación por coloración de grafos: Chaitin y Briggs

Asignar registros es **colorear** el grafo con $k$ colores, uno por registro, de modo que dos vértices unidos no compartan color. Gregory Chaitin y sus colegas, en IBM, lo propusieron en 1981 y lo refinaron en 1982. La idea es de Kempe (1879), para el teorema de los cuatro colores:

**Teorema 12.4** (simplificar: un vértice de grado menor que k se puede dejar para el final). Si $v$ tiene menos de $k$ vecinos en $G$, entonces $G$ es $k$-coloreable si y solo si $G - v$ lo es.

**Demostración · [Teorema 12.4](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#c12-teo-kempe).** Si $G$ es $k$-coloreable, la misma coloración restringida a $G - v$ sirve. Al revés, dada una coloración de $G - v$ con $k$ colores, los vecinos de $v$ usan a lo sumo $\deg(v) < k$ colores distintos, así que queda al menos uno libre para $v$. $\blacksquare$

∎

De ahí sale el algoritmo en dos fases:

- **Simplificar** (*simplify*): mientras haya un vértice de grado menor que $k$, quitarlo del grafo y **apilarlo**.
- **Seleccionar** (*select*): desapilar y dar a cada vértice el menor color que no usen sus vecinos ya coloreados.

**Teorema 12.5** (simplificar y seleccionar siempre colorea si simplificar vació el grafo). Si la fase de simplificar quita todos los vértices, la de seleccionar colorea cada uno con a lo sumo $k$ colores, sin conflicto.

**Demostración · [Teorema 12.5](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#c12-teo-seleccionar).** Por inducción sobre el orden de desapilado. Al desapilar $v$, los únicos vecinos ya coloreados son los que quedaban en el grafo cuando $v$ se quitó (los que se quitaron antes están más abajo en la pila y se desapilan después). Eran menos de $k$, así que usan menos de $k$ colores y hay uno libre. $\blacksquare$

∎

Con tres registros, `sin_divisor` se colorea sin tropiezo: la fase de simplificar quita `t1`, `t2`, `t3` (grado 2 < 3), luego `n` (que ya perdió a los temporales), luego `d` y `t4`; al desapilar, `t4` toma el registro 0, `d` el 1, `n` el 2 y `t3`, `t2` y `t1` el 0, porque no se tocan entre sí. Es el listado de arriba, con los colores traducidos a registros: los cuatro temporales comparten `t0`, y `n` y `d` ya llegaban en `a0` y `a1`.

```
function colorear(g: Grafo, k: number, variante: "chaitin" | "briggs"): Coloracion {
  const quedan = new Set(g.nodos);
  const grado = (n: string) => g.adj[n].filter(m => quedan.has(m)).length;
  const pila: { n: string; candidato: boolean }[] = [];
  const derramadas: string[] = [];
  while (quedan.size > 0) {
    let elegido = g.nodos.find(n => quedan.has(n) && grado(n) < k);          // simplificar
    if (elegido !== undefined) { pila.push({ n: elegido, candidato: false }); quedan.delete(elegido); continue; }
    // ninguno es simplificable: el de menor costo / grado
    elegido = g.nodos.filter(n => quedan.has(n)).reduce((a, b) => g.costo[a] / grado(a) <= g.costo[b] / grado(b) ? a : b);
    quedan.delete(elegido);
    if (variante === "briggs") pila.push({ n: elegido, candidato: true });  // optimista: se decide al colorear
    else derramadas.push(elegido);                                           // Chaitin: se derrama ya
  }
  const colores: Record<string, number> = {};
  while (pila.length > 0) {                                                  // seleccionar
    const { n } = pila.pop()!;
    const usados = new Set(g.adj[n].filter(m => colores[m] !== undefined).map(m => colores[m]));
    let c = 0; while (usados.has(c)) c++;
    if (c < k) colores[n] = c; else derramadas.push(n);
  }
  return { colores, derramadas };
}
```

*Diagrama: **Colorear `sin_divisor`.** A la izquierda, con $k = 3$: la pila que deja *simplificar* y la coloración final, sin derrames. A la derecha, con $k = 2$: ningún vértice tiene grado menor que 2, así que se elige el de menor costo entre grado, `n` (21 / 5 = 4,2), que pasa a la pila de la máquina. Con trazo discontinuo, `n` y sus aristas ya no cuentan.* ([ver el diagrama](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-diagrama-4))

### Briggs: el optimismo

Cuando ningún vértice tiene grado menor que $k$, Chaitin **derrama** de inmediato el que menos cuesta. Preston Briggs, Keith Cooper y Linda Torczon (1994) notaron que un vértice con $k$ vecinos o más **puede** colorearse igual, si sus vecinos repiten colores. La variante **optimista** (*optimistic*) lo apila como *candidato* y decide al seleccionar: si en ese momento queda un color libre, no se derrama.

**Ejemplo 12.6** (un ciclo de cuatro variables con dos registros). Cuatro variables `a`, `b`, `c`, `d` con aristas `a–b`, `b–c`, `c–d`, `d–a` (un ciclo de cuatro). Todas tienen grado 2, ninguna es menor que $k = 2$: Chaitin derrama una. Briggs apila `a` como candidata, simplifica las demás y, al desapilar, `a` ve a `b` y `d` con el mismo color y toma el otro: `a, c` con el 0 y `b, d` con el 1, sin derrames. El laboratorio trae esta función.

> **Laboratorio interactivo: El grafo de interferencia de una función: elige *k* registros y mira la coloración y las variables que se derraman**
>
> Parte con `sin_divisor`, edita el código intermedio o elige otra función. Mueve *k* de 1 a 6, cambia entre Chaitin y Briggs y avanza paso a paso por las fases de simplificar y seleccionar. La tabla da el grado, el costo de derramar y el registro de cada variable.
>
> Con `sin_divisor` y *k* = 3 no se derrama nada: los cuatro temporales comparten un registro. Baja a *k* = 2 y se derrama `n`, la variable con menor costo entre grado. Elige «Cuatro variables en ciclo» con *k* = 2: Chaitin derrama una variable porque ningún nodo tiene grado menor que 2, y Briggs, que apila el candidato y decide al colorear, la colorea con dos registros. Los pasos recorren las dos fases: simplificar (quitar y apilar) y colorear (desapilar).
>
> Se usa en la página: https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-lab-1

## Derrames: qué variable va a memoria cuando no alcanzan los registros

Si el grafo no se colorea con $k$ colores, alguna variable vive en la **pila** y no en un registro: se **derrama** (*spill*). El costo no es el mismo para todas. Derramar `x` cambia cada uso por una **carga** (`ld`) y cada definición por un **almacenamiento** (`sd`): cuanto más se usa, más cuesta, y mucho más si es dentro de un ciclo. `ceibac` estima el costo como la suma de usos y definiciones **ponderada por 10 elevado a la profundidad de ciclo** (los parámetros cuentan una definición fuera del ciclo). En `sin_divisor`, `n` cuesta 21 (dos usos en el ciclo, 10 cada uno, y su definición como parámetro) y `d` cuesta 51.

La heurística de Chaitin elige derramar el vértice de menor **costo / grado**: poco costoso de derramar y que, al salir, libera a muchos vecinos. Con $k = 2$: `n` vale 21 / 5 = 4,2; `d`, 51 / 5 = 10,2; cada temporal, 20 / 2 = 10. Se derrama `n`. Con Briggs sale lo mismo, porque `n` no se puede colorear.

Hay que reescribir el código. Con `n` en la pila, un `sd` la guarda al entrar y un `ld` la trae antes de cada uso, a un registro nuevo de vida corta:

```
sin_divisor2:           # a0 = n, a1 = d
    addi sp, sp, -16
    sd   a0, 0(sp)      # n va a la pila
.B1:
    mul  t0, a1, a1     # t1 = d * d
    ld   t1, 0(sp)      # recarga de n
    blt  t1, t0, .B2
    rem  t0, t1, a1     # t3 = n % d
    bnez t0, .B5
    li   a0, 0
    addi sp, sp, 16
    ret
.B5:
    addi a1, a1, 1
    j    .B1
.B2:
    li   a0, 1
    addi sp, sp, 16
    ret
```

El ciclo pasa de 6 a **7 instrucciones por vuelta**, y la función de 10 a 15. Hay dos sutilezas. Primero, la recarga necesita un registro: aquí `t1` es el registro de **recarga** (*reload*), que un asignador real o reserva fuera de los $k$ o hace entrar en el grafo (en cuyo caso se vuelve a colorear: se repite el ciclo *construir, simplificar, derramar, reconstruir* de Chaitin hasta que no haya derrames nuevos). Con `blt` se necesitan a la vez `t1`, `t0` y `d`: son tres registros, de modo que la cuenta honesta en una máquina de carga y almacenamiento para esta función es $k = 3$, y el grafo con $k = 2$ solo dice **quién** se derrama. Segundo, no todo se derrama: una constante se **rematerializa** (*rematerialize*: se recalcula con `li` en lugar de guardarse), y los compiladores modernos **parten los rangos de vida** (*live-range splitting*) para derramar solo en el tramo donde falta sitio, como hace el asignador voraz (*greedy*) de LLVM.

### Práctica (en el navegador): Mira los derrames de x86-64 frente a RISC-V en Compiler Explorer

x86-64 tiene 16 registros enteros (15 utilizables sin contar `rsp`); RISC-V, 32. Una función con muchas variables vivas a la vez debería derramar antes en x86-64. Necesitas un navegador y conexión; no hay que registrarse.

1. Abre `https://godbolt.org/`, elige **C** y pega este programa (16 valores que se usan en cada vuelta de un ciclo):

```
long sumar(const long *a, long n) {
    long v0 = a[0], v1 = a[1], v2 = a[2], v3 = a[3];
    long v4 = a[4], v5 = a[5], v6 = a[6], v7 = a[7];
    long v8 = a[8], v9 = a[9], v10 = a[10], v11 = a[11];
    long v12 = a[12], v13 = a[13], v14 = a[14], v15 = a[15];
    long s = 0;
    for (long i = 0; i < n; i++) {
        s = (s ^ v0) + i;  s = (s ^ v1) + i;  s = (s ^ v2) + i;  s = (s ^ v3) + i;
        s = (s ^ v4) + i;  s = (s ^ v5) + i;  s = (s ^ v6) + i;  s = (s ^ v7) + i;
        s = (s ^ v8) + i;  s = (s ^ v9) + i;  s = (s ^ v10) + i; s = (s ^ v11) + i;
        s = (s ^ v12) + i; s = (s ^ v13) + i; s = (s ^ v14) + i; s = (s ^ v15) + i;
    }
    return s;
}
```

2. Elige el compilador **x86-64 gcc (trunk)** con la opción `-O2`. Busca la etiqueta `.L3` y el salto que vuelve a ella.
3. Abre un segundo panel de compilador (**Add new → Compiler**) con **RISC-V (64-bits) gcc (trunk)** y `-O2`, y busca el mismo ciclo.
4. Cuenta las instrucciones que mencionan `rsp` (x86-64) o `(sp)` (RISC-V) **dentro** del ciclo.
5. Repite con 34 valores: sigue el patrón y agrega líneas `v16`…`v33`.

**Qué observar:** con 16 valores, x86-64 tiene **cinco** accesos a la pila dentro del ciclo (instrucciones como `xorq -32(%rsp), %rax`), que son los derrames del capítulo: los operandos de memoria son la forma de x86 de leer una variable derramada. RISC-V tiene **cero** dentro del ciclo; solo guarda y restaura `s0` a `s3` fuera de él, que no es un derrame sino la convención de llamada de la sección final. Con 34 valores, RISC-V también derrama (en las pruebas hechas, 23 accesos en x86-64 y 11 en RISC-V). Las cifras exactas cambian con la versión del compilador; el patrón, no.

## Asignación por barrido lineal: la que usan los JIT

La coloración construye un grafo y lo recorre varias veces: da buen código, pero cuesta. Un **JIT** (*just-in-time*, [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html)) compila mientras el programa corre y no puede esperar. Massimiliano Poletto y Vivek Sarkar propusieron en 1999 el **barrido lineal** (*linear scan*): numerar las instrucciones en orden, resumir cada variable en un **intervalo** $[\text{inicio}, \text{fin})$ (del primer punto donde se define al último donde se usa, **ignorando los huecos**) y asignar registros en **una sola pasada** por los intervalos ordenados por inicio:

```
function barridoLineal(ints: Intervalo[], R: number): Map<string, number | "pila"> {
  const res = new Map<string, number | "pila">();
  const libres = [...Array(R).keys()];                    // registros disponibles
  let activos: Intervalo[] = [];                          // ordenados por fin creciente
  for (const i of [...ints].sort((a, b) => a.inicio - b.inicio)) {
    for (const j of [...activos]) {                       // expirar los que ya terminaron
      if (j.fin > i.inicio) break;
      activos = activos.filter(x => x !== j); libres.push(res.get(j.nombre) as number);
    }
    if (libres.length === 0) {                            // derramar el que termina más tarde
      const ult = activos[activos.length - 1];
      if (ult.fin > i.fin) { res.set(i.nombre, res.get(ult.nombre)!); res.set(ult.nombre, "pila"); activos.pop(); }
      else { res.set(i.nombre, "pila"); continue; }
    } else res.set(i.nombre, libres.pop()!);
    activos.push(i); activos.sort((a, b) => a.fin - b.fin);
  }
  return res;
}
```

*Diagrama: **Barrido lineal de `sin_divisor` con $R = 2$.** `n` y `d` ocupan los dos registros desde la posición 0. Cuando empieza `t1` no hay registro libre: el algoritmo derrama el activo que **termina más tarde**, que empata entre `n` y `d` y se queda con `d`, y `t1` usa su registro; `t2`, `t3` y `t4` lo reutilizan cuando el anterior expira. Abajo, la comparación con la coloración.* ([ver el diagrama](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-diagrama-5))

**Teorema 12.7** (el barrido lineal no comparte un registro entre intervalos que se solapan). En todo momento, los intervalos activos tienen registros distintos, así que dos intervalos que se solapan nunca reciben el mismo registro.

**Demostración · [Teorema 12.7](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#c12-teo-barrido).** Un registro entra a la lista de libres solo cuando su intervalo expira (su fin es menor o igual que el inicio del que llega) o cuando se derrama. Al asignarlo a un intervalo $i$ sale de la lista y queda activo hasta que expire. Mientras un intervalo está activo, su registro no está en la lista, y nadie más lo recibe; cuando $i$ llega, todos los activos tienen fin mayor que su inicio, es decir, **son los que se solapan con $i$**, y $i$ toma un registro que no es de ninguno de ellos. Al derramar $j$ para dar su registro a $i$, $j$ sale de los activos, así que el registro no queda en dos a la vez. $\blacksquare$

∎

Con $R = 3$ no se derrama nada. Con $R = 2$ sale un hecho que enseña lo que cuesta ser rápido: el barrido lineal **no mira costos**, solo los fines de los intervalos, y entre `n` y `d`, que terminan juntos, se queda con la última que entró, `d`: la que se usa tres veces por vuelta, no la que la coloración eligió. Los asignadores de los JIT lo compensan con mejores criterios y con la partición de los intervalos, como el de Wimmer y Mössenböck (2005), que usa el compilador cliente C1 de HotSpot. Según su documentación, V8 asigna con una variante de barrido lineal en TurboFan y en una sola pasada en Liftoff, su compilador base de WebAssembly. Los compiladores que compilan una vez, como `gcc` y LLVM con `-O2`, pagan el grafo (o equivalente) a cambio de mejor código. HotSpot C2, el compilador optimizador de la JVM, colorea grafos.

## Planificación de instrucciones y la convención de llamada

### Planificar: esconder la latencia

Un procesador con **segmentación** (*pipeline*, [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html)) no puede usar el resultado de una carga en la instrucción siguiente: tarda varios ciclos. La **planificación de instrucciones** reordena las instrucciones de un bloque, sin cambiar su resultado, para llenar esas esperas. Se hace con un **grafo de dependencias**: un vértice por instrucción y una arista por cada dato que una produce y otra usa, con la latencia como peso. El algoritmo habitual, la **planificación por listas** (*list scheduling*), emite en cada ciclo una instrucción lista, eligiendo la que tenga el camino crítico más largo hasta el final. Hallar el orden óptimo es NP-difícil (*NP-hard*: al menos tan difícil como los NP-completos), y la heurística da casi siempre lo bueno.

**Ejemplo 12.8** (dos cargas y dos sumas). Con una carga que tarda 3 ciclos y una suma que tarda 1, en un procesador en orden que emite una instrucción por ciclo: `ld t0,0(a0)`, `add t1,t0,t0`, `ld t2,8(a0)`, `add t3,t2,t2` tarda **8 ciclos** (cada suma espera a su carga). Reordenado, `ld t0`, `ld t2`, `add t1`, `add t3` tarda **5**: la segunda carga se emite mientras llega la primera.

Planificar y asignar registros **se estorban**: adelantar cargas deja más valores vivos a la vez y sube la presión sobre los registros, y reordenar después de asignar queda limitado por las dependencias falsas que crean los registros reutilizados. Por eso los compiladores planifican antes y después de asignar, y los procesadores **fuera de orden** (*out-of-order*, los de teléfonos y servidores) recuperan buena parte de lo que el compilador no ordenó. En `sin_divisor` casi no hay nada que reordenar: cada instrucción depende de la anterior.

### La convención de llamada

La **convención de llamada** (*calling convention*) es el contrato entre quien llama (*caller*) y quien es llamado (*callee*). La de RISC-V (la *psABI*, *processor-specific application binary interface*, estándar) reparte los 32 registros así:

- `a0`–`a7`: los argumentos; `a0` y `a1`, además, el resultado. Los guarda **quien llama**, si los necesita después.
- `t0`–`t6`: temporales; los guarda quien llama.
- `s0`–`s11`: **guardados**; los preserva **el llamado**: si los usa, los guarda en su **marco** (*stack frame*, su zona de la pila) y los restaura.
- `ra`: la dirección de retorno; la guarda **quien llama**, y una función que llama a otras la guarda en su marco. `sp`: el puntero de pila, siempre múltiplo de 16 bytes; lo preserva **el llamado**, que lo deja como lo encontró.

El reparto es una decisión del asignador: una variable que vive a través de una llamada va a un `s` (se paga una vez guardarlo en el **prólogo**, las instrucciones con que la función arma su marco al entrar; el **epílogo** es lo mismo al revés, al salir) o se derrama; una de vida corta usa un `t` y no cuesta nada. En `primos.ceiba`, `es_primo` recibe la clausura en `a0` y `n` en `a1`; para llamar a `sin_divisor(n, 2)` mueve `n` a `a0` y pone 2 en `a1`, y como la llamada está en **posición de cola** salta con `tail` y reutiliza su marco: no guarda `ra` y la pila no crece.

```
es_primo:               # a0 = clo, a1 = n
    li   t0, 2
    blt  a1, t0, .falso # n >= 2
    mv   a0, a1         # n pasa a ser el primer argumento
    li   a1, 2          # d = 2
    tail sin_divisor    # llamada de cola: sin marco, sin guardar ra
.falso:
    li   a0, 0          # false
    ret
```

Una función que llama a otras, sin ser de cola, necesita un marco: `addi sp, sp, -N`, guarda `ra`, los `s` que use y las variables derramadas, y los restaura al volver (el capítulo 7 de *Arquitectura del computador* detalla los marcos, en [funciones y pila](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html)). La figura muestra ambas cosas. Las funciones **hoja** (*leaf*) como `sin_divisor`, que no llaman a nadie, se arreglan solo con temporales y no necesitan marco; en la versión con derrame, el `addi sp` crea el suyo.

*Diagrama: **La convención de llamada.** A la izquierda, `es_primo` recibe `clo` en `a0` y `n` en `a1`, reordena los argumentos y salta a `sin_divisor` con `tail`. A la derecha, el marco de una función que llama a otras, de la dirección alta a la baja: registros guardados, `ra`, variables derramadas y argumentos que no caben en registros; `sp` apunta al fondo.* ([ver el diagrama](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html#12-diagrama-6))

> **Un caso real.** Un operador FTTH de la región compila un motor de reglas pequeño, que filtra eventos de la red, a una máquina virtual con un JIT. En una versión nueva, una regla con docenas de condiciones encadenadas hizo el programa más lento justo en el ciclo caliente. El perfil mostró accesos a la pila donde no había variables en el código: eran derrames del JIT, que con tantas condiciones vivas a la vez se quedaba sin registros. La solución no tocó al compilador: partieron la regla en dos funciones, y cada una cupo en los registros. Es la sección de derrames vista desde el otro lado: cuando el código se ve lento y no hay un motivo en el código fuente, conviene mirar el ensamblador.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Escribe en RV64 la línea `t1 = d * d` de `sin_divisor` con enteros **etiquetados** (`2n + 1`), con la fórmula de los capítulos 10 y 11 para multiplicar.

**Pista.** La fórmula es $((a \gg 1) \cdot (b - 1)) + 1$. Los desplazamientos aritméticos son `srai`.

**Solución.** Con `d` en `a1`: `srai t0, a1, 1` (quita la etiqueta de un factor), `addi t1, a1, -1` (el otro factor, ya multiplicado por 2), `mul t0, t0, t1` y `addi t0, t0, 1` (vuelve a poner la etiqueta). Son cuatro instrucciones en lugar de una, y piden dos registros temporales (aquí `t0` y `t1`) en lugar de uno. El grafo de interferencia gana un nodo.

**Ejercicio 12.2** ★☆☆. En el laboratorio de cobertura, con la instrucción compuesta `addm` encendida y los costos por defecto, cubre `M[p] + M[q]`. ¿Cuánto cuestan *maximal munch* y el óptimo, y por qué difieren?

**Pista.** En la raíz hay dos patrones: `add` y `addm`. Mira cuántos nodos cubre cada uno y qué deja sin cubrir.

**Solución.** *Maximal munch* elige `addm` en la raíz (cubre `ADD` y una `MEM`, 2 nodos contra 1 de `add`), cuesta 3 y deja `M[p]` para un `ld` (1): total 4. El óptimo usa `add` (1) y dos `ld` (1 cada uno): total 3. `addm` es el patrón más grande pero no el más barato por nodo: 3 por dos nodos frente a 2 por la `add` y el `ld`.

**Ejercicio 12.3** ★★☆. Para la función `f(x)` con `t1 = x + 1`, `t2 = t1 * 2`, `t3 = t1 + t2`, `ret t3`, calcula el grafo de interferencia y di cuántos registros necesita.

**Pista.** Mira dónde se define cada variable y quién está viva en ese momento. Recuerda que una variable cuyo último uso es la instrucción que define otra no interfiere con ella.

**Solución**

`x` muere en la definición de `t1`: no interfiere con nadie. `t1` está viva cuando se define `t2` (se usa en `t3`): arista `t1–t2`. `t3` se define cuando `t1` y `t2` mueren: ninguna arista. El grafo tiene **una** arista, y dos registros bastan (por ejemplo `x`, `t1` y `t3` en uno, `t2` en otro).

**Ejercicio 12.4** ★★☆. Demuestra que, con $k = 2$, un ciclo de cuatro vértices no puede simplificarse en la fase de Chaitin, pero se colorea. ¿Qué hace la variante optimista que no hace la de Chaitin?

**Pista.** Calcula el grado de cada vértice y compáralo con $k$. Después colorea a mano alternando.

**Solución.** Todos los vértices tienen grado 2, que no es menor que 2: *simplificar* no puede quitar ninguno, y Chaitin derrama uno. Pero el ciclo de cuatro es bipartito: `a, c` con el color 0 y `b, d` con el 1 es una coloración válida. Briggs apila un vértice como candidato, simplifica el resto (al quitarlo, los demás bajan a grado 1) y, al desapilarlo, ve que sus dos vecinos tienen el mismo color: queda uno libre.

**Ejercicio 12.5** ★★☆. Aplica el barrido lineal con $R = 2$ a los intervalos $A = [0, 9)$, $B = [1, 4)$, $C = [2, 7)$ y $D = [5, 6)$. ¿Cuál se derrama?

**Pista.** Ordena por inicio. Cuando no hay registro libre, derrama el activo que termina más tarde (o el que llega, si termina aún más tarde).

**Solución**

`A` toma `r0` y `B` toma `r1`. Llega `C` (inicio 2): no hay libres; el activo que termina más tarde es `A` (fin 9 > fin de `C`, 7), así que se derrama `A` y `C` toma `r0`. Llega `D` (inicio 5): `B` ya expiró (fin 4 ≤ 5), `r1` queda libre y `D` lo toma. Se derrama `A`.

**Ejercicio 12.6** ★★★. Escribe `es_primo` sin llamada de cola, con una `call` a `sin_divisor`, y cuenta las instrucciones del prólogo y del epílogo. ¿Qué cambia respecto a la versión con `tail`?

**Pista.** Una función que hace `call` pisa `ra`: tiene que guardarlo antes y restaurarlo después, y `sp` debe seguir alineado a 16.

**Solución.** Un marco mínimo de 16 bytes: prólogo `addi sp, sp, -16` y `sd ra, 8(sp)` (2 instrucciones); la llamada es `call sin_divisor`; epílogo `ld ra, 8(sp)`, `addi sp, sp, 16` y `ret` (3). Hace falta repetir el epílogo en la rama `.falso`. Son 5 instrucciones más por cada camino, y la pila crece un marco por cada `es_primo` activo; con `tail` no crece. Por eso un compilador que conoce la llamada de cola la prefiere.

## La idea clave

Asignar registros es colorear un grafo: dos variables vivas a la vez no pueden compartir registro, y cuando no alcanzan los colores, algo se derrama a memoria. Simplificar se justifica porque un vértice de grado menor que $k$ siempre tiene color libre al final; Chaitin derrama el de menor costo entre grado, y Briggs espera a colorear para ver si de verdad no cabe. El barrido lineal sacrifica calidad por velocidad y es el de los JIT. Antes, la selección de instrucciones cubre el árbol con patrones: *maximal munch* es local y rápido, y la programación dinámica es óptima en árboles. Y todo cuelga de una convención de llamada que dice dónde están los argumentos y quién conserva qué registro.

## Pruébate

### Pruébate

- **¿Cuándo interfieren dos variables?**
  Respuesta: Cuando una se define mientras la otra está viva (salvo en una copia entre ellas): no pueden compartir registro.
- **¿Por qué se puede quitar primero un vértice de grado menor que k?**
  Respuesta: Porque al desapilarlo sus vecinos usarán menos de k colores y quedará uno libre, así que no limita al resto del grafo.
- **¿Qué variable derrama Chaitin en `sin_divisor` con 2 registros y por qué?**
  Respuesta: `n`: el menor cociente costo entre grado (21 / 5 = 4,2 frente a 10,2 de `d` y 10 de cada temporal).
- **¿En qué se diferencia *maximal munch* de la programación dinámica?**
  Respuesta: El primero elige en cada nodo el patrón que cubre más y no mira el costo del resto; la segunda calcula el costo mínimo de cada subárbol y es óptima en árboles.
- **¿Qué reparto de registros hace RISC-V entre quien llama y quien es llamado?**
  Respuesta: `a0`–`a7`, `t0`–`t6` y `ra` los guarda quien llama; `s0`–`s11` los guarda el llamado, que también preserva `sp`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la coalescencia iterada de George y Appel y cómo evita que juntar dos variables vuelva el grafo incolorable?
   Pista: busca «iterated register coalescing».
2. ¿Por qué el grafo de interferencia de un programa en SSA es cordal y qué permite eso?
   Pista: busca «SSA-based register allocation chordal graph».
3. ¿Cómo asigna registros el asignador *greedy* de LLVM y qué es dividir un rango de vida (*live-range splitting*)?
   Pista: busca «LLVM greedy register allocator».
4. ¿Qué es el selector de instrucciones `GlobalISel` de LLVM y en qué se diferencia de `SelectionDAG`?
   Pista: busca «LLVM GlobalISel».
5. ¿Qué hacen los procesadores fuera de orden con el orden de instrucciones que el compilador emitió?
   Pista: busca «out-of-order execution reorder buffer».

## Para saber más

### Para saber más

- [Compiler Explorer](https://godbolt.org/) · el ensamblador de gcc y clang para x86-64, RISC-V y muchos más, con la vista de las fases, en inglés
- [Especificación del conjunto de instrucciones RISC-V](https://riscv.org/specifications/) · el manual de RV64I y de las extensiones, en inglés
- [Convención de llamada de RISC-V (psABI)](https://github.com/riscv-non-isa/riscv-elf-psabi-doc) · quién guarda cada registro, en inglés
- [Register allocation (Wikipedia)](https://en.wikipedia.org/wiki/Register_allocation) · coloración, barrido lineal y las referencias originales de Chaitin, Briggs y Poletto, en inglés
- [Instruction Selection en LLVM](https://llvm.org/docs/CodeGenerator.html) · cómo cubre LLVM el DAG y asigna registros, en inglés
