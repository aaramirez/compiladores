---
titulo: "Una máquina virtual de pila para Ceiba"
curso: "Compiladores"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/compiladores/10-maquina-de-pila.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Una máquina virtual de pila para Ceiba

*Hasta aquí el compilador produjo grafos y código de tres direcciones; falta un destino que se pueda ejecutar. La máquina virtual de pila es el más fácil de generar: cada nodo del árbol empuja su resultado. Este capítulo diseña las 33 instrucciones del bytecode de Ceiba, las genera desde la representación intermedia, demuestra por qué el recorrido en postorden funciona y por qué la fusión de GUARDAR y CARGAR es correcta, ejecuta primos.ceiba con marcos y clausuras a la vista, y mide el resultado contra el intérprete de árboles: el resultado, honesto, no es el que se esperaría.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/10-maquina-de-pila.html.

El material de Computación está en proceso de curado: puede tener errores.

## Máquinas de pila y máquinas de registros: la JVM, la CPython y Lua

> **Imagínalo así.** Una calculadora de las que usan notación polaca inversa no tiene botón de «igual» ni paréntesis. Para sumar 3 y 4 se teclea `3`, `4`, `+`: los números se apilan como platos en una bandeja y cada operación toma los platos de arriba, los reemplaza por su resultado y deja la bandeja lista para la siguiente. Nadie dice dónde van los platos: siempre es «encima del último». Una máquina de pila es esa calculadora con saltos y llamadas.

Un **intérprete de árboles** (*tree-walking interpreter*), como el de [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html), recorre el árbol de sintaxis cada vez que ejecuta el programa. Una **máquina virtual** (*virtual machine*, VM) hace antes un trabajo: traduce el programa a una secuencia lineal de instrucciones sencillas, el **bytecode**, y un ciclo corto las ejecuta una tras otra. Es lo que el [capítulo 1](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html) llamó «algo en medio»: más cerca de la máquina que el árbol, más portátil que el código nativo. Para elegir el estilo de la máquina hay dos familias.

En una **máquina de pila** (*stack machine*), las instrucciones no nombran sus operandos: los toman de una pila y dejan el resultado en ella. `SUMAR` es una instrucción sin argumentos. En una **máquina de registros** (*register machine*), cada instrucción nombra los suyos: `ADD r1 r2 r3`. La primera da código compacto y fácil de generar; la segunda, menos instrucciones por programa.

| Máquina | Estilo | Una suma, por ejemplo | Dónde se ve su código |
|---|---|---|---|
| JVM (*Java Virtual Machine*; Java, Kotlin) | pila, con tipos | `iadd` | `javap -c` |
| CPython | pila | `BINARY_OP` | `python -m dis` |
| Lua desde 5.0 (2003) | registros, 32 bits por instrucción | `ADD A B C` | `luac -l` |
| Ignition (V8) | registros y un acumulador | `Add a0, [0]` | `node --print-bytecode` |
| WebAssembly | pila, con tipos | `i64.add` | [capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html) |
| ceibac (este capítulo) | pila | `SUMAR` | `ceibac --emitir pila` |

El equilibrio no es obvio. Shi, Gregg, Beatty y Ertl compararon las dos familias sobre la JVM (Shi y colegas, 2005): traduciendo el código de pila a registros se ejecutaban en promedio más de un 47 % menos de instrucciones, con un código solo 25 % más grande, y los programas tardaban 32 % menos con un `switch` como despacho. Lua adoptó los registros por eso: los autores de Lua 5.0 señalan que el código de registros evita muchos `push` y `pop`, que en Lua cuestan una copia de un valor etiquetado (Ierusalimschy y colegas, 2005). En contra, cada instrucción lleva más bytes porque nombra sus operandos. Ceiba usa pila por una razón de ingeniería: el generador es casi trivial y, como se verá, hay un destino real que también es de pila, WebAssembly.

### Práctica (en la terminal): El *bytecode* de CPython, una máquina de pila

Vas a pedirle a Python que muestre el *bytecode* de una función con un filtro, como el `filter` de `primos.ceiba`. Necesitas Python 3 instalado; no hay que instalar nada más.

```
# Windows (PowerShell)
python -c "import dis; dis.dis(lambda xs: [x for x in xs if x % 2])"

# macOS y Linux
python3 -c "import dis; dis.dis(lambda xs: [x for x in xs if x % 2])"
```

1. Lee la columna del medio: son los nombres de las instrucciones (`LOAD_FAST`, `BINARY_OP`, `POP_JUMP_IF_TRUE`, `JUMP_BACKWARD`…). Las versiones de Python cambian algunos nombres, pero la forma es la misma.
2. Busca en la salida las instrucciones que **cargan** una variable y las que **operan**: son el equivalente de las `CARGAR` y `SUMAR` que verás en Ceiba en este capítulo.
3. Cambia `x % 2` por `x * 2 + 1` y vuelve a correrlo.

**Qué observar:** el *bytecode* de CPython es el de una máquina de pila, con cargas, operaciones y saltos como los que diseña este capítulo. Hay instrucciones propias de Python (`GET_ITER`, `FOR_ITER`, `LIST_APPEND`) que Ceiba no necesita, y por cada operación, una carga por cada operando: la misma proporción de `CARGAR` que se medirá en `primos.ceiba`.

### Por qué generar código de pila es fácil

Para la expresión `d * d > n` de `sin_divisor`, el código de pila sale de recorrer el árbol en **postorden** (*post-order*): primero los hijos, de izquierda a derecha, y al final el nodo.

