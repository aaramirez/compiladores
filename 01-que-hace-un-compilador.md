---
titulo: "Qué hace un compilador: fases, representaciones e historia"
curso: "Compiladores"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué hace un compilador: fases, representaciones e historia

*Entre el texto que escribe el programador y las instrucciones que ejecuta el procesador hay una cadena de traducciones, y cada una deja el programa en una representación más cercana a la máquina. Este capítulo da el mapa de todo el curso: qué distingue compilar de interpretar y qué hay en medio (bytecode, JIT, transpiladores), de dónde viene la idea, qué hace cada fase, por qué un frente, un medio y un fondo permiten que muchos lenguajes lleguen a muchas máquinas, qué es compilar el compilador con él mismo y cómo Ken Thompson usó eso para esconder una puerta trasera (*backdoor*). Termina con el plan: compilar Ceiba, el lenguaje de Lenguajes de programación, a una máquina de pila y a WebAssembly.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html.

El material de Computación está en proceso de curado: puede tener errores.

## Compilar, interpretar y algo en medio: *bytecode*, JIT y transpiladores

> **Imagínalo así.** Un libro en inglés llega a una oficina que lee en español. Hay dos maneras de resolverlo. Un **intérprete simultáneo** se sienta junto al lector y traduce frase por frase, cada vez que se lee: arranca de inmediato, pero si el libro se lee mil veces se traduce mil veces. Un **traductor de libros** lo traduce una sola vez, con calma, y entrega un libro en español que cualquiera lee sin el traductor al lado. En el medio hay arreglos: un resumen en un idioma neutro que luego cada oficina lee a su manera, o un traductor que pasa de un dialecto a otro.

Un **compilador** (*compiler*) es un programa que traduce un programa escrito en un lenguaje fuente a otro programa equivalente en un lenguaje destino. Un **intérprete** (*interpreter*) es un programa que ejecuta un programa fuente directamente, sin producir un programa destino. En [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html) se escribió uno para Ceiba. Este curso escribe el compilador. Lo que une a las dos cosas cabe en una definición.

**Definición 1.1** (traductor correcto). Sea $\llbracket p \rrbracket_L$ lo que significa el programa $p$ en el lenguaje $L$ (su valor, sus efectos, o que no termina). Un traductor $T$ de $L$ a $M$ es **correcto** (*semantics-preserving*) si, para todo programa $p$ de $L$ que $T$ acepta, $\llbracket T(p) \rrbracket_M = \llbracket p \rrbracket_L$. Un intérprete es la función $\llbracket \cdot \rrbracket_L$ misma; un compilador es una función $T$ que se calcula **antes** y deja un $T(p)$ que otro ejecuta.

La diferencia práctica es **cuándo** se paga el trabajo. El intérprete no tiene espera antes de empezar, pero repite el análisis del programa en cada ejecución. El compilador paga una espera, que se llama **tiempo de compilación** (*compile time*), y a cambio deja un programa que corre sin analizar nada más.

*Diagrama: **Cuatro caminos de un programa a su resultado.** Arriba, el intérprete traduce y ejecuta a la vez. Después, el compilador clásico: una traducción a código de máquina y un procesador que lo ejecuta sin traductor. Abajo, los dos arreglos de en medio: un compilador a *bytecode* que ejecuta una máquina virtual (con un compilador *just-in-time*, JIT, que compila lo caliente) y un transpilador que pasa de un lenguaje de alto nivel a otro.* ([ver el diagrama](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-diagrama-1))

En el medio hay tres arreglos que importan, y casi todo lenguaje que se usa hoy es uno de ellos.

- **Bytecode y máquina virtual** (*bytecode*, *virtual machine*). El compilador no apunta a un procesador real sino a una máquina inventada, de instrucciones sencillas, que otro programa ejecuta. Java compila a *bytecode* de la JVM (*Java virtual machine*) y Python (CPython, su implementación de referencia) a su propio *bytecode*. El *bytecode* es portátil: la misma salida corre donde haya una máquina virtual. Es lo que hace el [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) con Ceiba.
- **Compilación en el momento** (*just-in-time*, **JIT**). La máquina virtual empieza interpretando, cuenta qué funciones se repiten y compila **esas** a código de máquina mientras el programa corre, con datos que ningún compilador previo tenía. Es lo que hacen V8 (el motor de JavaScript de Chrome) y la JVM, y lo que hace el [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html).
- **Transpilador** (*transpiler*, o compilador de fuente a fuente). Traduce de un lenguaje de alto nivel a otro: TypeScript a JavaScript es el caso corriente. No baja de nivel, pero tiene el mismo frente que cualquier compilador, y el JavaScript que produce lo ejecuta un motor con JIT.

La frontera, entonces, es un espectro: un intérprete de árboles, uno de *bytecode*, un JIT y un compilador anticipado (*ahead-of-time*, AOT) difieren en **cuánto** se traduce antes de ejecutar y **a qué**. El laboratorio de esta sección mide los dos extremos con el mismo programa.

