---
titulo: "Probabilidad: densidad y distribución"
curso: "Mate para ML"
posicion: "Módulo 09 de 17"
url: https://aaramirez.github.io/mate/09-probabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Probabilidad: densidad y distribución

*Variables aleatorias, la función de masa, la función de densidad, la función de distribución acumulada, la normal, la probabilidad condicional y el teorema de Bayes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/09-probabilidad.html.

## Probabilidad: una razón entre 0 y 1

Un modelo nunca está seguro. Cuando una red dice «es un gato», en realidad dice «es un gato con probabilidad 0.92». La probabilidad es una [razón](https://aaramirez.github.io/mate/01-aritmetica.html) entre 0 (imposible) y 1 (seguro): casos favorables entre casos posibles.

La estadística resume datos con pocos números. Con los datos [2, 4, 4, 4, 5, 5, 7, 9]:

### Media (*mean*)

x̄ = 40 / 8 = 5

El centro de los datos: suma entre cantidad. La barra de x̄ se lee «promedio de x».

### Varianza (*variance*)

(9+1+1+1+0+0+4+16) / 8 = 4

Promedio de las distancias al cuadrado a la media.

### Desviación estándar (*standard deviation*)

σ = √4 = 2

La raíz de la varianza (σ es la letra griega sigma): qué tan dispersos están, en las mismas unidades que los datos.

## Variables aleatorias: discretas y continuas

Una **variable aleatoria** (*random variable*) X es un número que sale de un experimento: lo que marca un dado, la estatura de una persona, los segundos hasta el próximo clic. Hay dos tipos, y cada uno se describe con una función distinta:

**Discreta**: toma valores separados que se pueden contar (1, 2, 3…). Cada valor tiene su propia probabilidad, y la función que las reúne es la **función de masa** (PMF, *probability mass function*, función de masa de probabilidad): p(k) = P(X = k). Las probabilidades de todos los valores suman 1.

**Continua**: puede tomar cualquier valor de un intervalo (1.7231… metros). Aquí la probabilidad de un valor *exacto* es 0, y hace falta una idea nueva: la densidad.

> **Laboratorio interactivo: Función de masa: la suma de varios dados**
>
> Con un dado todas las caras valen lo mismo. Al sumar más dados aparece una campana: es el **teorema central del límite** (*central limit theorem*), que dice que la suma de muchas variables aleatorias independientes tiende a esa forma, y explica por qué la distribución normal está en todas partes.

### Práctica (en la terminal): Lanza 36 000 pares de dados

Simula dados en Python y mira aparecer la función de masa de la suma.

1. Abre una terminal (PowerShell en Windows, Terminal en macOS o Linux) y entra a Python: escribe el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/).
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import random
   from collections import Counter
   sumas = Counter(random.randint(1, 6) + random.randint(1, 6) for _ in range(36000))
   sorted(sumas.items())
   # (suma, veces): el 7 sale unas 6000 veces
   sumas[7] / 36000
   # cerca de 6/36 ≈ 0.167
   ```
3. Ahora suma cinco dados:
   
   ```
   sumas = Counter(sum(random.randint(1, 6) for _ in range(5)) for _ in range(36000))
   sorted(sumas.items())
   ```

**Qué observar:** con dos dados el 7 sale unas 6 veces más que el 2 o el 12, como predice el conteo de casos. Con cinco dados los conteos suben y bajan en forma de campana alrededor de 17 y 18: es el teorema central del límite del laboratorio.

## La función de densidad (PDF, *probability density function*)

Imagina que mides la estatura de miles de personas y haces un histograma. Si en vez de contar personas pones en cada barra la **proporción de datos dividida entre el ancho de la barra**, el área de cada barra es la fracción de datos que cae en ella, y el área total es 1.

Ahora usa más datos y barras más angostas. Los bordes de las barras se suavizan hasta formar una curva: esa curva es la **función de densidad** f(x). Mueve los controles y mírala aparecer.

> **Laboratorio interactivo: Del histograma a la densidad**

Formalmente, la densidad es el [límite](https://aaramirez.github.io/mate/06-limites.html) de una [razón](https://aaramirez.github.io/mate/01-aritmetica.html): la probabilidad de caer en un tramo pequeño dividida entre el ancho del tramo, cuando ese ancho se va a cero.

f

(

x

) = lím_Δx→0 P(

x

<

X

<

x

+ Δ

x

) / Δ

x

«probabilidad por unidad de x»

### La altura no es probabilidad

f(x) puede valer más de 1

Mide qué tan concentrada está la probabilidad alrededor de x. Mira la uniforme en [0, 0.5]: vale 2.

### El área sí lo es

P(a < X < b) = ∫ₐᵇ f(x) dx

Para obtener una probabilidad hay que [integrar](https://aaramirez.github.io/mate/08-integrales.html): sumar el área bajo la curva.

### El área total es 1

∫ f(x) dx = 1

Algún valor tiene que salir. Por eso 2 × 0.5 = 1 en la uniforme.

### Un punto exacto vale 0

P(X = 1.70000…) = 0

Una tira de ancho 0 tiene área 0. Que sea 0 no significa que sea imposible.

## La función de distribución acumulada (CDF, *cumulative distribution function*)

La **función de distribución** F(x) responde: ¿qué probabilidad hay de obtener un valor **menor o igual** que x? Es el área acumulada bajo la densidad, desde la izquierda hasta x.

F

(

x

) = P(

X

≤

x

) = ∫_−∞^x

f

(

t

)

dt

y, al revés,

f

(

x

) =

F

′(

x

)

Las dos funciones describen lo mismo desde dos ángulos, conectadas por el [teorema fundamental](https://aaramirez.github.io/mate/08-integrales.html): la distribución es la integral de la densidad, y la densidad es la derivada (la pendiente) de la distribución. Donde la densidad es alta, la distribución sube rápido.

> **Laboratorio interactivo: Densidad y distribución, lado a lado**

### Siempre sube

de 0 a 1

Al avanzar solo se acumula más área, nunca menos.

### Probabilidad de un tramo

P(a < X ≤ b) = F(b) − F(a)

Resta de dos áreas acumuladas. Así lo calculan las librerías.

### Una nota de vocabulario

«distribución»

En el día a día se dice «la distribución normal» para hablar del modelo completo. En rigor, «función de distribución» es F(x), la acumulada.

## La distribución normal

La campana de Gauss es la densidad más famosa. Se define con dos números: la media μ (dónde está el centro) y la desviación σ (qué tan ancha es). Elige un tramo y mira su probabilidad.

> **Laboratorio interactivo: La probabilidad es un área**
>
> El área se calcula de dos formas: con una suma de Riemann de 400 tiras y con F(b) − F(a). Con μ ± σ siempre da cerca de 68%, con μ ± 2σ cerca de 95% y con μ ± 3σ cerca de 99.7%. Normalizar con **z = (x − μ) / σ** lleva cualquier campana a μ = 0 y σ = 1.

### Práctica (en la terminal): La normal en la biblioteca estándar

Calcula áreas bajo la campana con `statistics.NormalDist`, sin instalar nada.

1. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   from statistics import NormalDist, mean, pstdev
   datos = [2, 4, 4, 4, 5, 5, 7, 9]
   mean(datos), pstdev(datos)
   # (5, 2.0): la media y la σ del módulo
   N = NormalDist(mu=170, sigma=10)
   N.cdf(180) - N.cdf(160)
   # 0.6827: el 68 %
   1 - N.cdf(190)
   # 0.0228
   N.zscore(185)
   # 1.5
   NormalDist(0, 0.1).pdf(0)
   # 3.99: más que 1
   ```

