---
titulo: "Compilar a WebAssembly"
curso: "Compiladores"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/compiladores/11-webassembly.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Compilar a WebAssembly

*La máquina de pila del capítulo anterior corre dentro de un programa de JavaScript. WebAssembly es otra máquina de pila, pero con tipos verificados, control estructurado y memoria lineal, y los navegadores la compilan a código nativo. Este capítulo lleva primos.ceiba a un módulo de 622 bytes, lee el texto WAT que genera ceibac, demuestra por qué sus `loop`, `block` y `br` bastan para cualquier grafo de flujo razonable, explica cómo se representan listas y clausuras en la memoria lineal y corre el resultado en la página, con un tiempo varias decenas de veces menor, cerca de cien, que el de la máquina de pila.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/11-webassembly.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué es WebAssembly (2017) y por qué es un buen destino

> **Imagínalo así.** Piensa en un contenedor de carga. No importa si dentro van frutas, repuestos o ropa: el contenedor tiene medidas fijas, cualquier puerto sabe moverlo y se inspecciona sin abrirlo. WebAssembly es el contenedor para programas: casi cualquier lenguaje puede compilar a él, cualquier navegador sabe ejecutarlo y se **valida** antes de correr, sin necesidad de confiar en quien lo envió.

**WebAssembly** (abreviado Wasm) es un formato de código binario para una máquina virtual de pila, diseñado para ser compacto, rápido de validar y de compilar, y seguro: un módulo solo puede tocar su propia memoria y lo que el programa anfitrión (*host*, el que lo carga, como el navegador) le entregue. Nació de un intento anterior de JavaScript, `asm.js` (2013), un subconjunto del lenguaje que los motores sabían compilar bien. A finales de 2017 los cuatro motores principales de navegador lo soportaban (la primera versión, el MVP, *minimum viable product*, «producto mínimo viable»); en diciembre de 2019 el consorcio W3C (*World Wide Web Consortium*, que fija los estándares de la web) lo publicó como recomendación, y en septiembre de 2025 apareció la versión 3.0, que añade, entre otras cosas, la recolección de basura (*garbage collection*) y las llamadas de cola (*tail calls*: una llamada que reemplaza el marco en lugar de apilar otro) (anuncio oficial, 17 de septiembre de 2025). No es solo para navegadores: también corre en servidores y en dispositivos pequeños.

¿Por qué es un buen destino para un compilador? Cuatro razones, que son las del capítulo:

- **Es de pila**, así que la generación de código es la del [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html).
- **Tiene tipos y se valida**: el verificador comprueba antes de ejecutar que cada instrucción recibe operandos del tipo y la cantidad correctos. Un módulo inválido no corre.
- **Tiene control estructurado**: no hay saltos a direcciones, solo `block`, `loop`, `if` y `br` hacia etiquetas visibles. Eso hace la validación y la compilación a nativo de una sola pasada, y es lo que este capítulo demuestra.
- **Está en todos los navegadores**, sin instalar nada. El mismo `primos.ceiba` que se ejecutó en el intérprete de árboles y en la máquina de pila corre aquí, en la página, como código nativo.

