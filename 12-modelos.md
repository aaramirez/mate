---
titulo: "Los modelos clásicos de Machine Learning"
curso: "Mate para ML"
posicion: "Módulo 12 de 17"
url: https://aaramirez.github.io/mate/12-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los modelos clásicos de Machine Learning

*Regresión logística, k vecinos, árboles, k-means, Naive Bayes, SVM y ensambles. Cada uno es una forma de función, una medida del error y una manera de reducirlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/12-modelos.html.

## Todos los modelos siguen la misma receta

Hay decenas de algoritmos de *Machine Learning* (aprendizaje automático: programas que aprenden de los datos en lugar de seguir reglas escritas a mano) con nombres intimidantes, pero casi todos se construyen con los mismos tres ingredientes. Si los identificas, cualquier modelo nuevo deja de ser una caja negra:

1. **Una forma de función.** Qué tipo de máquina vamos a usar: una recta, una curva en S, un árbol de preguntas, una lista de ejemplos guardados.
2. **Una medida del error** (la **función de pérdida**, *loss function*). Un número que dice qué tan mal lo está haciendo el modelo con los datos de entrenamiento.
3. **Una forma de reducir ese error.** Descenso del gradiente, buscar el mejor corte, mover promedios… Entrenar es exactamente esto.

### Regresión (*regression*)

predice un número

¿Cuánto costará esta casa? ¿Cuántas ventas habrá el lunes?

### Clasificación (*classification*)

predice una categoría

¿Este correo es spam? ¿El cliente se dará de baja? ¿Es un gato o un perro?

### Agrupamiento (*clustering*)

sin respuestas correctas

No hay **etiquetas** (*labels*, la respuesta correcta de cada ejemplo): el modelo descubre por sí solo qué datos se parecen entre sí.

Los dos primeros son **aprendizaje supervisado** (*supervised learning*): aprendemos de ejemplos que ya traen la respuesta. El tercero es **no supervisado** (*unsupervised learning*). Recorramos los modelos más importantes, cada uno con su idea, su fórmula mínima y lo que aprende.

## Regresión logística (*logistic regression*): una recta que da probabilidades