**Qué observar:** las librerías calculan la probabilidad de un tramo como F(b) − F(a). Arriba de 190 cm queda el 2.28 %: la regla 68-95-99.7 dio 2.5 % porque redondea. Y una densidad angosta vale 3.99 en su centro: la altura no es una probabilidad.

## Probabilidad condicional: preguntar dentro de un mundo más pequeño

Toda probabilidad se calcula **dentro de un espacio**: el conjunto Ω de todo lo que puede pasar. Con dos dados, Ω tiene 36 resultados y cada uno vale 1/36. Ahora alguien mira los dados y te da una pista: «la suma es 8». De golpe, 31 de los 36 resultados dejan de ser posibles. Tu universo se achicó a los 5 resultados que suman 8, y ahora las preguntas se hacen ahí dentro.

Eso es la **probabilidad condicional** (*conditional probability*). P(A | B) se lee «la probabilidad de A **dado** B» y significa: **suponiendo que B ya pasó**, ¿qué fracción de B es también A?

P(A | B) = P(A ∩ B) / P(B) = casos de A dentro de B / casos de B

La fórmula hace dos cosas. **Recorta**: de A solo cuenta la parte que cae dentro de B (A ∩ B). Y **cambia el punto de vista**: divide entre P(B) para que B pase a valer 1, el 100 % del nuevo universo. Antes medías contra todo Ω; ahora mides contra B.