*Diagrama: **Un árbol se vuelve código de pila.** El árbol de `d * d > n` con sus nodos numerados en el orden de visita, y a la derecha la pila de operandos después de cada una de las cinco instrucciones, con `d = 4` y `n = 11`: `CARGAR d` deja 4; el segundo `CARGAR d`, 4 y 4; `MULT` los reemplaza por 16; `CARGAR n` agrega 11; `MAYOR` deja `true`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-diagrama-1))

Que esto funciona siempre es un lema pequeño, y su demostración muestra el truco de las demostraciones sobre código de pila: hay que probar algo más fuerte de lo que se necesita.

**Lema 10.1** (el postorden deja un valor encima de la pila). Sea $\mathrm{cod}(e)$ el código de pila de una expresión $e$ de constantes, variables y operadores binarios, definido por $\mathrm{cod}(n) = \texttt{CONST}\ n$, $\mathrm{cod}(x) = \texttt{CARGAR}\ x$ y $\mathrm{cod}(e_1 \oplus e_2) = \mathrm{cod}(e_1)\ \mathrm{cod}(e_2)\ \mathtt{OP}_{\oplus}$. Ejecutado sobre **cualquier** pila $\sigma$, termina con la pila $\sigma\,v$, donde $v$ es el valor de $e$, sin haber tocado $\sigma$.