> **Laboratorio interactivo: El intérprete de Lenguajes de programación contra el compilador terminado: el mismo programa y el tiempo de cada uno**
>
> Elige un programa (`primos.ceiba` con rangos distintos, un ciclo de cola o un `1 + 2`) o escribe el tuyo, y pulsa «Compilar y medir los dos». El intérprete es el `interpretar` de ceibac; el compilado es el módulo de WebAssembly que genera `generarWasm` y que se instancia con `WebAssembly.instantiate`. Cada uno se repite durante el tiempo elegido con `performance.now()` y se reporta el promedio. El deslizador de abajo suma el costo de compilar: mueve el número de ejecuciones y mira dónde cruzan las dos líneas.
>
> El intérprete es el `interpretar` de `ceibac.js`, el mismo recorrido del árbol que se escribió en Lenguajes de programación. El compilador termina en un módulo de WebAssembly que se instancia con `WebAssembly.instantiate` y se llama a `principal()`. Cada motor se repite durante el tiempo elegido y se reporta el promedio por ejecución. Los tiempos cambian de equipo en equipo y de una medición a otra; lo que se conserva es el orden de magnitud. Cambia `rango 1 30` por `rango 1 2000` y mira cómo se mueve el punto en que compilar empieza a valer la pena; prueba con un solo `1 + 2`, donde compilar no compensa.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-lab-2

