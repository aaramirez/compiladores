---
titulo: "Tabla de contenido"
curso: "Compiladores"
url: https://aaramirez.github.io/compiladores/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
