---
titulo: "Recolección de basura"
curso: "Compiladores"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