Dos cosas se ven en el laboratorio. La primera es el orden de magnitud: el módulo corre de decenas a un centenar de veces más rápido que el intérprete (el [capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html) mide y explica la cifra). La segunda es que **compilar no es gratis**. Si el programa se ejecuta una sola vez, como `1 + 2`, el intérprete gana. Con $n$ ejecuciones, con $t_I$ el tiempo del intérprete por ejecución, $t_C$ el de compilar y $t_W$ el del módulo, compilar conviene cuando $t_C + n\,t_W < n\,t_I$, es decir, cuando $n > t_C/(t_I - t_W)$: el [ejercicio 4](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#c1-ejr-4). Por eso los JIT empiezan interpretando y compilan solo lo que se repite.

## Historia: A-0 de Grace Hopper, el Fortran de Backus (1957) y el libro del dragón

La palabra viene de antes que la idea moderna. En 1951 y 1952 **Grace Hopper** escribió para la UNIVAC I el sistema **A-0**: el programador describía su programa como una secuencia de llamadas a subrutinas numeradas, y A-0 las **compilaba** en el sentido de «juntar» (*to compile*): las copiaba de una cinta y las unía en un programa ejecutable. Hoy lo llamaríamos un **enlazador** (*linker*) más que un compilador, porque no había un lenguaje con sintaxis que traducir.

*Diagrama: **De 1952 a 2017, los hitos de los compiladores.** Los diez hitos que cita este capítulo, en una escala de tiempo lineal. Arriba y abajo se alternan para que se lean.* ([ver el diagrama](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-diagrama-2))

El salto siguiente fue el que demostró que la idea valía la pena. En **1957** un equipo de IBM dirigido por **John Backus** entregó **Fortran** (*FORmula TRANslation*) para el IBM 704: el primer manual salió en octubre de 1956 y el primer compilador se entregó a clientes en abril de 1957. Lo decisivo no fue el lenguaje sino su compilador. Los programadores de la época desconfiaban de cualquier traductor automático porque creían que producía código lento; el de Fortran dedicó buena parte de su esfuerzo a **optimizar**, y el código que generaba competía con el escrito a mano. Ese es el origen del medio del compilador.

Después llegaron el compilador de LISP escrito en LISP (Hart y Levin, 1962), que suele citarse como el primero que se compila a sí mismo (el tema de la penúltima sección), y el algoritmo de búsqueda con expresiones regulares de Ken Thompson (1968), base del [capítulo 2](https://aaramirez.github.io/compiladores/02-analisis-lexico.html).

La memoria colectiva del oficio quedó en un libro. **Alfred Aho** y **Jeffrey Ullman** publicaron en **1977** *Principles of Compiler Design*, y en **1986**, con **Ravi Sethi**, *Compilers: Principles, Techniques, and Tools*; la segunda edición, de **2006**, suma a **Monica Lam**. Se le llama «el libro del dragón» (*the dragon book*) por la portada, donde un caballero se enfrenta a un dragón que representa la complejidad de construir un compilador.

Dos hitos más: en **2004**, Chris Lattner y Vikram Adve publicaron **LLVM** (*Low Level Virtual Machine*, hoy solo un nombre), con una representación intermedia común (la sección «Frente, medio y fondo» la explica); y en **2017** **WebAssembly** llegó a los navegadores principales, el destino principal de este curso.

## Las fases: léxico, sintaxis, semántica, representación intermedia, optimización y generación

> **Imagínalo así.** Una línea de montaje de coches no construye el coche de una vez: la carrocería pasa por estaciones, y cada una recibe algo y entrega algo más cercano al producto. Nadie en la estación de pintura mira el motor. Un compilador es una línea de montaje de representaciones del programa: cada fase recibe una forma y entrega otra, y cada una resuelve **un** problema, de modo que se puede construir, probar y reemplazar por separado.

Las **fases** (*phases*) de un compilador son esas estaciones. Cada una existe porque un problema se resuelve mejor en la representación adecuada: el texto es cómodo de escribir, el árbol de leer, el grafo de flujo de optimizar y los registros de ejecutar. La tabla recorre las fases con el recorrido de `primos.ceiba` y el capítulo donde se construye cada una.

| Fase | Recibe → entrega | Capítulo | En `primos.ceiba` |
|---|---|---|---|
| **Análisis léxico** (*lexical analysis*) | caracteres → fichas | [2](https://aaramirez.github.io/compiladores/02-analisis-lexico.html) | 409 caracteres → 107 fichas (incluye 3 `SEP` y `FIN`) |
| **Análisis sintáctico** (*parsing*) | fichas → árbol | [3](https://aaramirez.github.io/compiladores/03-analisis-sintactico-descendente.html) y [4](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html) | 107 fichas → árbol de 80 nodos (`&&` cuenta como uno; 81 sin el azúcar) |
| **Análisis semántico** (*semantic analysis*) | árbol → árbol con tipos y nombres resueltos | [5](https://aaramirez.github.io/compiladores/05-analisis-semantico.html) | `filter : ('a -> bool) -> 'a list -> 'a list` |
| **Representación intermedia** (*intermediate representation*, RI) | árbol → código de tres direcciones y grafo de flujo | [6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html) | 40 instrucciones en 5 funciones |
| **SSA** (*static single assignment*) **y análisis de flujo** | RI → RI con cada variable definida una vez; hechos sobre el programa | [7](https://aaramirez.github.io/compiladores/07-ssa.html) y [8](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html) | una función φ (*phi*: elige el valor según el camino de llegada), en `sin_divisor` |
| **Optimización** (*optimization*) | RI → RI equivalente y más barata | [9](https://aaramirez.github.io/compiladores/09-optimizaciones.html) | de 40 a 38 instrucciones (capítulo 9, sin desenrollado) |
| **Generación de código** (*code generation*) | RI → código del destino | [10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) a [12](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html) | 83 instrucciones de *bytecode*, un módulo de 622 bytes |
| **Tiempo de ejecución** (*runtime*) | el código en marcha | [13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html) y [14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html) | 40 celdas, 960 bytes de montículo (*heap*) |

*Diagrama: **Las fases con las cifras de `primos.ceiba`.** De arriba abajo: el frente entiende el programa, el medio lo analiza y lo mejora, el fondo lo traduce a cuatro destinos. Cada caja dice qué representación produce y cuánto mide; todas las cifras son las de `ceibac`, salvo la RI optimizada y el IR (*intermediate representation*) de LLVM, que publican los capítulos 9 y 14.* ([ver el diagrama](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-diagrama-3))

Cada fase conoce una clase de error y es la única que puede reconocerla. El **léxico** detecta un carácter que no pertenece al lenguaje, como un `@`. La **sintaxis**, un programa que no se arma, como un `if` sin `else`. La **semántica**, uno que se arma pero no tiene sentido, como `1 + true` (`Error de tipo: se esperaba int y llegó bool`). Lo que ninguna ve, como `10 / 0`, es un error de **ejecución**. Si falla una fase, no se llega a la siguiente.

> **Laboratorio interactivo: `primos.ceiba` por todas las fases: haz clic en cada una y mira la representación que produce**
>
> Cada botón es una fase de ceibac y muestra su salida real: las fichas, el árbol, los tipos, la RI, la forma SSA de `sin_divisor`, el *bytecode* y el WAT (formato de texto de WebAssembly) se calculan en la página con el código de `ceibac.js`, así que puedes editar el programa y verlos cambiar. La RI optimizada, el RISC-V (un conjunto de instrucciones abierto) y el IR de LLVM no los implementa ceibac de referencia: se muestran tal como los publican los capítulos 9, 12 y 14, y solo para `primos.ceiba`. Prueba también los programas con un error de tipo y con un `@`, y mira en qué fase se detiene la cadena.
>
> Las fases que no dicen «publicado» corren aquí mismo con el código de `ceibac.js`: edita el programa y cambian. Las que sí lo dicen (optimizada, RISC-V y LLVM) son las que ceibac de referencia no implementa: se muestra el texto tal como lo publican los capítulos 9, 12 y 14, y solo existe para `primos.ceiba` sin cambios. Prueba quitar el `else` de una condicional y mira dónde se detiene el compilador; cambia el tipo de un operando y mira que el *bytecode* y el WAT no se generan si falla el análisis de tipos.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-lab-1

Una aclaración: la **representación intermedia** (RI) no es un formato único. La de `ceibac`, que todo el curso reusa, es el **código de tres direcciones** (*three-address code*): cada instrucción tiene a lo más un operador, como `t1 = d * d`, y el programa es una lista plana de pasos en **bloques básicos** (*basic blocks*) unidos por saltos. Así preguntas como «¿qué variable se vuelve a leer?» son un cálculo sobre un grafo y no una búsqueda en un árbol.

La separación en fases es una decisión de ingeniería, no una ley: varias fases pueden fundirse en una pasada, y una posterior puede informar a una anterior.

### Práctica (en el navegador): Compila la misma función con `-O0` y con `-O2` en Compiler Explorer y compara el ensamblador

Abre [Compiler Explorer](https://godbolt.org/) (no hace falta registrarse). En el panel de código elige el lenguaje **C** y pega:

```
int suma(const int *a, int n) {
  int s = 0;
  for (int i = 0; i < n; i++)
    s += a[i];
  return s;
}
```

1. Elige el compilador **x86-64 gcc** (una versión reciente, como 16.2) y escribe `-O0` en las opciones. Mira el ensamblador de la derecha.
2. Cambia las opciones a `-O2`. Compara.
3. Repite con **x86-64 clang** (por ejemplo 19.1.0) y los mismos dos niveles.

**Qué observar:** el mismo código fuente produce ensamblador muy distinto. Con `-O0` y gcc 16.2, `s` e `i` viven en la pila (`mov DWORD PTR [rbp-4], 0`) y se leen y escriben en cada vuelta, y cada `a[i]` recalcula su dirección con `cdqe` y `lea`. Con `-O2`, `s` vive en un registro (`eax`) y el ciclo queda en cuatro instrucciones (`add eax, DWORD PTR [rdi]`, `add rdi, 4`, `cmp rdi, rdx`, `jne`): desaparecen la pila y las cargas, y el índice `i` se sustituyó por un puntero que avanza. Clang 19.1.0 con `-O2` va más lejos y **vectoriza** (*vectorize*: usa instrucciones SIMD, que operan sobre varios datos a la vez): el ciclo principal suma ocho enteros por vuelta con `paddd` sobre registros `xmm`, con un ciclo final para el resto. Lo exacto depende de la versión; el patrón no: el medio reescribe el programa y el fondo lo baja a registros (capítulos [8](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html) y [9](https://aaramirez.github.io/compiladores/09-optimizaciones.html)).

## Frente, medio y fondo: por qué LLVM tiene muchos lenguajes y muchas máquinas

Las fases se agrupan en tres bloques. El **frente** (*front end*) entiende el lenguaje fuente: léxico, sintaxis y semántica, y entrega la RI. El **medio** (*middle end*) trabaja solo con la RI: SSA, análisis y optimizaciones. El **fondo** (*back end*) traduce la RI al destino: selección de instrucciones, registros y formato del ejecutable. La frontera entre el frente y el medio es la RI; la que hay entre el medio y el fondo es la misma RI optimizada.

La razón de esa partición es de **cuenta**. Sin una RI común, para llevar $M$ lenguajes a $N$ máquinas hay que escribir un compilador completo por cada pareja. Con ella, el frente de cada lenguaje produce la RI y el fondo de cada máquina la consume, y las dos mitades se combinan a voluntad.

*Diagrama: **$M \times N$ frente a $M + N$.** A la izquierda, tres lenguajes y tres máquinas, sin RI común: nueve compiladores. A la derecha, con una RI en medio: tres frentes y tres fondos, seis piezas. Con diez de cada uno serían cien compiladores contra veinte piezas.* ([ver el diagrama](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-diagrama-4))

**Teorema 1.2** (frente más fondo basta, y es correcto). Sean $F_1, \dots, F_M$ traductores correctos de $M$ lenguajes a una RI y $B_1, \dots, B_N$ traductores correctos de la RI a $N$ máquinas. Entonces cada composición $B_j \circ F_i$ es un compilador correcto del lenguaje $i$ a la máquina $j$, y los $M \cdot N$ compiladores se obtienen con $M + N$ piezas. Además, $M + N < M \cdot N$ si y solo si $(M-1)(N-1) > 1$.

**Demostración · [Teorema 1.2](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#c1-teo-mn).** **Corrección.** Sea $p$ un programa del lenguaje $i$. Como $F_i$ es correcto, $\llbracket F_i(p) \rrbracket_{RI} = \llbracket p \rrbracket_{L_i}$. Como $B_j$ es correcto, $\llbracket B_j(F_i(p)) \rrbracket_{M_j} = \llbracket F_i(p) \rrbracket_{RI}$. Encadenando las dos igualdades, $\llbracket (B_j \circ F_i)(p) \rrbracket_{M_j} = \llbracket p \rrbracket_{L_i}$, que es la definición de traductor correcto. **Cuenta.** Hay $M$ frentes y $N$ fondos, y cada pareja $(i, j)$ sale de elegir uno de cada uno: $M \cdot N$ compiladores, $M + N$ piezas escritas. **Ahorro.** $M \cdot N - (M + N) = (M-1)(N-1) - 1$, que es positivo si y solo si $(M-1)(N-1) > 1$. Con $M = N = 2$ empatan (4 contra 4); con $M = N = 3$ el ahorro es $9 - 6 = 3$. $\blacksquare$

∎

La RI es, entonces, una **interfaz**: la corrección del medio se reduce a que cada optimización sea una transformación correcta de RI en RI, que es lo que el [capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html) comprueba pasada por pasada.

Esa es la idea de **LLVM**: una RI común con tipos, SSA y un conjunto grande de optimizaciones, un frente por lenguaje (clang para C y C++, rustc para Rust, Swift y otros) y un fondo por máquina (x86-64, ARM, RISC-V, WebAssembly). Por eso un lenguaje nuevo con un frente a LLVM obtiene gratis las optimizaciones y todos los destinos. El [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html) escribe el IR de LLVM de `primos.ceiba`. El conjunto de instrucciones de la máquina de destino, por su parte, es tema de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html).

## *Bootstrapping*: el compilador que se compila a sí mismo, y el ataque de Ken Thompson

Un compilador es un programa, y como todo programa está escrito en algún lenguaje. Si ese lenguaje es **el mismo que compila**, aparece una pregunta que parece un huevo y una gallina: ¿con qué se compila el primer compilador? El **arranque** (*bootstrapping*) es la respuesta. Se escribe una primera versión con un compilador ya existente (en otro lenguaje, o a mano en ensamblador), y con ella se compila la versión escrita en el propio lenguaje. Desde entonces el compilador se compila a sí mismo, y cada mejora del compilador se aprovecha al compilarlo. Go, Rust y OCaml, entre muchos otros, hoy se compilan con ellos mismos.

Hay una prueba clásica de que el arranque salió bien, la de **tres etapas** (*three-stage bootstrap*). Sea $K_0$ el compilador previo y $C$ la fuente del compilador, escrita en el lenguaje que compila. Se compila $C$ con $K_0$ y sale $K_1$; se compila $C$ con $K_1$ y sale $K_2$; se compila $C$ con $K_2$ y sale $K_3$. Se espera que $K_2$ y $K_3$ coincidan byte a byte.

*Diagrama: **La prueba de tres etapas y por qué no basta.** Arriba, la cadena con un $K_0$ honesto. Abajo, la cadena con un $K_0'$ contaminado: como el compilador contaminado se reinserta al compilarse, la fuente limpia no cambia nada, y $K_2'$ y $K_3'$ también son idénticos.* ([ver el diagrama](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-diagrama-5))

**Teorema 1.3** (la prueba de tres etapas). Sea $C$ la fuente de un compilador que, como programa, calcula una función **determinista** $\mathrm{comp}$ de texto a texto, y sea $\mathrm{comp}$ correcta. Sea $K_0$ un compilador correcto del lenguaje de $C$. Con $K_1 = K_0(C)$, $K_2 = K_1(C)$ y $K_3 = K_2(C)$ se cumple que $K_1$, $K_2$ y $K_3$ se comportan igual y que $K_2 = K_3$ como secuencias de bytes.

**Demostración · [Teorema 1.3](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#c1-teo-arranque).** Como $K_0$ es correcto, $K_1 = K_0(C)$ tiene el significado de $C$: calcula $\mathrm{comp}$. (Sus bytes pueden diferir de los de $K_2$, porque $K_0$ pudo optimizar de otra manera.) Ejecutar $K_1$ sobre $C$ calcula, entonces, $\mathrm{comp}(C)$, así que $K_2 = K_1(C) = \mathrm{comp}(C)$. Como $\mathrm{comp}$ es correcta, $K_2 = \mathrm{comp}(C)$ también tiene el significado de $C$, y ejecutarla sobre $C$ calcula $\mathrm{comp}(C)$ de nuevo: $K_3 = K_2(C) = \mathrm{comp}(C)$. Luego $K_2 = K_3$. La determinación se usó dos veces: que $\mathrm{comp}(C)$ es **un** texto, y no depende de quién lo calcule (ni de la hora, ni de direcciones de memoria). $\blacksquare$

∎

La hipótesis que importa es «$K_0$ es correcto». La prueba **no la verifica**: la supone. Eso es lo que explotó **Ken Thompson** en la conferencia que dio al recibir el premio Turing, publicada en *Communications of the ACM* en agosto de 1984 con el título **«Reflections on Trusting Trust»** (reflexiones sobre confiar en la confianza). El ataque tiene tres pasos. Primero, se modifica el compilador para que, al compilar el programa `login`, inserte una puerta trasera que acepte una contraseña fija. Segundo, se modifica también para que, al **reconocer que se está compilando a sí mismo**, se reinserte la modificación entera. Tercero, se compila ese compilador, y se **borra** el código malicioso de su fuente. El binario contaminado, $K_0'$, sigue en circulación.

La fuente del compilador queda limpia y se puede auditar sin encontrar nada. Pero $K_1' = K_0'(C)$ reinserta la puerta trasera, y también $K_2'$ y $K_3'$, y $K_2' = K_3'$: la prueba de tres etapas **pasa**. La falla está en la hipótesis del teorema: $K_0'$ no es correcto. La conclusión de Thompson es incómoda: no se puede confiar en código que uno no escribió por completo, y eso incluye al compilador y a las herramientas que lo produjeron.

Hay una defensa, la **doble compilación diversa** (*diverse double-compiling*), propuesta por **David A. Wheeler** (2005): compilar la fuente $C$ con un compilador $B$ **independiente** y honesto, obtener $X$; compilar $C$ con $X$ para obtener $Y$; y comparar $Y$ con el binario sospechoso. Si $B$ es honesto, $Y$ es el resultado de ejecutar la **fuente limpia**. Wheeler supone, además, que $A$ es el binario que la fuente $C$ produce al compilarse con $A$ mismo (un punto fijo, $A(C) = A$) y que los dos compiladores son deterministas. Entonces, si el binario sospechoso trae una puerta trasera que $Y$ no tiene, las dos salidas difieren. Es el [ejercicio 6](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#c1-ejr-6). La idea tiene un costo: exige un segundo compilador de confianza. El [curso de seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html) trata esta clase de ataques a la cadena de suministro del software.

## Ceiba 1.0, de Lenguajes de programación, como lenguaje fuente; WebAssembly y una máquina de pila como destino

Todo el curso compila un lenguaje, **Ceiba**, el lenguaje pequeño de la familia ML que se diseñó, se interpretó y se tipó en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html). Su especificación completa, en su versión 1.0, cierra el [capítulo 14 de ese curso](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html); la sintaxis concreta y abstracta está en el [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html), y el sistema de tipos con inferencia en el [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html). Aquí no se repiten: se usan.

El compilador se llama **`ceibac`** y está escrito en TypeScript (el [curso de TypeScript](https://aaramirez.github.io/typescript/03-tipos-basicos.html) explica sus tipos). Sus módulos llevan el nombre de su fase: `lexico.ts` (capítulo 2), `sintactico.ts` (3 y 4), `semantico.ts` (5), `cierres.ts` y `ri.ts` (6), `ssa.ts` (7), `flujo.ts` (8), `optimizar.ts` (9), `pila.ts` (10), `wasm.ts` (11), `registros.ts` (12), `gc.ts` (13), `jit.ts` y `llvm.ts` (14). La línea de órdenes, que el curso muestra y no instala, es:

```
ceibac primos.ceiba --emitir fichas|ast|ri|ssa|pila|wat|riscv|llvm [-O0|-O2]
```

**Qué compila `ceibac`, y qué no.** Compila **el núcleo** de Ceiba: enteros, booleanos y operadores, `if`, `let`, `fun`, aplicación, `let rec`, listas, tuplas, `type` con constructores, `match`, y `unit`, `ref`, `!`, `:=` y `;`. Lo demás se **deja fuera** a propósito, y cada exclusión tiene su razón.

*Diagrama: **El núcleo que se compila y lo que se deja al intérprete.** A la izquierda, el lenguaje que `ceibac` traduce. A la derecha, tres grupos de cosas que no compila y la razón de cada uno. Abajo, el mensaje que responde ante ellos.* ([ver el diagrama](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html#01-diagrama-6))

- **Cadenas y registros:** se compilarían como las tuplas (un bloque con campos), y no agregan una idea nueva; quedan fuera por brevedad.
- **Efectos, `callcc` y concurrencia:** exigen **capturar la pila**, es decir, guardar «lo que falta por hacer» para reanudarlo después. Un compilador a una máquina de pila común no puede hacerlo sin cambiar la representación (convirtiendo el programa a estilo de paso de continuaciones, CPS, *continuation-passing style*) o sin una máquina que lo permita (el *stack switching* de WebAssembly). El intérprete de Lenguajes de programación los resuelve con la máquina CEK (control, entorno y continuación), que sí tiene la continuación a la vista.
- **Módulos y macros:** se **resuelven en el frente**: una macro se expande antes de la semántica y un módulo se aplana, de modo que no llegan al medio. Su tratamiento es de Lenguajes de programación.

Ante un programa que los usa, `ceibac` responde `Error: ceibac no compila efectos (usa el intérprete)` (o `callcc`, `módulos`, `macros`, `cadenas`, `registros`). Los demás mensajes de error son los de la especificación, iguales a los del REPL (*read-eval-print loop*) de Lenguajes de programación.

**Los destinos.** El primero es una **máquina de pila** de 33 instrucciones, un *bytecode* de Ceiba (capítulo 10). El segundo es **WebAssembly** (capítulo 11): un módulo que corre en cualquier navegador y que se ve en el laboratorio de arriba. Los otros dos se muestran sin implementar en `ceibac` de referencia, que tampoco implementa la optimización: `-O2` es el optimizador del capítulo 9, y en el destino `llvm` el de `opt` (capítulo 14). Son **RISC-V**, con selección de instrucciones y asignación de registros (capítulo 12), y el **IR de LLVM** (capítulo 14). Entre medias, el capítulo 13 agrega al módulo un **recolector de basura** (*garbage collector*), porque Ceiba reserva una celda con cada `cons` y no tiene `free`.

El programa que recorre todo el curso es `primos.ceiba`, el filtro de números primos que acompañó a Lenguajes de programación:

```
-- primos.ceiba, versión 1.0
let rec filter p xs =
  match xs with
  | [] -> []
  | x :: resto -> if p x then x :: filter p resto else filter p resto

let rec rango a b =
  if a > b then [] else a :: rango (a + 1) b

let es_primo n =
  let rec sin_divisor d =
    if d * d > n then true
    else if n % d == 0 then false
    else sin_divisor (d + 1)
  in n >= 2 && sin_divisor 2

filter es_primo (rango 1 30)
```

Calcula `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`, con 31 activaciones de `filter`, 31 de `rango`, 30 de `es_primo` y 55 de `sin_divisor`. Mide 17 líneas y 409 caracteres. El curso vuelve una y otra vez a `sin_divisor`, un ciclo con dos salidas: es el ejemplo de la RI, de SSA, de los análisis y de los registros.

El curso sigue ese orden: la parte 1 (capítulos 2 a 4) es el frente, la parte 2 (5 a 9) el medio y la parte 3 (10 a 14) el fondo y la ejecución.

> **En la práctica.** **Dónde vive esto.** `tsc` transpila TypeScript a JavaScript; V8 interpreta *bytecode* (Ignition) y compila a código de máquina lo caliente (TurboFan); CPython compila Python a *bytecode* y lo interpreta; Java compila con `javac` a *bytecode* que la JVM interpreta y compila con JIT; C, C++, Rust y Swift pasan por LLVM o por un compilador propio.

### Práctica (en la terminal): Mira el *bytecode* que Python compila antes de ejecutar una función

Necesitas Python 3.8 o más reciente; no hace falta instalar nada más. Python compila cada función a *bytecode* de una máquina de pila y la ejecuta con un intérprete: el camino «en medio» del primer apartado, a escala de un comando.

1. Guarda este programa como `dis_demo.py`. Es `sin_divisor` de `primos.ceiba`, escrito en Python:

```
import dis

def sin_divisor(n, d):
    while d * d <= n:
        if n % d == 0:
            return False
        d += 1
    return True

dis.dis(sin_divisor)
print(len(sin_divisor.__code__.co_code), "bytes de bytecode")
```

2. Ejecútalo.

```
# Windows (PowerShell)
python dis_demo.py

# macOS y Linux
python3 dis_demo.py
```

**Qué observar:** con Python 3.12 salen unas veintiséis instrucciones (los nombres cambian entre versiones, la forma no): `LOAD_FAST` empuja una variable a la pila (dos veces para `d * d`), `BINARY_OP` toma los dos de arriba y deja el resultado, `POP_JUMP_IF_FALSE` salta si es falso y `JUMP_BACKWARD` cierra el ciclo. Es una **máquina de pila** como la del [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html): cada operación saca sus operandos y empuja su resultado, sin registros con nombre.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Clasifica cada caso como intérprete, compilador a código de máquina, compilador a *bytecode* con máquina virtual, transpilador o JIT: (a) `tsc` convierte `.ts` en `.js`; (b) `gcc` produce un ejecutable; (c) CPython ejecuta un `.pyc`; (d) V8 compila a código de máquina una función que se llamó muchas veces.

**Pista.** Pregunta a qué lenguaje o representación se traduce y cuándo ocurre la traducción: antes de ejecutar o durante.

**Solución.** (a) Transpilador: de un lenguaje de alto nivel a otro. (b) Compilador a código de máquina, antes de ejecutar. (c) Compilador a *bytecode* con máquina virtual: el `.pyc` es el *bytecode* y CPython lo interpreta. (d) JIT: la traducción a código de máquina ocurre durante la ejecución, y solo para lo que se repite.

**Ejercicio 1.2** ★☆☆. Un equipo mantiene 6 lenguajes y quiere cubrir 4 máquinas. ¿Cuántos compiladores completos necesita sin RI común y cuántas piezas con ella? ¿Qué pasa si agregan una quinta máquina?

**Pista.** Usa $M \cdot N$ y $M + N$. Para la quinta máquina, calcula cuánto crece cada una.

**Solución.** Sin RI: $6 \cdot 4 = 24$ compiladores. Con RI: $6 + 4 = 10$ piezas. Con una quinta máquina: sin RI hay que escribir 6 compiladores más (el total sube a 30); con RI, **una** pieza más, un fondo (el total sube a 11). El costo de crecer en una dimensión es $M$ sin RI y 1 con ella.

**Ejercicio 1.3** ★★☆. Para cada programa de Ceiba, di en qué fase de `ceibac` se detecta el error y qué clase de error es: (a) `let f x = x @ 1`; (b) `if x > 0 then 1`; (c) `let f x = x + 1` seguido de `f true`; (d) `10 / 0`.

**Pista.** Piensa qué entiende cada fase: caracteres, estructura, significado, valores.

**Solución.** (a) Léxico: `@` no empieza ningún token (`Error léxico: carácter inesperado '@'…`). (b) Sintáctico: en Ceiba todo `if` lleva `else`, así que las fichas no arman un árbol. (c) Semántico: `f : int -> int` y se aplica a un `bool` (`Error de tipo: no se puede unificar int con bool`). (d) Ninguna fase de análisis: el programa es válido y el error aparece **al ejecutar** (`Error: división por cero`).

**Ejercicio 1.4** ★★☆. El intérprete tarda $t_I$ por ejecución, compilar cuesta $t_C$ y el módulo compilado tarda $t_W < t_I$ por ejecución. Demuestra que compilar conviene a partir de $n > t_C/(t_I - t_W)$ ejecuciones. Con $t_C = 5$ ms, $t_I = 0{,}2$ ms y $t_W = 0{,}002$ ms, ¿cuántas ejecuciones hacen falta?

**Pista.** Compara el tiempo total de cada camino con $n$ ejecuciones.

**Solución.** El intérprete tarda $n\,t_I$ en total y el compilado $t_C + n\,t_W$. Compilar gana cuando $t_C + n\,t_W < n\,t_I$, es decir, $t_C < n\,(t_I - t_W)$, y como $t_I - t_W > 0$, cuando $n > t_C/(t_I - t_W)$. Con los números dados: $5/(0{,}2 - 0{,}002) = 5/0{,}198 \approx 25{,}3$, así que desde la ejecución 26. Si $t_W \ge t_I$ nunca conviene.

**Ejercicio 1.5** ★★☆. La RI de `primos.ceiba` mide 40 instrucciones y con todas las pasadas del capítulo 9 menos el desenrollado baja a 38. Entre medias, la expansión en línea la sube a 55 y la eliminación de la función muerta `sin_divisor` (11 instrucciones) la baja. Explica cada paso de la cuenta.

**Pista.** Tras expandir `sin_divisor`, nadie llama a la original.

**Solución.** La expansión copia el cuerpo de `sin_divisor` dentro de `es_primo`, y como la original sigue existiendo, el código **sube**: de 40 a 55. El código muerto quita instrucciones sobrantes dentro de las copias (de 55 a 50). Ahora nadie llama a `sin_divisor`, y quitarla resta sus 11 instrucciones: $50 - 11 = 39$. Por último, la llamada de cola de `principal` a `filter` reemplaza la pareja `llamar` y `ret` por una sola instrucción `cola`: $39 - 1 = 38$. Terminó con menos instrucciones aunque la expansión sola las aumentó.

**Ejercicio 1.6** ★★★. Tienes un binario sospechoso $A$ de un compilador y su fuente $C$. Dispones de un compilador independiente $B$, honesto y determinista, y $A$ es el binario que da $C$ al compilarse con $A$ ($A(C) = A$). Describe la doble compilación diversa y demuestra que, si $A$ llevara una puerta trasera que no está en $C$, la comparación la delata.

**Pista.** Compila $C$ con $B$ para obtener $X$, y $C$ con $X$ para obtener $Y$. ¿Qué significado tiene $X$? ¿Qué función calcula, y qué salida da sobre $C$?

**Solución.** Se compila $C$ con $B$ y sale $X = B(C)$; se compila $C$ con $X$ y sale $Y = X(C)$; se compara $Y$ con $A$ byte a byte. Como $B$ es honesto, $X$ tiene el significado de $C$: calcula la función $\mathrm{comp}$ que describe la fuente limpia, sin puerta trasera. Entonces $Y = X(C) = \mathrm{comp}(C)$, el texto que calcularía la fuente limpia al compilarse. Si $A$ lleva una puerta trasera que reinserta al compilar $C$, $A = A(C)$ la contiene, mientras $Y$ no: $Y \ne A$. Si $A = Y$, el binario corresponde a su fuente. Se exige que $B$ sea independiente, que los compiladores sean deterministas y que $A$ sea el punto fijo $A(C) = A$; sin eso, una diferencia no prueba nada.

## La idea clave

Un compilador es una cadena de traducciones entre representaciones, cada una más cerca de la máquina: caracteres, fichas, árbol, árbol con tipos, código de tres direcciones, SSA, código del destino. Cada fase resuelve un problema y es la única que reconoce una clase de error; la separación en frente, medio y fondo, con la RI como interfaz, permite que $M$ lenguajes lleguen a $N$ máquinas con $M + N$ piezas y no $M \cdot N$. Entre interpretar y compilar hay un espectro (*bytecode*, JIT, transpiladores) y la diferencia es cuándo se paga el trabajo. Y como un compilador es un programa, hay que decidir en quién se confía: la prueba de tres etapas dice que se reproduce, no que sea honesto.

## Pruébate

### Pruébate

- **¿Qué distingue a un compilador de un intérprete?**
  Respuesta: El compilador traduce el programa una sola vez a otro lenguaje y deja un programa que otro ejecuta; el intérprete ejecuta el programa fuente directamente, y repite el análisis en cada ejecución.
- **¿Qué hace un JIT que un compilador anticipado no puede hacer?**
  Respuesta: Compila durante la ejecución, y por eso usa datos que solo existen al correr: qué funciones se repiten, qué tipos llegan, a qué función llama de verdad una llamada indirecta.
- **¿Qué fase detecta `1 + true` y por qué no la sintáctica?**
  Respuesta: La semántica, con la inferencia de tipos. Las fichas `1`, `+` y `true` arman un árbol válido; el error está en su significado, no en su forma.
- **¿Por qué una RI común reduce $M \cdot N$ a $M + N$?**
  Respuesta: Porque cada frente produce la misma RI y cada fondo la consume, y cada pareja se obtiene componiendo un frente con un fondo; la composición de traductores correctos es correcta.
- **¿Qué supone la prueba de tres etapas y por qué no detecta el ataque de Thompson?**
  Respuesta: Supone que el compilador previo $K_0$ es correcto. Con uno contaminado que se reinserta al compilarse, $K_2'$ y $K_3'$ también coinciden, así que la prueba pasa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una máquina virtual de registros (Lua, Dalvik) frente a una de pila, y qué se gana y qué se pierde?
   Pista: busca «register-based vs stack-based virtual machine Lua 5.0».
2. ¿Cómo logran los *bootstrappable builds* y el *full-source bootstrap* de Guix partir de un binario de unos pocos cientos de bytes?
   Pista: busca «Guix full-source bootstrap stage0».
3. ¿Qué es CompCert, y qué quiere decir que un compilador de C esté verificado con un asistente de pruebas?
   Pista: busca «CompCert verified compiler Leroy».
4. ¿En qué se diferencia la compilación anticipada (AOT) de un JIT en plataformas como Android o GraalVM Native Image?
   Pista: busca «ahead-of-time compilation Android ART GraalVM native image».
5. ¿Qué es la compilación de un solo paso de los primeros compiladores de Pascal, y por qué Turbo Pascal era tan rápido?
   Pista: busca «one-pass compiler Wirth Pascal».

## Para saber más

### Para saber más

- [A-0 System (Wikipedia)](https://en.wikipedia.org/wiki/A-0_System) · el sistema de Grace Hopper y por qué se le llama más un enlazador que un compilador, en inglés
- [El Fortran de IBM](https://www.ibm.com/history/fortran) · la historia del primer compilador optimizador, en inglés
- [Compilers: Principles, Techniques, and Tools (Wikipedia)](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools) · el libro del dragón y sus ediciones, en inglés
- [Reflections on Trusting Trust (Ken Thompson, 1984)](https://courses.csail.mit.edu/6.857/2013/files/Thompson.pdf) · la conferencia completa, en inglés
- [Countering Trusting Trust through Diverse Double-Compiling (Wheeler)](https://dwheeler.com/trusting-trust/) · la defensa del ejercicio 6, en inglés
- [Compiler Explorer](https://godbolt.org/) · el ensamblador y el IR de lo que se escribe, para la práctica, en inglés
- [Crafting Interpreters](https://github.com/munificent/craftinginterpreters) · el libro libre de Nystrom que construye un intérprete y una máquina virtual, en inglés
- [El módulo dis de Python](https://docs.python.org/3/library/dis.html) · el desensamblador de bytecode que usa la práctica
- [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/temario.html) · el curso anterior, donde se define Ceiba y se escribe su intérprete
