---
titulo: "Análisis semántico: tablas de símbolos y tipos"
curso: "Compiladores"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/compiladores/05-analisis-semantico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