> **Laboratorio interactivo: Dos dados: elige la pista y la pregunta**
>
> Cada casilla es un resultado (dado 1, dado 2). Las casillas apagadas quedaron fuera del universo por la pista. Las marcadas con color cumplen la pregunta.

### El orden importa

P(A | B) ≠ P(B | A)

Casi todos los que tienen gripe tosen, pero pocos de los que tosen tienen gripe. Son dos preguntas hechas en universos distintos: el de los enfermos y el de los que tosen.

### Independencia

P(A | B) = P(A)

Si la pista no cambia la respuesta, A y B son independientes. Saber que el primer dado es par no dice nada del segundo.

### Regla del producto

P(A ∩ B) = P(B) · P(A | B)

Despejando la definición. Encadenada muchas veces, es como un [modelo de lenguaje](https://aaramirez.github.io/mate/15-llm.html) (el que predice la siguiente palabra) calcula la probabilidad de una frase: palabra por palabra, cada una dado lo anterior.

> **Laboratorio interactivo: Cambiar el punto de vista: la parte se vuelve el todo**

### Práctica (en el navegador): Pelotas que caen en dos estantes

Mira la probabilidad condicional como un cambio de punto de vista, con una animación.

1. Abre [Conditional probability, Explained Visually](https://setosa.io/ev/conditional-probability/) (en inglés).
2. Las pelotas que tocan el estante rojo cumplen A y las que tocan el azul cumplen B. Arrastra y estira los estantes para cambiar cuánto se cruzan.
3. En «perspective» cambia entre «world», «P(B|A)» y «P(A|B)».

**Qué observar:** con «P(A|B)» solo quedan las pelotas que tocaron el estante azul: B pasa a ser el universo completo, igual que la pista de los dados. Si separas los estantes hasta que no se crucen, P(A|B) cae a 0.

## Teorema de Bayes: pasar de un punto de vista al otro

El laboratorio de arriba ya es el teorema de Bayes. Los datos suelen venir desde un punto de vista: «el 60 % del spam dice "gratis"», que es P(gratis | spam), medido dentro del universo del spam. Pero la pregunta útil se hace desde el otro: «este correo dice "gratis", ¿es spam?», P(spam | gratis), medida dentro del universo de los que dicen «gratis».

Las dos miradas comparten la misma intersección, los correos spam que dicen «gratis»: P(spam ∩ gratis) = P(gratis | spam)·P(spam) = P(spam | gratis)·P(gratis). Despejando sale Bayes:

P(spam | gratis) = P(gratis | spam) · P(spam) / P(gratis) = (0.6 · 0.2) / (0.6 · 0.2 + 0.05 · 0.8) = 0.12 / 0.16 = 0.75

En palabras: de cada 1000 correos, 200 son spam y 120 de ellos dicen «gratis». De los 800 normales, 40 dicen «gratis». En el universo de los que dicen «gratis» hay 160 correos, y 120 son spam: 120 / 160 = 75 %. P(spam) = 0.2 es la creencia **antes** de leer el correo (probabilidad **a priori**, *prior*) y 0.75 la creencia **después** de ver la evidencia (probabilidad **a posteriori**, *posterior*).

## Repaso del módulo

> **Dónde aparece en ML.** Un clasificador entrega una distribución discreta: las salidas de **softmax**, la función que convierte puntajes en probabilidades que suman 1 ([módulo 13](https://aaramirez.github.io/mate/13-neurona.html)). Los modelos generativos, que crean datos nuevos, aprenden densidades de imágenes o sonidos; los **modelos de difusión** (*diffusion models*), por ejemplo, generan una imagen quitando ruido paso a paso. Los pesos de una red se inicializan con muestras de una normal o una uniforme (`torch.randn`, la función de la librería PyTorch que saca números de una normal con μ = 0 y σ = 1). La **verosimilitud** (*likelihood*) y la **entropía cruzada** (*cross-entropy*, la pérdida que mide qué tan lejos está la distribución predicha de la correcta; [módulo 13](https://aaramirez.github.io/mate/13-neurona.html)) se calculan con densidades y funciones de masa. Los datos se estandarizan con media y desviación: `StandardScaler`, de la librería scikit-learn, aplica z = (x − μ) / σ a cada columna. Y **Naive Bayes** (Bayes ingenuo), un clasificador que supone independientes las palabras o rasgos, clasifica con el teorema de Bayes ([módulo 12](https://aaramirez.github.io/mate/12-modelos.html)).

### Pruébate

- **¿Probabilidad de sacar 5 o más con un dado?**
  Respuesta: 2 casos favorables (5 y 6) / 6 posibles = 1/3 ≈ 0.333
- **¿Puede una función de densidad valer 3 en algún punto?**
  Respuesta: Sí. La uniforme en [0, 1/3] vale 3 en todo el tramo; su área es 3 × 1/3 = 1.
- **Si F(2) = 0.8 y F(1) = 0.5, ¿cuánto vale P(1 < X ≤ 2)?**
  Respuesta: F(2) − F(1) = 0.8 − 0.5 = 0.3
- **Con μ = 170 cm y σ = 10 cm, ¿cuál es el valor z de 185 cm?**
  Respuesta: z = (185 − 170) / 10 = 1.5

### Para investigar

1. ¿Qué condiciones necesita el teorema central del límite? ¿Existe alguna distribución para la que falle?Pista: busca «distribución de Cauchy teorema central del límite».
2. ¿Por qué aparece π en la fórmula de la densidad normal, si la campana no tiene nada de círculo?Pista: busca «integral de Gauss» o mira el video de 3Blue1Brown de este módulo.
3. El módulo divide la varianza entre n. ¿Por qué muchas calculadoras dividen entre n − 1?Pista: busca «corrección de Bessel» y compara `statistics.pvariance` con `statistics.variance`.
4. ¿Quién fue Thomas Bayes? ¿Publicó él su teorema?Pista: busca «Thomas Bayes Richard Price 1763 Laplace».
5. El recuadro de ML nombra la verosimilitud. ¿En qué se diferencia de la probabilidad?Pista: busca «probabilidad vs verosimilitud».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Why "probability of 0" does not mean "impossible"](https://www.youtube.com/watch?v=ZA4JkHKZM50)La función de densidad: por qué un valor exacto tiene probabilidad 0 y el área sí es probabilidad.
- [Binomial distributions | Probabilities of probabilities](https://www.youtube.com/watch?v=8idr1WZ1A7Q)Una distribución discreta en acción, paso a paso.
- [But what is the Central Limit Theorem?](https://www.youtube.com/watch?v=zeJD6dqJ5lo)Por qué al sumar dados aparece una campana.
- [Why π is in the normal distribution](https://www.youtube.com/watch?v=cy8r7WSuT1I)De dónde sale la fórmula de la densidad normal.
- [Bayes theorem, the geometry of changing beliefs](https://www.youtube.com/watch?v=HZGCoVF3YvM)Bayes con áreas, sin memorizar fórmulas.

### Para saber más

- [StatQuest · distribución normal](https://www.youtube.com/@statquest/search?query=normal%20distribution) · EN
- [StatQuest · probabilidad vs. verosimilitud](https://www.youtube.com/@statquest/search?query=probability%20vs%20likelihood) · EN
- [julioprofe · función de densidad](https://www.youtube.com/@julioprofe/search?query=funci%C3%B3n%20de%20densidad)
- [Khan Academy Español · densidad de probabilidad](https://www.youtube.com/results?search_query=khan+academy+espa%C3%B1ol+funci%C3%B3n+de+densidad+de+probabilidad)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Contar casos**

Se lanza un dado. Calcula P(par), P(mayor o igual que 5) y P(par y mayor o igual que 5).

**Ver la solución paso a paso**

1. Hay 6 resultados igual de probables: 1, 2, 3, 4, 5 y 6.
2. Par: {2, 4, 6} son 3 casos, así que 3/6 = 0.5.
3. Mayor o igual que 5: {5, 6} son 2 casos, así que 2/6 = 1/3 ≈ 0.33.
4. Las dos cosas a la vez: solo el {6}, así que 1/6 ≈ 0.17.

Resultado: 0.5, 1/3 y 1/6.

2

**Densidad y distribución de una uniforme**

X es uniforme entre 0 y 10. Escribe su densidad f(x) y su distribución F(x). Calcula P(2 ≤ X ≤ 5) y P(X = 4).

**Ver la solución paso a paso**

1. La densidad es constante y el área total debe ser 1: altura · 10 = 1, así que
   
   f
   
   (
   
   x
   
   ) = 1/10.
2. La distribución acumula el área desde 0:
   
   F
   
   (
   
   x
   
   ) =
   
   x
   
   /10, para
   
   x
   
   entre 0 y 10.
3. Probabilidad del intervalo:
   
   P
   
   (2 ≤
   
   X
   
   ≤ 5) =
   
   F
   
   (5) −
   
   F
   
   (2) = 0.5 − 0.2 = 0.3
4. Un valor exacto es una tira de ancho 0, y su área es 0. Por eso
   
   P
   
   (
   
   X
   
   = 4) = 0, aunque 4 sea perfectamente posible.

Resultado: f(x) = 0.1, F(x) = x/10, P(2 ≤ X ≤ 5) = 0.3 y P(X = 4) = 0.

3

**La regla 68-95-99.7**

La estatura de un grupo es normal con media μ = 170 cm y desviación σ = 10 cm. ¿Qué porcentaje mide entre 160 y 180 cm? ¿Qué porcentaje mide más de 190 cm?

**Ver la solución paso a paso**

1. 160 y 180 están a una σ de la media (170 ± 10). Entre μ − σ y μ + σ cae cerca del 68 %.
2. 190 está a dos σ (170 + 2·10). Entre μ − 2σ y μ + 2σ cae cerca del 95 %, así que fuera queda el 5 %.
3. La campana es simétrica: la mitad de ese 5 % está arriba y la otra mitad abajo.
   
   5 % / 2 = 2.5 %

Resultado: cerca del 68 % mide entre 160 y 180 cm, y cerca del 2.5 % mide más de 190 cm.

En ML: así se detectan valores atípicos. Un dato a más de 2 o 3 desviaciones de la media es sospechoso.

4

**Condicional: preguntar en un mundo más pequeño**

Se lanzan dos dados. ¿Cuál es la probabilidad de que la suma sea 8? ¿Y si ya sabes que el primer dado salió par?

**Ver la solución paso a paso**

1. Sin información hay 36 resultados. Suman 8: (2,6), (3,5), (4,4), (5,3) y (6,2), que son 5 casos.
   
   P
   
   (suma = 8) = 5/36 ≈ 0.139.
2. Saber que el primero es par **restringe el espacio**: solo quedan las filas 2, 4 y 6, es decir 3 · 6 = 18 resultados. Ese es el mundo nuevo.
3. Dentro de ese mundo, los que suman 8 son (2,6), (4,4) y (6,2): 3 casos.
   
   P
   
   (suma = 8 | primero par) = 3/18 = 1/6 ≈ 0.167
4. Con la fórmula se llega a lo mismo:
   
   P
   
   (
   
   A
   
   ∩
   
   B
   
   ) /
   
   P
   
   (
   
   B
   
   ) = (3/36) / (18/36) = 3/18. Dividir entre
   
   P
   
   (
   
   B
   
   ) es reescalar el mundo pequeño para que vuelva a sumar 1.

Resultado: 5/36 ≈ 0.139 sin información y 1/6 ≈ 0.167 sabiendo que el primero es par.

5

**Bayes en un filtro de spam**

El 20 % de los correos es spam. La palabra «gratis» aparece en el 60 % del spam y en el 5 % de los correos normales. Si un correo dice «gratis», ¿qué probabilidad hay de que sea spam?

**Ver la solución paso a paso**

1. Imagina 1000 correos: 200 son spam y 800 son normales.
2. Con «gratis»: 60 % de 200 = 120 de spam y 5 % de 800 = 40 normales.
3. Cambia el punto de vista: ahora el mundo son solo los 120 + 40 = 160 correos que dicen «gratis». De ellos, 120 son spam.
   
   P
   
   (spam | gratis) = 120 / 160 = 0.75
4. Con la fórmula de Bayes: (0.6 · 0.2) / (0.6 · 0.2 + 0.05 · 0.8) = 0.12 / 0.16 = 0.75.

Resultado: 75 %. La palabra sube la sospecha del 20 % al 75 %.

En ML: esta es la cuenta de Naive Bayes. Repite el mismo paso con cada palabra del correo ([módulo 12](https://aaramirez.github.io/mate/12-modelos.html)).
