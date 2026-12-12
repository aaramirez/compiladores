---
titulo: "Optimizaciones: de la propagación de constantes a la expansión en línea"
curso: "Compiladores"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/compiladores/09-optimizaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