**La idea en una frase:** calcular un puntaje como en la regresión lineal y aplastarlo con la **sigmoide** σ (*sigmoid*, la curva en S del [módulo 03](https://aaramirez.github.io/mate/03-funciones.html)) para que salga una probabilidad entre 0 y 1.

z

=

w

₁

x

₁ +

w

₂

x

₂ +

b

→

p

= σ(

z

) = 1 / (1 + e^−z)

Si p > 0.5 decimos «sí»; si no, «no». El punto donde p = 0.5 es justo donde z = 0, así que la **frontera de decisión** (*decision boundary*) es la recta w₁x₁ + w₂x₂ + b = 0: de un lado todo es «sí» y del otro todo es «no». Los **pesos** (*weights*) w₁ y w₂ inclinan esa recta y el **sesgo** (*bias*) b, un número fijo que se suma al puntaje, la desplaza.

**Qué minimiza:** la **entropía cruzada** (*cross-entropy*), que castiga dar poca probabilidad a la respuesta correcta. Para un ejemplo cuya respuesta real es y (1 o 0):

pérdida = −[

y

·ln(

p

) + (1 −

y

)·ln(1 −

p

) ]

### Acierta con seguridad

y = 1, p = 0.95 → 0.05

Castigo casi nulo.

### Duda

y = 1, p = 0.5 → 0.69

Castigo moderado: «no sé».

### Se equivoca muy seguro

y = 1, p = 0.01 → 4.6

El logaritmo dispara el castigo. Equivocarse con confianza sale carísimo.

Los pesos w y b se ajustan con [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html). Y el gradiente sale sorprendentemente simple: (p − y)·x, es decir, «cuánto me equivoqué» por «cuánto pesaba esa entrada». **Ejemplo cotidiano:** un filtro de spam que suma puntos por cada palabra sospechosa y convierte el total en una probabilidad.

Una neurona con sigmoide es exactamente una regresión logística. Una red neuronal es muchas de ellas apiladas ([módulo 13](https://aaramirez.github.io/mate/13-neurona.html)).

> **Laboratorio interactivo: Mueve la frontera y mira la probabilidad**
>
> El fondo se colorea con p = σ(z): más intenso donde el modelo está más seguro y casi blanco junto a la frontera. Las líneas punteadas marcan p = 0.1 y p = 0.9. Los puntos con un anillo están mal clasificados. Toca el gráfico para medir p en un punto, y pulsa «Entrenar» para ver cómo el descenso del gradiente baja la entropía cruzada.

## k vecinos más cercanos: dime con quién andas

**La idea en una frase:** para clasificar un punto nuevo, mira los k ejemplos más parecidos y haz que voten. En inglés se llama *k-nearest neighbors* (k-NN).

«Parecido» significa «cerca», y la cercanía se mide con la distancia euclídea (*Euclidean distance*), el teorema de Pitágoras aplicado a [vectores](https://aaramirez.github.io/mate/04-vectores.html):

d

(**a**, **b**) = √[ (

a

₁ −

b

₁)² + (

a

₂ −

b

₂)² + … ]

**Qué aprende:** nada. Solo guarda los datos y hace todo el trabajo al predecir. Por eso es fácil de entender, pero lento con millones de ejemplos. **Ejemplo cotidiano:** recomendar una película porque les gustó a las cinco personas con gustos más parecidos a los tuyos.

> **Laboratorio interactivo: Vota con tus vecinos**
>
> Toca o arrastra sobre el gráfico para mover el punto nuevo. Pinta las regiones y compara k = 1, que dibuja islas alrededor de cada punto raro, con k = 21, que suaviza tanto que empieza a ignorar los detalles.

### Práctica (en la terminal): k vecinos en cinco líneas

Clasifica el punto del ejercicio 2 contando votos en Python.

1. Abre una terminal (PowerShell en Windows, Terminal en macOS o Linux) y entra a Python: escribe el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/). Necesitas Python 3.8 o más reciente.
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver. Después de la línea del `for`, pulsa Enter dos veces.
   
   ```
   import math
   from collections import Counter
   A = [(1, 1), (2, 4), (0, 3)]
   B = [(3, 2), (4, 4), (5, 2)]
   vecinos = sorted([(math.dist(p, (2, 2)), 'A') for p in A] + [(math.dist(p, (2, 2)), 'B') for p in B])
   vecinos
   # (distancia, clase), del más cercano al más lejano
   for k in [1, 3, 5]: print(k, Counter(c for d, c in vecinos[:k]).most_common(1))
   ```

**Qué observar:** sale B con k = 1 y A con k = 3 y 5, como en el ejercicio 2. Fíjate en que no hubo entrenamiento: el «modelo» es la lista de puntos y todo el trabajo ocurre al predecir.

## Árboles de decisión (*decision trees*): veinte preguntas con los datos

**La idea en una frase:** partir los datos con preguntas de sí o no («¿x₁ ≤ 5?») elegidas para que cada grupo quede lo más «puro» posible.

Para elegir la mejor pregunta hace falta medir el desorden de un grupo. La medida más usada es la **impureza de Gini** (*Gini impurity*), donde pᵢ es la proporción de cada clase en el grupo. La otra opción es la **entropía** (*entropy*), que mide cuánta sorpresa hay, en promedio, al sacar un dato al azar del grupo: 0 si todos son de la misma clase y 1 (con dos clases) si están mitad y mitad.

Gini = 1 − Σ

p

ᵢ² · Entropía = −Σ

p

ᵢ·log₂(

p

ᵢ)

### Grupo puro

10 A y 0 B → Gini = 0

No queda nada que separar.

### Mitad y mitad

5 A y 5 B → Gini = 0.5

El máximo desorden con dos clases.

### Ganancia (*gain*)

Gini antes − Gini después

El «después» es el promedio de los dos lados, pesado por cuántos datos tiene cada uno.

**Qué aprende:** las preguntas y sus umbrales. Prueba todos los cortes posibles, se queda con el de mayor ganancia y repite dentro de cada lado. **Ejemplo cotidiano:** un médico que pregunta «¿hay fiebre?», luego «¿hace más de tres días?», y así hasta un diagnóstico.

> **Laboratorio interactivo: Busca el corte con más ganancia**

### Práctica (en el navegador): Un árbol de decisión que crece mientras lees

Mira cómo un árbol elige preguntas para separar casas de Nueva York y de San Francisco.

1. Abre [Una introducción visual al machine learning](https://r2d3.us/una-introduccion-visual-al-machine-learning-1/), de R2D3 (en español).
2. Baja despacio con la rueda del ratón. Cada pantalla agrega una pregunta al árbol.
3. Al final, mira cómo cambia la precisión con los datos de entrenamiento y con los de prueba.

**Qué observar:** cada corte es un umbral sobre una variable, como «elevación > 73 m», elegido para que los grupos queden lo más puros posible. Un árbol que crece hasta acertar todo en entrenamiento falla más con datos nuevos: es el sobreajuste del módulo 11.

## k-means (k medias): agrupar sin respuestas

**La idea en una frase:** elegir k centros (o centroides, *centroids*) al azar y repetir dos pasos, asignar y mover, hasta que nada cambie.

1. **Asignar:** cada punto se une al centro más cercano.
2. **Mover:** cada centro se muda al promedio de sus puntos.

**Qué minimiza:** la **inercia** (*inertia*), la suma de las distancias al cuadrado de cada punto a su centro. Cada uno de los dos pasos solo puede bajarla o dejarla igual, así que el algoritmo siempre termina. Eso sí, puede quedarse en una solución mediocre si los centros empezaron mal; por eso en la práctica se corre varias veces.

inercia = Σ ‖**x** − **μ**_c(x)‖²**μ**_c(x) es el centro del grupo del punto **x**, y ‖ ‖ la longitud de un vector

**Ejemplo cotidiano:** segmentar clientes por cuánto compran y cada cuánto, sin decirle al modelo qué segmentos existen.

> **Laboratorio interactivo: k-means en acción**

### Práctica (en el navegador): k-means paso a paso

Ejecuta tú mismo los dos pasos de k-means sobre distintos tipos de datos.

1. Abre [Visualizing K-Means Clustering](https://www.naftaliharris.com/blog/visualizing-k-means-clustering/) (en inglés).
2. Elige cómo poner los centros iniciales (por ejemplo «Randomly») y un tipo de datos, como «Gaussian Mixture».
3. Agrega centros haciendo clic, pulsa «Go!» y alterna «Reassign Points» y «Update Centroids» hasta que nada cambie.
4. Repite con los datos «Smiley» o «Packed Circles».

**Qué observar:** «Reassign Points» es el paso asignar y «Update Centroids» es el paso mover. Con nubes redondas k-means acierta; con la cara sonriente corta los grupos de forma extraña, porque solo sabe medir distancias a un centro.

## Naive Bayes (Bayes ingenuo): sumar evidencias

**La idea en una frase:** usar el [teorema de Bayes](https://aaramirez.github.io/mate/09-probabilidad.html) y suponer, con «ingenuidad», que cada pista es independiente de las demás.

P(clase | pistas) ∝ P(clase) · P(pista₁ | clase) · P(pista₂ | clase) · …

**Qué aprende:** solo cuenta frecuencias en los datos. **Ejemplo:** el 40 % de los correos son spam. La palabra «gratis» aparece en el 30 % del spam y en el 2 % del correo normal. Llega un correo con «gratis»:

|  | P(clase) | P(«gratis» \| clase) | Producto | Normalizado |
|---|---|---|---|---|
| Spam | 0.40 | 0.30 | 0.120 | **0.91** |
| Normal | 0.60 | 0.02 | 0.012 | 0.09 |

Se multiplica, y luego se divide por la suma (0.132) para que todo sume 1: 91 % de probabilidad de spam. Con más palabras se agregan más factores. Como multiplicar muchas probabilidades pequeñas da números diminutos, en la práctica se suman sus [logaritmos](https://aaramirez.github.io/mate/03-funciones.html).

## Máquinas de soporte vectorial (SVM, *support vector machines*): la calle más ancha

**La idea en una frase:** entre todas las rectas que separan dos clases, elegir la que deja la «calle» más ancha entre ellas.

ancho de la calle = 2 / ‖**w**‖ → minimizar ‖**w**‖² con todos los puntos del lado correcto

La frontera es la misma recta **w**·**x** + b = 0 que en la regresión logística. Lo que cambia es el criterio: aquí importa el **margen** (*margin*), el ancho de la calle. Solo los puntos que tocan el borde de la calle, los **vectores de soporte** (*support vectors*), definen la solución; los demás podrían moverse sin cambiar nada. Con el **truco del kernel** (*kernel trick*; *kernel* significa «núcleo» y aquí es una función que mide la similitud entre dos puntos), una SVM puede trazar fronteras curvas: mide la similitud de los puntos como si vivieran en un espacio con más dimensiones, donde sí se pueden separar con un plano.

**Ejemplo cotidiano:** trazar la línea entre dos barrios dejando la mayor distancia posible a las casas de ambos lados.

> **Laboratorio interactivo: Busca la calle más ancha**
>
> Para cada inclinación, el laboratorio pone la calle lo más ancha posible sin dejar puntos adentro: sus bordes (punteados) tocan el punto más cercano de cada clase. Esos puntos son los vectores de soporte. Si mueves cualquier otro punto sin cruzar un borde, la calle no cambia. En la fórmula, los bordes son **w**·**x** + b = 1 y **w**·**x** + b = −1, y por eso el ancho es 2 / ‖**w**‖.

## Ensambles (*ensembles*): la sabiduría de muchos modelos

### Random forest (bosque aleatorio)

ŷ = promedio de T árboles

Cientos de árboles, cada uno entrenado con una muestra al azar de los datos y de las variables. Cada árbol se equivoca distinto y al promediarlos los errores se cancelan. Es como preguntar a muchas personas en lugar de a una.

### Boosting (refuerzo)

F_nuevo = F_anterior + η · h

Árboles en fila: cada uno nuevo, h, aprende a corregir los errores (residuos) que dejaron los anteriores, y se suma con un paso pequeño η. Es descenso del gradiente, pero sumando árboles en lugar de mover pesos. XGBoost y LightGBM, dos librerías gratuitas muy usadas en competencias de datos, son de esta familia.

Con datos en tabla (filas y columnas, como una hoja de cálculo), el boosting suele ser el modelo más preciso. Las redes neuronales dominan con imágenes, audio y texto.

## Resumen

| Modelo | Tipo | Qué aprende | Qué minimiza o busca |
|---|---|---|---|
| Regresión lineal | Regresión | Pesos **w** y sesgo b de una recta | Error cuadrático medio |
| Regresión logística | Clasificación | Pesos de una frontera recta | Entropía cruzada |
| k vecinos | Ambos | Nada: guarda los datos | Nada; vota entre los k más cercanos |
| Árbol de decisión | Ambos | Preguntas y umbrales | Impureza (Gini o entropía) en cada corte |
| k-means | Agrupamiento | Posición de k centros | Inercia |
| Naive Bayes | Clasificación | Frecuencias de cada pista por clase | Nada: cuenta y aplica Bayes |
| SVM | Clasificación | Frontera y vectores de soporte | ‖**w**‖², para maximizar el margen |
| Random forest / boosting | Ambos | Muchos árboles | La pérdida del problema, árbol por árbol |
| Red neuronal | Ambos | Millones de pesos en capas | Entropía cruzada o error cuadrático |

> **En la práctica.** Empieza siempre por un modelo simple, como una regresión lineal o logística, que sirva de **línea base** (*baseline*): el resultado mínimo que cualquier modelo más complejo debe superar. Luego prueba un árbol o un ensamble. Con `scikit-learn`, la librería de Python más usada para estos modelos, todos estos modelos se usan igual: `modelo.fit(X, y)` para entrenar y `modelo.predict(X_nuevo)` para predecir. Lo que cambia por dentro es la matemática de esta página.

### Pruébate

- **Un grupo tiene 8 de la clase A y 2 de la clase B. ¿Cuál es su Gini?**
  Respuesta: 1 − (0.8² + 0.2²) = 1 − (0.64 + 0.04) = 0.32
- **Con p = σ(z), ¿qué valor de z está justo sobre la frontera de decisión?**
  Respuesta: z = 0, porque σ(0) = 0.5.
- **¿Por qué k-means siempre termina?**
  Respuesta: Porque asignar y mover nunca suben la inercia, y hay un número finito de formas de repartir los puntos entre los centros.
- **¿Qué modelo no hace nada al entrenar?**
  Respuesta: k vecinos: solo guarda los datos y calcula distancias al predecir.

### Para investigar

1. El módulo nombra el truco del kernel. ¿Qué es el kernel gaussiano (RBF) y en cuántas dimensiones «vive» de forma implícita?Pista: busca «kernel RBF dimensión infinita».
2. ¿Por qué Naive Bayes funciona bien aunque su suposición de independencia casi nunca se cumple?Pista: busca «why naive Bayes works independence assumption».
3. k-means puede quedarse en una solución mediocre. ¿Qué es k-means++ y cómo elige los centros iniciales?Pista: busca «k-means++ inicialización».
4. Si nadie te dice cuántos grupos hay, ¿cómo eliges k en k-means?Pista: busca «método del codo» y «coeficiente de silueta».
5. El random forest entrena cada árbol con una muestra al azar. ¿Qué es el «bagging» y de dónde sale su nombre? ¿Quién propuso el random forest?Pista: busca «bootstrap aggregating Breiman».

### Para saber más

- [StatQuest · regresión logística](https://www.youtube.com/@statquest/search?query=logistic%20regression) · EN
- [StatQuest · árboles de decisión](https://www.youtube.com/@statquest/search?query=decision%20trees) · EN
- [StatQuest · k-means](https://www.youtube.com/@statquest/search?query=k-means%20clustering) · EN
- [StatQuest · Naive Bayes](https://www.youtube.com/@statquest/search?query=naive%20bayes) · EN
- [StatQuest · SVM](https://www.youtube.com/@statquest/search?query=support%20vector%20machines) · EN
- [StatQuest · gradient boosting](https://www.youtube.com/@statquest/search?query=gradient%20boost) · EN
- [Dot CSV · machine learning](https://www.youtube.com/@DotCSV/search?query=machine%20learning)
- [Ringa Tech · machine learning](https://www.youtube.com/@RingaTech/search?query=machine%20learning)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Regresión logística: probabilidad, pérdida y un paso**

Un modelo tiene w₁ = 2, w₂ = −1 y b = −1. Llega el ejemplo x = (1, 0.5), cuya respuesta real es y = 1. Calcula p, la entropía cruzada y el nuevo w₁ tras un paso con η = 0.5. Usa e^−0.5 ≈ 0.607.

**Ver la solución paso a paso**

1. Puntaje:
   
   z
   
   = 2·1 + (−1)·0.5 − 1 = 2 − 0.5 − 1 = 0.5
2. Sigmoide:
   
   p
   
   = 1 / (1 + 0.607) = 1 / 1.607 ≈ 0.62. Como
   
   p
   
   > 0.5, el modelo dice «sí».
3. Pérdida con
   
   y
   
   = 1: −ln(0.6225) ≈ 0.47. Si la respuesta real fuera
   
   y
   
   = 0 sería −ln(0.38) ≈ 0.97.
4. Gradiente para
   
   w
   
   ₁: (
   
   p
   
   −
   
   y
   
   )·
   
   x
   
   ₁ = (0.62 − 1)·1 = −0.38.
5. Paso:
   
   w
   
   ₁ ← 2 − 0.5·(−0.38) = 2 + 0.19 = 2.19.

Resultado: p ≈ 0.62 · pérdida ≈ 0.47 · w₁ sube a ≈ 2.19.

En ML: el peso sube porque el modelo acertó con poca seguridad; el siguiente intento dará una probabilidad más alta a este ejemplo.

2

**k vecinos: cambiar k cambia la respuesta**

Clase A: (1, 1), (2, 4), (0, 3). Clase B: (3, 2), (4, 4), (5, 2). Clasifica el punto nuevo (2, 2) con k = 1, k = 3 y k = 5.

**Ver la solución paso a paso**

1. Distancias desde (2, 2) con
   
   d
   
   = √[(Δ
   
   x
   
   )² + (Δ
   
   y
   
   )²]:
   
   B (3, 2): √(1 + 0) = 1 · A (1, 1): √(1 + 1) ≈ 1.41 · A (2, 4): √(0 + 4) = 2
   
   A (0, 3): √(4 + 1) ≈ 2.24 · B (4, 4): √(4 + 4) ≈ 2.83 · B (5, 2): √(9 + 0) = 3
2. k
   
   = 1: el más cercano es B.
3. k
   
   = 3: B, A, A → gana A por 2 a 1.
4. k
   
   = 5: B, A, A, A, B → gana A por 3 a 2.

Resultado: k = 1 → B · k = 3 → A · k = 5 → A.

En ML: k es un **hiperparámetro** (*hyperparameter*): un valor que eliges tú antes de entrenar, en lugar de aprenderlo de los datos. Un k pequeño se deja llevar por un solo vecino; uno grande suaviza la decisión.

3

**Árbol de decisión: elegir el mejor corte con Gini**

Un nodo tiene 10 datos: 6 A y 4 B. El corte 1 deja 4 A + 0 B a la izquierda y 2 A + 4 B a la derecha. El corte 2 deja 3 A + 1 B a la izquierda y 3 A + 3 B a la derecha. ¿Cuál tiene más ganancia?

**Ver la solución paso a paso**

1. Gini antes: 1 − (0.6² + 0.4²) = 1 − (0.36 + 0.16) = 0.48.
2. Corte 1. Izquierda pura: Gini = 0. Derecha: 1 − [(2/6)² + (4/6)²] = 1 − 5/9 ≈ 0.444. Promedio pesado por tamaño:
   
   0.4·0 + 0.6·0.444 ≈ 0.267 → ganancia = 0.48 − 0.267 ≈ 0.213
3. Corte 2. Izquierda: 1 − [(3/4)² + (1/4)²] = 1 − 10/16 = 0.375. Derecha (mitad y mitad): 0.5. Promedio pesado:
   
   0.4·0.375 + 0.6·0.5 = 0.15 + 0.30 = 0.45 → ganancia = 0.48 − 0.45 = 0.03

Resultado: gana el corte 1, con ganancia ≈ 0.21 contra 0.03.

En ML: el árbol repite esta cuenta con todos los umbrales posibles de cada variable y se queda con el mejor, como en el laboratorio.

4

**k-means hasta que nada cambie**

Datos en una recta: 1, 2, 3, 8, 9, 12. Con k = 2 y centros iniciales 2 y 3, haz los pasos «asignar» y «mover» hasta converger. Calcula la inercia final.

**Ver la solución paso a paso**

1. Asignar (centros 2 y 3): {1, 2} van con el 2; {3, 8, 9, 12} van con el 3.
2. Mover:
   
   c
   
   ₁ = (1 + 2)/2 = 1.5 y
   
   c
   
   ₂ = (3 + 8 + 9 + 12)/4 = 32/4 = 8.
3. Asignar otra vez: el 3 está a 1.5 de
   
   c
   
   ₁ y a 5 de
   
   c
   
   ₂, así que cambia de grupo. Grupos: {1, 2, 3} y {8, 9, 12}.
4. Mover:
   
   c
   
   ₁ = 6/3 = 2 y
   
   c
   
   ₂ = 29/3 ≈ 9.67. Al asignar de nuevo nadie cambia: convergió.
5. Inercia: (1 − 2)² + 0 + (3 − 2)² = 2 en el primer grupo; (8 − 9.67)² + (9 − 9.67)² + (12 − 9.67)² ≈ 2.78 + 0.44 + 5.44 = 8.67 en el segundo.
   
   inercia ≈ 2 + 8.67 = 10.67

Resultado: centros 2 y 9.67, grupos {1, 2, 3} y {8, 9, 12}, inercia ≈ 10.67.

En ML: con los centros iniciales, la inercia era (1 + 0 + 0 + 25 + 36 + 81) = 143. Cada paso la bajó, como promete el algoritmo.

5

**Naive Bayes con dos palabras**

Como en el ejemplo del módulo, P(spam) = 0.4 y «gratis» aparece en el 30 % del spam y en el 2 % del correo normal. Además, «reunión» aparece en el 5 % del spam y en el 20 % del normal. Llega un correo con las dos palabras. ¿Qué probabilidad tiene de ser spam?

**Ver la solución paso a paso**

1. Spam: 0.4 · 0.30 · 0.05 = 0.006.
2. Normal: 0.6 · 0.02 · 0.20 = 0.0024.
3. Normalizar dividiendo entre la suma 0.006 + 0.0024 = 0.0084:
   
   P(spam | pistas) = 0.006 / 0.0084 ≈ 0.71

Resultado: ≈ 71 % spam (con solo «gratis» era 91 %).

En ML: cada palabra multiplica por su propia evidencia; «reunión» empuja hacia «normal» y baja la probabilidad de spam. Es Bayes del [módulo 09](https://aaramirez.github.io/mate/09-probabilidad.html) aplicado pista por pista.
