---
titulo: "Compilación JIT y LLVM"
curso: "Compiladores"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/compiladores/14-jit-y-llvm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