**Demostración · [Lema 10.1](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#c10-lema-postorden).** Por inducción estructural sobre $e$, con $\sigma$ cualquiera. Si $e = n$ o $e = x$, la única instrucción empuja el valor y no toca lo de abajo. Si $e = e_1 \oplus e_2$: por hipótesis de inducción sobre $e_1$, $\mathrm{cod}(e_1)$ transforma $\sigma$ en $\sigma\,v_1$. Ahora $\mathrm{cod}(e_2)$ corre sobre la pila $\sigma\,v_1$, y la hipótesis vale para **cualquier** pila de partida, así que la deja como $\sigma\,v_1\,v_2$ y no toca $v_1$. Por último $\mathtt{OP}_\oplus$ saca dos valores y empuja $v_1 \oplus v_2$, que es el valor de $e$. $\blacksquare$

∎

Con el lema, una expresión se traduce sin conocer su contexto, y por eso es el destino más fácil de generar.

## Diseñar el *bytecode* de Ceiba

El bytecode de Ceiba tiene 33 instrucciones: una de sus decisiones más importantes es que hay **pocas** y que cada una hace una cosa. Sus operandos son locales: variables numeradas del marco, constantes, etiquetas de salto o conteos. Los valores de esta máquina son valores de JavaScript sin etiquetar; el etiquetado de la palabra de 64 bits (`2n + 1`) lo introduce el [capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html).

| Grupo | Instrucciones | Efecto sobre la pila |
|---|---|---|
| Constantes y variables | `CONST v`, `CARGAR i`, `GUARDAR i` | `→ v`; `→ local[i]`; `v →` |
| Aritmética y lógica | `SUMAR`, `RESTAR`, `MULT`, `DIV`, `MOD`, `NEG`, `NO`, `IGUAL`, `DISTINTO`, `MENOR`, `MENOR_IGUAL`, `MAYOR`, `MAYOR_IGUAL` | `a b → a ⊕ b` (`NEG` y `NO`: `a → ⊖a`) |
| Control | `SALTAR L`, `SALTAR_SI_FALSO L`, `VOLVER`, `ERROR "…"` | `c →` (el segundo); `v →` y regresa al llamador |
| Datos | `CONS`, `TUPLA n`, `CONSTRUCTOR k n`, `CAMPO i`, `ETIQUETA`, `ES_VACIA`, `REF`, `LEER`, `ESCRIBIR` | `h t → h::t`; `v₁…vₙ → tupla`; `bloque → campo i`; `xs → bool`; `r v →` |
| Llamadas | `CLAUSURA f n`, `LLAMAR f n`, `LLAMAR_CLO n`, `APLICAR n` | `v₁…vₙ → clausura`; `a₁…aₙ → r`; `c a₁…aₙ → r` |

Cada función es una lista de instrucciones con sus variables numeradas (los parámetros primero) y una tabla de etiquetas que dice en qué posición empieza cada bloque. Así se ve `rango` (16 instrucciones; `mostrarPila` es lo que imprime `ceibac --emitir pila`):

```
fun rango(a, b)   locales: 0=a 1=b 2=t3
  B0:
      0  CARGAR 0   ; a
      1  CARGAR 1   ; b
      2  MAYOR
      3  SALTAR_SI_FALSO B2
  B1:
      4  CONST []
      5  VOLVER
  B2:
      6  CARGAR 0   ; a
      7  CONST 1
      8  SUMAR
      9  CARGAR 1   ; b
     10  LLAMAR rango 2
     11  GUARDAR 2   ; t3
     12  CARGAR 0   ; a
     13  CARGAR 2   ; t3
     14  CONS
     15  VOLVER
```

`SALTAR_SI_FALSO B2` consume la condición y salta si es falsa; si no, sigue con la instrucción siguiente, que es el bloque `B1`. Por eso la representación intermedia (RI) `si t1 ir B1 sino B2` se traduce a una sola instrucción: el bloque `B1` está justo después. Y el tamaño: si cada instrucción ocupa un byte de código de operación más uno por operando, el *bytecode* de `primos.ceiba` mide **83 instrucciones y 152 bytes**: `filter` 26, `rango` 16, `es_primo` 10, `sin_divisor` 21 y `principal` 10. Es un orden de magnitud menos que un árbol de 80 nodos con punteros, aunque eso no lo vuelve más rápido, como se verá.

## Generar código de pila desde la representación intermedia

La traducción es una sola pasada por los bloques de la RI ([capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html)). Cada instrucción de tres direcciones carga sus operandos, aplica la operación y guarda el resultado en la variable de destino; los terminadores se vuelven `SALTAR`, `SALTAR_SI_FALSO` o `VOLVER`, y se omite el salto cuando el destino es el bloque siguiente. El núcleo, en TypeScript:

```
function traducirBloque(b: Bloque, f: FuncionRI, E: Emisor): void {
  for (const i of b.instrs) {
    switch (i.k) {
      case "copia":    operando(i.a); break;                          // x = y
      case "bin":      operando(i.a); operando(i.b); E(OPS_PILA[i.o]); break;   // x = y + z
      case "cons":     operando(i.a); operando(i.b); E("CONS"); break;
      case "llamar":   i.args.forEach(operando); E("LLAMAR", i.f, i.args.length); break;
      case "llamar_clo": operando(i.c); i.args.forEach(operando); E("LLAMAR_CLO", i.args.length); break;
      // … las demás siguen el mismo molde
    }
    E("GUARDAR", numero(i.dest));      // el resultado va a su variable local
  }
  const t = b.term;
  if (t.k === "ret") { operando(t.a); E("VOLVER"); }
  else if (t.k === "si") { operando(t.c); E("SALTAR_SI_FALSO", t.b); if (t.a !== siguiente(b)) E("SALTAR", t.a); }
  else if (t.k === "ir" && t.a !== siguiente(b)) E("SALTAR", t.a);
}
```

Es el lema del postorden aplicado instrucción por instrucción: cada una de tres direcciones es una expresión de un solo nivel, y el `GUARDAR` final deja la pila como estaba. Esto último es una propiedad útil por sí sola.

**Lema 10.2** (la pila está vacía entre instrucciones de la RI). En el código que genera la traducción literal, la pila de operandos del marco está vacía al empezar cada bloque y después de cada instrucción de la RI. En consecuencia, nunca supera $k$ valores, donde $k$ es el mayor número de operandos de una instrucción de la RI (en `primos.ceiba`, $k = 2$).

**Demostración · [Lema 10.2](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#c10-lema-vacia).** El código de una instrucción de la RI con $m$ operandos empuja $m$ valores (cada uno, una sola instrucción), los consume la operación y deja a lo sumo un resultado, que `GUARDAR` quita; las instrucciones que no producen valor (`escribir`) consumen sus operandos sin dejar nada. Así, si la pila estaba vacía antes, queda vacía después, y en medio llegó a $m \le k$. Los terminadores consumen a lo sumo la condición o el valor devuelto. Un bloque empieza vacío porque el anterior terminó en un salto o un retorno con la pila vacía. $\blacksquare$

∎

Por eso la profundidad máxima de la pila de operandos de `primos.ceiba` es **2**, aunque el programa llega a 32 marcos de llamada.

### Optimización de mirilla: fusionar GUARDAR y CARGAR

La traducción literal es ineficiente de una manera típica: `t1 = d * d; t2 = t1 > n` calcula `d * d`, lo **guarda** en `t1` y lo **vuelve a cargar** de inmediato. Una **optimización de mirilla** (*peephole optimization*) mira una ventana pequeña de instrucciones y la reemplaza por una más corta. Aquí la ventana es de dos: `GUARDAR t; CARGAR t` se quita cuando el temporal no hace falta en ningún otro lado.

*Diagrama: **La fusión en el bloque B1 de `sin_divisor`.** La RI, la traducción literal (10 instrucciones, con dos pares `GUARDAR`/`CARGAR` resaltados) y la traducción con fusión (6 instrucciones). Abajo, la condición y un caso donde no se aplica: en `filter`, entre el `GUARDAR t3` y su `CARGAR t3` hay otra carga.* ([ver el diagrama](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-diagrama-2))

**Proposición 10.3** (la fusión de GUARDAR y CARGAR es correcta). Sea $t$ un temporal que la RI define una vez y usa una vez, y sea `GUARDAR t` seguido de inmediato por `CARGAR t`, dentro del mismo bloque. Borrar las dos instrucciones no cambia la pila, ni las demás variables, ni el flujo de control, ni el resultado del programa.

**Demostración · [Proposición 10.3](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#c10-prop-fusion).** Con una pila $\sigma\,v$, `GUARDAR t` deja $\sigma$ y escribe $v$ en la variable $t$; `CARGAR t` empuja de nuevo $v$. El efecto neto sobre la pila es nulo y el único cambio es el contenido de $t$. Nadie más lo lee: la RI usa $t$ una sola vez, y es este `CARGAR`. Como las dos instrucciones son contiguas y están en un bloque, ningún salto puede caer entre ellas (los destinos de salto son principios de bloque). Cada vez que el código se ejecuta, esa lectura ve el valor escrito un instante antes; sin el par, el valor ya está en la pila. $\blacksquare$

∎

Las condiciones (una sola definición, un solo uso, contiguos, mismo bloque) no son decoración: sin la del uso único, `y * y` con `let y = x + 1` leería `y` dos veces y la fusión dejaría un `CARGAR` sin `GUARDAR`, que es el [ejercicio 5](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#c10-ejr-5). Solo se fusiona el **primer** operando, el que acaba de calcularse: en `t4 = cons x, t3`, el `CARGAR x` queda en medio y `t3` conserva su `GUARDAR`.

La fusión es generosa. En `primos.ceiba` pasa de **109 a 83 instrucciones** (24 % menos), de 204 a 152 bytes y de **2.841 a 1.997 pasos** (30 % menos): quita 422 pares, 844 pasos. La función `filter` guarda de 8 a 5 variables locales.

## El ciclo de despacho: `switch`, *threaded code* y su costo

Todo el trabajo de una máquina virtual ocurre en un ciclo pequeño: **buscar** la instrucción en `pc`, **decodificarla** y **ejecutarla**. A elegir cuál es la rutina de la instrucción se le llama **despacho** (*dispatch*). La forma más simple es un `switch`:

```
for (;;) {
  const m = marcos[marcos.length - 1];
  const x = m.f.codigo[m.pc++];                 // buscar
  switch (x.op) {                                // decodificar y despachar
    case "CARGAR": pila.push(m.locales[x.a]); break;
    case "SUMAR":  { const b = pila.pop(), a = pila.pop(); pila.push(a + b); break; }
    case "SALTAR_SI_FALSO": if (!pila.pop()) m.pc = m.f.etiquetas[x.a]; break;
    // … 30 casos más
  }
}
```

Con `primos.ceiba`, ese ciclo da **1.997 vueltas**. El perfil por instrucción de esa ejecución dice dónde se va el tiempo: `CARGAR` 735 pasos, `SALTAR_SI_FALSO` 222, `CONST` 194, `GUARDAR` 148, `VOLVER` 102, `MAYOR` 86, `LLAMAR` 71, `CAMPO` 60 y las 10 demás juntas 379. Casi la mitad (46 %) son `CARGAR` y `CONST`. Por función, `sin_divisor` consume 788 de los 1.997 pasos.

*Diagrama: **Dos formas de despachar.** A la izquierda, un ciclo con `switch`: todos los manejadores vuelven al mismo punto, donde hay **un** salto indirecto compartido. A la derecha, código enhebrado (*threaded code*): cada manejador termina con su propio salto al manejador de la instrucción siguiente.* ([ver el diagrama](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-diagrama-3))

El costo de despachar es un salto indirecto por instrucción, que el procesador no sabe predecir bien si todos los saltos son el mismo: el predictor de saltos (la parte del procesador que adivina el siguiente salto) ve un destino distinto cada vez y falla. Con **código enhebrado** (*threaded code*) cada manejador termina con su propio salto, y el predictor aprende patrones como «después de `CARGAR` suele venir otro `CARGAR`». En C se escribe con una extensión de GCC y Clang, las etiquetas como valores:

```
static void *tabla[] = { &&L_CARGAR, &&L_SUMAR /* … */ };
#define SIGUIENTE() goto *tabla[*pc++]

L_CARGAR: *sp++ = locales[*pc++]; SIGUIENTE();
L_SUMAR:  sp--; sp[-1] = sp[-1] + sp[0]; SIGUIENTE();
```

Ertl y Gregg midieron el efecto en intérpretes reales (2003). CPython lo adoptó en la versión 3.1 con una opción de compilación, `--with-computed-gotos`, y sus notas de esa versión hablan de «mejoras de hasta 20 %, según el sistema, el compilador y la prueba» (documentación de Python 3.1). Con procesadores modernos la diferencia se ha reducido: conviene medir.

Otra forma de gastar menos despachos es hacer instrucciones más grandes. La fusión de la sección anterior es una mirilla en el momento de **generar**; una **superinstrucción** (*superinstruction*) fusiona pares de instrucciones frecuentes en el momento de **ejecutar**. En `primos.ceiba`, `CARGAR` seguido de `CARGAR` ocurre **212 veces** (10,6 % de los pasos): una instrucción `CARGAR2 i j` los despacharía una vez en lugar de dos.

## Marcos de llamada y clausuras en la máquina virtual: las *upvalues* de Lua

Cada llamada crea un **marco** (*frame*, el equivalente de lo que [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html) llama marco de pila). En esta máquina un marco guarda estas cosas: la función, el contador de programa, la base de la pila de operandos y las variables locales; si hace falta, también el `resto` de argumentos por aplicar (lo usa el [ejercicio 6](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#c10-ejr-6)). La pila de operandos es una sola para todos los marcos.

*Diagrama: **Marcos y pila en el paso 1.501 de 1.997.** Doce marcos de llamada, de `principal` hasta `sin_divisor`, que va a ejecutar `CARGAR n` con la pila `[9]`. Nueve de ellos son de `filter`: una llamada real por cada uno de los 8 primos hallados (2 a 19), más la primera, la de `principal` (las otras vueltas son el ciclo de la RI). `LLAMAR` saca los argumentos de la pila y los convierte en las primeras locales del marco; `VOLVER` vacía la pila hasta la base y deja el resultado en el llamador.* ([ver el diagrama](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-diagrama-4))

`LLAMAR f n` saca `n` valores de la pila y abre un marco para `f`; `VOLVER` saca el resultado, quita el marco, vacía la pila hasta su base y empuja el resultado. Los marcos de `filter` del diagrama son nueve, no veintinueve: la llamada de cola (*tail call*, la que es lo último que hace una función) a sí misma se volvió un salto en el [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html), y solo el `then` de `filter` hace una llamada real. El máximo de la ejecución son **32 marcos**: `principal` y las 31 llamadas anidadas de `rango`. Como la recursión vive en un arreglo de marcos y no en la pila de JavaScript, la máquina llega mucho más lejos que el intérprete de árboles: `cuenta 20000`, una recursión que no es de cola, corre en la máquina y desborda el intérprete, y el tope es el que fija la propia máquina, 100.000 marcos.

La base de todos los marcos aquí es 0, por el lema de la sección anterior. Un generador que sacara el código directamente del árbol vería otra cosa: en `f(1, g(2))`, el `1` espera en la pila mientras `g` corre y el marco de `g` tendría base 1; por eso el campo `base` existe.

### Clausuras

Una **clausura** (*closure*) es una función junto con los valores de sus variables libres, tal como se definió en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html). En la máquina virtual es un bloque con etiqueta 247: el campo 0 es el índice de la función, el campo 1 su aridad (*arity*, el número de parámetros) y, desde el campo 2, los valores de las variables libres. `CLAUSURA f n` saca `n` valores de la pila y arma el bloque; la clausura de `es_primo`, que no tiene variables libres, es `[247 | 2 | 1]`.

*Diagrama: **Clausuras y aplicación genérica.** Arriba, el bloque de una clausura. En el centro, los tres casos de `LLAMAR_CLO n` según el número de argumentos frente a la aridad de la clausura. Abajo, la diferencia con las *upvalues* de Lua: Lua apunta a la pila y cierra el valor al salir del alcance; ceibac copia los valores al crear la clausura.* ([ver el diagrama](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-diagrama-5))

Como en OCaml, una función conserva su aridad. La instrucción `LLAMAR_CLO n` no sabe a qué función va a llamar, así que hace la **aplicación genérica**, que en OCaml se llama `caml_applyN` (véase el manual de OCaml). Hay tres casos según los $n$ argumentos y la aridad $m$ de la clausura: si $n = m$, abre el marco con la clausura como primer argumento; si $n < m$, arma una **clausura parcial** (*partial application*) que guarda los argumentos ya dados y espera los demás; si $n > m$, llama con los $m$ que caben, deja el resto en el marco y, cuando la función **vuelve**, aplica el resultado a lo que sobraba.

### Capturar por copia o por referencia

Lua usa **upvalues**: la clausura apunta a la variable en la pila de su función (*open upvalue*) y, cuando esa variable sale del alcance, el valor se copia dentro del upvalue (*closed upvalue*) (Ierusalimschy y colegas, 2005). Eso es necesario porque una variable local de Lua puede cambiar, y la clausura y su función deben seguir viendo la misma. Ceiba no tiene ese problema:

**Proposición 10.4** (en Ceiba, capturar por copia equivale a capturar por referencia). Si ninguna variable ligada por `let` o por un parámetro cambia de valor después de ligarse, una clausura que copia el valor de cada variable libre al crearse se comporta igual que una que apunta a la variable.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#c10-prop-planas).** Una variable que no cambia tiene el mismo valor durante toda su vida, así que leer su valor en el momento de crear la clausura y leerlo cada vez que se usa dan lo mismo. En Ceiba las únicas ligaduras son `let`, `let rec`, parámetros y patrones, y ninguna se reasigna; el único estado que cambia es el contenido de una celda `ref`, que es un bloque del montículo (*heap*, la memoria de los datos que sobreviven a una llamada). Copiar la variable que contiene la `ref` copia el puntero, y la celda sigue compartida. $\blacksquare$

∎

Por eso en ceibac las clausuras son **planas** (*flat closures*): copian los valores y no necesitan una lista de *upvalues* abiertos.

## Medir: el intérprete de árboles de Lenguajes de programación frente a la máquina virtual

El laboratorio 1 ejecuta `primos.ceiba` instrucción por instrucción, con los marcos y la pila a la vista. El laboratorio 2 la compara con el intérprete de árboles:

> **Laboratorio interactivo: La máquina de pila de Ceiba: ejecuta `primos.ceiba` instrucción por instrucción con la pila y los marcos a la vista**
>
> Avanza con «Paso» o con el deslizador. Mira cómo `CARGAR` empuja, cómo `MULT` reemplaza dos valores por uno y cómo `LLAMAR` abre un marco. Cambia a «sin fusión» y compara el número de pasos. Escribe tu propio programa o elige uno de los preajustes.
>
> Verde: la instrucción que acaba de ejecutarse. Azul: la que se ejecutará en el paso siguiente. Con *primos.ceiba*, llega al paso 1.501 con el deslizador y mira los doce marcos y el valor 9 en la pila. Cambia a «sin fusión» y compara: mismo resultado, 2.841 pasos en lugar de 1.997. Prueba el preajuste de la aplicación parcial para ver una clausura parcial en la pila.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-lab-1

Las cifras exactas de `primos.ceiba`:

| Motor | Qué se cuenta | Operaciones |
|---|---|---|
| Intérprete de árboles | evaluaciones de nodos | 1.852 |
| RI | instrucciones (con saltos y retornos) | 980 |
| Máquina de pila, sin fusión | pasos | 2.841 |
| Máquina de pila, con fusión | pasos | 1.997 |

*Diagrama: **Qué ejecuta cada motor.** A la izquierda, las operaciones de cada motor para `primos.ceiba`; a la derecha, los 1.997 pasos de la máquina de pila por instrucción. Las unidades no son iguales, y el tiempo no sale de este gráfico.* ([ver el diagrama](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-diagrama-6))

La máquina de pila ejecuta **más** operaciones que el intérprete de árboles (1.997 contra 1.852), pero la comparación no es justa: una evaluación de nodo de un árbol hace una vuelta entera de recursión, con el entorno enlazado, y un paso de la máquina hace una sola operación pequeña. Lo que importa es el tiempo, y se mide repitiendo el programa muchas veces con `performance.now()`.

> **Laboratorio interactivo: El mismo programa en el intérprete de árboles y en la máquina virtual, con el número de operaciones de cada uno**
>
> Elige un programa y pulsa «Contar y medir»: la figura muestra las operaciones de cada motor y el tiempo por ejecución. Prueba la recursión profunda: el intérprete de árboles se queda sin pila de JavaScript y la máquina de pila no.
>
> Las operaciones se cuentan exactas; el tiempo se mide repitiendo el programa durante el intervalo elegido, con `performance.now()`, y cambia de una máquina a otra y de una ejecución a otra: mira el orden de magnitud, no los decimales. Un «paso» de la máquina de pila hace menos trabajo que una «evaluación» del intérprete de árboles, así que los números de la primera columna no se comparan uno a uno. Prueba la recursión profunda: el intérprete de árboles y la RI usan la pila de JavaScript y se agotan; la máquina de pila lleva sus marcos en un arreglo.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/10-maquina-de-pila.html#10-lab-2

El resultado, medido con Node 24 en el equipo donde se escribió este capítulo, no es el que se esperaría: los dos tardan **del orden de cien microsegundos** por ejecución de `primos.ceiba`, y según la corrida gana uno u otro. Cada paso de la máquina cuesta decenas de nanosegundos, mucho más de lo que costaría en C. El laboratorio muestra el mismo orden de magnitud en el navegador. Hay tres razones, y las tres enseñan algo:

1. **Las dos son programas de JavaScript sobre un compilador JIT (*just-in-time*, compila mientras el programa corre).** V8 convierte el intérprete de árboles, que es un `switch` recursivo corto, en código nativo muy eficiente. La máquina, en cambio, hace trabajo extra por paso: `switch` sobre cadenas, un arreglo de marcos y `push` y `pop` con comprobación de límites. La primera versión de la máquina de ceibac resolvía en cada paso el operador y el destino de cada salto y llamada, y era de dos a tres veces más lenta que el árbol; resolverlos una sola vez, antes de ejecutar, la dejó a la par, pero no más rápida.
2. **El despacho es el costo dominante.** Si cada paso hace tan poco, el tiempo es sobre todo despachar. Con opcodes enteros, un arreglo de bytes y despacho por tabla, como en C, el costo por paso baja mucho: es la razón por la que CPython y Lua escriben su ciclo en C.
3. **La máquina virtual no es una meta, es una etapa.** Su valor está en que el *bytecode* es compacto, se puede guardar y mover, y es el punto de partida de un compilador JIT ([capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html)) o de un destino nativo. Con un destino que **sí** es código nativo, el resultado cambia por completo: el [capítulo siguiente](https://aaramirez.github.io/compiladores/11-webassembly.html) corre el mismo programa en un tiempo dos órdenes de magnitud menor.

La lección de método es más general que el resultado: no se sabe cuál es más rápido hasta medir, y el número de operaciones no es el tiempo.

> **En la práctica.** **Dónde vive esto.** Casi todo lenguaje de scripting ejecuta una máquina virtual: CPython y Lua con *bytecode* propio, Java y Kotlin sobre la JVM, JavaScript sobre Ignition (con un JIT por encima, el [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html)). Cuando un programa Python se ve lento, el primer paso es mirar su *bytecode* con `dis`; cuando un servidor Java tarda en arrancar, parte del tiempo es la JVM verificando y cargando *bytecode*. Para un intérprete propio, primero un intérprete de árboles, y una máquina virtual solo cuando la medición lo pide.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe el código de pila de `(1 + 2) * (3 - 4)` con el recorrido en postorden y calcula la profundidad máxima de la pila. Compara con el que genera `ceibac` desde la RI.

**Pista.** Dibuja el árbol y escribe una instrucción por nodo, de izquierda a derecha, con el nodo al final.

**Solución.** En postorden: `CONST 1`, `CONST 2`, `SUMAR`, `CONST 3`, `CONST 4`, `RESTAR`, `MULT`: 7 instrucciones y profundidad máxima 3 (después del segundo `CONST 4`). Desde la RI, que no se optimiza, ceibac genera `t1 = 1 + 2; t2 = 3 - 4; t3 = t1 * t2`: `CONST 1`, `CONST 2`, `SUMAR`, `GUARDAR t1`, `CONST 3`, `CONST 4`, `RESTAR`, `GUARDAR t2`, `CARGAR t1`, `CARGAR t2`, `MULT`, `VOLVER` (12 instrucciones, pues `t3` se fusiona con `VOLVER`) y profundidad 2, por el lema de la pila vacía. El resultado es el mismo, −3: la RI gasta más instrucciones y menos pila.

**Ejercicio 10.2** ★★☆. En `rango`, el temporal `t3` conserva su `GUARDAR` aunque se use una sola vez. Agrega una instrucción `INTERCAMBIAR` (*swap*, que cambia los dos valores de arriba) para fusionarlo. ¿Cuántas instrucciones tiene la función ahora? ¿Funciona siempre?

**Pista.** El problema es el orden: `CONS` espera `a` debajo y `t3` encima, y `t3` salió primero.

**Solución.** Con `INTERCAMBIAR`, la secuencia `GUARDAR t3; CARGAR a; CARGAR t3; CONS` pasa a `CARGAR a; INTERCAMBIAR; CONS`: tras `LLAMAR rango`, la cima es `t3`; `CARGAR a` deja `t3 a` e `INTERCAMBIAR` lo vuelve `a t3`. Son 3 instrucciones en lugar de 4, así que `rango` pasa de 16 a 15 instrucciones (`GUARDAR 2` y `CARGAR 2` desaparecen y se agrega `INTERCAMBIAR`). Funciona siempre que el otro operando sea una carga sin efectos (una variable o una constante); si fuera una llamada, cambiar el orden cambiaría el orden de evaluación, que en Ceiba es de izquierda a derecha.

**Ejercicio 10.3** ★☆☆. La función `cuenta n = if n == 0 then 0 else 1 + cuenta (n - 1)` se llama con `cuenta 1000`. ¿Cuántos marcos hay en el punto más profundo? ¿Cuál es el mayor `n` que acepta la máquina, con su tope de 100.000 marcos?

**Pista.** Cuenta `principal` y las llamadas desde `cuenta 1000` hasta `cuenta 0`.

**Solución**

`principal` más las llamadas con $n = 1000, 999, \dots, 0$: $1 + 1001 = 1002$ marcos, es decir, $n + 2$. Con el tope de 100.000, la llamada aceptada es la que deja $n + 2 \le 100000$, es decir $n \le 99998$. Se comprobó con ceibac: `cuenta 99998` devuelve 99998 y `cuenta 99999` da «desbordamiento de la pila de llamadas».

**Ejercicio 10.4** ★★☆. Cuenta cuántas instrucciones ejecuta una vuelta completa del ciclo de `sin_divisor` (bloques B1, B3 y B5) en la máquina de pila con fusión, y cuántas ejecutaría una máquina de registros de tres operandos (`MULT t1, d, d`, `SALTAR_SI_FALSO t2, B3`, etc.). ¿Qué porcentaje menos?

**Pista.** Mira el bytecode de `sin_divisor`: B1 son las posiciones 0 a 5, B3 de 8 a 13 y B5 de 16 a 20.

**Solución.** En pila: B1 tiene 6 instrucciones, B3 tiene 6 y B5 tiene 5 (`CARGAR d`, `CONST 1`, `SUMAR`, `GUARDAR d`, `SALTAR B1`): 17. En registros: B1 es `MULT t1,d,d`, `MAYOR t2,t1,n`, `SALTAR_SI_FALSO t2,B3` (3); B3 es `MOD t3,n,d`, `IGUAL t4,t3,0`, `SALTAR_SI_FALSO t4,B5` (3); B5 es `SUMAR d,d,1` y `SALTAR B1` (2): 8. Es $1 - 8/17 \approx 53\,\%$ menos, de acuerdo con el «más de 47 %» promedio de Shi y colegas.

**Ejercicio 10.5** ★★☆. Muestra con un programa que la fusión de `GUARDAR t; CARGAR t` es incorrecta si se quita la condición «se usa una sola vez».

**Pista.** Busca una variable que se lea dos veces seguidas, como en `y * y`.

**Solución.** Con `let f x = let y = x + 1 in y * y`, la traducción literal es `CARGAR x; CONST 1; SUMAR; GUARDAR y; CARGAR y; CARGAR y; MULT; VOLVER`. Si se fusionara el primer par `GUARDAR y; CARGAR y`, el valor de `x + 1` quedaría en la pila pero `y` no se escribiría nunca; el segundo `CARGAR y` leería una variable sin valor y `MULT` fallaría. Por eso `y` se queda con su `GUARDAR` (ceibac cuenta sus usos y la deja intacta).

**Ejercicio 10.6** ★★★. Sea `apl f = f 1 2` y llámala con `fun x -> let z = x + 10 in fun y -> z + y`. La clausura tiene aridad 1 y `LLAMAR_CLO 2` sobre ella cae en el caso $n > m$. Describe qué ocurre con la pila y los marcos desde `LLAMAR_CLO 2` hasta el resultado final 13.

**Pista.** Mira `planAplicar`: se llama con los $m = 1$ argumentos que caben y el resto, `[2]`, queda en el marco.

**Solución.** La pila antes de la instrucción es `[clo, 1, 2]`. `LLAMAR_CLO 2` saca los dos argumentos y la clausura, y como $n = 2 > m = 1$ abre un marco para `lambda1` con la clausura y el argumento 1 como parámetros (`clo`, `x`), y anota en el marco `resto = [2]`. `lambda1` calcula `x + 10 = 11` y ejecuta `CLAUSURA lambda2 1`, que arma `[247 | índice | 1 | 11]`; `VOLVER` quita el marco y, como había `resto`, en lugar de empujar la clausura la **aplica** a `[2]`: abre un marco para `lambda2` con `clo` y `y = 2`. Su cuerpo lee el campo 2 de la clausura (`z = 11`), suma 2 y devuelve 13, que `VOLVER` empuja en el marco de `apl`. Son 18 pasos con 3 marcos como máximo, y el mismo valor 13 que da el intérprete de árboles.

## La idea clave

Una máquina de pila es el destino más fácil de generar: cada nodo del árbol empuja su resultado y el recorrido en postorden produce el código sin mirar el contexto. Ceiba la usa con 33 instrucciones, una pila de operandos única y una pila de marcos que lleva la recursión; la generación desde la representación intermedia deja la pila vacía entre instrucciones, y una fusión de `GUARDAR` y `CARGAR` quita el 30 % de los pasos. Contar operaciones no es medir tiempo: el despacho domina, y en JavaScript ni gana ni pierde: quedan a la par, y solo un destino nativo (el capítulo siguiente) cambia el orden de magnitud. Para correr de verdad más rápido hace falta un destino que sea código nativo, y ese es el siguiente capítulo.

## Pruébate

### Pruébate

- **¿Por qué el recorrido en postorden produce código de pila correcto?**
  Respuesta: Porque el código de cada subárbol deja exactamente un valor encima de la pila sin tocar lo de abajo, así que los dos operandos de un nodo quedan en el orden y el lugar que su operación espera.
- **¿Qué es una optimización de mirilla y cuál se usa aquí?**
  Respuesta: Mirar una ventana pequeña de instrucciones y reemplazarla por una más corta; aquí `GUARDAR t; CARGAR t` se quita cuando `t` se define y usa una sola vez.
- **¿Cuántos pasos hace `primos.ceiba` y cuántos se ahorra la fusión?**
  Respuesta: 1.997 pasos con fusión y 2.841 sin ella: 844 menos, el 30 %.
- **¿Qué diferencia hay entre el despacho con `switch` y el código enhebrado?**
  Respuesta: El `switch` tiene un solo salto indirecto compartido; el código enhebrado termina cada manejador con su propio salto, que el predictor aprende mejor.
- **¿Por qué las clausuras de ceibac copian los valores y las de Lua apuntan a la pila?**
  Respuesta: Porque en Ceiba las variables no cambian (copiar equivale a compartir) y en Lua una variable local puede cambiar, así que la clausura debe ver la misma variable.
- **¿Gana siempre una máquina virtual al intérprete de árboles?**
  Respuesta: No: en JavaScript, con ceibac, no necesariamente: en JavaScript, con ceibac, quedan a la par (del orden de cien µs); el despacho domina y solo medir lo dice.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo verifica la JVM un archivo `.class` antes de ejecutarlo, y por qué le sirve que la altura de la pila sea la misma por todos los caminos?
   Pista: busca «JVM bytecode verifier stack map frames».
2. ¿Qué es la especialización adaptativa de CPython 3.11 y cómo cambia el *bytecode* mientras el programa corre?
   Pista: busca «PEP 659 specializing adaptive interpreter».
3. ¿Cómo eligen las superinstrucciones intérpretes como el de Gforth o el de Lua: a mano, por perfil o de forma automática?
   Pista: busca «Proebsting superoperators» y «Ertl superinstructions».
4. ¿Cómo implementa una máquina de pila las llamadas de cola para no gastar marcos, y qué cambia en `VOLVER`?
   Pista: busca «tail call elimination bytecode interpreter».
5. ¿Qué es el código enhebrado indirecto, directo y de subrutinas, y por qué lo adoptó Forth?
   Pista: busca «threaded code Bell 1973».

## Para saber más

### Para saber más

- [The Implementation of Lua 5.0](https://www.lua.org/doc/jucs05.pdf) · el artículo donde Lua pasa a una máquina de registros y explica sus upvalues abiertos y cerrados, en inglés
- [Virtual Machine Showdown: Stack versus Registers](https://www.usenix.org/legacy/events/vee05/full_papers/p153-yunhe.pdf) · Shi, Gregg, Beatty y Ertl, VEE 2005, en inglés
- [The Structure and Performance of Efficient Interpreters](https://www.jilp.org/vol5/v5paper12.pdf) · Ertl y Gregg sobre el despacho y el código enhebrado, en inglés
- [The Java Virtual Machine Specification, capítulo 6](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html) · el conjunto de instrucciones de la JVM, en inglés
- [El módulo dis de Python](https://docs.python.org/3/library/dis.html) · el desensamblador de CPython y la lista de sus instrucciones, en inglés
- [Qué hay de nuevo en Python 3.1](https://docs.python.org/3.1/whatsnew/3.1.html) · donde aparecen los computed gotos en el ciclo de CPython, en inglés
- [Ignition: un intérprete de V8](https://v8.dev/blog/ignition-interpreter) · la máquina de registros con acumulador de V8, en inglés
- [lopcodes.h de Lua 5.4](https://www.lua.org/source/5.4/lopcodes.h.html) · el formato de las instrucciones de la máquina de registros de Lua, en inglés

(Shi y colegas, 2005): Y. Shi, D. Gregg, A. Beatty y M. A. Ertl, «Virtual Machine Showdown: Stack Versus Registers», *VEE 2005*. La versión ampliada, de Y. Shi, K. Casey, M. A. Ertl y D. Gregg, es de *ACM TACO*, 2008. (Ierusalimschy y colegas, 2005): R. Ierusalimschy, L. H. de Figueiredo y W. Celes, «The Implementation of Lua 5.0», *Journal of Universal Computer Science*, 2005. (2003): M. A. Ertl y D. Gregg, «The Structure and Performance of Efficient Interpreters», *Journal of Instruction-Level Parallelism*, 2003. (documentación de Python 3.1): «What's New in Python 3.1», sección de optimizaciones, documentación de Python. (véase el manual de OCaml): la aplicación genérica `caml_applyN` de OCaml, descrita en el manual de la implementación nativa y en el libro de Real World OCaml, capítulo «Compiler Backend».
