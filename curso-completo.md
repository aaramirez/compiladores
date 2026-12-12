# Compiladores

> Cómo se traduce un lenguaje a código que ejecuta la máquina: análisis léxico y sintáctico LL y LR, análisis semántico, representación intermedia y SSA, optimizaciones, asignación de registros, WebAssembly, recolección de basura, JIT y LLVM, compilando Ceiba, el lenguaje diseñado en Lenguajes de programación.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/compiladores/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Del texto al árbol

El frente del compilador: cortar el texto en tokens y reconocer su estructura con una gramática, con analizadores que se construyen a mano y con generadores.

### 01. Qué hace un compilador: fases, representaciones e historia

Del texto al código de máquina en fases, el frente, el medio y el fondo, y el plan para compilar Ceiba.

- Compilar, interpretar y algo en medio: *bytecode*, JIT y transpiladores
- Historia: A-0 de Grace Hopper, el Fortran de Backus (1957) y el libro del dragón
- Las fases: léxico, sintaxis, semántica, representación intermedia, optimización y generación
- Frente, medio y fondo: por qué LLVM tiene muchos lenguajes y muchas máquinas
- *Bootstrapping*: el compilador que se compila a sí mismo, y el ataque de Ken Thompson
- Ceiba 1.0, de Lenguajes de programación, como lenguaje fuente; WebAssembly y una máquina de pila como destino

**Laboratorios**

- `primos.ceiba` por todas las fases: haz clic en cada una y mira la representación que produce
- El intérprete de Lenguajes de programación contra el compilador terminado: el mismo programa y el tiempo de cada uno

**Prácticas**

- En Compiler Explorer (godbolt.org), escribe una función en C que sume un arreglo y compílala con `-O0` y con `-O2`. Qué observar: el mismo código fuente produce ensamblador muy distinto, y en `-O2` desaparecen cargas y saltos que en `-O0` estaban.

**La idea clave:** Un compilador es una cadena de traducciones entre representaciones, cada una más cerca de la máquina.

### 02. Análisis léxico: de expresiones regulares a autómatas

Tokens, la construcción de Thompson, la construcción de subconjuntos y la minimización, aplicadas al léxico de Ceiba.

- Tokens, lexemas y patrones
- Las expresiones regulares y los autómatas están en Teoría de la computación; aquí se implementan
- La construcción de Thompson: de expresión regular a AFN
- La construcción de subconjuntos: de AFN a AFD
- Minimización de Hopcroft y la tabla de transiciones
- La regla del lexema más largo, las palabras reservadas y la prioridad entre patrones
- Generadores de analizadores léxicos: lex, flex y re2c
- Posiciones y errores léxicos: mensajes que señalan la columna exacta

**Laboratorios**

- Escribe los patrones de los tokens de Ceiba y mira el AFN, el AFD y el AFD mínimo que resultan
- El analizador léxico en marcha: `primos.ceiba` carácter por carácter, con el estado del autómata y los tokens que salen

**La idea clave:** Un analizador léxico es un AFD que se genera solo a partir de expresiones regulares.

### 03. Análisis sintáctico descendente: LL(1) y descenso recursivo

Conjuntos FIRST y FOLLOW, tablas LL(1), descenso recursivo y el análisis de Pratt para los operadores de Ceiba.

- Del token al árbol: derivaciones por la izquierda
- Descenso recursivo: una función por no terminal
- Recursión por la izquierda y factorización: preparar la gramática
- Conjuntos FIRST y FOLLOW
- La tabla LL(1) y sus conflictos
- El análisis de Pratt: precedencia de operadores sin reescribir la gramática
- Recuperación de errores: modo pánico y tokens de sincronización

**Laboratorios**

- Escribe una gramática y mira los conjuntos FIRST y FOLLOW y la tabla LL(1), con los conflictos en rojo
- El analizador LL(1) con su pila: avanza token por token sobre una expresión de Ceiba
- El análisis de Pratt: cambia la potencia de enlace de un operador y mira cómo se reorganiza el árbol

**La idea clave:** Mirar un token adelante para decidir qué regla usar: el analizador más simple que se puede escribir a mano.

### 04. Análisis sintáctico ascendente: LR, SLR y LALR

Desplazar y reducir, el autómata de ítems LR, los conflictos y los generadores de analizadores.

- Desplazar y reducir: construir el árbol desde las hojas
- Ítems LR(0) y el autómata canónico
- SLR, LR(1) canónico y LALR (DeRemer, 1969): potencia frente a tamaño
- Conflictos desplazar-reducir y reducir-reducir, y cómo leerlos
- yacc, bison y la precedencia declarada
- Más allá de LR: GLR, PEG, combinadores de analizadores y tree-sitter

**Laboratorios**

- Construye el autómata LR(0) de una gramática pequeña y mira los estados con sus ítems
- El analizador LALR en marcha: la pila de estados, cada desplazamiento y cada reducción
- Provoca el conflicto del `else` colgante y resuélvelo con una declaración de precedencia

**La idea clave:** Leer primero y decidir después: LR reconoce más gramáticas porque reduce cuando ya vio todo el lado derecho.

## Parte 2 · Significado y representación

El medio del compilador: comprobar que el programa tiene sentido y traducirlo a una representación intermedia sobre la que se puede razonar.

### 05. Análisis semántico: tablas de símbolos y tipos

Resolución de nombres, tablas de símbolos por alcance y la implementación eficiente de la inferencia de Ceiba.

- Del árbol de análisis al árbol de sintaxis abstracta
- Tablas de símbolos: alcances anidados y resolución de nombres
- Gramáticas de atributos: sintetizados y heredados
- La inferencia de Hindley-Milner implementada: unión-búsqueda y niveles para generalizar (la teoría está en Lenguajes de programación)
- Comprobaciones que no son de tipos: exhaustividad, variables sin usar y código inalcanzable
- Diagnósticos buenos: el error en el lugar correcto y con una sugerencia

**Laboratorios**

- La tabla de símbolos de `primos.ceiba`: pasa el cursor por cada nombre y mira a qué declaración se resuelve
- Introduce un error de tipos y compara el mensaje de un verificador ingenuo con el del compilador de Ceiba

**La idea clave:** El análisis semántico decora el árbol con lo que el resto del compilador necesita saber: a qué se refiere cada nombre y qué tipo tiene.

### 06. Representación intermedia: código de tres direcciones y grafos de flujo

Bajar del árbol a instrucciones simples, bloques básicos y el grafo de flujo de control, incluidas las clausuras.

- Por qué una representación intermedia: un frente y un fondo independientes
- Código de tres direcciones y temporales
- Bloques básicos y el grafo de flujo de control
- Traducir expresiones, condicionales y ciclos
- Bajar las clausuras de Ceiba: conversión de clausuras y elevación de lambdas
- Bajar la coincidencia de patrones a árboles de decisión
- Registros de activación y la convención de llamada

**Laboratorios**

- `primos.ceiba` en código de tres direcciones, con cada instrucción enlazada al nodo del árbol de donde salió
- Dibuja el grafo de flujo de control de una función con un ciclo y un condicional, bloque por bloque

**La idea clave:** Una buena representación intermedia es lo bastante simple para analizarla y lo bastante rica para no perder información.

### 07. La forma SSA

Cada variable asignada una sola vez: funciones φ, dominadores y la construcción de Cytron.

- La idea: una asignación por nombre, y las cadenas uso-definición gratis
- Las funciones φ en los puntos donde se juntan los caminos
- Dominadores y el árbol de dominadores
- Fronteras de dominancia y el algoritmo de Cytron y colegas (1991)
- Renombrar variables recorriendo el árbol de dominadores
- Salir de SSA: copias y el problema de la permutación
- SSA en LLVM, GCC, V8 y la JVM

**Laboratorios**

- Un grafo de flujo y su árbol de dominadores: elige un nodo y mira su frontera de dominancia
- Convierte una función de Ceiba a SSA paso a paso: dónde se insertan las φ y cómo se renombran las variables

**La idea clave:** En SSA cada nombre tiene una sola definición, y eso convierte muchos análisis en recorridos simples.

## Parte 3 · Optimizar

Demostrar hechos sobre el programa sin ejecutarlo y usarlos para que corra más rápido sin cambiar lo que hace.

### 08. Análisis de flujo de datos

Retículos, el marco monótono y el algoritmo de punto fijo de Kildall: variables vivas, definiciones que llegan y expresiones disponibles.

- Qué se puede saber de un programa sin ejecutarlo, y el límite del teorema de Rice
- Variables vivas: un análisis hacia atrás
- Definiciones que llegan y expresiones disponibles: análisis hacia adelante
- Retículos y funciones de transferencia monótonas
- El algoritmo iterativo de Kildall y por qué termina
- Seguridad: aproximar hacia el lado que no rompe el programa
- Interpretación abstracta en una sección (Cousot y Cousot, 1977)

**Laboratorios**

- Variables vivas en el grafo de flujo: itera el análisis y mira los conjuntos cambiar hasta el punto fijo
- Cambia el orden en que se visitan los bloques y cuenta cuántas iteraciones hacen falta

**La idea clave:** Un análisis estático es un punto fijo sobre un retículo: aproxima de forma segura lo que pasará en todas las ejecuciones.

### 09. Optimizaciones: de la propagación de constantes a la expansión en línea

Las transformaciones clásicas, su orden y lo que cada una le aporta a `primos.ceiba`.

- Plegado y propagación de constantes, y la propagación condicional dispersa (SCCP)
- Eliminación de código muerto
- Subexpresiones comunes y numeración global de valores
- Expansión en línea: la optimización que habilita a las demás
- Llamadas de cola: recursión sin pila para los ciclos de Ceiba
- Optimizaciones de ciclos: código invariante, reducción de fuerza y desenrollado
- El orden de las pasadas y el costo de compilar
- La vectorización y el paralelismo SIMD están en Computación paralela

**Laboratorios**

- El tablero de pasadas: enciende y apaga cada optimización y mira el código intermedio de `primos.ceiba` y el número de instrucciones
- Cambia el umbral de la expansión en línea y mira cómo crece el código y cuánto bajan las llamadas

**Prácticas**

- En Compiler Explorer, compila con `clang -O2 -emit-llvm` una función que llama a otra pequeña dentro de un ciclo y activa la vista de pasadas (*Opt Pipeline*). Qué observar: en qué pasada desaparece la llamada por la expansión en línea y qué otras pasadas actúan justo después.

**La idea clave:** Cada optimización es pequeña; el efecto viene de encadenarlas en el orden correcto.

## Parte 4 · Generar código

El fondo del compilador: llevar la representación intermedia a una máquina de pila propia, a WebAssembly y a un procesador con registros.

### 10. Una máquina virtual de pila para Ceiba

*Bytecode*, el ciclo de despacho, la pila de operandos y las clausuras en una máquina virtual.

- Máquinas de pila y máquinas de registros: la JVM, la CPython y Lua
- Diseñar el *bytecode* de Ceiba
- Generar código de pila desde la representación intermedia
- El ciclo de despacho: `switch`, *threaded code* y su costo
- Marcos de llamada y clausuras en la máquina virtual: las *upvalues* de Lua
- Medir: el intérprete de árboles de Lenguajes de programación frente a la máquina virtual

**Laboratorios**

- La máquina de pila de Ceiba: ejecuta `primos.ceiba` instrucción por instrucción con la pila y los marcos a la vista
- El mismo programa en el intérprete de árboles y en la máquina virtual, con el número de operaciones de cada uno

**Prácticas**

- Con Python instalado, abre el intérprete con `python` y escribe `import dis` y luego `dis.dis(lambda xs: [x for x in xs if x % 2])`. Qué observar: el *bytecode* de CPython es el de una máquina de pila, con cargas, operaciones y saltos como los que diseña el capítulo.

**La idea clave:** Una máquina de pila es el destino más fácil de generar: cada nodo del árbol empuja su resultado.

### 11. Compilar a WebAssembly

Una máquina de pila tipada con control estructurado y memoria lineal: Ceiba corre en el navegador.

- Qué es WebAssembly (2017) y por qué es un buen destino
- El formato: módulos, funciones, tipos y el texto WAT
- Control estructurado: `block`, `loop` y `br` en lugar de saltos libres
- La memoria lineal y cómo se representan las listas y las clausuras de Ceiba
- Llamadas a JavaScript: importar y exportar
- WasmGC y las llamadas de cola: lo que cambia para un lenguaje funcional

**Laboratorios**

- Ceiba a la izquierda y el WAT generado a la derecha: edita el programa y mira el código cambiar
- Ejecuta `primos.ceiba` compilado a WebAssembly en la página y compara el tiempo con la máquina de pila y el intérprete

**Prácticas**

- En Compiler Explorer, elige el lenguaje C y el compilador clang con destino `wasm32` y compila una función con un ciclo `for`. Qué observar: el ciclo se convierte en un `loop` con un `br_if`, sin saltos a direcciones, como en el código que genera el compilador de Ceiba.

**La idea clave:** Un destino con control estructurado y tipos verificados deja que el código compilado corra seguro en cualquier navegador.

### 12. Selección de instrucciones y asignación de registros

Cubrir el árbol con instrucciones de máquina, colorear el grafo de interferencia y decidir qué va a memoria.

- Del código intermedio a una máquina con registros (el conjunto de instrucciones está en Arquitectura del computador)
- Selección de instrucciones por cobertura de árboles: *maximal munch* y programación dinámica
- Rangos de vida y el grafo de interferencia
- Asignación por coloración de grafos: Chaitin y Briggs
- Derrames: qué variable va a memoria cuando no alcanzan los registros
- Asignación por barrido lineal: la que usan los JIT
- Planificación de instrucciones y la convención de llamada

**Laboratorios**

- El grafo de interferencia de una función: elige *k* registros y mira la coloración y las variables que se derraman
- Cubre un árbol de expresiones con patrones de instrucciones y compara el costo de *maximal munch* con el óptimo

**Prácticas**

- En Compiler Explorer, compila la misma función con muchas variables vivas para x86-64 y para RISC-V. Qué observar: con menos registros disponibles aparecen accesos a la pila (`rsp` o `sp`) que son los derrames del capítulo.

**La idea clave:** Asignar registros es colorear un grafo: cuando no alcanzan los colores, algo se derrama a memoria.

## Parte 5 · El tiempo de ejecución

Lo que acompaña al código compilado mientras corre: la memoria que se libera sola y el compilador que trabaja durante la ejecución.

### 13. Recolección de basura

Conteo de referencias, marcar y barrer, copia de Cheney, generaciones y recolección concurrente, implementados para Ceiba.

- Por qué Ceiba necesita un recolector: clausuras y listas en el montículo (la pila y el montículo están en Arquitectura del computador)
- Raíces y alcanzabilidad: los mapas de pila
- Conteo de referencias y el problema de los ciclos
- Marcar y barrer (McCarthy, 1960) y la fragmentación
- Copia con el algoritmo de Cheney
- La hipótesis generacional y las barreras de escritura
- Recolección incremental y concurrente: el marcado tricolor
- Pausas y rendimiento: los recolectores de la JVM, Go y V8

**Laboratorios**

- El montículo de Ceiba a la vista: ejecuta `primos.ceiba` y mira cómo marcar y barrer recorre los objetos desde las raíces
- Cheney paso a paso: los objetos vivos se copian al otro semiespacio y se actualizan los punteros
- Mueve la tasa de asignación y el tamaño de la generación joven y mira las pausas en una línea de tiempo

**La idea clave:** Lo que no se alcanza desde las raíces es basura: toda recolección es un recorrido de grafo.

### 14. Compilación JIT y LLVM

Compilar mientras el programa corre, con perfiles y desoptimización, y usar LLVM como fondo para Ceiba.

- Por qué compilar durante la ejecución: los datos que el compilador estático no tiene
- Niveles: intérprete, compilador base y compilador optimizador (V8, HotSpot)
- Cachés en línea y clases ocultas
- JIT de trazas y JIT de métodos: LuaJIT y PyPy
- Especulación y desoptimización
- LLVM: la representación intermedia, las pasadas y los fondos para cada máquina
- Un frente de Ceiba para LLVM: el compilador completo, del texto al ejecutable

**Laboratorios**

- Un JIT de juguete para Ceiba: mira cuándo una función se vuelve caliente, se compila y se desoptimiza al cambiar el tipo de un argumento
- `primos.ceiba` en IR de LLVM, con la representación antes y después de `-O2`

**Prácticas**

- Con Node.js instalado, ejecuta un archivo que llame miles de veces a una función pequeña con `node --trace-opt --trace-deopt archivo.js`. Qué observar: V8 avisa cuándo optimiza la función y, si cambias el tipo del argumento a mitad de camino, cuándo la desoptimiza y por qué.

**La idea clave:** Un JIT apuesta con los datos de la ejecución y, si pierde la apuesta, desoptimiza y vuelve atrás.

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

---

# Análisis semántico: tablas de símbolos y tipos

*El análisis sintáctico entrega un árbol que tiene la forma correcta pero todavía no significa nada: no sabe a qué se refiere cada nombre ni qué tipo tiene cada expresión. Este capítulo quita al árbol lo que sobra, construye la tabla de símbolos con sus ámbitos anidados, calcula atributos sobre el árbol, implementa la inferencia de Hindley-Milner de forma eficiente con unión-búsqueda y niveles, demuestra la terminación de la unificación y la corrección de los niveles, y termina con lo que un compilador comprueba además de los tipos y con la manera de contar un error para que se pueda corregir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/05-analisis-semantico.html.

El material de Computación está en proceso de curado: puede tener errores.

## Del árbol de análisis al árbol de sintaxis abstracta

> **Imagínalo así.** Un plano de obra tiene muchas líneas: muros, cotas, flechas, el membrete, la escala. El maestro de obra no necesita el membrete para saber qué construir; necesita saber qué muro lleva a qué muro. El análisis sintáctico entrega el plano completo con todas sus líneas. El análisis semántico empieza por borrar lo que no cambia el significado y se queda con lo esencial: qué se hace y con qué.

El [capítulo 4](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html) terminó con un analizador que reconoce las frases del lenguaje. Reconocer no es entender. La frase `n % d == 0` es sintácticamente correcta aunque `n` no exista, aunque `d` sea una lista o aunque nadie haya dicho jamás qué es `%`. El **análisis semántico** (*semantic analysis*) es la fase que comprueba lo que la gramática no puede decir y lo anota en el árbol, para que las fases siguientes no tengan que volver a preguntarlo.

Hay dos árboles con nombres parecidos. El **árbol de análisis** (*parse tree*, o árbol de sintaxis concreta) tiene un nodo por cada paso de la derivación: aparecen los no terminales de precedencia (`comp`, `adit`, `mult`, `unario`, `aplic`, `atomo` en la [gramática B de Ceiba](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html)) y la puntuación. El **árbol de sintaxis abstracta** (*abstract syntax tree*, AST) guarda solo lo que importa para el significado.

**Definición 5.1** (árbol de sintaxis abstracta). Un **árbol de sintaxis abstracta** tiene un nodo por cada construcción del lenguaje (`Op`, `If`, `Let`, `Fun`, `App`, `Match`…) y como hijos sus partes con significado. No guarda paréntesis, separadores, palabras clave que solo marcan posición ni los no terminales que existen solo para dar precedencia. Dos textos que se escriben distinto pero significan lo mismo, como `1 + 2` y `(1 + 2)`, dan el mismo árbol.

La figura muestra la diferencia con `n % d == 0`: el árbol de análisis de la gramática B tiene 22 nodos, y el abstracto, 5. Las cadenas `unario → aplic → atomo` no hacen nada: existen para que la gramática respete la precedencia y no dejan rastro en el árbol que importa.

*Diagrama: **Del árbol de análisis al árbol de sintaxis abstracta.** A la izquierda, el árbol de análisis de `n % d == 0` con los niveles de la gramática B: 22 nodos. A la derecha, el árbol abstracto: 5 nodos, un `Op ==` con un `Op %` y un `Num 0`. La precedencia ya hizo su trabajo al construir el árbol y no hay que repetirla.* ([ver el diagrama](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-diagrama-1))

Dos decisiones de diseño aparecen ya aquí.

- **No construir el árbol de análisis.** `ceibac` no lo crea: su analizador de descenso recursivo y Pratt (capítulo 3) devuelve directamente el abstracto. Los generadores como bison lo hacen de la misma manera, con una **acción semántica** (*semantic action*) por regla que arma el nodo en el momento de reducir.
- **Quitar el azúcar** (*desugaring*). Una construcción que es comodidad y no concepto se reescribe a otra más básica. En Ceiba, `a && b` se convierte en `if a then b else false` y una lista literal `[1, 2]` en `1 :: 2 :: []`. Así las fases siguientes tratan menos casos. `primos.ceiba` tiene 80 nodos si `&&` cuenta como un `Op`, y 81 si se quita el azúcar (el `If` que lo reemplaza): al citar una cifra hay que decir qué convención se usa.

Un detalle que `ceibac` omite por brevedad: **cada nodo debería recordar su posición en el texto** (línea y columna). Sin ella, un error de tipos no puede decir dónde está; los laboratorios la agregan a una copia del árbol.

## Tablas de símbolos: alcances anidados y resolución de nombres

> **Imagínalo así.** Para entender una frase como «el jefe llamó», tu cerebro busca primero el jefe del equipo donde estás; si no lo encuentra, el de tu área; si tampoco, el de la empresa. Buscas del contexto más cercano al más lejano y te quedas con la primera coincidencia. Un compilador resuelve los nombres igual: busca en el ámbito más interno y sube.

Cada nombre que aparece en un programa es una **declaración** (*declaration*: la que lo crea) o un **uso** (*use*: la que lo menciona). Resolver un nombre es unir cada uso con su declaración. La estructura que lo permite es la **tabla de símbolos** (*symbol table*).

**Definición 5.2** (ámbito y tabla de símbolos). Un **ámbito** (*scope*) es una región del programa donde un conjunto de nombres está declarado. Los ámbitos se anidan: el de una función está dentro del de las declaraciones del programa. La **tabla de símbolos** es una pila de ámbitos; cada ámbito es un diccionario de nombre a información (su tipo, de dónde viene, si se usó). Resolver un uso es buscar el nombre empezando por el ámbito de arriba de la pila y siguiendo hacia abajo; la primera coincidencia gana. Si ninguna tabla lo tiene, el nombre es **no ligado** (*unbound*).

Esta regla es el **alcance léxico** (*lexical scoping*): a qué se refiere un nombre se decide mirando el texto, no la ejecución. Es el que usan casi todos los lenguajes desde Algol, y es el que hace posible que un compilador lo resuelva sin ejecutar nada.

La figura sigue a `es_primo`. Al llegar a la llamada `sin_divisor (d + 1)` hay cinco ámbitos en la pila: las primitivas, las declaraciones del programa, el parámetro `n` de `es_primo`, el nombre `sin_divisor` que introduce `let rec` y el parámetro `d`. El uso de `d` se resuelve en el ámbito de más adentro; el de `n`, dos ámbitos más afuera; el de `sin_divisor`, uno más afuera, porque `let rec` declara el nombre **antes** de analizar el cuerpo, que es lo que permite la recursión.