*Diagrama: **Del texto de Ceiba al navegador.** `primos.ceiba` pasa por el análisis, la inferencia y la representación intermedia; `generarWasm` produce un binario de 622 bytes; el navegador lo valida, lo compila a código nativo y lo instancia. A la derecha, la frontera con JavaScript: lo que el módulo importa (`env.fallo`) y lo que exporta (`principal`, `memoria`, `libre`).* ([ver el diagrama](https://aaramirez.github.io/compiladores/11-webassembly.html#11-diagrama-1))

Todo lo anterior vive en `ceibac`, el compilador de referencia del curso: `generarWAT` produce el texto y `generarWasm` el binario. Los dos salen de la misma representación intermedia ([capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html)) y de las mismas decisiones que se explican abajo.

## El formato: módulos, funciones, tipos y el texto WAT

Un **módulo** (*module*) es una lista de secciones, cada una con un número de identificación y un tamaño. El binario del `primos.ceiba` mide **622 bytes**, y se reparte así:

| Sección | Bytes | Qué contiene |
|---|---|---|
| (cabecera) | 8 | `\0asm` y la versión 1 |
| Tipos | 16 | las firmas de funciones, como `(i64, i64) → i64` |
| Funciones | 9 | el tipo de cada una de las 5 funciones del programa y las 3 del compilador |
| Tabla | 4 | la tabla `$funciones`, de 5 entradas |
| Memoria | 3 | una página de 64 KiB |
| Globales | 7 | `$libre`, el puntero del montículo |
| Exportaciones | 31 | `principal`, `memoria` y `libre` |
| Elementos | 11 | qué función ocupa cada casilla de la tabla |
| Código | 484 | los cuerpos de las funciones |
| Datos | 30 | la clausura de `es_primo`, escrita en la memoria al cargar |

(Cada sección agrega un byte de identificación y, antes de su contenido, su tamaño: 2 bytes para el código y 1 para los demás.) El código es el 78 % del módulo.

*Diagrama: **Anatomía de los 622 bytes.** Una barra proporcional con las secciones y, debajo, el detalle de dos de ellas: cómo se escribe el número 300 en LEB128 (`0xAC 0x02`) y cómo se ve la cabecera.* ([ver el diagrama](https://aaramirez.github.io/compiladores/11-webassembly.html#11-diagrama-2))

Los enteros del formato binario usan **LEB128** (*little-endian base 128*): cada byte aporta 7 bits del número y el bit alto dice si sigue otro byte. Así los números chicos ocupan un byte y los grandes crecen según lo necesitan. Para 300, que en binario es `1 0010 1100`: se separa en grupos de 7 bits desde la derecha, `0101100` y `0000010`; el primero se escribe con el bit alto encendido, `10101100 = 0xAC`, y el segundo con el apagado, `0x02`.

El mismo módulo tiene una forma de texto, **WAT** (*WebAssembly Text format*), con paréntesis como Lisp. Una función de Ceiba, `sin_divisor`, queda así (resumida):

```
(func $sin_divisor (param $n i64) (param $d i64) (result i64)
  (local $t1 i64) (local $t2 i64) (local $t3 i64) (local $t4 i64)
  (loop $ciclo_B1
    (local.set $t1 …)                     ;; d * d
    (local.set $t2 …)                     ;; t1 > n
    (if (i64.ne (local.get $t2) (i64.const 1))
        (then (return (i64.const 3))))     ;; true
    …                                     ;; n % d == 0
    (if (i64.ne (local.get $t4) (i64.const 1))
        (then (return (i64.const 1))))     ;; false
    (local.set $d (i64.sub (i64.add (local.get $d) (i64.const 3)) (i64.const 1)))
    (br $ciclo_B1))                       ;; d = d + 1 y a repetir
  (unreachable))
```

Cada función declara parámetros, resultado y variables locales con su tipo; hay cuatro tipos numéricos (`i32`, `i64`, `f32`, `f64`) y ceibac solo usa `i64` para los valores de Ceiba e `i32` para las direcciones de memoria. El texto admite expresiones anidadas como la de arriba, que son azúcar para la secuencia de pila: `(i64.add (local.get $d) (i64.const 3))` equivale a `local.get $d; i64.const 3; i64.add`.

El laboratorio 1 deja editar el programa y ver cómo cambia el WAT:

> **Laboratorio interactivo: Ceiba a la izquierda y el WAT generado a la derecha: edita el programa y mira el código cambiar**
>
> Elige un programa de partida y cambia el texto: el WAT se regenera en la página con el mismo `generarWAT` de ceibac. Elige una función con los botones, alterna entre el WAT y la RI de la que sale y mira los contadores de `loop`, `br`, `if`, `return` y `block`. Los programas de partida muestran cuándo aparece un `block`, una aplicación parcial o la importación `env.fallo`.
>
> Elige *sin_divisor* y mira el `loop` con su `br` y los dos `if` con `return`. El programa «un `if` cuyas ramas se juntan» obliga al compilador a abrir un `block`. «Aplicación parcial» agrega `$apply2` y `$pap_1_1`; «un error en tiempo de ejecución» agrega la importación `env.fallo`. Las funciones `$reservar`, `$cons` y `$apply1` no vienen de Ceiba: las escribe el compilador.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/11-webassembly.html#11-lab-1

## Control estructurado: `block`, `loop` y `br` en lugar de saltos libres

El bytecode del capítulo anterior salta a cualquier etiqueta con `SALTAR`. WebAssembly no puede: solo existen tres estructuras anidadas.

| Estructura | Qué hace | `br` a su etiqueta |
|---|---|---|
| `block` | agrupa instrucciones | salta al **final** |
| `loop` | agrupa instrucciones | salta al **principio** |
| `if … else` | ejecuta una de dos ramas | salta al **final** |

`br n` sale `n` niveles hacia afuera (`br 0` es la estructura más interna); `br_if` salta solo si el tope de pila es distinto de cero; `return` sale de la función. Como las estructuras son anidadas, un `br` siempre apunta a una etiqueta que **está a la vista**, y el verificador comprueba el tipo de la pila en cada una. De ahí viene la rapidez de la validación: no hace falta calcular un grafo de flujo.

*Diagrama: **El grafo de `sin_divisor` y su traducción.** A la izquierda, el grafo de flujo: B1 y B3 se bifurcan, B2 y B4 retornan, B5 vuelve a B1 por la arista de retorno. A la derecha, el WAT con las mismas partes: el ciclo es un `loop` con un `br` al final, y las dos salidas son un `if` con `return`, sin `block`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/11-webassembly.html#11-diagrama-3))

El problema para el compilador es traducir un grafo cualquiera, que viene de la RI, a estas estructuras. Basta con tres casos, y el tercero casi nunca aparece en un programa funcional como `primos.ceiba`:

- **Una arista de retorno** (*back edge*, la que vuelve a un nodo que la domina) se traduce a un `loop` que empieza en el destino y un `br` a su etiqueta. En `sin_divisor`, la arista B5 → B1 produce el `loop $ciclo_B1` y el `br $ciclo_B1`. Como los ciclos de cola de Ceiba ya son un salto hacia atrás ([capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html)), el ciclo no gasta marcos.
- **Una salida temprana** (el bloque termina con `ret`) se traduce a un `if` con `return`: B2 y B4 son `(if … (then (return …)))`. Es la forma natural de las funciones que devuelven en medio.
- **Un nodo con dos entradas hacia adelante** (dos ramas que se juntan) necesita un `block` que termine justo antes de él: cada rama que llega hace `br` hacia el final del `block`. Por ejemplo, `let f x = (if x > 0 then 1 else 2) + 3`: los dos valores se juntan para sumar 3.

Que esto cubra todos los grafos no es obvio. La construcción de ceibac sigue la que Ramsey llamó «más allá de Relooper» (ICFP 2022): se recorre el árbol de dominadores y cada **nodo de fusión** (*merge node*: uno con más de una entrada hacia adelante) se vuelve un `block` que termina antes de él, con los `block` ordenados de forma que se cierren de adentro hacia afuera. La demostración es corta.

**Proposición 11.1** (todo grafo reducible se traduce sin duplicar código). Sea $G$ el grafo de flujo de una función, **reducible** (toda arista de retorno apunta a un dominador de su origen, y esa propiedad cumplen todos los ciclos que produce Ceiba, que no tiene `goto`). La traducción de arriba produce un programa de `block`, `loop`, `if` y `br` en que **todo `br` apunta a una etiqueta visible** en ese punto, y cada bloque de $G$ aparece una sola vez.

**Demostración · [Proposición 11.1](https://aaramirez.github.io/compiladores/11-webassembly.html#c11-prop-estructurado).** Se numeran los bloques en orden inverso al de la finalización de una búsqueda en profundidad (RPO, *reverse postorder*): en él, toda arista que no es de retorno va de un número menor a uno mayor. El código de un bloque $b$ va justo después del de su dominador inmediato, con sus hijos del árbol de dominadores ordenados por RPO. Hay tres clases de aristas. Primero, una **arista de retorno** $b \to h$: por la reducibilidad, $h$ domina a $b$, así que el código de $b$ está dentro del `loop` que se abrió en $h$; el `br` a su etiqueta es visible. Segundo, una **arista hacia adelante** $b \to m$ donde $m$ es un nodo de fusión: $m$ es hijo de un dominador común $d$ de sus predecesores, y el `block` de $m$ se abre al principio del código de $d$ y se cierra justo antes del de $m$; como los predecesores de $m$ están dentro de esa región (los domina $d$) y tienen número menor, el `br` está dentro del `block`. Tercero, una arista hacia adelante a un nodo que no es de fusión: es un `if` o una caída natural a la instrucción siguiente. El orden RPO de los hijos asegura que los `block` anidan sin cruzarse: si $m_1 < m_2$, el `block` de $m_2$ envuelve al de $m_1$. Cada bloque se emite una sola vez, en su lugar del árbol de dominadores. $\blacksquare$

∎

Un grafo **irreducible** (con un ciclo de dos entradas) no se puede traducir así sin duplicar código o introducir una variable de estado; por eso `goto` hacia el interior de ciclos es un problema para el destino Wasm, y por eso Ceiba, que no lo tiene, se traduce sin trucos. Si no hubiera ninguna fusión, la salida no tiene ni un `block`: es lo que se ve en `primos.ceiba`, cuyo módulo tiene 2 `loop`, 2 `br`, 8 `if`, 12 `return` y **ningún** `block`, y en `sin_divisor` con 1 `loop`, 1 `br`, 2 `if` y 2 `return`.

Un detalle: la función termina con `(unreachable)` después del `loop`. El verificador exige que el cuerpo deje un `i64`, y ese punto, al que no se llega nunca (el `loop` no cae al final: o hace `br` o hace `return`), se marca con una instrucción que acepta cualquier tipo de pila.

### Práctica (en el navegador): Un ciclo `for` de C se vuelve `block`, `loop` y `br_if`

Vas a ver cómo un compilador de verdad, clang (el compilador de C del proyecto LLVM), traduce un ciclo a WebAssembly. Solo necesitas un navegador.

1. Abre [godbolt.org](https://godbolt.org) (Compiler Explorer). 2. En el editor de la izquierda elige el lenguaje **C** y pega esta función: ```c int suma(const int *a, int n) { int s = 0; for (int i = 0; i < n; i++) s += a[i]; return s; } ``` 3. En el selector de compilador de la derecha elige **WebAssembly clang (trunk)** y deja las opciones vacías. Verás texto WAT. 4. Busca las palabras `block`, `loop`, `br_if` y `br`. Luego escribe `-O2` en la casilla de opciones del compilador y compara.

**Qué observar:** el ciclo `for` se convierte en un `block` con un `loop` dentro, un `br_if 1` que sale del `block` cuando la condición falla y un `br 0` al final que repite el `loop`, sin ninguna dirección de salto, igual que en `sin_divisor` de Ceiba. Con `-O2` el compilador desenrolla el ciclo y aparecen varios `loop` y `block` anidados.

## La memoria lineal y cómo se representan las listas y las clausuras de Ceiba

Wasm no tiene punteros a objetos ni el montículo de JavaScript: tiene una **memoria lineal** (*linear memory*), un arreglo de bytes que el módulo lee y escribe con `i64.load`, `i64.store` y variantes. Una página son 64 KiB; `memory.grow` agrega más. El módulo de `primos.ceiba` usa una página, con este mapa:

- **Direcciones 0 a 15:** libres. Reservarlas es una convención, no una protección: en Wasm la dirección 0 es válida y leerla no produce una trampa (*trap*, un error que detiene el módulo). Un fallo como `cabeza []` lo detecta una comprobación explícita que llama a `env.fallo`.
- **Dirección 16:** la clausura estática de `es_primo`, en la sección de datos.
- **Desde 1024:** el montículo, que crece con un puntero `$libre`.

Cada valor de Ceiba ocupa una palabra de 64 bits, **etiquetada** (*tagged*): el bit bajo distingue un entero de un puntero.

| Valor de Ceiba | Palabra de 64 bits |
|---|---|
| entero $n$ | $2n + 1$ (bit bajo 1) |
| `false`, `[]`, `()` | 1 (es el entero 0) |
| `true` | 3 (es el entero 1) |
| puntero a un bloque | dirección + 8 |

Con el etiquetado, la aritmética cambia. La suma `a + b` de enteros etiquetados es `(2a+1) + (2b+1) − 1`, la resta `(2a+1) − (2b+1) + 1`; la multiplicación necesita quitarle la etiqueta a uno de los factores: `((a>>1) · (b−1)) + 1`, porque $\tfrac{2a+1-1}{2}\cdot(2b+1-1)+1 = a\cdot 2b + 1$. Lo mismo se ve en el WAT de `sin_divisor`: la expresión `d * d` es `(i64.add (i64.mul (i64.shr_s d 1) (i64.sub d 1)) 1)`. Y la comparación `d * d > n` da un `i32` que hay que volver a etiquetar con `shl 1` y `+ 1`. Una comparación de igualdad con la etiqueta de `false`, `(i64.ne … (i64.const 1))`, hace de `if`.

*Diagrama: **La memoria lineal de `primos.ceiba`.** El mapa de direcciones, tres celdas de lista, con las cabezas 28, 29 y 30 (cabecera 2048, cabeza etiquetada, cola con dirección + 8) y la tabla de etiquetado con sus ejemplos.* ([ver el diagrama](https://aaramirez.github.io/compiladores/11-webassembly.html#11-diagrama-4))

Una celda de lista ocupa **24 bytes**: una cabecera de 8 bytes (con la etiqueta del bloque y su tamaño; 2048 es la de `::`), la cabeza y la cola. El puntero apunta a la cabeza, **8 bytes después de la cabecera**: así el campo $i$ está en `puntero + 8·i` y la cabecera, útil para el recolector del [capítulo 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html), queda en `puntero − 8`. Construir una lista es llamar a `$cons`:

```
(func $cons (param $h i64) (param $t i64) (result i64)
  (local $p i32)
  (local.set $p (call $reservar (i32.const 24)))   ;; 24 bytes del montículo
  (i64.store (local.get $p) (i64.const 2048))       ;; cabecera
  (i64.store offset=8  (local.get $p) (local.get $h))
  (i64.store offset=16 (local.get $p) (local.get $t))
  (return (i64.extend_i32_u (i32.add (local.get $p) (i32.const 8)))))
```

`$reservar` avanza `$libre` y, si se acaba la página, llama a `memory.grow`. No hay recolector: el montículo solo crece, y para `primos.ceiba` con `rango 1 30` son **960 bytes**, 40 celdas de 24 bytes. Es el tema del [capítulo 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html).

### Las clausuras y `$apply1`

Una clausura es un bloque como los del capítulo anterior: `[índice de función, aridad, variables libres…]`, con el índice y la aridad **etiquetados**. La clausura de `es_primo` es la de la dirección 16 de la sección de datos: sus tres palabras son la cabecera, el índice `2` (escrito 5) y la aridad `1` (escrita 3).

Los índices se usan para **llamar sin saber a quién**. Wasm tiene una tabla de funciones, `$funciones`, con una casilla por función de Ceiba, y una instrucción, `call_indirect`, que llama a la que esté en la casilla que indica un número. Antes de llamar, el motor comprueba al ejecutar que la firma de la función coincide con el tipo declarado, `$clo1`; si no, hay una trampa. (La validación del módulo, en cambio, es estática y ocurre antes de correr.)

*Diagrama: **`$apply1`, la aplicación genérica.** La clausura apunta a su bloque; `$apply1` lee la aridad, comprueba que es 1 y usa el índice como casilla de la tabla: `call_indirect` llama a la función con la clausura y el argumento. En el recuadro, la fila de la tabla `$funciones` con sus 5 entradas.* ([ver el diagrama](https://aaramirez.github.io/compiladores/11-webassembly.html#11-diagrama-5))

Es la misma idea que la aplicación genérica del capítulo anterior, y la misma que usa OCaml, donde se llama `caml_applyN` (véase el manual de OCaml):

```
(func $apply1 (param $c i64) (param $a1 i64) (result i64)
  (local $ar i64)
  (local.set $ar (i64.shr_s (i64.load offset=8 (i32.wrap_i64 (local.get $c))) (i64.const 1)))
  (if (i64.eq (local.get $ar) (i64.const 1))
      (then (return (call_indirect (type $clo1)
              (local.get $c) (local.get $a1)
              (i32.wrap_i64 (i64.shr_s (i64.load (i32.wrap_i64 (local.get $c))) (i64.const 1)))))))
  (unreachable))
```

Si la aridad no es 1, la rama no entra y llega a `unreachable`. Para los demás casos, ceibac genera `$apply2`, `$apply3`… y clausuras parciales (`$pap_1_1`, el *partial application*: una clausura que ya guarda un argumento) cuando el programa las usa; el laboratorio 1 muestra esas funciones con el programa «aplicación parcial». Dos detalles útiles: `call_indirect` es la **única** llamada indirecta del módulo, y el resto son llamadas directas, que el motor puede convertir en saltos o en código en línea; y `$es_primo` recibe la clausura como primer parámetro (`$clo`) aunque no la use, porque todas las funciones que pueden llamarse por clausura comparten la misma firma.

## Llamadas a JavaScript: importar y exportar

Un módulo Wasm está aislado: no puede llamar a `console.log`, escribir en la pantalla ni leer un archivo. Lo único que sabe hacer es lo que su anfitrión le **importe**, y lo único que el anfitrión puede ver es lo que el módulo **exporte**.

El módulo de `primos.ceiba` exporta tres cosas: `principal`, una función sin parámetros que devuelve un `i64`; `memoria`, para que JavaScript lea el resultado; y `libre`, la variable global del montículo. Y si el programa puede fallar (como `cabeza (cola [1])`), importa una función, `env.fallo`, a la que llama con el número del mensaje y que en JavaScript lanza una excepción.

```
const bin = generarWasm(ri);                          // Uint8Array, 622 bytes
const { instance } = await WebAssembly.instantiate(bin, {
  env: { fallo: (i) => { throw new Error(bin.mensajes[i]); } }
});
const r = instance.exports.principal();               // BigInt: 3 es 1 etiquetado, etc.
```

Tres cosas del lado de JavaScript conviene saber:

1. **Los `i64` llegan como `BigInt`.** `principal()` devuelve, por ejemplo, `1968n`, la dirección etiquetada de la lista (un puntero). Hay que desetiquetar los enteros (`>> 1n`) y recorrer la memoria para reconstruir la lista; eso hace `ejecutarWasm` en ceibac.
2. **Las trampas son excepciones.** Si el módulo ejecuta `unreachable`, divide por cero o accede fuera de la memoria, JavaScript recibe un `WebAssembly.RuntimeError`. Un módulo no puede dejar al navegador en un estado inconsistente.
3. **Cada instancia tiene su memoria.** Para repetir una medición se pone `libre.value = 1024` y el montículo vuelve a empezar, porque aún no hay recolector.

El laboratorio 2 hace exactamente esto en la página:

> **Laboratorio interactivo: Ejecuta `primos.ceiba` compilado a WebAssembly en la página y compara el tiempo con la máquina de pila y el intérprete**
>
> El programa se compila con `generarWasm`, se instancia con `WebAssembly.instantiate` y se mide por repeticiones con `performance.now()`. Compara los tres motores con una escala logarítmica, prueba la recursión profunda (donde WebAssembly también se queda sin pila) y un ciclo de cola de 100.000 vueltas, que el intérprete de árboles no resiste.
>
> El módulo se instancia en esta página con `WebAssembly.instantiate` y se llama a `principal()`; entre una repetición y otra se reinicia el montículo (`libre = 1024`) porque aún no hay recolector. La escala del tiempo es logarítmica: cada marca vale diez veces la anterior. Los milisegundos que salgan dependen de tu máquina y de tu navegador; lo que se repite es el orden de magnitud entre los tres motores. Prueba la recursión profunda: la máquina de pila lleva los marcos en un arreglo y llega más lejos que la pila nativa de WebAssembly.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/11-webassembly.html#11-lab-2

Los números cambian de equipo en equipo, pero el orden de magnitud no: en `primos.ceiba`, el módulo tarda **del orden de un microsegundo** por ejecución, la máquina de pila y el intérprete de árboles, **del orden de cien**; es decir, WebAssembly es de **60 a 100 veces** más rápido que los dos en `primos.ceiba` (menos con listas más largas), aunque ejecute la misma representación intermedia y calcule el mismo resultado. Recuerda el capítulo anterior: V8 también compila a nativo los dos intérpretes, así que la diferencia no es «nativo contra no nativo». El módulo es el programa ya traducido a instrucciones de máquina, sin capa de interpretación ni objetos por valor; los otros dos son intérpretes (compilados a nativo por V8) que despachan cada operación. Compilar desde el texto, generar el binario e instanciarlo cuesta una veintena de ejecuciones del intérprete de árboles: se paga una vez y se recupera si el programa corre muchas veces.

## WasmGC y las llamadas de cola: lo que cambia para un lenguaje funcional

Dos limitaciones del módulo de ceibac se resuelven con propuestas que forman parte de Wasm 3.0 (anuncio oficial, 17 de septiembre de 2025).

**Las llamadas de cola.** En Ceiba las llamadas de cola a sí mismas se vuelven un `loop` y no gastan marcos ([capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html)), pero una llamada de cola a **otra** función, o a una clausura, queda como un `call` normal que sí consume pila nativa. Con la recursión `cuenta 20000`, que no es de cola, el módulo falla con un `RangeError: Maximum call stack size exceeded`, igual que el intérprete de árboles, mientras la máquina de pila, que lleva sus marcos en un arreglo, llega hasta los 100.000. Wasm 3.0 agrega `return_call` y `return_call_indirect`, que **reemplazan** el marco en lugar de apilar uno. Con un módulo mínimo escrito a mano, una función con un contador que se llama a sí misma 10^8 veces **corre sin pila adicional con `return_call`**, y falla con `RangeError` con una llamada normal en menos de 20.000 vueltas (la medida cayó entre 10.000 y 20.000 en Node 24). Para un lenguaje funcional es la diferencia entre poder expresar un ciclo como una función o no: el [ejercicio 7](https://aaramirez.github.io/compiladores/11-webassembly.html#c11-ejr-7) lo pone en práctica.

**WasmGC.** El montículo de ceibac está dentro de la memoria lineal y su recolección es asunto del [capítulo 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html). Wasm 3.0 agrega tipos estructurados, `struct` y `array`, y referencias a ellos que **recolecta el propio motor**, el mismo que recolecta JavaScript. Para Ceiba cambia mucho: una celda de lista sería un `struct` con dos campos, sin cabecera ni tamaño que escribir a mano; un entero pequeño, un `i31ref`, un valor de 31 bits que no se reserva en el montículo, hace el trabajo que hoy hace la etiqueta; y no habría recolector propio que escribir. Lenguajes como Kotlin, Dart y OCaml ya se apoyan en ella (blog de V8). El precio es que se pierde el control del diseño de la memoria: la forma de las celdas, el etiquetado y el tamaño de cada objeto pasan a decidirse en el motor.

*Diagrama: **Qué cambia con las llamadas de cola y WasmGC.** A la izquierda, el módulo actual: `call` apila un marco por llamada, y la lista vive en la memoria lineal con una cabecera de 8 bytes. A la derecha, lo que cambia: `return_call` reemplaza el marco, y la celda es un `struct` con dos campos que recolecta el motor.* ([ver el diagrama](https://aaramirez.github.io/compiladores/11-webassembly.html#11-diagrama-6))

> **En la práctica.** **Dónde vive esto.** WebAssembly es el destino de las aplicaciones de escritorio que corren en el navegador (editores gráficos, hojas de cálculo, juegos), de las funciones de borde de algunos proveedores de nube y de las extensiones sin riesgo de programas más grandes. Compiladores reales que lo apuntan: clang y Rust (con LLVM, un conjunto de herramientas para construir compiladores), Go, Kotlin, Dart y OCaml. Cuando un producto web empaqueta una biblioteca en C o Rust para correr en el navegador, lo que se descarga es un módulo como el de este capítulo: se valida, se compila a nativo y se instancia. En una empresa de servicios, es una ruta para ejecutar el mismo código en el navegador del cliente y en el servidor sin escribirlo dos veces.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Escribe el número 300 en LEB128 sin signo y comprueba con el número 624485, que en LEB128 se escribe `E5 8E 26`.

**Pista.** Parte el número en grupos de 7 bits desde la derecha y enciende el bit alto de todos menos el último.

**Solución.** $300 = 100101100_2$, es decir, grupos `0000010` y `0101100`. El primer byte (los 7 bits bajos con el bit alto encendido) es `1_0101100 = 0xAC`; el segundo, `0x02`. Para 624485 son $1001\,1000\,0111\,0110\,0101_2$; en grupos de 7 desde la derecha: `1100101`, `0001110`, `0100110`; con el bit de continuación, `E5`, `8E`, `26`.

**Ejercicio 11.2** ★☆☆. Etiqueta los valores de Ceiba `0`, `7`, `-3`, `true` y `[]` según la tabla (palabra de 64 bits) y calcula con la aritmética etiquetada la suma `7 + (-3)`.

**Pista.** El entero $n$ es $2n+1$ y la suma se hace restando 1 al resultado de sumar las dos palabras.

**Solución**

`0` es 1; `7` es 15; `-3` es $-5$; `true` es 3; `[]` es 1. La suma: $15 + (-5) - 1 = 9$, que es $2\cdot 4 + 1$: el valor 4. Es el resultado correcto de $7 + (-3)$.

**Ejercicio 11.3** ★★☆. Mira el WAT de `let f x = (if x > 0 then 1 else 2) + 3` en el laboratorio 1. ¿Dónde aparece el `block` y qué `br` salen a su etiqueta? ¿Por qué `sin_divisor` no necesita ninguno?

**Pista.** Busca el nodo que recibe dos aristas hacia adelante: es el que suma 3.

**Solución.** El bloque que suma 3 tiene dos predecesores, el de la rama `then` y el de la rama `else`: es un nodo de fusión. El `block` (con etiqueta `$sig_B3`) se abre antes del `if` y se cierra justo antes de ese bloque; las dos ramas hacen `br $sig_B3` (el último, al final del `else`, es redundante). En `sin_divisor` ningún bloque tiene dos entradas hacia adelante: B2 y B4 retornan y B5 vuelve a B1 por una arista de retorno, que es un `loop`.

**Ejercicio 11.4** ★★☆. Calcula el tamaño en bytes de la memoria usada por `filter es_primo (rango 1 30)`: 30 celdas de `rango` y 10 de `filter`. ¿Cuántas páginas haría falta para `rango 1 3000`?

**Pista.** Cada celda ocupa 24 bytes y la página, 65.536 bytes menos los 1.024 de la zona reservada.

**Solución.** $(30 + 10) \cdot 24 = 960$ bytes. Para `rango 1 3000` son $3000 + 430$ celdas (hay 430 primos menores que 3000), es decir $3430 \cdot 24 = 82.320$ bytes, más que lo que queda de una página ($65.536 - 1.024 = 64.512$); `$reservar` llama a `memory.grow` y hacen falta 2 páginas.

**Ejercicio 11.5** ★★☆. La función `apl f = f 1 2` llama a una clausura con dos argumentos. ¿Qué haría `$apply2` si la clausura es la de `es_primo` (aridad 1)? ¿Y si fuera una de aridad 3?

**Pista.** Compara la aridad con el número de argumentos, como en los tres casos del capítulo anterior.

**Solución.** Con aridad 1 y dos argumentos sobran: llamaría con el primero y aplicaría el resultado al segundo (`$apply1` encadenado). Con aridad 3 faltan: arma una clausura parcial con los dos argumentos ya dados, de aridad restante 1, que espera el tercero. Es el mismo reparto de tres casos de `LLAMAR_CLO`.

**Ejercicio 11.6** ★★☆. Explica por qué la salida `(return …)` dentro de un `if` y no un `br` fuera de él es una forma válida de salir de `sin_divisor`, y qué tipo de pila verifica Wasm después del `loop`.

**Pista.** Piensa en qué instrucciones tienen tipo «polimórfico»: las que no vuelven.

**Solución**

`return` es una instrucción que **no vuelve**: después de ella el verificador considera la pila «inalcanzable» y acepta cualquier cosa, como `br` y `unreachable`. Dentro del `if`, la rama `then` tiene tipo vacío y la salida con `return` es válida con cualquier pila. Después del `loop`, que solo termina con `br` o `return`, el código es inalcanzable; `unreachable` hace que el cuerpo de la función tenga el tipo `i64` que declara su firma.

**Ejercicio 11.7** ★★★. Dos funciones se llaman entre sí: `par n = if n == 0 then true else impar (n - 1)` e `impar n = if n == 0 then false else par (n - 1)`. Con `par 100000000`, ¿qué pasa en el módulo de ceibac y por qué `return_call` lo resolvería?

**Pista.** Las dos llamadas son de cola, pero a otra función, no a sí misma.

**Solución.** La llamada de cola a **sí misma** se convierte en un salto, pero aquí cada función llama a la otra, así que ceibac emite un `call` normal y cada vuelta gasta un marco nativo: con 10^8 vueltas se produce un `RangeError` (el límite de la pila de Node ronda las decenas de miles de marcos). Con `return_call $impar` el marco actual se **reemplaza** por el de la llamada, y la pila no crece: la recursión mutua corre en espacio constante, como un ciclo.

**Ejercicio 11.8** ★★★. Demuestra que la suma etiquetada `a + b − 1` y la resta `a − b + 1` mantienen el bit bajo en 1, y que la multiplicación `((a>>1)·(b−1)) + 1` da $2xy + 1$ cuando $a = 2x+1$ y $b = 2y+1$.

**Pista.** Escribe $a = 2x + 1$ y $b = 2y + 1$ y desarrolla.

**Solución.** Suma: $(2x+1) + (2y+1) - 1 = 2(x+y) + 1$. Resta: $(2x+1) - (2y+1) + 1 = 2(x-y) + 1$. En ambas el resultado es impar, así que el bit bajo es 1 y la palabra es el entero $x+y$ o $x-y$. Multiplicación: $a >> 1 = x$ (el desplazamiento aritmético descarta el 1), $b - 1 = 2y$, y $x \cdot 2y + 1 = 2xy + 1$, la palabra del entero $xy$. $\blacksquare$

## La idea clave

Un destino con control estructurado y tipos verificados deja que el código compilado corra seguro en cualquier navegador. WebAssembly es una máquina de pila como la del capítulo anterior, pero con `block`, `loop` y `br` en lugar de saltos, memoria lineal en lugar de punteros y un verificador que rechaza lo inválido antes de ejecutarlo. Ceiba se traduce a él con los valores etiquetados en una palabra de 64 bits, listas de 24 bytes, clausuras con `call_indirect` y un módulo de 622 bytes que corre varias decenas de veces más rápido, cerca de cien, que la máquina de pila. Lo que falta, la recolección de basura, es el siguiente tema.

## Pruébate

### Pruébate

- **¿Qué tres estructuras de control tiene WebAssembly y a dónde salta un `br` de cada una?**
  Respuesta: `block` e `if` (el `br` va al final) y `loop` (el `br` va al principio); un `br n` sale `n` niveles hacia afuera.
- **¿En qué se traduce una arista de retorno del grafo de flujo?**
  Respuesta: En un `loop` que empieza en el destino de la arista y un `br` a su etiqueta.
- **¿Cuándo hace falta un `block`?**
  Respuesta: Cuando un nodo recibe dos o más aristas hacia adelante (ramas que se juntan): el `block` termina justo antes de él.
- **¿Cómo se representa el entero 5 y la lista vacía en la memoria de ceibac?**
  Respuesta: El 5 es la palabra 11 ($2\cdot5+1$) y la lista vacía es 1.
- **¿Para qué sirve `$apply1`?**
  Respuesta: Para llamar a una clausura sin saber a qué función apunta: lee la aridad y, si coincide, usa el índice como casilla de la tabla y hace `call_indirect`.
- **¿Qué recibe JavaScript cuando el módulo devuelve un `i64`?**
  Respuesta: Un `BigInt`, que hay que desetiquetar.
- **¿Qué cambian las llamadas de cola y WasmGC?**
  Respuesta: `return_call` reemplaza el marco y permite recursión mutua en espacio constante; WasmGC deja que el motor recolecte `struct` y `array`, con `i31ref` para enteros chicos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo es el algoritmo con que un motor valida un módulo de Wasm en una sola pasada, con su pila de operandos y su pila de control?
   Pista: busca «WebAssembly validation algorithm operand stack control stack».
2. ¿Qué es el algoritmo Relooper de Emscripten y qué hace Stackifier distinto del de Ramsey?
   Pista: busca «Emscripten Relooper Zakai» y «LLVM Stackifier WebAssembly».
3. ¿Cómo compilan Kotlin o Dart sus clases y listas a `struct`, `array` e `i31ref` de WasmGC, y qué problemas tuvieron que resolver?
   Pista: busca «WasmGC Kotlin Dart V8 blog».
4. ¿Qué es el modelo de componentes de WebAssembly y para qué sirve WASI fuera del navegador?
   Pista: busca «WebAssembly component model WASI».
5. ¿Qué es la integridad del flujo de control (*control-flow integrity*, CFI) y qué cosas no protege el aislamiento de Wasm, como los errores de memoria dentro del propio módulo?
   Pista: busca «WebAssembly security model control-flow integrity».

## Para saber más

### Para saber más

- [WebAssembly Specification](https://webassembly.github.io/spec/core/) · la especificación oficial: formato binario, texto, validación y ejecución, en inglés
- [Anuncio de WebAssembly 3.0](https://webassembly.org/news/2025-09-17-wasm-3.0/) · qué incluye la versión de septiembre de 2025, en inglés
- [MDN: WebAssembly](https://developer.mozilla.org/en-US/docs/WebAssembly) · guía de uso desde JavaScript, en inglés
- [Beyond Relooper](https://www.cs.tufts.edu/~nr/pubs/relooper.pdf) · Ramsey, la traducción de control no estructurado a estructurado, en inglés
- [Proposal: tail calls](https://github.com/WebAssembly/tail-call) · la propuesta de return_call, en inglés
- [Proposal: garbage collection](https://github.com/WebAssembly/gc) · la propuesta de WasmGC, en inglés
- [Porting GC languages to WasmGC](https://v8.dev/blog/wasm-gc-porting) · el blog de V8 sobre Kotlin y Dart en WasmGC, en inglés
- [Compiler Explorer](https://godbolt.org) · compila C a WebAssembly y ve el WAT, en inglés

(anuncio oficial, 17 de septiembre de 2025): «WebAssembly 3.0 Completed», webassembly.org, 17 de septiembre de 2025, y la especificación del W3C. (ICFP 2022): N. Ramsey, «Beyond Relooper: Recursive Translation of Unstructured Control Flow to Structured Control Flow», *ICFP 2022*. (véase el manual de OCaml): la aplicación genérica `caml_applyN` de OCaml, descrita en el manual de la implementación nativa y en el libro de Real World OCaml, capítulo «Compiler Backend». (blog de V8): «Wasm GC porting», v8.dev; propuesta de recolección de basura de WebAssembly.