*Diagrama: **La pila de ámbitos de `es_primo`.** A la izquierda, el código, con los usos coloreados según dónde se resuelven. A la derecha, los cinco ámbitos que hay al llegar a `sin_divisor (d + 1)`, del más externo al más interno. Cada uso se busca desde el ámbito 4 hacia afuera y se queda con la primera declaración que encuentra.* ([ver el diagrama](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-diagrama-2))

Los casos que hay que decidir al construir la tabla son pocos, y cada lenguaje los resuelve a su manera:

- **Sombreado** (*shadowing*). Una declaración nueva con el mismo nombre en un ámbito interno **oculta** la de afuera mientras dure. En Ceiba `let x = 1 in let x = x + 1 in x * 2` vale 4: el `x` de `x + 1` es el de afuera, porque el `let` normal declara después de analizar su lado derecho.
- **Variables libres** (*free variables*). Un nombre que se usa dentro de una función pero se declara fuera. Son las que el capítulo 6 tendrá que llevar a una clausura.

El conteo de `primos.ceiba` sirve de prueba de que todo encaja: el programa tiene 8 ámbitos, 12 declaraciones y 28 usos de nombres. Como 12 + 28 = 40, y el analizador léxico del [capítulo 2](https://aaramirez.github.io/compiladores/02-analisis-lexico.html) encontró 40 fichas `NOMBRE`, cada ficha de nombre es una declaración o un uso, ni una más ni una menos. No hay sombreados, ni declaraciones sin usar, ni nombres no ligados.

> **Laboratorio interactivo: La tabla de símbolos de `primos.ceiba`: pasa el cursor por cada nombre y mira a qué declaración se resuelve**
>
> Se muestra el programa con cada nombre sensible al cursor. Al pasar sobre un uso se resalta su declaración y todos los demás usos de ese mismo nombre ligado, y a un lado aparece la pila de ámbitos de ese punto. Edita el programa o prueba los ejemplos: uno con un sombreado (¿a cuál `x` se refiere cada uso?), uno con un nombre inexistente y uno con una declaración que nadie usa.
>
> Subrayado grueso: la declaración de un nombre. Subrayado punteado: un uso, que se resuelve buscando hacia afuera en la pila de ámbitos, de adentro hacia afuera, hasta la primera tabla que lo tiene. Al pasar por un nombre se resaltan su declaración y todos sus usos. Prueba «Sombra» para ver una declaración que oculta a otra, y «Un nombre que no existe» para ver una búsqueda que llega a la última tabla sin éxito. Los tipos que aparecen vienen de la inferencia del capítulo, que corre después de resolver los nombres.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-lab-1

Cómo se guarda la pila es una decisión de implementación. Una pila de tablas hash entra y sale de un ámbito en $O(1)$ pero busca en cada ámbito; un **entorno** (*environment*: los nombres visibles en un punto) **persistente** (inmutable) conserva el viejo al salir, y es el que usa `ceibac`, en forma de cadena. Como nunca se modifica, cada nodo puede guardar «el entorno que tenía» sin copiarlo: es un **atributo** que baja por el árbol.

### Práctica (en la terminal): Los ámbitos de un programa, vistos por el compilador de Python

Python tiene una tabla de símbolos que se puede consultar desde el propio lenguaje: el módulo `symtable`. Vas a pedirle los ámbitos de una versión de `es_primo` escrita en Python. Necesitas Python 3.8 o más reciente.

```
# Windows (PowerShell)
mkdir compi
cd compi

# macOS y Linux
mkdir compi
cd compi
```

1. Guarda este programa como `simbolos.py`:

```
import symtable

codigo = """
def es_primo(n):
    def sin_divisor(d):
        if d * d > n:
            return True
        if n % d == 0:
            return False
        return sin_divisor(d + 1)
    return n >= 2 and sin_divisor(2)
"""

def mostrar(tabla, sangria=0):
    pad = "  " * sangria
    print(f"{pad}ambito {tabla.get_type()} {tabla.get_name()}")
    for s in tabla.get_symbols():
        papel = []
        if s.is_parameter(): papel.append("parametro")
        if s.is_local(): papel.append("local")
        if s.is_free(): papel.append("libre (viene de afuera)")
        if s.is_global(): papel.append("global")
        print(f"{pad}  {s.get_name():12} {', '.join(papel)}")
    for hijo in tabla.get_children():
        mostrar(hijo, sangria + 1)

mostrar(symtable.symtable(codigo, "primos.py", "exec"))
```

2. Corre `python simbolos.py` (Windows) o `python3 simbolos.py` (macOS y Linux).

**Qué observar:** salen tres ámbitos anidados: el del módulo (`top`), el de `es_primo` y el de `sin_divisor`. En el de `es_primo`, `n` es un parámetro y `sin_divisor` es local. En el más interno, `d` es parámetro y `n` y `sin_divisor` aparecen como **libres**: vienen de un ámbito de afuera, justo los dos usos que la figura resuelve subiendo uno o dos ámbitos. Cambia `n >= 2` por `m >= 2` y vuelve a correr: `m` aparece como global en el ámbito de `es_primo`, porque Python no la encuentra declarada en ningún ámbito de afuera, y solo fallará al ejecutarse.

## Gramáticas de atributos: sintetizados y heredados

> **Imagínalo así.** En una fábrica de ensamblaje, cada pieza recibe instrucciones de la línea («esta pieza va pintada de rojo, y la caja mide tanto») y entrega información a la línea («pesé tanto, medí tanto»). Lo que baja con las instrucciones y lo que sube con los resultados son dos flujos distintos sobre la misma estructura. Un análisis semántico trabaja con los dos sobre el árbol.

Un compilador necesita saber cosas de cada nodo: su tipo, el ámbito en que está, si es constante, cuántas variables libres tiene. Se anotan en el nodo como **atributos** (*attributes*). La **gramática de atributos** (*attribute grammar*, Knuth, 1968) es la forma de decir, regla por regla, cómo se calculan.

**Definición 5.3** (atributo sintetizado y atributo heredado). Un atributo de un nodo es **sintetizado** (*synthesized*) si se calcula a partir de los atributos de sus **hijos**: su valor sube. Es **heredado** (*inherited*) si se calcula a partir del padre y de los hermanos: su valor baja. Una **gramática de atributos** asocia a cada regla las ecuaciones que dan los atributos sintetizados de la cabeza y los heredados de los hijos.

La figura lo muestra con `d * d > n`. El entorno (qué nombres hay y de qué tipo) es heredado: lo recibe la raíz y cada nodo se lo pasa a sus hijos. El **tipo** es sintetizado: nace en las hojas (buscar `d` en el entorno da `int`), sube por `*`, que exige dos `int` y devuelve `int`, y llega a `>`, que devuelve `bool`. Las reglas caben en pocas líneas:

```
e = Op(>, e1, e2):   e1.env = e.env    e2.env = e.env
                     e1.tipo = int     e2.tipo = int     e.tipo = bool
e = Var(x):          e.tipo = buscar(x, e.env)
```

*Diagrama: **Atributos sobre `d * d > n`.** El **entorno** baja de la raíz a las hojas (verde, heredado); el **tipo** sube de las hojas a la raíz (azul, sintetizado). A la derecha, las reglas de dos formas de nodo y la definición de cada clase de atributo. La función `infer(e, G)` de `ceibac` recibe el entorno `G` y devuelve el tipo: heredado y sintetizado en una sola función recursiva.* ([ver el diagrama](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-diagrama-3))

Importa clasificarlos porque de ellos depende **cuándo** se pueden calcular. Una gramática es **S-atribuida** (*S-attributed*) si solo tiene atributos sintetizados: se evalúa con un recorrido ascendente, mientras el analizador LR (*left-to-right*, el ascendente del [capítulo 4](https://aaramirez.github.io/compiladores/04-analisis-sintactico-ascendente.html)) reduce (es lo que hacen las acciones de bison). Es **L-atribuida** (*L-attributed*) si cada heredado depende solo del padre y de los hermanos **a su izquierda**: se evalúa en un solo recorrido en profundidad, y la inferencia de Ceiba es de este tipo. Se programa una función recursiva por forma de nodo, con el heredado como parámetro y el sintetizado como resultado, como hace `infer`.

## La inferencia de Hindley-Milner implementada: unión-búsqueda y niveles para generalizar

La teoría de la inferencia (los tipos con variables, los esquemas con $\forall$, la unificación de Robinson y el algoritmo W) está en el [capítulo 10 de Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html). Aquí se da por sabida y se pregunta otra cosa: ¿cómo se escribe de forma **eficiente**? La versión de libro aplica sustituciones: cada unificación devuelve una sustitución que hay que aplicar a todo el entorno, y generalizar un `let` obliga a recorrerlo entero. Los compiladores reales usan dos ideas que cambian el costo sin cambiar el resultado.

### Unión-búsqueda

Una **variable de tipo** deja de ser un nombre y pasa a ser una **celda mutable** (*mutable cell*) que está libre o apunta a otro tipo. Unificar una variable libre con un tipo es escribir un puntero. Es la estructura **unión-búsqueda** (*union-find*, de Galler y Fischer, 1964): **unir** dos conjuntos es enlazar sus representantes, y **buscar** es seguir los enlaces hasta el representante. En `ceibac` la búsqueda se llama `poda`:

```
poda(t):   mientras t es una variable enlazada a u:  t = u
           devolver t
unificar(a, b):
   a = poda(a); b = poda(b)
   si a y b son la misma celda: nada
   si a es una variable libre: ocurre(a, b); a.enlace = b
   si b es una variable libre: simétrico
   si son flechas (o constructores con los mismos argumentos): unificar hijo a hijo
   en otro caso: error «no se puede unificar»
```

No hay sustituciones que componer ni que aplicar: el tipo de **todos** los nombres que contenían esa variable cambia al mismo tiempo, porque comparten la celda.

*Diagrama: **Unión-búsqueda al inferir `fun f -> fun x -> f (f x)`.** Primero se unifica la variable de `f` con una flecha de `β` a `γ` (un enlace), luego `β` con `γ` (otro enlace). Es una traza simplificada: omite las variables de los nodos intermedios y un tercer enlace. `poda` sigue los enlaces y entrega el tipo `(γ → γ) → γ → γ`, que se escribe `('a -> 'a) -> 'a -> 'a`. Abajo, el costo medido en `primos.ceiba`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-diagrama-4))

La versión académica añade la **compresión de caminos** (*path compression*) y la **unión por rango** (*union by rank*), que dejan cada operación en tiempo casi constante (Tarjan, 1975, probó la cota). `ceibac` no comprime, y los números dicen que no hace falta: al inferir `primos.ceiba` hay 57 llamadas a `unificar` y 253 a `poda`, que siguieron 81 enlaces en total, menos de uno por búsqueda.

El tipo de una función como `fun x -> x x` muestra por qué existe la **comprobación de ocurrencia** (*occurs check*). Sin ella, `x` recibiría una flecha que se contiene a sí misma: se crearía un ciclo y el tipo no se podría ni imprimir. `ceibac` responde `Error de tipo: tipo infinito 'a = 'a -> 'b`. La comprobación se hace en `ocurre`, y hay 41 en `primos.ceiba`.

**Teorema 5.4** (corrección y terminación de la unificación). Sean $a$ y $b$ dos tipos sin ciclos. Entonces `unificar(a, b)` termina. Si no falla, después de la llamada `poda(a)` y `poda(b)` son el mismo tipo, y es el más general posible. Si falla, no existe ninguna sustitución de variables que haga iguales a $a$ y $b$. Además, los tipos siguen sin ciclos.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#c5-teo-unificar).** **Terminación.** Cada llamada recursiva sigue una de dos ramas. Si une una variable libre, escribe un enlace y **disminuye en 1** el número de variables libres, que no puede bajar de 0 ni aumentar (unificar nunca crea variables). Si baja a los hijos de una flecha o de un constructor, los tipos que compara son estrictamente más chicos. El par (variables libres, tamaño) decrece en el orden lexicográfico en cada llamada, y no hay cadena infinita en ese orden. Para que el tamaño esté bien definido hace falta que el tipo sea un árbol sin ciclos: es la hipótesis, y la siguiente parte muestra que se conserva.

**Sin ciclos.** Un enlace $a \to b$ crea un ciclo solo si $a$ aparece dentro de $b$. La comprobación `ocurre(a, b)` examina todo $b$ y falla antes de enlazar si $a$ está. Así ningún enlace escrito cierra un ciclo.

**Corrección.** Por inducción sobre la estructura. Si $a$ es una variable libre y no ocurre en $b$, el enlace los hace iguales, y es el más general posible: cualquier sustitución que iguale $a$ con $b$ debe dar a $a$ el valor de $b$. Si ambos son flechas $a_1 \to a_2$ y $b_1 \to b_2$, son iguales si y solo si $a_1 = b_1$ y $a_2 = b_2$: la hipótesis de inducción sirve para cada par, y los enlaces del primero se ven al unificar el segundo porque `poda` los sigue. Si los constructores raíz difieren, o una variable ocurre en el tipo con el que debería ser igual, ninguna sustitución los iguala: una variable no puede valer un tipo que la contiene. $\square$

∎

### Niveles

Generalizar es lo que hace que `let f = fun x -> x in (f 1, f true)` funcione: `f` recibe el esquema $\forall a.\, a \to a$ y cada uso lo instancia con variables frescas. Pero hay que generalizar **solo las variables que no están en el entorno**: en `fun y -> let f = fun x -> (x, y) in f`, la variable del tipo de `y` es del entorno y no se puede generalizar, porque otra parte del programa todavía puede decidir qué es `y`. La versión de libro calcula las variables libres de todo el entorno y las resta: un recorrido de todos los tipos del entorno en cada `let`.

Los **niveles** (*levels*, Rémy, 1992) evitan ese recorrido. Cada variable guarda **la profundidad de `let` en que nació**; entrar al lado derecho de un `let` sube el nivel actual en 1. Al unificar una variable con un tipo, `ocurre` recorre el tipo (de todos modos lo hace) y **baja a $k$ el nivel de toda variable con nivel mayor que $k$**, siendo $k$ el nivel de la variable que se enlaza. Al salir del `let`, generalizar es una sola pasada sobre el tipo de la ligadura: se generaliza toda variable libre con nivel **mayor** que el actual.

*Diagrama: **Niveles en `fun y -> let f = fun x -> (x, y) in f`.** `y` nació fuera de todo `let` (nivel 0); `x`, dentro del de `f` (nivel 1). Al salir del `let`, la variable de `x` tiene nivel 1, mayor que 0, y se generaliza; la de `y` tiene nivel 0 y queda libre. Abajo, lo que se ahorra: en `primos.ceiba`, la generalización ingenua visitaría 92 nodos de tipo en los 4 `let`; con niveles, ninguno.* ([ver el diagrama](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-diagrama-5))

**Lema 5.5** (los niveles sustituyen al entorno). Sea $\ell$ el nivel actual al terminar de inferir el lado derecho de un `let`, y sea $v$ una variable libre del tipo de la ligadura con nivel mayor que $\ell$. Entonces $v$ no aparece en el tipo de ningún nombre del entorno exterior, y generalizarla es correcto. Recíprocamente, una variable que sí aparece en un tipo del entorno tiene nivel menor o igual que $\ell$ y no se generaliza.

**Demostración · [Lema 5.5](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#c5-lem-niveles).** Se mantiene el invariante (I): **toda variable libre del tipo de un nombre ligado en el nivel $k$ tiene nivel $\le k$**. Al ligar un nombre, sus variables libres vienen de un tipo creado en ese nivel o en uno menor, así que (I) vale. Falta ver que ninguna unificación lo rompe. Cuando `unificar` enlaza la variable $a$ con el tipo $t$, `ocurre` baja a $\text{nivel}(a)$ el nivel de toda variable de $t$ que lo exceda. Una variable $w$ que aparece en el tipo de un nombre del nivel $k$ puede cambiar de tipo solo por un enlace; si lo hace, las variables de lo que ocupa su lugar quedan con nivel $\le \text{nivel}(w) \le k$, que es (I) otra vez. Con (I), si $v$ tuviera nivel $> \ell$ y apareciera en el tipo de un nombre exterior (ligado en nivel $\le \ell$), contradiría (I). $\square$

∎

### Instanciar, valor y qué puede salir mal

Usar un nombre con esquema $\forall a_1 \ldots a_n.\, t$ es **instanciar**: copiar $t$ reemplazando cada $a_i$ por una variable fresca, del nivel actual. Cada uso recibe su propia copia, por eso `f 1` y `f true` conviven. En `primos.ceiba` hay 25 variables frescas y 7 generalizaciones (3 primitivas y 4 `let`), y los tipos salen como era de esperar: `filter : ('a -> bool) -> 'a list -> 'a list`, `rango : int -> int -> int list`, `es_primo : int -> bool`, y el programa, `int list`.

**La restricción de valor** (*value restriction*, Wright, 1995). `let r = ref []` no se debe generalizar. Si `r` tuviera el tipo $\forall a.\, a\ \text{list ref}$, un uso podría guardar `[1]` y otro leer `r` como una lista de `bool`: el programa pasaría la comprobación y fallaría al ejecutarse. La regla es generalizar solo cuando el lado derecho es una **expresión sin efectos** (una función, una constante, una variable). `ceibac` lo implementa con una función `expansivo`, y `let r = ref [] in r` da `'a list ref` con la variable sin generalizar.

**El tipo puede ser doblemente exponencial en el tamaño del programa.** Con `dup x = (x, x)` y `fk y = f(k-1) (f(k-1) y)`, el tipo de `f1` tiene 5 variables `'a`, el de `f2`, 17, el de `f3`, 257 y el de `f4`, 65 537 (Mairson, 1990). Dentro del compilador no importa, porque las celdas se comparten; se nota solo al **imprimirlo**.

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región mantenía un lenguaje pequeño de reglas con una inferencia de libro que aplicaba sustituciones a todo el entorno, y al crecer los programas la compilación se volvió lenta. Cambió la representación: variables como celdas, enlaces en vez de sustituciones y un nivel por variable. Cada programa recibió el mismo tipo que antes y la compilación fue un orden de magnitud más rápida.

> **Laboratorio interactivo: Introduce un error de tipos y compara el mensaje de un verificador ingenuo con el del compilador de Ceiba**
>
> Escribe un programa con un error (o elige uno de los ejemplos: una suma con un `bool`, una condición que no es `bool`, un nombre mal escrito, una función que se aplica a sí misma). La columna de la izquierda muestra lo que diría un verificador ingenuo, que reporta el choque de tipos internos sin posición ni contexto; la de la derecha, el mensaje de `ceibac` con la línea y la columna, la causa, un fragmento del texto con una marca y, si procede, una sugerencia. Abajo aparecen los avisos que no son errores: casos de `match` que faltan o sobran, variables sin usar y nombres que sombrean a otros.
>
> El verificador ingenuo avisa donde el unificador tropieza, con variables de tipo con número interno y sin posición. El compilador de Ceiba conserva la primera línea de siempre, el mensaje de la especificación, y suma el lugar exacto, la causa cuando el error se origina en otra parte, y una sugerencia. Edita el programa: prueba a escribir `cuenta` con una letra de más, o a quitar el caso `[]` del `match`. Los avisos se calculan aunque el programa tenga un error de tipos.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-lab-2

## Comprobaciones que no son de tipos: exhaustividad (*exhaustiveness*), variables sin usar y código inalcanzable

Un programa puede tener todos sus tipos en orden y seguir siendo dudoso. Hay una familia de comprobaciones, casi todas **avisos** (*warnings*) y no errores, que el análisis semántico hace sobre el árbol decorado.

**Exhaustividad de los `match`.** Con `type forma = Punto | Circulo of int | Rect of int * int`, esta función se tipa sin problema:

```
let area f = match f with
  | Punto -> 0
  | Circulo r -> r * r * 3
```

`ceibac` la acepta con `area : forma -> int`, y `area (Rect (2, 3))` falla **al ejecutar** con `Error: ningún caso del match acepta el valor …`. Un compilador mejor lo avisa antes: falta `Rect _`. El algoritmo es el de **utilidad** (*usefulness*, Maranget, 2007). Se trabaja con una **matriz de patrones** (*pattern matrix*) $P$, con una fila por caso, y un **vector** $q$ de patrones nuevos. Se dice que $q$ es **útil** respecto de $P$ si algún valor lo cumple y ninguna fila de $P$ lo cumple. Los dos avisos son dos preguntas con el mismo algoritmo:

- **¿Es exhaustivo?** Lo es si el patrón comodín $(\_)$ **no** es útil respecto de la matriz completa. Si lo es, el algoritmo entrega un **testigo** (*witness*): un valor que ningún caso acepta, como `Rect _`.
- **¿Hay un caso inalcanzable?** El caso $i$ es inalcanzable si su patrón **no** es útil respecto de las filas $1 \ldots i-1$: los casos anteriores ya recogen todo lo que él aceptaría.

La recursión se hace por constructor: se parte la matriz según la forma de la primera columna (`Punto`, `Circulo`, `Rect`, y el resto cuando no están todos), y se pregunta lo mismo en cada trozo, con columnas más cortas. El laboratorio 2 aplica este algoritmo para dar sus avisos.

*Diagrama: **El algoritmo de utilidad sobre `area`.** A la izquierda, la matriz de patrones: una fila por caso (`Punto`, `Circulo r`) y, debajo, el vector comodín `_`. En el centro, la matriz partida por el constructor de la primera columna: con `Punto` hay una fila que cubre; con `Circulo` también; con `Rect` no queda ninguna fila y el comodín es útil. A la derecha, el testigo `Rect _`: el valor que ningún caso acepta.* ([ver el diagrama](https://aaramirez.github.io/compiladores/05-analisis-semantico.html#05-diagrama-6))

**Variables sin usar.** Una declaración que ningún uso alcanza suele ser un error: un `let paso = ...` que nunca se llama, un parámetro que no se mira, un nombre mal escrito en un caso del `match` (`Circulo radio -> r * r`, donde `radio` queda sin uso y `r` no está ligado). Sale gratis de la resolución de nombres: cada declaración lleva un contador de usos. La convención de empezar el nombre con `_` para decir «sé que no lo uso» es la forma de callar el aviso.

**Código inalcanzable** (*unreachable code*). Lo que sigue a un `return` o a un `if` cuyas dos ramas terminan. Se detecta mejor sobre el grafo de flujo, que construye el capítulo siguiente: un bloque sin predecesores lo delata.

**Sombreado.** Declarar un nombre que oculta a otro no es un error, pero conviene avisar: casi siempre es un descuido. El laboratorio de la sección anterior muestra todos estos avisos en una lista aparte de los errores.

## Diagnósticos (*diagnostics*) buenos: el error en el lugar correcto y con una sugerencia

Un compilador se juzga tanto por sus mensajes de error como por el código que genera: se leen decenas de veces al día y deciden si la herramienta se siente como una ayuda o como un obstáculo. Elm, Rust y `clang` convirtieron los mensajes en parte del producto, y sus principios se pueden copiar.

**1. En el lugar correcto.** La unificación detecta el error donde la contradicción se hace visible, que no siempre es donde está el error. En `fun n -> (n + 1, if n then 1 else 2)`, el `if` dice que `n` es `bool`, pero la suma ya había decidido que era `int`: el choque aparece en el `if`, la decisión que lo provocó está en la suma. Un buen diagnóstico señala **los dos lugares**: «aquí se esperaba `bool`», «pero `n` se usó como `int` aquí». Para eso cada variable de tipo recuerda el nodo que la creó o la unificó por primera vez.

**2. El mensaje cuenta qué se esperaba y qué llegó**, con las palabras del programador y no las del algoritmo. `ceibac` dice `Error de tipo: se esperaba int y llegó bool` para `1 + true`, y no `no se puede unificar t17 con bool`, que es lo que sabe el compilador por dentro. Los tipos se imprimen con nombres ordenados (`'a`, `'b`), no con los números internos de las celdas.

**3. Una sugerencia, cuando hay una.** Para un nombre no ligado, la mejor es parecida a una ya declarada: se mide con la **distancia de edición** (*edit distance*, de Levenshtein): el número mínimo de inserciones, borrados y sustituciones para pasar de una cadena a otra. `rangoo` dista 1 de `rango` y se sugiere «¿quisiste decir `rango`?»; `zzz` no se parece a nada y el laboratorio solo aconseja declararlo, porque una sugerencia mala es peor que ninguna. Otras sugerencias salen del contexto: si una condición es `int`, «¿quisiste comparar con `==`?»; si una función recibe un argumento de más, «sobra un argumento».

**4. Una cita del texto con una marca** bajo el lugar exacto, y con la línea y la columna.

Estos son los mensajes que `ceibac` produce, y el laboratorio los compara con los de un verificador ingenuo:

| Programa | Mensaje |
|---|---|
| `1 + true` | `Error de tipo: se esperaba int y llegó bool` |
| `if 3 then 1 else 2` | `Error de tipo: se esperaba bool y llegó int` |
| `if true then 1 else false` | `Error de tipo: no se puede unificar int con bool` |
| `fun x -> x x` | `Error de tipo: tipo infinito 'a = 'a -> 'b` |
| `(fun x -> x) 1 2` | `Error de tipo: no se puede unificar int con int -> 'a` |
| `rangoo 1 3`, con `rango` declarada | `Error: variable no ligada: rangoo`, y la sugerencia «¿Quisiste decir «rango»?» |

En el penúltimo, «le diste un argumento de más» sería más legible que «no se puede unificar `int` con `int -> 'a`», la misma verdad contada desde dentro del algoritmo; en el último, la sugerencia por parecido hace su trabajo; con `zzz` no hay ninguna parecida y solo se aconseja declararlo.

## Ejercicios

**Ejercicio 5.1** ★☆☆. En `let x = 1 in let x = x + 1 in x * 2`, ¿a qué declaración se refiere cada uso de `x` y cuánto vale el programa?

**Pista.** El `let` normal analiza su lado derecho **antes** de declarar el nombre nuevo.

**Solución.** El `x` de `x + 1` es el primero (valor 1), porque el segundo todavía no está declarado; esa suma da 2. El `x` de `x * 2` es el segundo. El programa vale 4. Hay un sombreado: el segundo `x` oculta al primero dentro de su cuerpo.

**Ejercicio 5.2** ★★☆. Con el entorno $\{a : \text{int}\}$, calcula el atributo `tipo` de cada nodo de `if a > 0 then a else 0 - a`. Indica cuáles son sintetizados y cuál se hereda.

**Pista.** Empieza por las hojas: `Var a` consulta el entorno y `Num 0` es siempre `int`. Después sube.

**Solución**

`Var a` y `Num 0` son `int`; `Op >` pide dos `int` y devuelve `bool`; `Op -` pide dos `int` y devuelve `int`; el `If` pide que la condición sea `bool` y que las dos ramas tengan el mismo tipo, y su tipo es `int`. Todos los tipos son sintetizados. El entorno $\{a : \text{int}\}$ es el único atributo heredado: entra por la raíz y cada nodo se lo pasa a sus hijos sin cambiarlo.

**Ejercicio 5.3** ★★☆. Unifica `'a -> 'b` con `int -> 'c`, y después `'b` con `bool`. ¿En qué estado queda cada variable? ¿Qué pasa si luego se unifica `'c` con `int`?

**Pista.** Cada unificación de una variable libre escribe un enlace. Antes de comparar, siempre se aplica `poda`.

**Solución.** Al unificar las flechas se unen sus partes: `'a` se enlaza a `int` y `'b` con `'c` (digamos `'b → 'c`). Después `poda('b)` es `'c`, y se enlaza `'c → bool`. Quedan `'a = int` y `'b = 'c = bool`. Si luego se unifica `'c` con `int`, `poda('c)` es `bool`, y `bool` contra `int` falla con un error de tipo.

**Ejercicio 5.4** ★★☆. Infiere el tipo de `fun z -> let g = fun x -> z in g`. ¿Qué variables se generalizan al salir del `let` y cuál se queda libre? Escribe el tipo del programa.

**Pista**

`z` nació en el nivel 0, y `x`, dentro del `let`, en el 1. Se generalizan las de nivel mayor que el actual.

**Solución.** El tipo de `g` es `'x -> 'z`, con `'x` de nivel 1 y `'z` de nivel 0. Al salir del `let` se generaliza solo `'x`: `g : ∀x. x -> 'z`. `'z` queda libre porque es el tipo del parámetro del programa. En el cuerpo, `g` se instancia con una variable fresca en lugar de `'x`, y el programa es `'a -> 'b -> 'a` (con `'a` el tipo de `z`), el mismo que da `ceibac`.

**Ejercicio 5.5** ★★★. Si `let r = ref []` se generalizara a `∀a. a list ref`, escribe un programa que pase la comprobación de tipos y falle al ejecutarse. Explica qué cambia con la restricción de valor.

**Pista.** Cada uso del nombre instancia el esquema con una variable fresca: dos usos pueden ver tipos distintos de la misma celda.

**Solución**

`let r = ref [] in (r := [1]; if cabeza (!r) then 0 else 1)`. Con el esquema generalizado, el primer uso de `r` se instancia como `int list ref` y el segundo, como `bool list ref`: los dos son correctos por separado. Pero es la misma celda: tras guardar `[1]`, la `cabeza` es un entero y el `if` la trata como `bool`, y el programa falla al ejecutarse. Con la restricción de valor, `ref []` no es un valor (crea una celda), no se generaliza y la variable queda libre: el primer uso la fija en `int` y el `if` da `Error de tipo: se esperaba bool y llegó int`, antes de ejecutar nada.

## La idea clave

El análisis semántico decora el árbol con lo que el resto del compilador necesita saber: a qué se refiere cada nombre y qué tipo tiene. Se parte del árbol de sintaxis abstracta, sin la puntuación ni los niveles de precedencia; la tabla de símbolos, una pila de ámbitos, une cada uso con su declaración; los atributos heredados (el entorno) bajan y los sintetizados (el tipo) suben. La inferencia de Hindley-Milner se implementa con variables que son celdas, unión-búsqueda para unificar y un nivel por variable para generalizar sin recorrer el entorno; la restricción de valor protege a las referencias. Lo que sobra se avisa: casos que faltan o sobran en un `match`, variables sin usar, sombreados. Y un buen compilador cuenta el error en el lugar correcto, con las palabras del programador y, cuando puede, una sugerencia.

## Pruébate

### Pruébate

- **¿Qué se quita del árbol de análisis para llegar al árbol de sintaxis abstracta?**
  Respuesta: La puntuación, las palabras clave que solo marcan posición y los no terminales que existen solo para dar precedencia, como `unario`, `aplic` y `atomo`.
- **¿Qué diferencia hay entre un atributo heredado y uno sintetizado?**
  Respuesta: El heredado se calcula desde el padre y los hermanos y baja, como el entorno; el sintetizado se calcula desde los hijos y sube, como el tipo.
- **¿Por qué la unificación con unión-búsqueda no necesita aplicar sustituciones?**
  Respuesta: Porque las variables son celdas compartidas: enlazar una cambia su valor en todos los tipos que la contienen a la vez.
- **¿Cómo se sabe si un `match` es exhaustivo?**
  Respuesta: Con el algoritmo de utilidad: es exhaustivo si el patrón comodín no es útil respecto de la matriz de casos; si lo es, da un valor testigo que nadie acepta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo hace Rust para dar mensajes de error con varias marcas en el mismo fragmento y con sugerencias que se pueden aplicar con una orden?
   Pista: busca «rustc diagnostics suggestions applicability» y «rustfix».
2. ¿Qué es la inferencia bidireccional y por qué lenguajes como TypeScript o Scala la prefieren a Hindley-Milner?
   Pista: busca «bidirectional type checking Dunfield Krishnaswami».
3. ¿Por qué OCaml usa niveles y Haskell, en cambio, no generaliza algunos `let` locales?
   Pista: busca «levels generalization Rémy OCaml» y «GHC MonoLocalBinds».

## Para saber más

### Para saber más

- [How OCaml type checker works, or what polymorphism and garbage collection have in common](https://okmij.org/ftp/ML/generalization.html) · los niveles y la generalización eficiente, de Oleg Kiselyov, en inglés
- [Basic Polymorphic Typechecking](http://lucacardelli.name/Papers/BasicTypechecking.pdf) · el artículo de Luca Cardelli que implementa la inferencia con variables mutables, en inglés
- [Warnings for pattern matching](https://pauillac.inria.fr/~maranget/papers/warn/warn.pdf) · el algoritmo de utilidad y exhaustividad de Luc Maranget, en inglés
- [Compiler Errors for Humans](https://elm-lang.org/news/compiler-errors-for-humans) · cómo Elm rediseñó sus mensajes de error, en inglés
- [Expressive Diagnostics](https://clang.llvm.org/diagnostics.html) · los principios de los diagnósticos de clang, con ejemplos, en inglés
- [El módulo symtable de Python](https://docs.python.org/3/library/symtable.html) · la tabla de símbolos del propio Python, en inglés
- [Polimorfismo e inferencia](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html) · la teoría de Hindley-Milner que este capítulo implementa, del curso Lenguajes de programación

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

---

# Optimizaciones: de la propagación de constantes a la expansión en línea

*Cada optimización es una reescritura pequeña de la representación intermedia que no cambia lo que el programa calcula. Este capítulo escribe las que importan sobre la representación intermedia (RI) de ceibac, demuestra que la propagación condicional de constantes termina y es segura, que la numeración de valores solo repite lo que de verdad se repite y que la expansión en línea no hace crecer el código sin cota, y mide lo que cada una le aporta a `primos.ceiba`, que a veces es nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/09-optimizaciones.html.

El material de Computación está en proceso de curado: puede tener errores.

> **Imagínalo así.** Una receta escrita deprisa dice «añade 2 más 3 cucharadas de azúcar», «pesa la harina» dos veces, «pica una cebolla que nadie usará» y «llama a la abuela para que bata los huevos». Un cocinero la reescribe sin cambiar el plato: «añade 5 cucharadas» (**plegado**), «pesa la harina una vez» (**subexpresión común**), «tira el paso de la cebolla» (**código muerto**), «bate tú los huevos» (**expansión en línea**). Ninguna reescritura es profunda; el plato mejora porque se hacen todas, en el orden que deja a la siguiente algo que reescribir.

Una **optimización** (*optimization*) usa lo que el [análisis de flujo de datos](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html) averiguó para reescribir la **representación intermedia** (RI, el código de tres direcciones del [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html)) en otra que **calcula lo mismo con menos trabajo**. «Lo mismo» es la parte seria.

**Definición 9.1** (transformación correcta). Una transformación de $P$ en $P'$ es **correcta** (*semantics-preserving*) si, para toda entrada, $P'$ termina con el mismo valor que $P$, o falla con el mismo error, o no termina, exactamente cuando $P$ lo hace. Cambiar el **costo** (instrucciones, llamadas, memoria) es el propósito, no un defecto.

En ceibac, el módulo `optimizar.ts` (la opción `-O2`) tiene una **pasada** (*pass*) por sección: recibe una función de RI y devuelve otra. En este curso el optimizador vive en los laboratorios del capítulo; los fondos de los capítulos 10 a 12 reciben la RI sin optimizar. Se comprueban corriendo el programa antes y después con el intérprete de RI: sobre los siete programas del capítulo, con todas las combinaciones de pasadas, el valor no cambia. `primos.ceiba` tiene **40 instrucciones de RI** sin optimizar (21 sin terminadores: las instrucciones que cierran un bloque, `ir`, `si`, `ret`, `error` y, desde la sección 5, `cola` y `cola_clo`). Es un programa ya muy limpio y varias pasadas **no le cambian nada**; cuando pase, el capítulo lo dice y usa otro programa de Ceiba.

## Plegado y propagación de constantes, y la propagación condicional dispersa

El **plegado de constantes** (*constant folding*) calcula en compilación lo que ya se sabe: `t = 2 * 3` pasa a `t = 6`. La **propagación** (*constant propagation*) lleva el valor a sus usos. En `plegado.ceiba`:

```
let f x =
  let n = 4 in
  let limite = n * 2 + 1 in
  let r = if limite > 7 then 10 else x in
  if limite > 100 then x - 1 else r + x * 1 + (2 * 3)

f 10
```

su RI baja de 20 a 5 instrucciones con plegado y código muerto (con todas las pasadas del capítulo, a 4). La parte interesante es `r`: vale `10` en una rama y `x` en la otra, y un análisis ingenuo dice «no es constante». Hay que saber que **la rama de `x` nunca se ejecuta**.

La idea de Wegman y Zadeck (1991), la **propagación condicional dispersa de constantes** (SCCP, *sparse conditional constant propagation*), es descubrir constantes y ramas **a la vez**. Cada variable lleva un valor de este retículo:

**Definición 9.2** (retículo de constantes). Los elementos son $\top$ («todavía no sé nada»), una constante $c$ y $\bot$ («no es constante»), con $\top \sqsupset c \sqsupset \bot$ y constantes distintas incomparables. El **encuentro** (*meet*, el ínfimo) $\sqcap$ cumple $\top \sqcap c = c$, $c \sqcap c = c$, $c \sqcap d = \bot$ si $c \neq d$ y $\bot \sqcap x = \bot$. Su **altura** es 2: la cadena descendente estricta más larga, $\top \sqsupset c \sqsupset \bot$, tiene tres elementos y dos escalones.

Es un retículo de las [órdenes parciales](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html), y el algoritmo es el punto fijo del capítulo anterior más las **aristas ejecutables** (*executable edges*).

*Diagrama: **Retículo de constantes y SCCP sobre `plegado.ceiba`.** A la izquierda, los tres niveles y la tabla del encuentro. A la derecha, el grafo de flujo de `f`: como `limite > 7` vale `true`, solo la arista verde a `B1` es ejecutable. `B2` y `B4` (atenuados) no se visitan, así que en `B3` el valor de `r` es solo el de `B1`, y `limite > 100` vale `false`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-diagrama-1))

```
function sccp(f: Funcion): Funcion {
  const entrada = new Map<Id, Estado>();          // variable → constante | ⊥ ; ausente = ⊤
  entrada.set(f.entrada, estadoDeParametros(f));   // los parámetros son ⊥
  const cola = [f.entrada];
  while (cola.length > 0) {
    const b = bloque(f, cola.pop()!);
    const env = copiar(entrada.get(b.id)!);
    for (const i of b.instrs) env.set(i.dest, evaluar(i, env));   // plegar con lo que se sabe
    for (const s of sucesoresEjecutables(b, env))                 // condición constante: una sola arista
      if (unir(entrada, s, env)) cola.push(s);                    // vuelve a la cola solo si algo baja
  }
  // el bloque sin estado de entrada nunca se alcanzó y se borra; los demás se reescriben con las constantes
}
```

`evaluar` pliega si los operandos son constantes, no hay división por cero y el resultado cabe en $\pm 2^{53}$ (la aritmética de Ceiba es de 63 bits); si no, da $\bot$. La versión de los libros trabaja sobre SSA (*static single assignment*, el [capítulo 7](https://aaramirez.github.io/compiladores/07-ssa.html)) y solo revisa las instrucciones cuyos operandos cambiaron (de ahí «disperso», *sparse*); la de ceibac es la **densa** sobre la RI sin SSA, con el mismo retículo y las mismas aristas.

**Teorema 9.3** (terminación y seguridad de la propagación condicional). (a) El algoritmo termina tras a lo más $|B|\,(2|V| + 1)$ visitas de bloques ($B$ los bloques, $V$ las variables). (b) Es **seguro**: si afirma que $x$ vale $c$ al entrar a un bloque, en toda ejecución que llega a él $x$ vale $c$, y todo bloque que se ejecuta de verdad figura como alcanzado.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-teo-sccp).** (a) Un bloque se visita porque su estado de entrada **bajó** (o por ser el primero). El estado tiene $|V|$ posiciones, cada una baja a lo más dos veces ($\top \to c \to \bot$, por la altura 2), de modo que un bloque entra a la cola a lo más $2|V| + 1$ veces. (b) Por inducción sobre la longitud de una ejecución real. Al inicio solo la entrada es alcanzada y los parámetros son $\bot$: no se afirma nada. Si la afirmación vale al llegar a un bloque, el estado a su salida es correcto porque `evaluar` solo pliega con operandos que la hipótesis garantiza. Si la condición de un `si` es constante, la ejecución real solo puede tomar la rama declarada ejecutable. Y el estado de un bloque es el encuentro de los de sus predecesores **ejecutables**, cota inferior de lo que cada ejecución trae. $\blacksquare$

∎

**Por qué «condicional».** Se puede plegar, borrar código muerto y repetir, pero hay casos que ninguna iteración de pasadas separadas resuelve, porque cada una necesita el resultado de la otra. `optimismo.ceiba`:

```
let rec ciclo i n acc =
  if n == 0 then acc
  else ciclo (if i == 1 then 1 else 2) (n - 1) (acc + i)

ciclo 1 5 0
```

Con `ciclo` expandido en `principal` (sección 4; hace falta $U \ge 14$, porque `ciclo` mide 14 instrucciones), `i` empieza en 1 y cada vuelta se recalcula como `1` si `i == 1` y `2` si no. Si se **supone** que `i` es 1, solo la rama de `1` se ejecuta y la suposición se confirma sola. SCCP es **optimista**: parte de $\top$ y baja solo lo que la evidencia obliga. Un análisis pesimista nunca encontraría la constante. Con el plegado y el código muerto, el código pasa de 16 a **9 instrucciones** y de 56 a 31 ejecutadas (`acc = acc + 1`).

Sobre `primos.ceiba`, el plegado y SCCP **no cambian nada**: `d` y `a` nacen de parámetros y ninguna operación tiene sus dos operandos constantes.

## Eliminación de código muerto

El **código muerto** (*dead code*) es el que no se ejecuta, o se ejecuta sin que nadie use su resultado. Son dos casos, y el segundo usa las [variables vivas](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html): el bloque **inalcanzable** (por ejemplo, la rama que SCCP descartó) se borra recorriendo el grafo desde la entrada; la instrucción **sin efecto**, `x = a + b` con `x` no viva, se borra si es **pura** (*pure*: no escribe en memoria, no falla y solo depende de sus operandos).

En la RI de ceibac son puras `copia`, `neg`, `no`, `campo`, `etiqueta`, `es_vacia`, `cons`, `tupla`, `ctor`, `ref`, `leer`, `clausura` y la aritmética, salvo `/` y `%` con un divisor que no sea un literal distinto de cero (una división por cero es un error observable). **No** se borran `llamar`, `llamar_clo`, `aplicar` ni `escribir`: una llamada puede fallar, escribir en una `ref` o no terminar, y probar que no lo hace exige analizar a la llamada.

```
function muerto(f: Funcion): Funcion {
  f = simplificarGrafo(f);                              // inalcanzables fuera, bloques fusionados
  for (;;) {
    const vivas = variablesVivasEnLaEntrada(f);          // capítulo 8
    let cambio = false;
    for (const b of f.bloques) {
      const live = vivasAlSalir(b, vivas);
      for (let j = b.instrs.length - 1; j >= 0; j--) {   // hacia atrás: la vida va de uso a definición
        const i = b.instrs[j];
        if (i.dest && !live.has(i.dest) && esPura(i)) { b.instrs.splice(j, 1); cambio = true; continue; }
        live.delete(i.dest); for (const u of usos(i)) live.add(u);
      }
    }
    if (!cambio) return f;
  }
}
```

**Teorema 9.4** (borrar una definición muerta es correcto). Si $i$ es pura, define $x$ y $x$ no está viva tras $i$, borrar $i$ no cambia el comportamiento. Repetir el borrado hasta que nada se borre termina.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-teo-muerto).** Que $x$ no esté viva significa que en ningún camino posterior se lee antes de redefinirse, así que nadie observa el valor que escribe $i$; como $i$ es pura no hace nada más (no falla, no escribe en memoria), y el resto de la ejecución es idéntica. Cada borrado quita una instrucción de un número finito, así que el proceso termina. Repetir sirve porque borrar $i$ puede dejar sin uso a sus operandos. $\blacksquare$

∎

También hay **funciones muertas**: la que nadie llama ni arma como clausura se quita. Por eso expandir `sin_divisor` termina **ahorrando** código. La **simplificación del grafo** va con esto: `si c ir B sino B` pasa a `ir B`, un salto a un bloque vacío se redirige, dos bloques en fila se fusionan y un `ir` a un bloque que solo hace `ret x` pasa a ser ese `ret`.

## Subexpresiones comunes y numeración global de valores

Una **subexpresión común** (*common subexpression*) es un cálculo repetido con los mismos operandos. `area.ceiba` calcula `r * r * 3` en cada rama:

```
let area r =
  if r * r * 3 > 100 then r * r * 3 - 100
  else r * r * 3 + r * r
```

Su RI tiene 15 instrucciones: `r * r` se calcula cuatro veces. Reutilizar un resultado solo es válido donde el cálculo previo ya se hizo en **todo camino**. La **numeración de valores** (*value numbering*) da a cada valor un número, y dos expresiones con la misma operación y los mismos números de operandos comparten valor. La versión **global** (Cocke, 1970; Alpern, Wegman y Zadeck, 1988; Briggs, Cooper y Simpson, 1997) usa el árbol de dominadores del [capítulo 7](https://aaramirez.github.io/compiladores/07-ssa.html): un cálculo en $A$ vale en todo bloque que $A$ **domina**.

**Teorema 9.5** (la numeración sobre el árbol de dominadores). Sean $x_1 = e$ en el bloque $A$ y $x_2 = e'$ en $B$, con la misma operación y operandos que son nombres de **una sola definición**, y $A$ domina a $B$. Entonces $e' = e$ siempre que $x_2$ se calcula, y $x_2$ puede sustituirse por $x_1$.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-teo-gvn).** En una ejecución que llega a $B$, tomemos la última ejecución de $A$ anterior: existe, porque $A$ domina a $B$. Cada operando tiene una sola definición, que domina a $A$ (el programa es estricto). Si esa definición se ejecutara entre $A$ y $B$ estaría en un ciclo que contiene a ambos, y el camino desde ella hasta $B$ pasaría antes por $A$ (que domina a $B$): contradice que fuera la última ejecución de $A$. Los operandos valen lo mismo en $B$ que en $A$, y $x_1$, con una sola definición, no cambió. $\blacksquare$

∎

La condición «una sola definición» es la de SSA, y por eso la numeración es **simple** en SSA e **incómoda** sin ella. ceibac trabaja con la RI normal: los nombres de una sola definición se tratan como en SSA, y las variables que se reasignan (`d`, `xs`) solo se reutilizan **dentro del bloque**, borrando la entrada de la tabla al reasignarlas.

```
function gvn(f: Funcion): Funcion {
  const global = new Map<string, string>();               // clave de expresión → variable que la guarda
  const visita = (id: Id) => {
    const anadidas: string[] = [], local = new Map<string, string>();
    for (const i of bloque(f, id).instrs) {
      const k = clave(i);                                 // «* r r», operandos conmutativos ordenados
      const tabla = usosEstables(i) ? global : local;
      if (k && tabla.has(k)) { sustituir(i.dest, tabla.get(k)!); borrar(i); }
      else if (k && unaSolaDefinicion(i.dest)) { tabla.set(k, i.dest); if (tabla === global) anadidas.push(k); }
      if (!estable(i.dest)) invalidar(local, i.dest);     // reasignada: sus entradas ya no valen
    }
    for (const h of hijosDominados(id)) visita(h);
    for (const k of anadidas) global.delete(k);           // al salir del subárbol se olvidan
  };
  visita(f.entrada);
  return f;
}
```

*Diagrama: **La numeración de valores sobre el árbol de dominadores de `area`.** `B0` anota `r * r`, `t1 * 3` y la comparación. Sus hijos `B1` y `B2` los repiten: la tabla heredada reemplaza cada repetición por `t1` o `t2`. Al salir de un hijo se borran sus anotaciones, para que no valgan en el otro.* ([ver el diagrama](https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-diagrama-2))

`area` pasa de **15 a 10 instrucciones** (de 10 a 8 ejecutadas) con esta pasada, y a 9 con todas. En `primos.ceiba` **no cambia nada**: cada cálculo aparece una vez. La numeración descubre que dos operaciones valen lo mismo y el plegado que valen una constante: cada una deja trabajo a la otra.

## Expansión en línea: la optimización que habilita a las demás

La **expansión en línea** (*inlining*) reemplaza una llamada por una copia del cuerpo llamado, con los argumentos en lugar de los parámetros. Ahorrar el costo de la llamada es lo de menos (Steele, 1977, «el mito del procedimiento caro»); lo que importa es que **abre el cuerpo al contexto**: en la copia los argumentos son valores conocidos, y las demás pasadas pueden plegarlos, numerarlos o sacarlos del ciclo.

*Diagrama: **Expansión en línea de `sin_divisor` en `es_primo`.** A la izquierda, `es_primo` llama y devuelve lo que `sin_divisor` devuelve. A la derecha, el cuerpo está copiado con sus variables renombradas (`d_1`, `t1_1`…): desaparecen el `llamar` y el `ret t2`, el parámetro pasa a ser la copia `d_1 = 2` y las salidas del ciclo devuelven `true` o `false` directamente.* ([ver el diagrama](https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-diagrama-3))

**Cuáles.** Las llamadas directas a una función que **no sea recursiva** (una recursiva no se agota nunca de expandir; el ciclo de cola de ceibac ya no cuenta como recursión), de **a lo más $U$ instrucciones** de RI (el **umbral**, *threshold*), y que no sea `principal`. Se expande **de abajo hacia arriba** en el grafo de llamadas, midiendo el tamaño de cada función **después** de expandir las suyas. Las llamadas por clausura no se expanden: no se sabe a quién llaman.

**Cómo.** Se parte el bloque de la llamada; se copian los bloques llamados con **todos** los nombres renombrados (`d` pasa a `d_1`); los parámetros pasan a ser copias de los argumentos; cada `ret v` pasa a `x = v; ir continuación`; y la continuación recibe el resto del bloque.

**Lema 9.6** (el código crece de forma acotada). Con umbral $U$, expansión de abajo hacia arriba y tamaños medidos después de expandir, cada llamada expandida agrega a lo más $2U + P + 1$ instrucciones ($P$ los parámetros), y las llamadas expandidas en $f$ son solo las llamadas candidatas de su cuerpo original: el tamaño final es a lo más $|f| + s_f\,(2U + P + 1)$.

**Demostración · [Lema 9.6](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-lema-enlinea).** La llamada se reemplaza por $P$ copias de argumentos, las $c \le U$ instrucciones llamadas (cada `ret` agrega una copia, a lo más $U$ más) y un salto: a lo más $2U + P + 1$. Una función ya procesada no contiene llamadas a candidatas (se expandieron al procesarla), salvo recursivas, que no lo son; copiar su cuerpo no trae nuevas expansiones. Medir **después** impide el crecimiento exponencial: si $f_1$ llama dos veces a $f_2$, que llama dos veces a $f_3$…, medir el tamaño original duplicaría $d$ veces, mientras que con la medida posterior una función apenas supera $U$ deja de ser candidata. $\blacksquare$

∎

El **umbral** es un compromiso: más alto quita más llamadas y habilita más pasadas, pero el código crece, y un código mayor cabe peor en la [caché de instrucciones](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html), con lo que puede resultar **más lento**.

El **costo ponderado** que sigue suma un peso por instrucción: los de la tabla `COSTO` del laboratorio 1, que son de juguete y no miden una máquina real.

```
peso 1:  copia, neg, no, es_vacia, + - y comparaciones, ir, ret, error
peso 2:  campo, leer, etiqueta, escribir, si
peso 3:  *
peso 4:  cons, tupla, ctor, ref, clausura, cola
peso 5:  llamar
peso 6:  cola_clo
peso 7:  llamar_clo, aplicar
peso 10: / y %
```

En `primos.ceiba`, `sin_divisor` mide **11 instrucciones**: con $U \le 10$ no se expande **nada**; con $U \ge 11$ se expande la única llamada que cumple las condiciones, la de `es_primo` (`filter` y `rango` son recursivas, `principal` solo llama a recursivas o a una clausura, y `es_primo` solo se llama por clausura). Con $U = 11$ y las demás pasadas encendidas, salvo la llamada de cola, las llamadas reales bajan de **102 a 73**, el costo ponderado de 2.364 a 2.219, las ejecutadas de 980 a 951 y el código de 40 a 39. Lo que se llevaría `filter` es expandir `p x`, que exigiría saber que `p` es `es_primo` (**especializar** `filter`, *specialization*: hacer una copia que solo sirve para `es_primo`): ceibac no lo hace y LLVM (*low level virtual machine*, la infraestructura de `clang`, [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html)) sí.

> **Laboratorio interactivo: Cambia el umbral de la expansión en línea y mira cómo crece el código y cuánto bajan las llamadas**
>
> Elige un programa y mueve el umbral de 0 a 40. La gráfica muestra el tamaño del código (azul) y las llamadas ejecutadas (rojo) para cada umbral; abajo ves qué llamadas se expandieron y la RI resultante. Con `primos.ceiba` no pasa nada antes de 11; con `geometria.ceiba` el código crece de golpe cerca de 16.
>
> Con `primos.ceiba` el umbral no hace nada hasta 11: `sin_divisor` mide 11 instrucciones y es la única llamada directa a una función pequeña no recursiva. Con `geometria.ceiba` sube el umbral hasta 16: el código crece de golpe cuando `norma` se copia en sus tres llamadas, y las llamadas caen de 64 a 2.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-lab-2

**Ejemplo 9.7** (el umbral en geometria.ceiba)

`geometria.ceiba` tiene una función pequeña (`cuadrado`, 2 instrucciones) y una mediana (`norma`) que un ciclo llama en tres sitios. Con plegado, numeración y código muerto, sin expansión hay 25 instrucciones y 191 llamadas; desde $U = 2$ se expande `cuadrado` en `norma` (23 y 65); desde $U = 16$, `norma` en sus tres sitios: 39 instrucciones y 2 llamadas. De $U = 12$ a $U = 16$ el código **crece 70 %** y el costo ponderado **baja 35 %** (de 1.243 a 802).

## Llamadas de cola: recursión sin pila para los ciclos de Ceiba

Una **llamada de cola** (*tail call*) es la que es lo **último** que hace la función: su resultado es el de quien llama. En la RI es la pareja `t = llamar g(a)` seguida de `ret t`. Quien llama ya no necesita su marco, así que la llamada puede **reemplazarlo** en lugar de apilar otro: un salto.

La llamada de cola **a la misma función** ya se tradujo en el [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html) a un salto, y así salieron los ciclos de `filter` y `sin_divisor`. Aquí va el caso general: a **otra** función o a una **clausura**. ceibac agrega dos terminadores que se ejecutan como «sustituye el marco»: `cola f(a, b)`, con `f` conocida, y `cola_clo c(a)`, con una clausura `c`. Como `llamar_clo`, `cola_clo` compara en ejecución la aridad de la clausura con los argumentos: con los justos reemplaza el marco; con menos, devuelve la clausura parcial; con más, llama con los justos (en un marco nuevo) y aplica el resultado a los que sobran. En `primos.ceiba` cambian dos funciones, `es_primo` y `principal`:

```
es_primo:   t2 = llamar sin_divisor(n, 2); ret t2   →   cola sin_divisor(n, 2)
principal:  t3 = llamar filter(t1, t2);    ret t3   →   cola filter(t1, t2)
```

La pasada baja la RI de 40 a 38 instrucciones y las ejecutadas de 980 a 950, pero la **profundidad** de marcos sigue en 32: viene de `rango`, que **no** es de cola (`a :: rango (a + 1) b` hace el `cons` al volver).

*Diagrama: **La llamada de cola en `cps.ceiba`.** A la izquierda, cada llamada a la continuación `k` deja su marco hasta que vuelve la siguiente: profundidad 103. A la derecha, con `cola_clo` el marco se reemplaza y la profundidad es 1. Abajo, la transformación en la RI.* ([ver el diagrama](https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-diagrama-4))

El programa escribe el ciclo en **estilo de paso de continuaciones** (*continuation-passing style*, de [Continuaciones](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html)):

```
let rec cuenta n k =
  if n == 0 then k 0
  else cuenta (n - 1) (fun r -> k (r + 1))

cuenta 100 (fun r -> r)
```

Sin la pasada el valor tarda 103 marcos en volver; con ella, 1, y las ejecutadas bajan de 1.009 a 907.

**Teorema 9.8** (la llamada de cola no cambia el resultado y ahorra la pila). Reemplazar `t = llamar g(a); ret t` por `cola g(a)` no cambia el valor devuelto, y una cadena de $k$ llamadas de cola usa un marco en lugar de $k$.

**Demostración · [Teorema 9.8](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-teo-cola).** Con la pareja, `g` corre en un marco nuevo, devuelve $v$ a `t` y `ret t` lo devuelve a quien llamó. Con `cola`, `g` corre en el marco de la función, que ya no se necesita (tras la llamada solo queda el `ret`, que no lee nada más), y su `ret v` devuelve $v$ directamente a quien llamó: el mismo valor. En una cadena $f_1 \to f_2 \to \dots \to f_k$ cada llamada reemplaza el marco de la anterior, así que hay uno solo. $\blacksquare$

∎

En algunos lenguajes no es opcional: Scheme las exige en su estándar y OCaml las compila como saltos. La [máquina de pila](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) debe reemplazar el marco; [WebAssembly](https://aaramirez.github.io/compiladores/11-webassembly.html) tiene `return_call` y `return_call_indirect` (WebAssembly 3.0); en RISC-V (*reduced instruction set computer*, versión 5, un conjunto de instrucciones abierto), `tail` es un salto que no escribe `ra`, y no sirve si la llamada necesita más argumentos en la pila de los que cupieron en el marco de quien llama (la [convención de llamada](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html)).

### Práctica (en el navegador): Una llamada de cola en un compilador de verdad

Abre [Compiler Explorer](https://godbolt.org/) y pega en C++, sin registrarte:

```
int g(int x);
int f(int x) { return g(x + 1); }
```

1. Elige el compilador **x86-64 gcc** (una versión reciente) y escribe `-O0` en las opciones.
2. Cambia las opciones a `-O2`.

**Qué observar:** con `-O0`, `f` abre un marco, calcula `x + 1`, hace `call g(int)` y después `leave` y `ret`: una llamada y un retorno separados. Con `-O2` quedan `add edi, 1` y `jmp g(int)`: la llamada es un salto y no hay `ret` propio, porque `g` volverá directo a quien llamó a `f`. Es el `cola g(a)` de este capítulo.

## Optimizaciones de ciclos: código invariante, reducción de fuerza y desenrollado

Un programa gasta casi todo su tiempo en ciclos. ceibac los halla como **bucles naturales** (*natural loops*): una arista de retorno $B \to H$ cuya cabecera $H$ domina a $B$ (todo camino desde la entrada hasta $B$ pasa por $H$), más los bloques que llegan a $B$ sin pasar por $H$. Usa un **preencabezado** (*preheader*): el bloque por el que se entra al ciclo, donde se deja lo que se hace una vez. El ejemplo es `ciclos.ceiba`:

```
let rec suma i n acc =
  if i >= n then acc
  else suma (i + 1) n (acc + i * 4 + n * n)

suma 0 10 0
```

Su ciclo calcula `i * 4` y `n * n` en cada vuelta: 13 instrucciones de RI, 96 ejecutadas, costo ponderado 151.

*Diagrama: **Las optimizaciones de ciclos sobre `ciclos.ceiba`.** Arriba, el ciclo original y, a la derecha, el mismo con `n * n` sacado al preencabezado y `i * 4` reemplazado por un acumulador que suma 4. Abajo, el desenrollado por 2: el cuerpo se copia y la prueba de salida se conserva en las dos copias.* ([ver el diagrama](https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-diagrama-5))

**Código invariante.** Una instrucción es **invariante** (*loop-invariant*) si da lo mismo en todas las vueltas: sus operandos son literales, variables que el ciclo no define o resultados de otras invariantes. `n * n` lo es, y se saca al preencabezado.

**Lema 9.9** (cuándo se puede sacar una instrucción del ciclo). Una instrucción invariante `x = e` puede moverse al preencabezado si (a) **no puede fallar ni tener efectos** (aritmética sin división por divisor no literal, copias, `es_vacia`), (b) $x$ tiene **una sola definición** en el ciclo y (c) $x$ **no está viva** a la entrada del encabezado.

**Demostración · [Lema 9.9](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-lema-invariante).** Con (a), ejecutarla antes de tiempo, incluso con cero vueltas, no cambia nada observable salvo $x$. Con (c) nadie lee un valor anterior de $x$, así que sobrescribirlo antes no afecta a ninguna lectura. Con (b) y operandos que no cambian, $e$ da en cada vuelta el valor de la entrada. $\blacksquare$

∎

La condición (a) es la que se olvida. Con `100 / d` en el ciclo, si se saca y el ciclo da cero vueltas con `d = 0`, el programa pasaría a dividir por cero (ejercicio 5). Por eso ceibac tampoco saca lecturas de memoria: un `campo` puede ser de una lista vacía que una prueba anterior protegía. En `suma`, sacar `n * n` baja las ejecutadas de 96 a **87** y el costo de 151 a 124.

**Reducción de fuerza.** La **reducción de fuerza** (*strength reduction*, Cocke y Kennedy, 1977) cambia una operación cara por una barata. La clásica: `i * 4` con `i` una **variable de inducción** (*induction variable*) que crece una cantidad fija por vuelta. En lugar de multiplicar, un acumulador $s = 4i$ suma 4 cuando `i` sube.

**Lema 9.10** (el acumulador de la reducción de fuerza). Si la única definición de `i` en el ciclo es `i = i + k` y $c$ es invariante, basta agregar al preencabezado $s = i \cdot c$ y justo después de la definición de `i` la instrucción $s = s + k \cdot c$. Entonces $s = i \cdot c$ en todo punto salvo entre esas dos, y `t = i * c` puede reemplazarse por `t = s`.

**Demostración · [Lema 9.10](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-lema-fuerza).** Por inducción en las vueltas. A la entrada, $s = i \cdot c$. Si vale al comenzar una vuelta, solo la pareja adyacente cambia `i` y $s$, y deja $s' = ic + kc = (i + k)c = i'c$. Al ser consecutivas, ninguna instrucción puede observar el desajuste. $\blacksquare$

∎

En ceibac la definición aparece como `t2 = i + 1 ... i = t2`, forma que la pasada reconoce: `t3 = i * 4` se vuelve `i_por_4 = i_por_4 + 4`. Contra la intuición, **no baja las instrucciones**: sola da 15 y 107 ejecutadas, más que las 96 de antes. Baja el **costo**: una multiplicación pesa 3 en la tabla de costos de la sección 4 y una suma, 1, y el costo cae de 151 a 144; con el código invariante y las demás pasadas, a **107**. Contar instrucciones es una mala métrica de «mejor». En una máquina real el beneficio mayor está en las direcciones de arreglos (`a[i]` pasa de `a + 8i` a un puntero que avanza 8).

**Desenrollado.** El **desenrollado** (*loop unrolling*) copia el cuerpo varias veces dentro de una vuelta para saltar de regreso menos veces. ceibac copia el cuerpo $K - 1$ veces y **conserva la prueba de salida** en cada copia: ninguna vuelta cambia, solo se agrupan, y es correcto para cualquier número de vueltas, sin ciclo de resto. Gana saltos y deja las copias a otras pasadas (por ejemplo, vectorizar: [Computación paralela](https://aaramirez.github.io/computacion-paralela/temario.html)); cuesta código. En `suma`, ya con código invariante y fuerza (14 instrucciones y 88 ejecutadas: otra base que las 13 y 96 originales), desenrollar por 2 da **21 instrucciones** y 83 ejecutadas. En `primos.ceiba`, **sola** sube el código de 40 a 56 y no cambia las 980 ejecutadas (los saltos sobrantes los fusiona el código muerto); con el conjunto, 52 y 917.

## El orden de las pasadas y el costo de compilar

Las pasadas **se estorban y se ayudan**: es el problema del orden (*phase ordering*). La expansión en línea va primero, porque crea las constantes y repeticiones que las otras aprovechan. SCCP precede a la numeración (una constante simplifica una clave). El código muerto cierra cada ronda y limpia lo que las demás dejan. Las tres se repiten hasta que nada cambia (máximo cuatro rondas). Los ciclos van después y el desenrollado al final, porque duplica. Las llamadas de cola cierran, cuando ya no se copia ni se mueve código.

*Diagrama: **La cadena de ceibac con `-O2` sobre `primos.ceiba`.** Arriba, cada paso con las instrucciones de RI que quedan después de él; las barras repiten esas cifras. La expansión en línea sube el código y el código muerto lo baja al borrar la función original; plegado, numeración, invariante y fuerza no cambian nada aquí.* ([ver el diagrama](https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-diagrama-6))

> **Laboratorio interactivo: El tablero de pasadas: enciende y apaga cada optimización y mira el código intermedio de `primos.ceiba` y el número de instrucciones**
>
> Enciende o apaga cada pasada y mira la RI antes y después (en verde, lo nuevo o cambiado), las instrucciones, las ejecutadas, las llamadas y el costo. Cambia a `plegado.ceiba`, `optimismo.ceiba`, `area.ceiba`, `ciclos.ceiba` o `cps.ceiba` para ver pasadas que sí tienen trabajo, o edita el programa.
>
> Prueba con `primos.ceiba`: casi todas las pasadas no hacen nada, y solo la expansión en línea de `sin_divisor` y la llamada de cola cambian el código. Cambia a `optimismo.ceiba`, sube el umbral a 14 o más (`ciclo` mide 14) y enciende la expansión en línea, el plegado y el código muerto: el plegado condicional descubre que `i` vale siempre 1. Con `ciclos.ceiba` compara el código invariante, la reducción de fuerza y el desenrollado.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/09-optimizaciones.html#09-lab-1

En `primos.ceiba` (40 instrucciones, 980 ejecutadas, 102 llamadas, costo 2.364), cada pasada **sola** da: expansión con $U = 12$, 55 (sube: no borra la función original); plegado, numeración, código muerto, invariante y fuerza, 40 (**sin cambio**); llamada de cola, 38; desenrollado por 2, 56. **El conjunto** (todas menos el desenrollado): **38 instrucciones** (20 sin terminadores), 950 ejecutadas, 73 llamadas y costo 2.217 (el 2.219 de la sección 4 no incluye la llamada de cola). No es de portada: el programa tiene una sola llamada a función pequeña y ningún cálculo repetido. Otros programas sí tienen trabajo: `plegado.ceiba` baja de 20 a 4 (a 5 solo con plegado y código muerto), `area.ceiba` de 15 a 9, `optimismo.ceiba` de 16 a 9 (solo con $U \ge 14$) y la pila de `cps.ceiba` de 103 a 1.

El **costo de compilar** también cuenta: cada ronda recorre el programa y la expansión agranda la entrada de las demás. Un compilador JIT (*just-in-time*, «justo a tiempo»: compila mientras el programa corre), el del [capítulo 14](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html), decide en milisegundos cuáles aplicar.

### Práctica (en el navegador): Mirar las pasadas de LLVM una por una: dónde desaparece la llamada

Abre [Compiler Explorer](https://godbolt.org/), sin registrarte. En C++ pega:

```
static int cuadrado(int x) { return x * x; }

int suma(const int *a, int n) {
  int s = 0;
  for (int i = 0; i < n; i++) s += cuadrado(a[i]);
  return s;
}
```

1. Elige **x86-64 clang (trunk)** (o una versión reciente de clang) y escribe `-O2` en las opciones.
2. Pulsa **Add new...** (en la barra del panel del compilador) y elige **Opt Pipeline**. Se abre el «Opt Pipeline Viewer»; en **Function:** elige `suma`.
3. Recorre la lista de pasadas; las que modificaron el código llevan la marca **(changed)**. Elige una para ver el LLVM IR antes y después.

**Qué observar:** la lista tiene unas 240 pasadas; la mayoría no cambia nada, y los nombres y el orden varían con la versión. La llamada a `cuadrado` desaparece en **`InlinerPass`**, que copia su cuerpo en `suma`. Después actúan `IndVarSimplifyPass` (normaliza la variable de inducción), `GVNPass` (la numeración de la sección 3), `LoopVectorizePass` y `LoopUnrollPass` (sección 6). Pasadas como `SimplifyCFGPass` o `InstCombinePass` se repiten: es la idea de rondas de la sección 7.

## La vectorización y el paralelismo SIMD están en Computación paralela

La **vectorización automática** convierte un ciclo escalar en uno que procesa varios datos por vuelta con instrucciones SIMD (*single instruction, multiple data*), como `LoopVectorizePass` en la práctica. Ceiba no la tiene (sus listas no son contiguas); la explica [Computación paralela](https://aaramirez.github.io/computacion-paralela/temario.html) es su dueño.

> **Un caso real.** Un operador FTTH (*fiber to the home*, fibra hasta el hogar) de la región compiló un lenguaje pequeño de reglas de aprovisionamiento a *bytecode* para su motor interno. Al encender la expansión en línea de las reglas cortas, el *bytecode* creció, el motor dejó de caber en la caché del procesador y las reglas se ejecutaban más lento. No apagaron la optimización: midieron un lote típico de pedidos con varios umbrales y se quedaron con el más pequeño que quitaba las llamadas de las reglas más usadas. El umbral se elige midiendo.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Aplica SCCP a esto, con `c` un parámetro. ¿Qué vale `w`?

```
B0: x = 3
    y = x + 1
    si c ir B1 sino B2
B1: z = y * 2
    ir B3
B2: z = 8
    ir B3
B3: w = z + x
    ret w
```

**Pista.** Calcula `y`; como `c` es $\bot$, ambas ramas son ejecutables: toma el encuentro de los valores de `z`.

**Solución**

`y = 4`. En `B1`, `z = 8`; en `B2`, `z = 8`. En `B3`, $z = 8 \sqcap 8 = 8$ y `w = 8 + 3 = 11`: el programa es `ret 11`.

**Ejercicio 9.2** ★☆☆. Con `x` e `y` parámetros, ¿cuántas instrucciones borra la numeración de valores aquí?

```
a = x + y
b = y + x
c = a * b
d = x + y
e = c * c
f = a * b
```

**Pista.** La suma es conmutativa. Tras reemplazar `b` por `a`, mira cómo queda la clave de `c`.

**Solución.** **Tres**: `b` y `d` repiten la clave `+ x y` de `a`; entonces `c` es `a * a` y `f = a * b` también, así que `f` pasa a ser `c`. Quedan `a`, `c` y `e`.

**Ejercicio 9.3** ★★☆

`g` mide 6 instrucciones y no llama a nadie; `h` mide 10 y llama dos veces a `g`; `k` mide 40 y llama tres veces a `h` y una a `g`. De abajo hacia arriba, ¿cuántas llamadas se expanden con $U = 5$, $12$ y $30$? ¿Por qué se mide `h` **después** de expandir `g`?

**Pista.** Con $U = 12$, `h` mide 10 al principio; ¿cuánto mide tras copiar `g` dos veces?

**Solución.** $U = 5$: ninguna. $U = 12$: `g` se expande en `h` (2) y en `k` (1), **3** en total; `h`, ya expandida, mide más de 20 y deja de ser candidata. $U = 30$: `h` queda entre 20 y 30 y se expande en las 3 llamadas de `k`: **6** en total. Medir el original (10) habría expandido `h` en `k` con $U = 12$ aunque su cuerpo real ya fuera el doble; la medida posterior da la cota del lema [Lema 9.6](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-lema-enlinea).

**Ejercicio 9.4** ★★☆. ¿Cuáles de estas llamadas son de cola? Reescribe las que lo sean.

```
B1: t1 = llamar g(x)
    t2 = t1 + 1
    ret t2
B2: t3 = llamar_clo k(r)
    ret t3
B3: t4 = llamar f(x)
    ret x
```

**Pista.** Es de cola si lo único que sigue es devolver **su** resultado, sin tocarlo.

**Solución.** Solo la de `B2`: `cola_clo k(r)`. En `B1` se suma 1 después de la llamada; en `B3` se devuelve `x`, no `t4`, y la función debe seguir viva.

**Ejercicio 9.5** ★★★. Da una entrada donde sacar `100 / d` del ciclo cambie el resultado:

```
let rec f i n d acc =
  if i >= n then acc else f (i + 1) n d (acc + 100 / d)
```

**Pista.** Piensa en una entrada donde el ciclo da **cero** vueltas.

**Solución.** Con `f 0 0 0 0`, `i >= n` es cierta de entrada y devuelve `0` sin evaluar la división. Sacada al preencabezado, se ejecuta con `d = 0` y falla con `Error: división por cero`: el resultado cambió y la transformación no es correcta [Definición 9.1](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-def-correcta). Falla la condición (a) del lema [Lema 9.9](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-lema-invariante).

**Ejercicio 9.6** ★★★. Con `i = i - 2` como única definición de `i` y `t = i * 5` dentro del ciclo, escribe las instrucciones de la reducción de fuerza y comprueba el invariante $s = 5i$. ¿Qué cambia si el paso es una variable invariante `p`?

**Pista.** Aplica el lema [Lema 9.10](https://aaramirez.github.io/compiladores/09-optimizaciones.html#c9-lema-fuerza) con $k = -2$ y $c = 5$.

**Solución.** Preencabezado: `s = i * 5`. Tras `i = i - 2`: `s = s + -10`. Si $s = 5i$ al comenzar, después $s' = 5i - 10 = 5(i - 2) = 5i'$; y `t = i * 5` pasa a `t = s`. Con paso `p` (`i = i - p`), el paso del acumulador, $-5p$, ya no es literal: se calcula una vez en el preencabezado (`paso = -p * 5`) y el ciclo hace `s = s + paso`. Que `p` sea invariante lo permite.

## La idea clave

Una optimización es una reescritura pequeña y correcta de la RI. SCCP encuentra las constantes y las ramas que nunca se toman, el código muerto lo que sobra, la numeración de valores los cálculos repetidos, la expansión en línea el contexto que una llamada ocultaba, la llamada de cola el marco inútil, y las de ciclos lo que se repite, lo caro y los saltos. SCCP termina por la altura 2 del retículo, la numeración vale sobre nombres de una sola definición y la expansión crece de forma acotada si se mide después de expandir. El efecto viene de encadenarlas en el orden correcto, y sobre `primos.ceiba`, un programa limpio, el conjunto la deja de 40 a 38 instrucciones y de 102 a 73 llamadas: optimizar no es mágico, solo reescribe lo que el programa dejó mejorable.

## Pruébate

### Pruébate

- **¿Por qué SCCP es «condicional» y por qué termina?**
  Respuesta: Descubre constantes y ramas a la vez (solo cuentan las aristas ejecutables); termina porque el retículo tiene altura 2 y cada variable baja a lo más dos veces.
- **¿Qué no puede borrar el código muerto aunque su resultado no se use?**
  Respuesta: Llamadas, `escribir` y divisiones con divisor no literal: pueden fallar, no terminar o tener efectos.
- **¿Por qué es correcta la numeración sobre dominadores?**
  Respuesta: Si $A$ domina a $B$ y los operandos tienen una sola definición, todo camino a $B$ pasó por $A$ después de ellas, y valen lo mismo.
- **¿Qué ahorra una llamada de cola?**
  Respuesta: Reemplaza el marco de quien llama: mismo resultado y una cadena de $k$ llamadas usa un marco en vez de $k$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo decide LLVM cuándo expandir una llamada y qué umbrales usa en `-O2` y `-Os`?
   Pista: busca «llvm inline threshold cost model».
2. ¿Qué es la optimización guiada por perfiles (PGO) y cómo cambia la expansión?
   Pista: busca «profile guided optimization clang».
3. ¿Por qué una escritura a memoria puede impedir sacar una carga de un ciclo?
   Pista: busca «alias analysis LICM».

## Para saber más

### Para saber más

- [Compiler Explorer](https://godbolt.org/) · la herramienta de la práctica, con la vista Opt Pipeline, en inglés
- [LLVM Analysis and Transform Passes](https://llvm.org/docs/Passes.html) · cada pasada de LLVM (sccp, gvn, inline, licm, loop-unroll, tailcallelim), en inglés
- [Propuesta de llamadas de cola de WebAssembly](https://github.com/WebAssembly/tail-call/blob/main/proposals/tail-call/Overview.md) · return_call y return_call_indirect, en inglés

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

---

# Recolección de basura

*Ceiba reserva una celda cada vez que escribe `cons` y nunca la devuelve: el programador no tiene un `free`. Alguien tiene que decidir qué celdas ya no sirven. Este capítulo parte de la lista de 40 celdas de primos.ceiba, define qué es una raíz y qué es basura, y recorre los cinco grandes recolectores (conteo de referencias, marcar y barrer, Cheney, generacional e incremental) con la misma traza como ejemplo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué Ceiba necesita un recolector

> **Imagínalo así.** Una cocina compartida sin nadie que lave. Cada cocinero usa platos nuevos, y cuando se acaban, la cocina se detiene. Un lavaplatos humano puede mirar cada plato y preguntar «¿alguien lo está usando?». La respuesta nunca es «¿alguien dijo que ya no lo quiere?» sino «¿hay alguien, ahora, que pueda alcanzarlo desde su mesa?». Un plato que ya nadie puede alcanzar es basura aunque nadie lo haya declarado así.

En Ceiba, `cons`, las tuplas, las clausuras y las `ref` viven en el **montículo** (*heap*): una región de memoria que crece mientras el programa corre. En el [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) y el [capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html) se vio cómo se reserva: un puntero que avanza. Eso basta para un programa corto, pero no para uno largo: si nunca se libera nada, la memoria se agota. Un lenguaje con **gestión automática de memoria** necesita un **recolector de basura** (*garbage collector*, GC).

El recorrido de `primos.ceiba` hace 40 reservas de `cons`: 30 de `rango`, que construye la lista de 30 a 1, y 10 de `filter`, que arma la lista de primos. Cada celda es un bloque de **24 bytes**: una cabecera de 8 bytes (con el tamaño, el color y la etiqueta) y dos campos de 8 bytes. El montículo empieza en la dirección 1024. Las **etiquetas** son 0 (`cons` y tuplas, con campos que pueden ser punteros), 247 (clausuras) y 250 (`ref`). Los enteros no viven en el montículo: llevan la etiqueta de un bit (`2n + 1`), así que un número impar es un entero, y uno par es un puntero.

*Diagrama: **Valores y bloques de Ceiba.** Arriba, un valor de 64 bits: impar, un entero con etiqueta; par, un puntero a un bloque. Abajo, dos celdas `cons` de primos.ceiba (c30 y c31) de 24 bytes: cabecera con tamaño, color y etiqueta (0), campo cabeza (entero con etiqueta) y campo cola (un puntero a la celda anterior o 1, la lista vacía). Las 40 celdas ocupan de 1024 a 1984.* ([ver el diagrama](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-diagrama-1))

La pregunta del recolector es **¿qué celdas pueden aún usarse?** Lo sabe hasta cierto punto: la respuesta exacta («¿se usará de verdad?») es indecidible, pero una aproximación segura sí se calcula: si ningún camino de punteros lleva a una celda desde los datos que el programa tiene en mano, nadie podrá volver a usarla.

**Definición 13.1** (alcanzable y basura). Una celda es **alcanzable** (*reachable*) si existe un camino de punteros desde alguna **raíz** hasta ella. Una celda no alcanzable es **basura**. Un recolector es **correcto** si nunca libera una alcanzable y **completo** si libera toda la basura (algunos, como el conteo de referencias, no lo son).

La definición usa la **alcanzabilidad**, no el uso: una celda puede estar alcanzable y no usarse nunca más (una fuga lógica), y ningún recolector la libera.

## Raíces y mapas de pila

Una **raíz** (*root*) es un lugar fuera del montículo donde puede haber un puntero a él: los registros, la pila de llamadas y las variables globales. Un recolector parte de ahí. El problema es **saber qué hay en la pila**: una palabra de 64 bits podría ser un puntero, un entero o una dirección de retorno.

Hay dos caminos. El **conservador** (*conservative*, Boehm y Weiser) trata como puntero cualquier palabra que parezca apuntar a un bloque del montículo: nunca libera por error, pero puede dejar basura viva por un entero que se parece a una dirección, y no puede mover objetos (no sabe cambiar los punteros que quizá no lo son). El **preciso** (*precise*) conoce exactamente dónde hay punteros. Ceiba usa el preciso, de dos formas.

- Con una **pila de sombra** (*shadow stack*): el código generado guarda en una región aparte de la memoria (direcciones 64 a 1023 en el módulo de Ceiba) cada puntero que podría necesitar un recolector, y la quita al terminar. La reserva de `cons` empuja la cabeza y la cola mientras reserva, porque una recolección en ese momento no debe perder los argumentos.
- Con un **mapa de pila** (*stack map*): para cada punto del programa donde puede ocurrir una recolección (una llamada o una reserva), el compilador anota cuáles posiciones de la pila y cuáles registros contienen punteros **vivos**. Se calcula con el análisis de variables vivas del [capítulo 8](https://aaramirez.github.io/compiladores/08-analisis-de-flujo-de-datos.html): una variable que ya no se lee no es raíz, aunque siga en el marco.

*Diagrama: **Raíces y alcanzabilidad.** A la izquierda, las raíces (registros, pila, globales); a la derecha, el montículo: las celdas conectadas a una raíz son las vivas, y las que no tienen camino desde ninguna son basura, aunque apunten entre sí. Abajo, un mapa de pila: en el punto de la reserva, de tres variables locales solo dos son raíces, porque la tercera ya no se leerá.* ([ver el diagrama](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-diagrama-2))

En `primos.ceiba` esto tiene un efecto concreto. Las 30 celdas de `rango` se crean **antes** de que `filter` empiece a reservar, y las 10 celdas de `filter` se reservan **cuando la recursión vuelve**, ya sin la lista original a la vista. Con mapas precisos, la lista de `rango` es basura justo cuando `filter` reserva su primera celda: las 30 celdas del principio, aunque estén en el montículo, no son raíces de nadie.

> **Laboratorio interactivo: Corre primos.ceiba con un recolector de marcar y barrer, y mira el montículo en cada evento**
>
> El laboratorio ejecuta el WebAssembly real que genera `ceibac` para `primos.ceiba`, con un recolector de marcar y barrer agregado a mano. Cambia el tamaño del montículo (de 26 a 44 celdas) y el momento de la recolección. Con 29 celdas o menos el programa se queda sin memoria; con 30 a 39 recolecta una vez; con 40 no recolecta nunca. Desliza los eventos y mira la cuadrícula de celdas y la pila de sombra.
>
> Lo que ves es la ejecución real de `primos.ceiba` como WebAssembly con el recolector del capítulo dentro del módulo; cada evento es una llamada del módulo al *laboratorio*. Con 40 celdas y sin recolección caben las 40 asignaciones. Prueba «recolectar antes de la 20»: todas las celdas de `rango` son alcanzables y no se libera nada. Con la 33 solo sobreviven 2 celdas del resultado y las 30 de `rango` se unen en un solo bloque libre. Con menos de 30 celdas el programa se queda sin memoria: la lista de `rango` está viva entera.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-lab-1

## Conteo de referencias y ciclos

La idea más antigua: guardar en cada celda **cuántos punteros apuntan a ella**. Al crear una referencia, el contador sube; al borrarla, baja, y cuando llega a cero, la celda se libera de inmediato (y baja los contadores de lo que ella apunta). Python (CPython), Swift y Objective-C lo usan. Ventajas: libera en cuanto se puede, no hace pausas largas y no necesita parar el programa.

Tiene dos problemas. El primero es el **costo**: cada asignación de un puntero toca contadores, y en un programa con muchos hilos cada contador debe actualizarse con operaciones atómicas. El segundo es el **ciclo** (*cycle*): si `a` apunta a `b` y `b` a `a`, ambos contadores valen al menos 1 aunque nadie más los alcance, y nunca se liberan.

*Diagrama: **Conteo de referencias y su ciclo.** A la izquierda, una lista que pierde su única referencia: el contador de la cabeza cae a 0, se libera y el efecto se propaga a la cola, celda por celda. A la derecha, dos objetos que se apuntan entre sí: sus contadores valen 1 aunque no haya ninguna raíz, y se quedan para siempre.* ([ver el diagrama](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-diagrama-3))

Las soluciones son dos: las **referencias débiles** (*weak references*), que no cuentan, para los ciclos que el programador conoce; o un **recolector de ciclos** que se ejecuta de vez en cuando con una alcanzabilidad desde las raíces, como el módulo `gc` de Python. Por eso un lenguaje con conteo suele tener también un recolector por alcanzabilidad: Ceiba tiene `ref` y clausuras que se capturan a sí mismas.

### Práctica (en la terminal): Mira cómo Python libera por conteo y por alcanzabilidad

Python usa conteo de referencias y, aparte, un recolector de ciclos. Necesitas Python 3 instalado.

Crea un archivo `ciclo.py`:

```
import gc
import weakref

class Nodo:
    pass

gc.disable()                 # solo queda el conteo de referencias
a = Nodo()
b = Nodo()
a.otro = b
b.otro = a                   # un ciclo: a apunta a b y b apunta a a
r = weakref.ref(a)           # una referencia débil: no cuenta

del a, b                     # ya no hay raíces que lleguen a los dos objetos
print(r() is None)           # ¿se liberó por conteo?
print(gc.collect() > 0)      # el recolector de ciclos los alcanza por alcanzabilidad
print(r() is None)
```

```
# Windows
python ciclo.py

# macOS y Linux
python3 ciclo.py
```

1. Corre el programa y lee las tres líneas.
2. Cambia `a.otro = b` y `b.otro = a` por solo `a.otro = b` y vuelve a correr.

**Qué observar:** con el ciclo, la primera línea es `False`: el conteo no libera los objetos, porque cada uno tiene una referencia del otro. Después de `gc.collect()`, que parte de las raíces y marca lo alcanzable, la segunda línea es `True` (encontró basura) y la tercera es `True`: la referencia débil ya apunta a nada. Sin el ciclo, la primera línea es `True` sin que nadie llame al recolector: el conteo libera de inmediato.

## Marcar y barrer (McCarthy, 1960) y la fragmentación

John McCarthy lo describió para Lisp en 1960 y es el modelo de todos los demás: una recolección tiene dos fases.

1. **Marcar** (*mark*): a partir de las raíces, recorrer el grafo de punteros y marcar cada celda que se visita (en el color del campo de la cabecera).
2. **Barrer** (*sweep*): recorrer **todo** el montículo, de la primera celda a la última. Las celdas sin marca se añaden a una **lista de libres** (*free list*); las marcadas se desmarcan para la siguiente.

```
marcar(v):
    si v no es un puntero o v ya está marcada: volver
    marcar v
    para cada campo c de v: marcar(c)

barrer():
    para cada bloque b del montículo, en orden de direcciones:
        si b está marcado: desmarcar b
        sino: añadir b a la lista de libres (fusionándolo con el libre anterior, si es contiguo)
```

**Teorema 13.2** (marcar visita exactamente las celdas alcanzables). Al terminar la fase de marcar, una celda está marcada si y solo si es alcanzable desde las raíces.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#c13-teo-marcar).** Solo se marca una celda que es una raíz o un campo de una celda ya marcada: por inducción sobre el orden de marcado, toda celda marcada tiene un camino desde una raíz. Al revés, si hay un camino $r \to v_1 \to \dots \to v_m$, la raíz $r$ se marca, y cada $v_i$ se marca cuando $v_{i-1}$ se recorre, porque la recursión visita todos los campos. La marca evita repetir celdas y asegura que el algoritmo termina: cada celda se marca una vez. $\blacksquare$

∎

Con el montículo de primos, el laboratorio muestra tres recolecciones distintas según el momento. Antes de la reserva número 20, se marcan 19 celdas (todas las de `rango` ya reservadas, que están en la pila) y se liberan 0. Antes de la 31, sin la lista a la vista, se marcan 0 y se liberan 30. Antes de la 33, quedan 2 marcadas (las dos primeras de `filter`, con la pila de sombra `[39, 1776]`), se liberan 30 y el barrido deja un solo bloque libre en la dirección 1024 de 720 bytes.

*Diagrama: **Marcar y barrer, y la fragmentación.** Arriba, un montículo con celdas vivas (oscuras) y basura (claras) intercaladas; abajo, el resultado del barrido: la lista de libres tiene huecos pequeños separados por celdas vivas. Un objeto grande no cabe en ningún hueco aunque la suma de los huecos sea suficiente. Eso es la **fragmentación externa** (*external fragmentation*): memoria libre que no se puede usar porque está partida en huecos.* ([ver el diagrama](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-diagrama-4))

Hay costos reales. **El barrido recorre todo el montículo**, vivo o no: su costo es proporcional al tamaño del montículo. **La recursión de marcar** usa pila, y una lista de un millón de celdas hace una recursión de un millón de niveles: los recolectores reales usan una **pila de marcado explícita** o la inversión de punteros (Schorr y Waite, 1967) para no desbordar. Y **la fragmentación**: tras muchas rondas, el montículo queda lleno de huecos pequeños. Para reservar, el montículo usa la lista de libres con una política de **primer ajuste** (*first fit*, el primer hueco donde quepa): si el hueco es más grande que lo que se pide, se parte y se devuelve el resto a la lista. La **fusión** de huecos contiguos en el barrido reduce el problema pero no lo elimina. La solución estructural es **mover** los objetos para compactar el montículo, como hace el siguiente algoritmo.

## Cheney: copiar los vivos

C. J. Cheney publicó en 1970 un recolector que no marca ni barre: **copia**. El montículo se divide en dos mitades iguales, **origen** (*from-space*) y **destino** (*to-space*). El programa reserva solo en el origen. Al llenarse, se copian a la otra mitad las celdas alcanzables, se intercambian los papeles y el origen entero se descarta de una vez.

El truco es hacerlo **sin pila ni recursión**, con dos punteros en el destino:

- `scan`: la próxima celda copiada cuyos campos todavía hay que revisar.
- `libre`: dónde se copiará la siguiente celda (*free* en la literatura).

```
recolectar():
    scan = libre = inicio del destino
    para cada raíz r:
        r = copiar(r)
    mientras scan < libre:
        para cada campo c de la celda en scan:
            c = copiar(c)
        scan += tamaño de esa celda

copiar(v):
    si v no es un puntero al origen: devolver v
    si v ya fue copiada (tiene un puntero de reenvío): devolver el destino que ahí se guarda
    copiar v byte a byte en libre; dejar en v un puntero de reenvío a libre
    libre += tamaño de v
    devolver la nueva dirección
```

El **puntero de reenvío** (*forwarding pointer*) es lo que mantiene la integridad: si dos celdas apuntan a la misma, una vez copiada, la otra recibe la misma dirección nueva, y los ciclos terminan. Las celdas entre `scan` y `libre` son el borde de la exploración, y por eso la cola de procesamiento es el propio destino.

*Diagrama: **Cheney sobre la lista de primos.** Dos mitades del montículo: el origen (con celdas vivas y basura) y el destino. Los punteros `scan` y `libre` parten juntos del inicio del destino; `libre` avanza cada vez que se copia una celda, `scan` cada vez que se revisan sus campos, y el algoritmo termina cuando se alcanzan. Las celdas del origen que se copiaron dejan un puntero de reenvío.* ([ver el diagrama](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-diagrama-5))

**Teorema 13.3** (Cheney termina, y lo copiado es exactamente lo alcanzable). El recolector de Cheney termina en tiempo proporcional a la cantidad de celdas **vivas**, y al terminar el destino contiene una copia de cada celda alcanzable, una sola vez, con todos los punteros ya actualizados.

**Demostración · [Teorema 13.3](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#c13-teo-cheney).** Invariante: las celdas del destino antes de `scan` ya tienen todos sus campos apuntando al destino; las que hay entre `scan` y `libre` están copiadas pero con campos que aún apuntan al origen (o a nada). Cada paso del bucle avanza `scan`, y `scan` nunca supera a `libre`; como cada celda alcanzable se copia a lo sumo una vez (el reenvío evita duplicar), `libre` está acotado por el tamaño de lo vivo, y el bucle termina. Al terminar, `scan = libre`: no quedan campos por revisar, y por la invariante todos apuntan al destino. Toda celda alcanzable se copió porque es una raíz o es un campo de una celda alcanzable, que fue revisada. $\blacksquare$

∎

El costo es **proporcional a lo vivo**, no al montículo: si el 99% es basura, la recolección es casi gratuita. Y compacta. A cambio, **gasta la mitad de la memoria** y mueve objetos, de modo que todos los punteros deben conocerse (hace falta un recolector preciso, con mapas de pila). La lista de primos lo muestra: con las 30 celdas de `rango` ya muertas, copiar las 2 vivas de `filter` cuesta 2 copias, y barrer costaría recorrer las 32 celdas reservadas hasta ese punto.

> **Laboratorio interactivo: Cheney paso a paso sobre tres montículos**
>
> Elige un escenario (la lista de primos con 40 celdas, un ciclo con `ref`, clausura y compartición, o una alternancia de reservas), y avanza un paso a la vez: cada copia, cada reenvío, cada movimiento de `scan` y `libre`. Mira cómo una celda compartida se copia una sola vez y cómo el ciclo termina.
>
> Cada caja es un objeto: su dirección (en palabras), su etiqueta y sus campos (`→@k` es un puntero). Con trazo discontinuo naranja, un objeto ya copiado, con su puntero de reenvío. Mira el montículo con el ciclo: la `ref` apunta a una tupla (una lista y una clausura) y la clausura apunta de vuelta a la `ref`, y Cheney no se pierde porque el reenvío le dice que ya la copió. Y con el de `primos.ceiba`: el trabajo es proporcional a las 10 celdas vivas, no a las 40 del montículo.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-lab-2

## Hipótesis generacional y barreras de escritura

Los programas reales cumplen la **hipótesis generacional débil** (*weak generational hypothesis*): la mayoría de los objetos mueren jóvenes. Lo que sobrevive a una recolección tiende a sobrevivir mucho más.

Un **recolector generacional** (Lieberman y Hewitt, 1983; Ungar, 1984) divide el montículo en **generaciones**: una **nueva** pequeña (*young*, *nursery*) donde se reserva todo, y una **vieja** (*old*) donde se promueve lo que sobrevive. La nueva se recolecta a menudo, con un copiador como el de Cheney: cuesta lo que sobrevive, que es poco. La vieja se recolecta rara vez y con otro algoritmo. El resultado son pausas cortas casi siempre.

Hay un problema: para recolectar solo la nueva, ¿de dónde salen las raíces? Además de las raíces normales, hay objetos **viejos que apuntan a nuevos** (el caso típico: una `ref` vieja a la que se le asigna una celda recién creada). Para no recorrer toda la generación vieja, se usa una **barrera de escritura** (*write barrier*): un trozo de código que el compilador agrega a **cada escritura** de un puntero en el montículo, y que anota «esta posición vieja ahora apunta a algo nuevo». La implementación común es una **tabla de tarjetas** (*card table*): la memoria vieja se divide en tarjetas de unos 512 bytes, y la barrera marca la tarjeta que se escribió. En una recolección menor, solo se recorren las tarjetas marcadas.

*Diagrama: **Generaciones y marcado tricolor.** A la izquierda, la generación nueva (con una `ref` vieja que apunta a una celda nueva, anotada en la tabla de tarjetas) y la vieja, con la flecha de promoción para lo que sobrevive. A la derecha, las tres sombras del marcado tricolor: blanco (sin visitar, candidato a basura), gris (visitado, con campos por revisar) y negro (visitado y revisado), y la regla que ninguna celda negra debe apuntar a una blanca sin que el recolector se entere.* ([ver el diagrama](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-diagrama-6))

En Ceiba, `ref` es la única forma de mutación, y por tanto el único lugar donde pondría una barrera: una celda inmutable (`cons`, tupla) solo apunta a lo que ya existía cuando se creó, es decir, a objetos más viejos. Casi todas las flechas van de lo nuevo a lo viejo, y las barreras casi no hacen falta.

> **Laboratorio interactivo: Un modelo de pausas: generacional frente a un solo espacio**
>
> Un modelo con costos simples (copiar 1 ms por MB, marcar 1,5 ms, barrer 0,1 ms, arranque de 0,3 ms, 24 MB vivos, una ventana de 20 segundos). Ajusta la tasa de reserva y la fracción que sobrevive. Con 10% de supervivencia, el tiempo total en el recolector cae del 4,4% al 1,8% con generaciones, pero la pausa mayor es parecida (48,3 ms frente a 49,1 ms); con 3% ni siquiera hay recolección mayor y la pausa más larga cae a 0,5 ms; con un 40% (una caché), el generacional empeora: 5,8% frente a 4,4%.
>
> Modelo didáctico con costos fijos: copiar 1 MB cuesta 1 ms, marcar 1 MB vivo cuesta 1,5 ms, barrer 1 MB de montículo cuesta 0,1 ms, y cada recolección tiene 0,3 ms de arranque; hay 24 MB de datos vivos de larga duración. Sube la generación joven: las pausas menores se espacian pero cada una dura más. Bájala a 1 MB con una tasa alta: la recolección menor se dispara cientos de veces por segundo. Sube los supervivientes al 40 %: la vieja se llena de basura y aparecen más recolecciones mayores, que es lo que pasa con una caché.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#13-lab-3

## Incremental y concurrente: el marcado tricolor

Marcar de un tirón **detiene** el programa (*stop the world*) y la pausa crece con lo vivo. Para repartirla, se hace **incremental** (el recolector trabaja en trozos pequeños, alternando con el programa) o **concurrente** (corre en otro hilo a la vez). Pero entonces el programa, el **mutador** (*mutator*), cambia el grafo mientras el recolector lo recorre.

El **marcado tricolor** (Dijkstra, Lamport, Martin, Scholten y Steffens, 1978) lo describe con tres colores: **blanco** (no visitado), **gris** (visitado, con campos pendientes) y **negro** (visitado y con todos sus campos revisados). Se marca hasta que no queda ningún gris; lo que sigue blanco es basura.

**Teorema 13.4** (la invariante tricolor fuerte garantiza que no se libera nada vivo). Si en todo momento ningún objeto negro apunta a uno blanco, entonces, cuando no queden grises, todo objeto alcanzable es negro.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html#c13-teo-tricolor).** Supón que al terminar un objeto alcanzable $v$ es blanco, con un camino desde una raíz. Las raíces son grises o negras; sea $u$ el último objeto del camino que no es blanco (negro, porque no quedan grises) y $w$ su sucesor, blanco. Entonces un negro apunta a un blanco, lo que contradice la invariante. $\blacksquare$

∎

El mutador puede romper la invariante: si guarda un puntero a un blanco en un negro (y borra el único otro camino), el blanco se perdería. Dos **barreras** lo impiden. La **barrera de inserción** (*insertion barrier*) de Dijkstra pinta de gris el objeto al que se apunta cada vez que se escribe un puntero (conserva la invariante fuerte). La **barrera de instantánea** de Yuasa (*snapshot at the beginning*) pinta de gris el objeto que **se pierde** al sobrescribir (preserva todo lo que era alcanzable al comenzar el marcado, aunque se vuelva basura durante él). La primera deja morir objetos nuevos antes; la segunda, los trata a todos como vivos hasta el final de la ronda.

## Pausas y rendimiento: Java, Go y V8

Las máquinas reales combinan todo lo anterior y eligen según la meta.

- **Java (la JVM, *Java Virtual Machine*, con su recolector HotSpot).** Generacional, con una generación nueva que se copia (la técnica de Cheney, con varios espacios de supervivientes) y una vieja con marcado concurrente. **G1** divide el montículo en regiones y recolecta primero las más llenas de basura; **ZGC** y **Shenandoah** apuntan a pausas muy cortas, con un recolector concurrente que también mueve objetos.
- **Go.** Marcado y barrido **concurrente, no generacional ni compactador**, con una barrera de escritura híbrida; las pausas son cortas y el costo se paga en hilos del recolector.
- **V8 (JavaScript).** Generacional: la nueva se copia (*scavenge*) y la vieja se marca de forma incremental y concurrente (Orinoco).
- **CPython.** Conteo de referencias más un recolector de ciclos.

La elección mide dos cosas que se oponen: el **rendimiento** (*throughput*, la fracción del tiempo que se gasta en recolectar) y la **latencia** (la pausa más larga). Más memoria libre reduce la frecuencia; copiar reduce la fragmentación y cuesta espacio; las barreras aumentan el costo de cada escritura a cambio de pausas más cortas.

### Práctica (en la terminal): Mira un recolector generacional trabajar en Node

V8 imprime cada recolección con `--trace-gc`. Necesitas Node.js instalado.

Crea `alloc.js`:

```
let viva = [];
for (let i = 0; i < 3e6; i++) {
  const celda = { cab: i, cola: null };   // casi todas mueren jóvenes
  if (i % 100 === 0) viva.push(celda);    // una de cada 100 sobrevive
}
console.log(viva.length);
```

```
node --trace-gc alloc.js
```

1. Corre el programa y mira las líneas que empiezan con `Scavenge` o con `Mark-Compact`.
2. Cambia `i % 100 === 0` por `i % 2 === 0` y vuelve a correr.

**Qué observar:** con una celda viva de cada cien, el recolector hace decenas de `Scavenge` (en la prueba hecha, 66) de menos de un milisegundo y **ningún** `Mark-Compact`: la generación nueva casi no tiene nada que copiar. Si sobrevive la mitad, hay menos `Scavenge` pero cada uno cuesta decenas de milisegundos, y aparecen `Mark-Compact` de la generación vieja: la hipótesis generacional deja de cumplirse. Las cifras exactas dependen de la versión y de la máquina.

> **Un caso real.** Un operador de fibra hasta el hogar (FTTH, *fiber to the home*) de la región tenía un servicio de eventos de red con pausas de un segundo cada pocos minutos, justo cuando los paneles de atención dejaban de actualizarse. El recolector de la plataforma, en modo por defecto, recorría una caché de millones de objetos que casi nunca moría. La solución fue medir primero (el registro del recolector mostraba la pausa mayor) y después cambiar a uno concurrente, de pausas cortas, y reducir la caché. El aprendizaje es el del capítulo: **el recolector adecuado depende de cuánto sobrevive**; con una caché grande, lo generacional no ayuda y lo concurrente sí.

## Ejercicios

**Ejercicio 13.1** ★☆☆. En `primos.ceiba`, ¿cuántas celdas hay vivas justo antes de la reserva número 31, y por qué?

**Pista.** Piensa en quién tiene la lista de `rango` en ese momento, con mapas de pila precisos.

**Solución.** Ninguna: 0 vivas y 30 de basura. Las 30 celdas de `rango` terminaron de usarse cuando la recursión de `filter` volvió, y ninguna raíz las alcanza. La primera celda de `filter` aún no existe.

**Ejercicio 13.2** ★☆☆. Di si cada situación se libera con conteo de referencias solo: (a) una lista que pierde su única referencia; (b) dos objetos que se apuntan entre sí y nadie más los alcanza; (c) una celda alcanzable que el programa ya no lee.

**Pista.** El conteo mira cuántos punteros hay, no desde dónde se alcanza.

**Solución.** (a) Sí: el contador llega a 0 y se propaga. (b) No: cada contador vale 1. (c) No: sigue alcanzable, y ningún recolector la libera; es una fuga lógica.

**Ejercicio 13.3** ★★☆. Un montículo tiene bloques libres de 24, 48 y 24 bytes, separados por bloques vivos. Se pide un bloque de 72 bytes. ¿Se puede reservar? ¿Qué lo resolvería?

**Pista.** La suma de los libres es 96. ¿Son contiguos?

**Solución.** No: ningún hueco aislado llega a 72 bytes, aunque la suma sea 96 (fragmentación externa). Compactar (mover los vivos para juntar los huecos), como hace Cheney, lo resolvería; sin mover, habría que pedir más memoria al sistema.

**Ejercicio 13.4** ★★☆. Ejecuta a mano Cheney con raíz `a`, donde `a` apunta a `b` y `c`, y `b` apunta a `c`. Escribe el orden en el destino y cuántas copias se hacen.

**Pista.** Copia la raíz primero; después recorre en el orden de `scan`. Recuerda el puntero de reenvío.

**Solución.** Se copia `a` (posición 0). `scan` revisa `a`: copia `b` (posición 1) y `c` (posición 2). `scan` revisa `b`: su campo `c` ya tiene reenvío y se actualiza sin copiar. `scan` revisa `c`: nada. Orden: `a, b, c`; **3** copias, aunque hay 4 referencias.

**Ejercicio 13.5** ★★☆. Con marcado tricolor, un objeto negro `N` recibe un puntero a un blanco `B` y el único otro camino a `B` se borra. ¿Qué barrera lo evita y cómo?

**Pista.** Hay dos barreras posibles: una actúa sobre el objeto al que se apunta, la otra sobre el que se pierde.

**Solución.** La de **inserción** (Dijkstra) pinta de gris `B` al guardar el puntero en `N`, y así se revisará. La de **instantánea** (Yuasa) pinta de gris el objeto que se pierde al borrar el otro camino: `B`, que era alcanzable al comenzar el marcado.

**Ejercicio 13.6** ★★★. Demuestra que si el recolector marca recursivamente una lista de $n$ celdas, la profundidad de la recursión es $n$, y propón cómo evitar el desbordamiento.

**Pista.** Cada celda marca la siguiente antes de volver. Piensa en una pila propia en el montículo.

**Solución.** La celda $i$ llama a `marcar` sobre su cola antes de terminar, así que hay $n$ llamadas activas a la vez: profundidad $n$. Se evita con una **pila de marcado explícita** (un arreglo de grises, de tamaño acotado, con rebosamiento a un segundo recorrido) o con la inversión de punteros de Schorr y Waite, que usa los propios campos como pila.

## La idea clave

Lo que no se alcanza desde las raíces es basura: toda recolección es un recorrido de grafo. El conteo de referencias libera al instante pero falla en los ciclos; marcar y barrer cuesta lo del montículo y fragmenta; Cheney copia solo lo vivo y compacta, a costa de media memoria; la hipótesis generacional hace barato recolectar lo joven, y las barreras de escritura y el marcado tricolor permiten recolectar mientras el programa corre.

## Pruébate

### Pruébate

- **¿Qué es una raíz?**
  Respuesta: Un lugar fuera del montículo donde puede haber un puntero: registros, pila y globales.
- **¿Por qué el conteo de referencias no libera un ciclo?**
  Respuesta: Porque cada objeto del ciclo tiene al menos una referencia, la del otro, aunque nada más los alcance.
- **¿Qué hacen `scan` y `libre` en Cheney?**
  Respuesta: `libre` marca dónde se copia la siguiente celda y `scan` la próxima copiada cuyos campos faltan por revisar; el algoritmo termina cuando se alcanzan.
- **¿Para qué sirve una barrera de escritura?**
  Respuesta: Para anotar los punteros que van de lo viejo a lo nuevo (o de lo negro a lo blanco), de modo que el recolector no pierda objetos vivos.
- **¿Por qué un recolector generacional puede empeorar con una caché grande?**
  Respuesta: Porque la hipótesis generacional no se cumple: lo que sobrevive es mucho, y se copia una y otra vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo logran ZGC y Shenandoah mover objetos mientras el programa corre?
   Pista: busca «load barrier» y «colored pointers».
2. ¿Qué es el conteo de referencias diferido y cómo reduce el costo de las actualizaciones?
   Pista: busca «deferred reference counting».
3. ¿Cómo gestiona Rust la memoria sin recolector y qué cambia en el compilador?
   Pista: mira el temario del curso de Rust y busca «ownership and borrowing».
4. ¿Cómo combina un recolector *mostly-copying* una pila conservadora con un montículo preciso, y qué objetos no puede mover?
   Pista: busca «mostly-copying garbage collection» (Bartlett, 1988).
5. ¿Cómo se coordinan los hilos de un programa paralelo con un recolector que los detiene a todos?
   Pista: busca «safepoint».

## Para saber más

### Para saber más

- [The Garbage Collection Handbook](https://gchandbook.org/) · el libro de referencia sobre recolectores, en inglés
- [Getting to Go: la evolución del recolector de Go](https://go.dev/blog/ismmkeynote) · cómo y por qué Go eligió un recolector concurrente, en inglés
- [Trash talk: el recolector Orinoco de V8](https://v8.dev/blog/trash-talk) · generacional, incremental y concurrente en JavaScript, en inglés
- [Ajuste de la recolección de basura en la JVM](https://docs.oracle.com/en/java/javase/21/gctuning/) · guía oficial de G1, ZGC y los demás, en inglés
- [Recolección de ciclos en Python](https://docs.python.org/3/library/gc.html) · el módulo gc, en inglés

---

# Compilación JIT y LLVM

*Hasta aquí el compilador de Ceiba trabajó antes de que el programa corriera. Este capítulo cierra el curso con dos ideas: compilar durante la ejecución, cuando el programa ya enseñó qué hace, y entregar el trabajo a LLVM, la infraestructura de compiladores que comparten muchos lenguajes. Se construye un JIT de juguete con contadores, guardas y desoptimización, se demuestra que especular con guardas no cambia el resultado, y se escribe el IR (la representación intermedia) de LLVM de `primos.ceiba` para ver qué hacen sus pasadas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/compiladores/14-jit-y-llvm.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué compilar durante la ejecución: los datos que el compilador estático no tiene

> **Imagínalo así.** Un sastre de tienda corta un traje para «un cliente promedio»: no ve al cliente, así que deja margen en todas partes. Otro sastre espera a que el cliente entre, le toma las medidas y recién entonces corta: el traje sale mucho mejor, pero cada medida cuesta tiempo, y para quien solo viene una vez no vale la pena. Un compilador que trabaja antes de ejecutar es el primero; uno que compila durante la ejecución, con lo que ya vio del programa, es el segundo.

Todo lo que construyó el curso es **compilación anticipada** (*ahead-of-time*, AOT): el compilador lee el programa, produce el código de máquina y desaparece antes de la primera instrucción. Su límite es lo que **no puede saber** sin correr el programa. Cuatro datos le faltan:

- **Los tipos de los valores**, en lenguajes dinámicos como JavaScript o Python: `a + b` puede sumar enteros, decimales o textos, y solo la ejecución dice cuál.
- **Qué caminos son los comunes.** Un `if` se compila igual si casi siempre da verdadero o casi nunca; el compilador estático adivina.
- **Qué se cargó.** En Java, una llamada virtual podría ir a cualquier subclase, pero quizá en esta ejecución solo existe una. En Ceiba, `filter` llama a `p` por una clausura, y si `p` es siempre `es_primo`, esa llamada indirecta es en realidad directa.
- **La máquina y las constantes**: qué extensiones tiene el procesador, qué llegó de un archivo de configuración.

**Definición 14.1** (compilación justo a tiempo). La **compilación justo a tiempo** (*just-in-time compilation*, **JIT**) traduce a código de máquina partes del programa **mientras este se ejecuta**, usando lo que la ejecución reveló (qué funciones son calientes, qué tipos llegaron) y pagando el tiempo de compilar con el tiempo de ejecución.

La idea es más vieja que casi todos los lenguajes actuales: la reseña de Aycock (2003) la rastrea hasta el LISP (*List Processing*) de McCarthy (1960) y hasta el compilador de expresiones regulares de Thompson (1968) del [capítulo 2](https://aaramirez.github.io/compiladores/02-analisis-lexico.html). Las técnicas de las secciones siguientes se pulieron en el lenguaje Self a comienzos de los años noventa y de ahí llegaron a la máquina virtual de Java (HotSpot) y a los motores de JavaScript.

Compilar en vivo tiene un precio que el AOT no paga: el tiempo de compilar es tiempo de ejecución (si la función corre una vez, compilarla es una pérdida), el **calentamiento** (*warm-up*) mientras el sistema aprende, la memoria del compilador y del código generado, y la complejidad de poder deshacer una apuesta perdida (sección «Especulación y desoptimización»).

Para Ceiba, con tipos estáticos, el beneficio es menor que para JavaScript: el verificador del [capítulo 5](https://aaramirez.github.io/compiladores/05-analisis-semantico.html) ya dijo que `sin_divisor` recibe enteros. Queda lo que ningún compilador estático ve: qué función está caliente, que `p` en `filter` es siempre la misma, que una función polimórfica solo ha visto enteros.

## Niveles: intérprete, compilador base y compilador optimizador (V8, HotSpot)

Un JIT real no compila todo ni de una vez. Arranca interpretando, porque un intérprete como la [máquina de pila](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) no cuesta nada de preparar, y **cuenta**: cada función y cada ciclo tiene un contador de activaciones. Cuando un contador cruza un **umbral**, la función se declara **caliente** (*hot*) y se compila. Casi todos los sistemas tienen **niveles** (*tiers*) con compromisos distintos:

- **Intérprete**: arranca al instante, es lento y recoge el **perfil** (*profile*): clases de los argumentos, ramas tomadas, destinos de las llamadas.
- **Compilador base** (*baseline compiler*): traduce el *bytecode* casi uno a uno a código de máquina, sin optimizar. Compila muy rápido y elimina el costo del despacho del intérprete.
- **Compilador optimizador** (*optimizing compiler*): construye una representación intermedia en SSA ([capítulo 7](https://aaramirez.github.io/compiladores/07-ssa.html)), **especula** con el perfil, expande llamadas, elimina comprobaciones y asigna registros. Es lento de compilar y genera el mejor código.

*Diagrama: **Los niveles de un JIT.** Cada función empieza en el intérprete y sube de nivel cuando su contador cruza un umbral; si una apuesta del nivel optimizador falla, vuelve al intérprete (flecha roja). A la derecha, los niveles reales de V8 y de HotSpot y, abajo, los del JIT de juguete de este capítulo, que tiene dos.* ([ver el diagrama](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-diagrama-1))

En **V8**, el motor de JavaScript de Chrome y de Node.js, el intérprete Ignition y el optimizador TurboFan fueron la única vía de ejecución desde 2017 (V8 5.9); en 2021 se agregó **Sparkplug**, un compilador base, y en 2023 **Maglev**, un optimizador rápido basado en SSA que según sus autores compila unas diez veces más lento que Sparkplug y unas diez veces más rápido que TurboFan. En **HotSpot**, la máquina virtual de Java, la compilación por niveles (*tiered compilation*) existe desde Java SE 7 (*Standard Edition*, 2011): el intérprete recoge perfil y compila con C1, el compilador rápido, y solo lo más caliente llega a C2, el que optimiza a fondo.

> **En la práctica.** **Dónde vive esto.** Los motores de WebAssembly de los navegadores también usan niveles. CPython 3.13 trae, desactivado de fábrica, un JIT experimental basado en *copy-and-patch* (copiar fragmentos de código de máquina ya compilados y rellenar sus huecos; PEP 744, *Python Enhancement Proposal*, propuesta de mejora de Python). Julia compila cada función con LLVM la primera vez que se llama con ciertos tipos.

### ¿Cuándo compilar? El umbral como una renta de esquíes

Compilar cuesta; no compilar también, porque se sigue pagando la lentitud. ¿Cuánto esperar? Es el problema de la **renta de esquíes** (*ski rental*): alquilar cada día cuesta poco, comprar cuesta mucho, y no sabes cuántos días esquiarás.

Sea $a$ el costo de una activación interpretada, $b < a$ el de una compilada y $C$ el de compilar la función. Si la función se activará $N$ veces (algo que el sistema no sabe de antemano), lo mejor que se puede hacer sabiéndolo es $\mathrm{OPT}(N) = \min(aN,\; C + bN)$: compilar de entrada si $N$ es grande y no compilar nunca si es pequeño. La política del JIT es **interpretar las primeras $k = C/(a-b)$ activaciones y compilar justo antes de la siguiente**: $k$ es el punto donde lo ahorrado por activación compilada iguala el costo de compilar (el juguete compila en cuanto el contador llega a $k$, un poco antes).

**Teorema 14.2** (el umbral cuesta a lo sumo el doble del óptimo). Con $k = C/(a-b)$ entero, el costo de la política «compilar tras $k$ activaciones interpretadas» es, para todo $N$, a lo sumo $2\,\mathrm{OPT}(N)$.

**Demostración · [Teorema 14.2](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#c14-teo-umbral).** Hay dos casos. Si $N \le k$ la política nunca compila y paga $aN$; como $N \le k$ significa $a N \le C + bN$ (porque $k(a-b) = C$), eso es $\mathrm{OPT}(N)$: razón 1. Si $N > k$ la política paga $k$ activaciones interpretadas, la compilación y las $N-k$ restantes compiladas: $ak + C + b(N-k) = C + bN + (a-b)k = 2C + bN$. Como $N > k$, el óptimo es compilar desde el inicio, $\mathrm{OPT}(N) = C + bN$, y entonces

$$
\frac{2C + bN}{C + bN} \le 2 \quad\text{porque}\quad 2C + bN \le 2C + 2bN. \qquad \blacksquare
$$

∎

Con $a = 10$, $b = 1$ y $C = 90$ (en las mismas unidades), $k = 90/9 = 10$: el umbral del laboratorio. Otro umbral $j$ no trae esa garantía por construcción, y con costos distintos puede superar el 2: es el ejercicio 6.

### El JIT de juguete

El JIT de juguete de Ceiba (`jit.ts`, que el laboratorio trae copiado en JavaScript) parte de la **máquina de pila** del [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html): el mismo *bytecode* y el mismo intérprete, con un contador por función. Cada **activación** suma uno: una llamada o un salto hacia atrás en un ciclo (en V8 también cuentan los ciclos). Su **umbral es 10**, el $k$ del ejemplo. Tiene dos niveles: el intérprete y un compilador que traduce el *bytecode* de la función a **JavaScript** y lo carga con `new Function`, de modo que el motor del navegador lo compila a código de máquina por nosotros. El corazón es corto:

```
function invocar(i: number, args: Valor[]): Valor {
  const fn = funciones[i];
  if (fn.compilada) {
    const r = fn.compilada(...args);
    if (!(r instanceof Desopt)) return r;        // la guarda pasó
    fn.compilada = null; fn.contador = 0;          // desoptimizar: volver al intérprete
  }
  registrarClases(fn, args);                       // retroalimentación de tipos
  if (++fn.contador === UMBRAL && !fn.compilada) compilar(fn);
  return interpretar(fn, args);
}
```

Un límite de juguete: no hay **sustitución en la pila** (*on-stack replacement*, OSR), así que una activación que ya está dentro de un ciclo termina en el intérprete aunque la función se compile a mitad del ciclo.

## Cachés en línea y clases ocultas

En un lenguaje dinámico, `o.x` parece obligar a buscar el nombre `x` en un diccionario de `o` cada vez. Los motores evitan esa búsqueda con dos ideas. La primera es que los objetos con las mismas propiedades agregadas en el mismo orden comparten una **clase oculta** (*hidden class*, también *shape* o *map*): un descriptor que dice «aquí `x` está en el desplazamiento 0 y `y` en el 1». Cada vez que se agrega una propiedad, el objeto pasa por una **transición** a otra clase oculta; las clases forman un árbol de transiciones que se reutiliza.

```
function Punto(x, y) { this.x = x; this.y = y; }
const a = new Punto(1, 2);      // clase {}  → {x}  → {x, y}
const b = new Punto(3, 4);      // la misma clase oculta que a
const c = {}; c.y = 1; c.x = 2; // {} → {y} → {y, x}: otra clase, aunque tenga las mismas propiedades
function leerX(o) { return o.x; }
```

La segunda idea es el **caché en línea** (*inline cache*, IC, de Deutsch y Schiffman, 1984): cada sitio donde se accede a una propiedad recuerda la última clase oculta que vio y el desplazamiento correspondiente. El acceso rápido es comparar un puntero y cargar de un desplazamiento fijo, que es lo que hace un acceso a un campo en un lenguaje compilado:

```
si objeto.clase == sitio.clase_vista:   // acierto: una comparación
    valor = cargar(objeto + sitio.desplazamiento)
si no:                                   // fallo: buscar, y actualizar el caché
    ...
```

**Definición 14.3** (estados de un caché en línea). Un sitio es **monomórfico** (*monomorphic*) si vio una sola clase, **polimórfico** (*polymorphic*) si vio unas pocas (en V8, hasta cuatro) y **megamórfico** (*megamorphic*) si vio más: pasa a una búsqueda general y lenta. El estado solo avanza, y es el **perfil** que lee el optimizador: un sitio monomórfico es una apuesta barata (una guarda); uno megamórfico no se especula.

*Diagrama: **Clases ocultas y cachés en línea.** A la izquierda, el árbol de transiciones: agregar `x` y luego `y` lleva a la clase del objeto `a`, que comparte `b`; agregar `y` primero lleva a otra clase. A la derecha, un sitio `o.x` recorre los tres estados del caché según cuántas clases ve, con el costo de cada acceso.* ([ver el diagrama](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-diagrama-2))

Ceiba no necesita clases ocultas: sus tipos son estáticos y `campo xs, 1` ya conoce su desplazamiento. Pero el mecanismo sirve para la **llamada por clausura**. El sitio `llamar_clo p(x)` de `filter` puede guardar «la función de la última clausura vista». Si `p` fue siempre la de `es_primo`, el sitio es monomórfico, la llamada indirecta se vuelve directa con una comparación del índice de función, y entonces el optimizador puede **expandir en línea** `es_primo` y luego `sin_divisor` dentro de `filter` ([capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html)): la expansión que el compilador estático no se atrevió a hacer.

## JIT de trazas y JIT de métodos: LuaJIT y PyPy

Hay dos formas de decidir **qué** se compila. Un **JIT de métodos** (*method JIT*) compila una función completa, con todas sus ramas: es lo de HotSpot y de TurboFan. Un **JIT de trazas** (*tracing JIT*) observa un ciclo caliente y graba el **camino lineal** que sigue una iteración, atravesando las llamadas, sin ramas: la **traza** (*trace*). En cada rama que la traza no sigue, deja una **guarda** con una **salida lateral** (*side exit*) que vuelve al intérprete.

Para el ciclo de `sin_divisor`, la iteración típica (la que no encuentra divisor y no llega a la raíz) graba esto:

```
traza del ciclo de sin_divisor, con n y d enteros
  t1 = d * d
  guarda t1 <= n       ; si no, salida lateral: devuelve true
  t3 = n % d
  guarda t3 != 0       ; si no, salida lateral: devuelve false
  d = d + 1
  saltar al inicio
```

Una traza es código lineal: no hay fusiones de caminos, no hacen falta funciones φ salvo en el encabezado del ciclo, y optimizar es casi trivial. El costo es que un ciclo con muchas ramas parejas genera muchas trazas (la **explosión de trazas**) y el rendimiento es más difícil de predecir. La idea llegó con Dynamo (Bala, Duesterwald y Banerjia, 2000), un optimizador dinámico de código binario; la usó TraceMonkey, el motor de Firefox (Gal y colegas, 2009), y la usan **LuaJIT** de Mike Pall, cuyo «compilador de trazas» tiene optimizaciones basadas en SSA, y **PyPy**, que tiene una vuelta de tuerca: en lugar de grabar los ciclos del programa de Python, graba los ciclos del **intérprete** que lo ejecuta (la técnica se llama *meta-tracing*; Bolz y colegas, 2009), de modo que el mismo marco sirve para cualquier lenguaje que se escriba como intérprete.

*Diagrama: **Método frente a traza.** Con el grafo de flujo de `sin_divisor`, a la izquierda un JIT de métodos compila los seis bloques; a la derecha un JIT de trazas graba solo el camino caliente B1, B3, B5 como una línea recta que vuelve a su inicio, con las salidas laterales a B2 y B4 que regresan al intérprete.* ([ver el diagrama](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-diagrama-3))

El JIT de juguete es de métodos. Los ciclos de Ceiba salen de las llamadas de cola ([capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html)) y están en el *bytecode* como saltos hacia atrás: un JIT de trazas empezaría a grabar justo en uno de ellos.

## Especulación y desoptimización

El JIT apuesta. La **especulación** (*speculation*) es generar código que vale solo si algo que se observó sigue siendo cierto, y poner una **guarda** (*guard*) que lo comprueba. Si se cumple, el código especializado corre sin más comprobaciones. Si falla, hay que abandonarlo y seguir en un nivel que funcione para cualquier dato: la **desoptimización** (*deoptimization*; Hölzle, Chambers y Ungar, 1992). La guarda es un seguro: se paga siempre una comparación barata a cambio de no pagar el caso general.

El laboratorio y la práctica usan el mismo ejemplo: un argumento entero. Un entero pequeño de V8 se llama **Smi** (*small integer*) y V8 lo guarda sin reservar memoria. Si una función se optimizó viendo solo Smi y un día llega un decimal, la guarda «es un Smi» falla y V8 informa `deopt-eager, reason: not a Smi`.

*Diagrama: **El ciclo de la apuesta.** Línea de tiempo de `esta` con umbral 10: se interpreta mientras ve enteros; al llegar al umbral se compila especulando que `x` es entero (guarda a la entrada); un booleano hace fallar la guarda, se descarta el código y se vuelve al intérprete; tras otro umbral se compila de nuevo, sin especular en `x`.* ([ver el diagrama](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-diagrama-4))

En el JIT de juguete, la especulación recae sobre los argumentos. Mientras interpreta, cada función anota la clase de cada argumento (`entero`, `booleano`, `lista`, `clausura`…). Al compilar, si un parámetro vio **una sola clase** y esa clase es `entero` o `booleano`, el compilador la especula: pone una guarda a la entrada y trata ese parámetro como entero en todo el cuerpo. Con eso puede escribir `d * d > n` como JavaScript directo en lugar de llamar a la función genérica `ar('*', d, d)` y comprobar cada tipo. El resultado, para `sin_divisor` con las guardas de `n` y `d` (salida real del laboratorio):

```
function sin_divisor(v0_n, v1_d) {
  if (typeof v0_n !== 'number') return D(0);   // guarda: n es entero
  if (typeof v1_d !== 'number') return D(1);   // guarda: d es entero
  let pc = 0;
  for (;;) switch (pc) {
    case 0: { // B0 B1
      if (!((v1_d * v1_d) > v0_n)) { pc = 8; continue; }
    }
    case 6: { // B2
      return true;
    }
    case 8: { // B3
      if (!((v1_d === 0 ? fallo('Error: división por cero') : v0_n % v1_d) === 0)) { pc = 16; continue; }
    }
    case 14: { // B4
      return false;
    }
    case 16: { // B5
      v1_d = (v1_d + 1);
      if (--G.pasos < 0) fallo('Error: se agotó el límite de pasos');
      pc = 0; continue;
    }
  }
}
```

Se ven las dos guardas de entrada (`return D(0)` avisa «desoptimiza, falló la guarda 0»), las variables locales de la máquina de pila convertidas en variables de JavaScript, el `switch (pc)` que reproduce el grafo de flujo y las operaciones `*`, `>` y `+` sin intermediarios. La comprobación del divisor cero de `%` sigue ahí porque es parte del significado de Ceiba; el contador de pasos es un seguro del laboratorio contra programas que no terminan.

¿Por qué es correcto? Que el código especializado dé el mismo resultado que el intérprete, siempre que las guardas se cumplan, hay que demostrarlo.

**Teorema 14.4** (la especulación con guardas a la entrada preserva el significado). Sea $f$ una función de *bytecode*, $\kappa$ las clases esperadas en sus parámetros y $S_\kappa(f)$ el código especializado, cuya primera acción es evaluar las guardas $G_\kappa$ y devolver $\mathsf{DESOPT}$ si alguna falla. Entonces: (a) si $G_\kappa(\vec{v})$ no se cumple, $S_\kappa(f)$ devuelve $\mathsf{DESOPT}$ sin haber producido ningún efecto; (b) si se cumple, $S_\kappa(f)(\vec{v})$ produce el mismo resultado, y los mismos efectos en el mismo orden, que el intérprete sobre $f(\vec{v})$. En consecuencia, «correr el código compilado y, si devuelve $\mathsf{DESOPT}$, correr el intérprete» calcula siempre lo mismo que el intérprete solo.

**Demostración · [Teorema 14.4](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#c14-teo-guarda).** (a) es inmediato: las guardas son las primeras instrucciones y solo leen sus argumentos. Para (b), el compilador asigna a cada variable local una clase (`entero`, `booleano` o desconocida) con una regla de punto fijo: los parámetros guardados tienen la clase esperada; las constantes numéricas, las operaciones aritméticas (por el sistema de tipos del [capítulo 5](https://aaramirez.github.io/compiladores/05-analisis-semantico.html)) y las comparaciones producen enteros y booleanos; y la clase de una variable es la unión de las de **todas** las expresiones que se le asignan, desconocida si difieren. Invariante: en cada punto, toda variable de clase `entero` contiene un número y toda de clase `booleano`, un booleano. Se cumple a la entrada por las guardas y cada asignación lo conserva, porque la clase de la variable incluye la de lo asignado. Así, cada operación especializada recibe operandos de la clase supuesta: `a + b`, `a * b` y `a < b` valen lo que la función genérica `aritmetica` del intérprete, y `a === b` vale lo que `igualRT` cuando un lado es número o booleano, porque esa función solo distingue más casos entre constructores. Las demás instrucciones generan lo mismo que ejecuta el intérprete, y los valores con efectos van a temporales para conservar el orden. Por inducción sobre los pasos, ambos llegan a los mismos valores y efectos. $\blacksquare$

∎

La demostración es de la forma habitual: **un invariante que la guarda establece y que cada paso conserva**. Un motor real tiene guardas en medio de la función, y entonces la desoptimización debe reconstruir el estado del intérprete (variables, pila de operandos, punto del *bytecode* donde reanudar) a partir del código optimizado, con una tabla en cada salida de desoptimización. El juguete evita todo eso poniendo las guardas a la entrada, donde no hay nada que reconstruir.

La desoptimización es un ciclo de vida, no un final:

1. La función se interpreta, y se anotan las clases de sus argumentos.
2. Llega al umbral y se compila, especulando con una clase por parámetro.
3. Llega una clase distinta: la guarda falla, se descarta el código compilado, el contador vuelve a cero y vuelve a interpretarse; la retroalimentación ahora dice «entero o booleano».
4. Vuelve a calentarse y se compila **de nuevo**, esta vez sin especular en ese parámetro.

Los motores reales limitan las recompilaciones para no entrar en un ciclo de apuestas y derrotas.

> **Laboratorio interactivo: Un JIT de juguete para Ceiba: mira cuándo una función se vuelve caliente, se compila y se desoptimiza al cambiar el tipo de un argumento**
>
> Elige `primos.ceiba` o `esta.ceiba` (o escribe tu programa) y mueve el umbral de calor, que abre en 10. La línea de tiempo muestra una fila por función: marcas grises mientras se interpreta, azules cuando corre código compilado, un rombo verde cuando se compila y una equis roja cuando se desoptimiza. Recorre la ejecución con el deslizador o con los botones de evento, elige una función para ver el JavaScript que generó el JIT, apaga la especulación para comparar y pulsa «Medir» para ver cuánto cuesta cada camino.
>
> Con **primos.ceiba** ninguna guarda falla: Ceiba tiene tipos estáticos y `sin_divisor` siempre recibe enteros. Con **esta.ceiba** la función polimórfica `esta` ve primero enteros y el JIT especula; cuando llega un booleano, la guarda falla, el código se descarta y, tras otro umbral de activaciones, se compila de nuevo sin especular. Baja el umbral a 1 y ve cómo casi todo se compila al instante; súbelo a 60 y mira que casi nada llega a compilarse. Apaga la especulación: el código compilado es más lento (usa `ar(...)` para cada operación) pero nunca se desoptimiza. Este JIT no tiene sustitución en la pila (OSR): una activación que ya está en un ciclo termina interpretada.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-lab-1

Con **`primos.ceiba`** y umbral 10, de sus 148 activaciones el contador ve 111 (el código compilado no cuenta sus propias vueltas de ciclo): `rango` se compila en la activación 11, `sin_divisor` en la 60, `filter` en la 62 y `es_primo` en la 63. `filter` queda genérica (una clausura y una lista: no hay entero que especular). Nada se desoptimiza: Ceiba tiene tipos estáticos y `sin_divisor` solo recibe enteros. Con umbral 1 se compilan las cinco funciones desde su primera activación; con 60 no se compila ninguna, porque `sin_divisor`, la que más se activa, llega a 55.

Con **`esta.ceiba`**, `esta : 'a -> 'a list -> bool` es polimórfica: primero ve enteros y después booleanos. En la activación 17 se compila especulando `x: entero`; en la 71 llega un booleano y la guarda falla; en la 85 se compila otra vez, sin especular en `x`. El resultado es siempre `(12, 10)`, con cualquier umbral y con la especulación encendida o apagada, como dice el teorema.

El botón de medir enseña la otra lección del umbral: si el código compilado se tira después de cada ejecución, compilar **cuesta más de lo que ahorra** en un programa tan pequeño, y con el código ya compilado es mucho más rápido. En una medición con Node 24 en esta máquina, el camino que compila cada vez tardó el doble que el intérprete solo, y el del código ya compilado, cerca de una quinta parte; en tu navegador los números serán otros, pero no el orden. Es la razón de los umbrales: un JIT solo gana cuando la función se usa muchas veces.

### Práctica (en la terminal): V8 optimiza y desoptimiza una función: `--trace-opt` y `--trace-deopt`

Vas a ejecutar un programa de JavaScript cuyo argumento cambia de tipo y a leer lo que V8 avisa. Necesitas Node.js instalado (versión 22 o más reciente, que trae Maglev).

1. Guarda este programa como `caliente.js`. Es el ciclo de `sin_divisor`, que primero recibe enteros y después decimales:

```
function sinDivisor(n, d) {
  while (d * d <= n) {
    if (n % d === 0) return false;
    d = d + 1;
  }
  return true;
}

let primos = 0;
for (let n = 2; n < 200000; n++) {
  if (sinDivisor(n, 2)) primos++;
}
console.log("enteros:", primos);

// Cambio de tipo: ahora los argumentos son decimales
let decimales = 0;
for (let n = 2.5; n < 20000; n++) {
  if (sinDivisor(n, 2.5)) decimales++;
}
console.log("con decimales:", decimales);
```

2. Corre el programa con las banderas de V8 y deja solo las líneas de esa función:

```
# Windows (PowerShell)
node --trace-opt --trace-deopt caliente.js | Select-String sinDivisor

# macOS y Linux
node --trace-opt --trace-deopt caliente.js | grep sinDivisor
```

**Qué observar:** en Node 24, el avance de la función por los niveles aparece como líneas `marking … for optimization to MAGLEV … reason: hot and stable`, y más tarde `… to TURBOFAN_JS`: es el contador que cruza un umbral, dos veces, como los niveles del capítulo. Después sale una línea `bailout (kind: deopt-eager, reason: not a Smi)`: la guarda «el argumento es un entero pequeño» falló cuando llegaron decimales, y es la desoptimización de esta sección. Más adelante la función se marca otra vez, ya con la retroalimentación nueva, para MAGLEV y, según la corrida, también para TURBOFAN_JS. Las líneas de V8 y las del programa pueden mezclarse, y los mensajes cambian con la versión: en Node 24 salieron estas, sin las direcciones:

```
[marking <JSFunction sinDivisor> for optimization to MAGLEV, reason: hot and stable]
[completed compiling <JSFunction sinDivisor> (target MAGLEV)]
[marking <JSFunction sinDivisor> for optimization to TURBOFAN_JS, reason: hot and stable]
[completed compiling <JSFunction sinDivisor> (target TURBOFAN_JS)]
[completed optimizing <JSFunction sinDivisor> (target TURBOFAN_JS)]
[bailout (kind: deopt-eager, reason: not a Smi): begin. deoptimizing <JSFunction sinDivisor>, <Code TURBOFAN_JS>, opt id 3, bytecode offset 2, deopt exit 0, FP to SP delta 56]
[marking <JSFunction sinDivisor> for optimization to MAGLEV, reason: hot and stable]
[completed compiling <JSFunction sinDivisor> (target MAGLEV)]
```

## LLVM: la representación intermedia, las pasadas y los fondos para cada máquina

Un compilador que quiere generar código para x86-64, ARM, RISC-V y WebAssembly puede escribir cuatro fondos o **uno** que acepte una representación intermedia común, con cualquier número de lenguajes al frente. Es la idea del [capítulo 1](https://aaramirez.github.io/compiladores/01-que-hace-un-compilador.html) («frente, medio y fondo»), y **LLVM** es su realización más usada. Nació como un proyecto de investigación en la Universidad de Illinois (Lattner y Adve, 2004), para dar una estrategia de compilación basada en SSA a lenguajes arbitrarios, de forma estática y dinámica.

*Diagrama: **LLVM: muchos frentes, un IR, muchos fondos.** A la izquierda los frentes (clang para C y C++, rustc, Swift, Julia, el `ceibac` de este curso); en el centro el IR de LLVM y la tubería de pasadas del medio; a la derecha los fondos que generan el código de cada máquina. Abajo, los tres formatos del IR y los dos usos: compilación anticipada con `clang` y compilación en vivo con ORC.* ([ver el diagrama](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-diagrama-5))

El **IR de LLVM** (*intermediate representation*, representación intermedia) es **tipado, está en SSA y tiene infinitos registros virtuales**, y existe en tres formas equivalentes: texto legible (`.ll`), un formato binario compacto (*bitcode*, `.bc`) y estructuras en memoria. Un **módulo** tiene funciones, una función tiene **bloques básicos** y un bloque tiene instrucciones y termina en un salto o un retorno; es el grafo de flujo del [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html) con tipos. La forma SSA ([capítulo 7](https://aaramirez.github.io/compiladores/07-ssa.html)) es de fábrica: `%x = add i64 %a, %b` define `%x` una sola vez, y donde los caminos se juntan hay una `phi`.

Las **pasadas** (*passes*) del medio son de **análisis**, que calculan hechos (dominadores, bucles, a qué puede apuntar cada puntero) sin cambiar el código, o de **transformación**, que lo reescriben usándolos. La herramienta `opt` ejecuta una lista de pasadas sobre un archivo `.ll`; `-O1`, `-O2` y `-O3` son listas predefinidas del *administrador de pasadas* (*pass manager*). Las de este capítulo son las del [capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html) con su nombre real: `inline` (expansión en línea), `instcombine` (reescribe instrucciones por otras equivalentes y más simples), `simplifycfg` (simplifica el grafo de flujo) y `loop-rotate` (mueve la prueba de un ciclo al final). Después viene el **fondo** (*backend*): la selección de instrucciones ([capítulo 12](https://aaramirez.github.io/compiladores/12-seleccion-y-asignacion-de-registros.html)), la asignación de registros, la planificación y el ensamblador de cada máquina, con fondos para x86, ARM, RISC-V, WebAssembly y muchos más. Y LLVM se puede usar también en vivo: su motor JIT (**ORC**, *On-Request Compilation*) compila funciones a código de máquina dentro del propio proceso.

LLVM no trae recolector de basura propio: para los lenguajes que lo tienen ofrece *statepoints* (los puntos seguros donde se anotan las raíces) y mapas de pila (*stack maps*) con ellas de cada punto seguro, la misma información que el [capítulo 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html) lleva a mano en la pila de sombra.

## Un frente de Ceiba para LLVM: el compilador completo, del texto al ejecutable

`ceibac` agrega un último destino, `llvm.ts`: toma la **RI** del [capítulo 6](https://aaramirez.github.io/compiladores/06-representacion-intermedia.html) y escribe el IR de LLVM, con la orden `ceibac primos.ceiba --emitir llvm -O2` (solo se muestra; el `-O2` ejecuta `opt`). La traducción es casi línea por línea, porque la RI ya tiene bloques, saltos y, tras el [capítulo 7](https://aaramirez.github.io/compiladores/07-ssa.html), funciones φ:

| RI de `ceibac` | IR de LLVM |
|---|---|
| `t = a * b`, `t = a > b` | `%t = mul i64 %a, %b`, `%t = icmp sgt i64 %a, %b` |
| `si t ir B1 sino B2` | `br i1 %t, label %B1, label %B2` |
| `d1 = φ(B0: d0, B5: d2)` | `%d1 = phi i64 [ %d0, %B0 ], [ %d2, %B5 ]` |
| `x = campo xs, 0` | un `getelementptr` (calcula la dirección del campo) y un `load` |
| `t = cons x, t3` | una llamada a la función `@cons` (que pide 16 bytes a `malloc`) |
| `t = llamar f(a, b)` | `call … @f(…)` |
| `t = llamar_clo p(x)` | `load ptr` de la función de la clausura y `call` indirecto |
| `ret t` | `ret … %t` |

Una decisión de diseño separa este fondo de los dos anteriores. En WebAssembly ([capítulo 11](https://aaramirez.github.io/compiladores/11-webassembly.html)) todos los valores son palabras de 64 bits **etiquetadas** (`2n + 1`). Aquí, para que el IR se lea, los enteros son `i64` **sin etiquetar**, los booleanos `i1` y las listas y clausuras punteros (`ptr`; `null` es la lista vacía): sirve porque en `primos.ceiba` `filter` solo se usa con enteros. Un frente completo usa la representación uniforme del [capítulo 10](https://aaramirez.github.io/compiladores/10-maquina-de-pila.html) para que `filter` sirva a cualquier tipo (el ejercicio 5 escribe esa aritmética). Tampoco hay recolector: las celdas se piden a `malloc` y no se devuelven; por eso `@cons` pide 16 bytes (cabeza y cola) y no los 24 del [capítulo 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html), sin la cabecera que usa el recolector.

El IR completo de `primos.ceiba` es éste: 47 instrucciones, contando saltos y retornos, escritas a mano a partir de la RI del capítulo 6. Los bloques conservan los nombres B0, B1… de la RI, y la `phi` de `sin_divisor` es la φ del capítulo 7:

```
; primos.ceiba, versión 1.0: IR de LLVM escrito a partir de la RI de ceibac
%celda = type { i64, ptr }        ; cabeza (entero sin etiquetar) y cola (null es [])
%clausura = type { ptr }          ; campo 0: la función; es_primo no tiene variables libres

declare noalias ptr @malloc(i64)

@clo_es_primo = internal constant %clausura { ptr @es_primo }

define ptr @cons(i64 %h, ptr %t) {
  %c = call ptr @malloc(i64 16)
  store i64 %h, ptr %c
  %cola = getelementptr %celda, ptr %c, i32 0, i32 1
  store ptr %t, ptr %cola
  ret ptr %c
}

define ptr @filter(ptr %p, ptr %xs) {
B0:
  br label %B1
B1:
  %xs1 = phi ptr [ %xs, %B0 ], [ %resto, %B5 ]
  %t1 = icmp eq ptr %xs1, null
  br i1 %t1, label %B2, label %B3
B2:
  ret ptr null
B3:
  %x = load i64, ptr %xs1
  %pcola = getelementptr %celda, ptr %xs1, i32 0, i32 1
  %resto = load ptr, ptr %pcola
  %f = load ptr, ptr %p
  %t2 = call i1 %f(ptr %p, i64 %x)
  br i1 %t2, label %B4, label %B5
B4:
  %t3 = call ptr @filter(ptr %p, ptr %resto)
  %t4 = call ptr @cons(i64 %x, ptr %t3)
  ret ptr %t4
B5:
  br label %B1
}

define ptr @rango(i64 %a, i64 %b) {
B0:
  %t1 = icmp sgt i64 %a, %b
  br i1 %t1, label %B1, label %B2
B1:
  ret ptr null
B2:
  %t2 = add i64 %a, 1
  %t3 = call ptr @rango(i64 %t2, i64 %b)
  %t4 = call ptr @cons(i64 %a, ptr %t3)
  ret ptr %t4
}

define i1 @es_primo(ptr %clo, i64 %n) {
B0:
  %t1 = icmp sge i64 %n, 2
  br i1 %t1, label %B1, label %B2
B1:
  %t2 = call i1 @sin_divisor(i64 %n, i64 2)
  ret i1 %t2
B2:
  ret i1 false
}

define i1 @sin_divisor(i64 %n, i64 %d0) {
B0:
  br label %B1
B1:
  %d1 = phi i64 [ %d0, %B0 ], [ %d2, %B5 ]
  %t1 = mul i64 %d1, %d1
  %t2 = icmp sgt i64 %t1, %n
  br i1 %t2, label %B2, label %B3
B2:
  ret i1 true
B3:
  %t3 = srem i64 %n, %d1
  %t4 = icmp eq i64 %t3, 0
  br i1 %t4, label %B4, label %B5
B4:
  ret i1 false
B5:
  %d2 = add i64 %d1, 1
  br label %B1
}

define ptr @principal() {
B0:
  %t2 = call ptr @rango(i64 1, i64 30)
  %t3 = call ptr @filter(ptr @clo_es_primo, ptr %t2)
  ret ptr %t3
}
```

Dos de sus funciones, tal como las dejó `opt -O2` (versión 19.1.0, en Compiler Explorer; los atributos `#3` están en el laboratorio):

```
define noundef i1 @es_primo(ptr nocapture readnone %clo, i64 %n) #3 {
B0:
  %t1 = icmp sgt i64 %n, 1
  br i1 %t1, label %B1, label %common.ret

common.ret:                                       ; preds = %B3.i, %B1.i, %B1, %B0
  %common.ret.op = phi i1 [ false, %B0 ], [ true, %B1 ], [ %t4.not.i.not, %B1.i ], [ %t4.not.i.not, %B3.i ]
  ret i1 %common.ret.op

B1:                                               ; preds = %B0
  %t22.i = icmp ult i64 %n, 4
  br i1 %t22.i, label %common.ret, label %B3.i

B1.i:                                             ; preds = %B3.i
  %d2.i = add i64 %d13.i, 1
  %t1.i = mul i64 %d2.i, %d2.i
  %t2.i = icmp sgt i64 %t1.i, %n
  br i1 %t2.i, label %common.ret, label %B3.i

B3.i:                                             ; preds = %B1, %B1.i
  %d13.i = phi i64 [ %d2.i, %B1.i ], [ 2, %B1 ]
  %t3.i = srem i64 %n, %d13.i
  %t4.not.i.not = icmp ne i64 %t3.i, 0
  br i1 %t4.not.i.not, label %B1.i, label %common.ret
}

define noundef i1 @sin_divisor(i64 %n, i64 %d0) local_unnamed_addr #3 {
B0:
  %t11 = mul i64 %d0, %d0
  %t22 = icmp sgt i64 %t11, %n
  br i1 %t22, label %common.ret, label %B3

B1:                                               ; preds = %B3
  %d2 = add i64 %d13, 1
  %t1 = mul i64 %d2, %d2
  %t2 = icmp sgt i64 %t1, %n
  br i1 %t2, label %common.ret, label %B3

common.ret:                                       ; preds = %B1, %B3, %B0
  %t2.lcssa = phi i1 [ true, %B0 ], [ %t4.not, %B3 ], [ %t4.not, %B1 ]
  ret i1 %t2.lcssa

B3:                                               ; preds = %B0, %B1
  %d13 = phi i64 [ %d2, %B1 ], [ %d0, %B0 ]
  %t3 = srem i64 %n, %d13
  %t4.not = icmp ne i64 %t3, 0
  br i1 %t4.not, label %B1, label %common.ret
}
```

> **Laboratorio interactivo: `primos.ceiba` en IR de LLVM, con la representación antes y después de `-O2`**
>
> A la izquierda está siempre el IR que escribiste; a la derecha, el resultado de aplicarle pasadas de `opt` (todos los textos son salida real de `opt` 19.1.0 en Compiler Explorer). Mueve el deslizador desde «sin pasadas» pasando por `inline`, `instcombine`, `simplifycfg` y `loop-rotate` hasta `-O1`, `-O2` y `-O3`, y elige una función. Las líneas con fondo azul son nuevas. La tabla de abajo cuenta las instrucciones de cada función según las pasadas.
>
> Las líneas con fondo azul son instrucciones que no existían tal cual en tu IR (cambiaron de forma, de operandos o vienen de una función copiada). Elige **sin_divisor** y avanza hasta *loop-rotate*: la comparación de salida aparece antes del ciclo. Elige **es_primo** con *inline*: el cuerpo de sin_divisor está dentro, con sufijo `.i`. Mira el total: el código **crece** (47 instrucciones a 64) porque se copian funciones; el beneficio está en lo que cada copia ya no tiene que hacer. Para otras pasadas o tu propio IR, pega `primos.ll` en Compiler Explorer con el lenguaje «LLVM IR» y el compilador `opt`.
>
> Se usa en la página: https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-lab-2

Se leen cuatro cosas, todas del [capítulo 9](https://aaramirez.github.io/compiladores/09-optimizaciones.html):

- **Expansión en línea.** `cons` se copia dentro de `filter` y de `rango` (el `malloc` y los dos `store` con sufijo `.i`) y `sin_divisor` dentro de `es_primo`. Por eso el módulo **crece** de 47 a 64 instrucciones: se copian funciones, y el beneficio está en lo que cada copia ya no tiene que hacer (la llamada, el marco). `filter` y `rango`, que son recursivas, no se copian dentro de `principal`.
- **Reescritura y limpieza.** `n >= 2` pasa a `n > 1`; `getelementptr %celda, i32 0, i32 1` pasa a un desplazamiento de 8 bytes; los retornos se juntan en un bloque `common.ret` con una `phi`.
- **Rotación del ciclo.** En `sin_divisor`, la comprobación de salida `d*d > n` se copia antes del ciclo y el ciclo queda como B3 → B1 → B3. Dentro de `es_primo`, donde `d` arranca en 2, la comparación de la primera vuelta se resuelve en tiempo de compilación: `2*2 > n` es `n < 4`.
- **Atributos deducidos.** `sin_divisor` y `es_primo` quedan marcadas `memory(none)` y `norecurse`: LLVM demostró que no leen ni escriben memoria, y por eso puede moverlas, repetirlas o borrarlas.

Lo que **no** hace es igual de instructivo: la llamada `call i1 %f` de `filter` sigue siendo indirecta, porque LLVM no sabe que `p` es siempre `es_primo`, dato que solo tiene un JIT (la sección «Cachés en línea y clases ocultas»). Y `-O3` da exactamente el mismo texto que `-O2` en este programa, según `diff`.

### Práctica (en el navegador): Pasa tu IR de LLVM por `opt` en Compiler Explorer

Vas a pegar el IR de `primos.ceiba` en el Compiler Explorer público y a ver el resultado de `opt` con distintas pasadas. No hace falta instalar nada ni registrarse.

1. Abre [godbolt.org](https://godbolt.org/).
2. En el menú del lenguaje del editor de la izquierda elige **LLVM IR**.
3. Pega el IR de arriba (el bloque que empieza con `%celda = type`).
4. En el panel de la derecha elige el compilador **opt 19.1.0** (o uno más nuevo) y, en sus opciones, escribe `-O2 -S`. Después prueba `-passes=inline -S` y `-passes=inline,instcombine,simplifycfg -S`.

**Qué observar:** con `-O2 -S` debes ver el texto que muestra el laboratorio: `cons` copiada en `filter` y `rango` (nombres con `.i`), `n > 1` en lugar de `n >= 2` y los atributos `memory(none)` de `sin_divisor`. Con solo `-passes=inline` el resultado conserva casi todo tu texto y solo cambia lo copiado: cada pasada hace un trabajo pequeño, y el efecto de `-O2` viene de encadenarlas. Una versión más nueva de `opt` puede dar un texto distinto, aunque con la misma forma. Cambia a mano `%d2 = add i64 %d1, 1` por `%d2 = add i64 %d1, 2` en `sin_divisor` y mira cómo se reorganiza el ciclo.

La figura reúne el curso: el texto de Ceiba atraviesa las fases anteriores, la RI se bifurca hacia cuatro destinos (la máquina de pila, WebAssembly, RISC-V y LLVM) y el tiempo de ejecución, con el recolector y el JIT, los acompaña.

*Diagrama: **Del texto al ejecutable.** El recorrido completo de `primos.ceiba` por `ceibac`, con el capítulo donde se construye cada fase: fichas, árbol, tipos, RI, SSA, análisis y optimizaciones, y los cuatro destinos. El de LLVM sale por `opt` y `llc` (o `clang`) hasta un ejecutable, y se enlaza con un pequeño programa en C que escribe la lista; el recolector y el JIT van del lado del tiempo de ejecución.* ([ver el diagrama](https://aaramirez.github.io/compiladores/14-jit-y-llvm.html#14-diagrama-6))

Con LLVM instalado, del texto al ejecutable hay cuatro pasos (se muestran, no se instalan):

```
ceibac primos.ceiba --emitir llvm -O2 > primos.ll
clang -O2 -c primos.ll -o primos.o
clang -O2 -c ejecucion.c -o ejecucion.o
clang primos.o ejecucion.o -o primos
```

`ejecucion.c` llama a `principal`, recorre la lista que devuelve e imprime `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`; con recolección de basura incluiría el recolector del capítulo 13.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Con $a = 20$, $b = 2$ y $C = 180$, calcula el umbral $k$ de la renta de esquíes. ¿Cuánto cuesta la política con $N = k$ activaciones y cuánto el óptimo?

**Pista.** $k = C/(a-b)$. Con $N = k$ la política compila justo al final.

**Solución.** $k = 180/18 = 10$. Con $N = 10$ nunca compila y paga $aN = 200$, igual que el óptimo $\min(200,\ 200)$: razón 1. Con $N = 11$ paga $200 + 180 + 2 = 382$ contra $180 + 22 = 202$: razón $1{,}89$, la mayor de todas, porque desde ahí baja al crecer $N$.

**Ejercicio 14.2** ★☆☆. Un sitio `o.x` ve estas clases ocultas en orden: A, A, A, B, A, B, C, D, E. ¿En qué estado está después de cada acceso, suponiendo que el polimórfico admite hasta cuatro?

**Pista.** El estado depende de cuántas clases **distintas** vio hasta ese momento.

**Solución.** Monomórfico en los tres primeros (solo A); polimórfico desde la B (dos clases), y sigue polimórfico con C (tres) y D (cuatro); con E (cinco, más de cuatro) pasa a megamórfico y ya no vuelve.

**Ejercicio 14.3** ★★☆. En el laboratorio con `esta.ceiba`, deja el umbral en 10 y apaga la especulación. ¿Cambian los eventos? Explica por qué el código compilado sigue siendo correcto, y más lento, con la especulación apagada.

**Pista.** Sin especulación, ningún parámetro tiene guarda. ¿Qué operaciones usa el JavaScript generado para `x == y`?

**Solución.** Ya no hay `desopt`: sin guardas nada falla y `esta` se compila una sola vez. Es correcto porque cada operación llama a `ar(...)`, el significado del intérprete (el teorema con cero guardas); es más lento porque cada `==` hace una llamada y un `switch` en lugar de `===`.

**Ejercicio 14.4** ★★☆. Escribe el IR de LLVM de `rango` a partir de su RI (`rango(a, b)` con bloques B0, B1, B2), usando `@cons` para la celda. ¿Qué instrucción de la RI se vuelve `icmp` y cuál `call`?

**Pista**

`t1 = a > b` es una comparación con signo; `rango` no tiene `phi`, porque no hay ciclo.

**Solución**

```
define ptr @rango(i64 %a, i64 %b) {
B0:
  %t1 = icmp sgt i64 %a, %b
  br i1 %t1, label %B1, label %B2
B1:
  ret ptr null
B2:
  %t2 = add i64 %a, 1
  %t3 = call ptr @rango(i64 %t2, i64 %b)
  %t4 = call ptr @cons(i64 %a, ptr %t3)
  ret ptr %t4
}
```

`t1 = a > b` es el `icmp sgt`; `llamar rango(t2, b)` y `cons a, t3` son las dos llamadas.

**Ejercicio 14.5** ★★☆. Con enteros etiquetados (`2n + 1`), la suma es $a + b - 1$. Escribe esa suma en IR de LLVM y di por qué un `-O2` no puede quitar el `- 1`.

**Pista.** Cada valor etiquetado lleva su bit bajo en 1; sumar dos valores sumaría dos unos.

**Solución**

`%s = add i64 %a, %b` y `%r = sub i64 %s, 1` (LLVM la reescribe como `add i64 %s, -1`). El `-1` es necesario: $(2m+1) + (2n+1) = 2(m+n) + 2$ y el resultado etiquetado debe ser $2(m+n) + 1$. LLVM solo puede juntarlo con otras constantes (`a + b - 1 + 6` es `a + b + 5`), no eliminarlo, porque no conoce la representación.

**Ejercicio 14.6** ★★★. Sea $a = 10$, $b = 1$ y $C = 90$ ($k = 10$). Calcula la razón entre el costo del JIT y el óptimo con umbral $j = 20$ y $N = 21$, y con umbral $j = 5$ y $N = 6$. ¿Qué dice eso de elegir un umbral distinto de $k$?

**Pista.** La política con umbral $j$ interpreta $j$ activaciones, compila y ejecuta el resto compilado: $aj + C + b(N-j)$. El óptimo sigue siendo $\min(aN,\ C + bN)$.

**Solución.** Con $j = 20$ y $N = 21$ paga $200 + 90 + 1 = 291$ y el óptimo es $\min(210,\ 111) = 111$: razón $2{,}62$. Con $j = 5$ y $N = 6$ paga $50 + 90 + 1 = 141$ contra $\min(60,\ 96) = 60$: razón $2{,}35$. Con $k = 10$ y $N = 11$, $191$ contra $101$: $1{,}89$. Un umbral mayor espera demasiado para compilar lo que ya valía la pena; uno menor compila funciones que se usan poco. Con estos números, los umbrales de 8 a 11 aún quedan bajo 2 (de $1{,}81$ a $1{,}97$) y la pierden $j \le 7$ y $j \ge 12$; solo $k$ la garantiza siempre, sea cual sea $N$.

## La idea clave

Compilar durante la ejecución permite usar datos que ningún compilador estático tiene: qué funciones son calientes, qué tipos llegan, a qué función llama de verdad una llamada indirecta. El sistema empieza en un intérprete que cuenta y recoge un perfil, compila cuando un contador cruza un umbral (compilar a partir de C/(a−b) activaciones cuesta como máximo el doble del óptimo) y sube por niveles: un compilador base barato y un optimizador que especula. La especulación pone guardas y, si fallan, desoptimiza: se vuelve a un nivel general sin cambiar el significado, lo que se demuestra con el invariante que las guardas establecen. LLVM es la otra mitad: un IR tipado en SSA, con pasadas de análisis y de transformación y fondos para cada máquina, al que un frente como el de Ceiba entrega la RI para obtener código nativo, y que se usa también como JIT.

## Pruébate

### Pruébate

- **¿Qué datos tiene un JIT que no tiene un compilador anticipado?**
  Respuesta: Los tipos que llegan, los caminos que se recorren de verdad, qué clases o funciones están cargadas y qué constantes o máquina hay: se aprenden ejecutando.
- **¿Por qué un umbral de C/(a−b) activaciones es una buena política?**
  Respuesta: Compila cuando lo ahorrado por activación compilada iguala el costo de compilar, y nunca paga más del doble que quien supiera de antemano cuántas veces se usará la función.
- **¿Qué es una clase oculta y para qué sirve un caché en línea?**
  Respuesta: La clase oculta es el descriptor que comparten los objetos con las mismas propiedades en el mismo orden; el caché de un sitio guarda la última clase vista y su desplazamiento, y el acceso es una comparación y una carga.
- **¿Qué hace una guarda y qué pasa si falla?**
  Respuesta: Comprueba la suposición con que se especializó el código; si falla, se desoptimiza: se descarta el código compilado y se sigue en un nivel que acepta cualquier dato.
- **¿Por qué `opt -O2` no vuelve directa la llamada indirecta de `filter`?**
  Respuesta: No sabe que `p` es siempre `es_primo`; ese dato está en la ejecución, y es lo que explota un caché en línea.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué un compilador de *copy-and-patch* compila mucho más rápido que un JIT clásico y qué código sacrifica?
   Pista: busca «copy-and-patch compilation Xu Kjolstad».
2. ¿Qué es la desoptimización «perezosa» (*lazy*) de V8 frente a la «ansiosa» (*eager*)?
   Pista: busca «V8 lazy deoptimization».
3. ¿Cómo hace GraalVM un JIT a partir del árbol de sintaxis de un lenguaje?
   Pista: busca «Truffle Graal partial evaluation».
4. ¿Qué es *profile-guided optimization* (PGO) y en qué se parece a un JIT?
   Pista: busca «clang profile guided optimization».
5. ¿Qué es *MLIR* y por qué se creó si LLVM IR ya existía?
   Pista: busca «MLIR multi-level intermediate representation».

## Para saber más

### Para saber más

- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html) · la definición del IR de LLVM, instrucción por instrucción, en inglés
- [Kaleidoscope: implementar un lenguaje con LLVM](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html) · el tutorial oficial de un frente completo hasta el JIT, en inglés
- [LLVM: A Compilation Framework for Lifelong Program Analysis & Transformation](https://llvm.org/pubs/2004-01-30-CGO-LLVM.pdf) · el artículo de Lattner y Adve (2004), en inglés
- [Maglev: el JIT optimizador más rápido de V8](https://v8.dev/blog/maglev) · cómo se agregó un nivel entre Sparkplug y TurboFan, en inglés
- [Fundamentos de los motores de JavaScript: formas y cachés en línea](https://mathiasbynens.be/notes/shapes-ics) · clases ocultas e IC explicados con ejemplos, en inglés
- [Maps (Hidden Classes) in V8](https://v8.dev/docs/hidden-classes) · cómo construye V8 sus clases ocultas, en inglés
- [PEP 744: compilación JIT en CPython](https://peps.python.org/pep-0744/) · el JIT experimental de copiar y parchear, en inglés
- [LuaJIT](https://luajit.org/luajit.html) · el compilador de trazas de Mike Pall, en inglés
- [Compiler Explorer](https://godbolt.org/) · la herramienta de las prácticas, con opt y LLVM IR, en inglés
