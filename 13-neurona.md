---
titulo: "La neurona y la red: todo junto"
curso: "Mate para ML"
posicion: "Módulo 13 de 17"
url: https://aaramirez.github.io/mate/13-neurona.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La neurona y la red: todo junto

*Una neurona es un producto punto, una suma y una función. Muchas neuronas forman una red, y la red aprende con el mismo ciclo de siempre: predecir, medir el error, retroceder con la regla de la cadena y ajustar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/13-neurona.html.

## Una neurona: producto punto, suma y activación

Ahora tienes todas las piezas. Una neurona hace un **producto punto** entre sus pesos y la entrada, le **suma** un sesgo (*bias*, un número que mueve el resultado) y pasa el resultado por una **función** de activación (*activation function*, la que decide cuánto «se enciende» la neurona):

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

→ ŷ = σ(

z

)

El laboratorio trae tres funciones de activación. La **sigmoide** (*sigmoid*, σ) aplasta z entre 0 y 1. La **tangente hiperbólica** (tanh) lo aplasta entre −1 y 1. **ReLU** (*Rectified Linear Unit*, unidad lineal rectificada) deja pasar z si es positivo y da 0 si es negativo: ReLU(z) = máx(0, z).

> **Laboratorio interactivo: Ajusta los pesos para separar los puntos**
>
> La neurona dice «azul» cuando z > 0 y «rojo» cuando z < 0. La línea es la frontera de decisión (*decision boundary*): donde z = 0. Mueve w₁, w₂ y b hasta acertar los 12 puntos.

### De una neurona a una red

Varias neuronas en paralelo forman una **capa** (*layer*): sus pesos se apilan en una **matriz** **W**. Varias capas en fila forman una **red**: una cadena de funciones. Una red pequeña para clasificar en 2 clases se escribe así:

**h** = ReLU(**W**₁**x** + **b**₁) → ŷ = softmax(**W**₂**h** + **b**₂)

### Softmax: de puntajes a probabilidades

La última capa produce puntajes sueltos (*logits*). Softmax los vuelve probabilidades que suman 1: aplica e^z a cada uno y divide entre el total.

softmax(

z

ᵢ) =

e

^zᵢ / Σⱼ

e

^zⱼ

> **Laboratorio interactivo: ¿Qué ve el clasificador en la foto?**

### ¿Qué tan mal le fue? La función de pérdida

Para clasificar se usa la **entropía cruzada** (*cross-entropy*):−ln(probabilidad que el modelo le dio a la respuesta correcta). Castiga poco a un modelo seguro y acertado, y muchísimo a uno seguro y equivocado.

| Probabilidad dada a la clase correcta | Pérdida −ln(p) | Lectura |
|---|---|---|
| 0.90 | 0.105 | Bien: casi no hay nada que corregir |
| 0.50 | 0.693 | Indeciso |
| 0.10 | 2.303 | Mal: hay que ajustar bastante |
| 0.01 | 4.605 | Muy mal: seguro y equivocado |

### El ciclo de entrenamiento

1. **Propagación hacia adelante** (*forward pass*). Los datos atraviesan la red: matrices, sumas y activaciones (módulos 03, 04 y 05).
2. **Calcular la pérdida.** Comparar ŷ con la respuesta real usando el MSE (*Mean Squared Error*, error cuadrático medio) o la entropía cruzada (módulos 02 y 09).
3. **Retropropagación** (*backpropagation*). Aplicar la regla de la cadena desde la pérdida hacia atrás para obtener el gradiente de cada peso (módulo 07).
4. **Actualizar.** Mover cada peso un paso: w ← w − η · ∂L/∂w (módulo 10).
5. **Repetir** con más datos, miles de veces, hasta que la pérdida deje de bajar.

### Práctica (en el navegador): Entrena una red en TensorFlow Playground

Arma y entrena una red neuronal pequeña sin escribir código.

1. Abre [TensorFlow Playground](https://playground.tensorflow.org/).
2. En «Data», elige los datos en círculo (el primero). Quita todas las capas ocultas con el botón − de «Hidden layers».
3. Pulsa ▶ y mira la pérdida («Test loss») durante unos segundos.
4. Pausa, agrega una capa oculta con 4 neuronas y cambia «Activation» a ReLU. Pulsa ▶ otra vez.
5. Prueba con «Learning rate» en 3 y luego en 0.0001.

**Qué observar:** sin capas ocultas la red es una sola neurona y solo puede trazar una frontera recta: nunca separa el círculo. Con una capa de neuronas ReLU la frontera se dobla y la pérdida baja. Con una tasa de aprendizaje enorme la pérdida salta; con una diminuta casi no se mueve, como en el módulo 10.

### Práctica (en la terminal): Softmax y entropía cruzada a mano

Calcula las probabilidades y la pérdida del ejercicio 3 con Python.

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
   import math
   z = [2, 1, 0]
   # puntajes: gato, perro, pájaro
   ex = [math.exp(v) for v in z]
   p = [v / sum(ex) for v in ex]
   [round(v, 3) for v in p]
   # [0.665, 0.245, 0.09]
   sum(p)
   # 1.0
   -math.log(p[1])
   # 1.41: la respuesta era «perro»
   -math.log(p[0])
   # 0.41: si hubiera sido «gato»
   ```
3. Cambia los puntajes a `z = [5, 1, 0]` y repite las líneas.

**Qué observar:** softmax siempre da números positivos que suman 1. Con `[5, 1, 0]` el modelo queda casi seguro de «gato»: si la respuesta era «perro», la pérdida sube a más de 4. Equivocarse con confianza sale caro.

### Práctica (en el navegador): Tu propio clasificador con Teachable Machine

Entrena en el navegador una red que reconoce imágenes y mira sus probabilidades en vivo.

1. Abre [Teachable Machine](https://teachablemachine.withgoogle.com/train/image) y elige el modelo de imagen estándar. No pide cuenta.
2. En «Class 1» graba unas 30 fotos con la cámara mostrando tu mano abierta. En «Class 2», tu puño. Si no tienes cámara, sube imágenes.
3. Pulsa «Train Model» y espera.
4. En la vista previa, cambia entre mano y puño frente a la cámara.

**Qué observar:** las barras de la vista previa son la salida de un softmax: siempre suman 100 %. Cuando muestras algo a medio camino, las dos barras se reparten la probabilidad. Las fotos se procesan en tu navegador.

> **Dónde aparece en ML.** Este ciclo es el mismo para una regresión logística, una red de visión o un modelo de lenguaje. Cambian el tamaño de las matrices y la forma de la red, no la matemática.

### Pruébate

- **Una capa recibe 4 entradas y tiene 3 neuronas. ¿Cuántos parámetros aprende?**
  Respuesta: W de 3 × 4 = 12 pesos + 3 sesgos = 15 parámetros
- **Si los tres puntajes de softmax son iguales, ¿qué probabilidad da a cada clase?**
  Respuesta: 1/3 ≈ 0.333 cada una (eᶻ es igual para todas)

### Para investigar

1. ¿Quiénes propusieron la primera neurona artificial, en 1943, y cómo era?Pista: busca «neurona de McCulloch y Pitts».
2. ¿Por qué una red sin funciones de activación, con las capas que sea, equivale a una sola capa lineal?Pista: busca «composición de funciones lineales redes sin activación».
3. ¿Qué dice el teorema de aproximación universal sobre lo que puede aprender una red con una sola capa oculta?Pista: busca «teorema de aproximación universal Cybenko».
4. ¿Por qué los pesos de una red se inician al azar y no todos en 0?Pista: busca «inicialización de pesos simetría Xavier He».
5. ¿Qué son una época, un lote (batch) y una iteración en el ciclo de entrenamiento?Pista: busca «época lote iteración diferencia».
6. ¿Quiénes popularizaron backpropagation con un artículo de 1986?Pista: busca «Rumelhart Hinton Williams 1986».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [But what is a neural network? (Deep learning, cap. 1)](https://www.youtube.com/watch?v=aircAruvnKk)Neuronas, pesos, sesgos y capas como matrices.
- [Backpropagation, intuitively (cap. 3)](https://www.youtube.com/watch?v=Ilg3gGewQ5U)Cómo el error viaja hacia atrás por la red.
- [Backpropagation calculus (cap. 4)](https://www.youtube.com/watch?v=tIeHLnjs5U8)La regla de la cadena aplicada a una red, con las derivadas escritas.

### Para saber más

- [Ringa Tech · redes neuronales](https://www.youtube.com/@RingaTech/search?query=red%20neuronal)
- [Dot CSV · ¿qué es una red neuronal?](https://www.youtube.com/@DotCSV/search?query=red%20neuronal)
- [StatQuest · Neural Networks](https://www.youtube.com/@statquest/search?query=neural%20networks) · EN
- [Andrej Karpathy · backprop desde cero](https://www.youtube.com/@AndrejKarpathy/search?query=micrograd) · EN · avanzado

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Una neurona hacia adelante**

Una neurona tiene w₁ = 0.5, w₂ = −1 y b = 0.5. La entrada es x = (2, 1). Calcula z y la salida con sigmoide, tanh y ReLU. ¿Qué clase predice? Usa e^−0.5 ≈ 0.607.

**Ver la solución paso a paso**

1. Producto punto más sesgo:
   
   z
   
   = 0.5·2 + (−1)·1 + 0.5 = 1 − 1 + 0.5 = 0.5
2. Sigmoide: 1 / (1 + 0.607) ≈ 0.62.
3. tanh(0.5) ≈ 0.46. ReLU(0.5) = máx(0, 0.5) = 0.5.
4. Como
   
   z
   
   > 0, el punto queda del lado «azul» de la frontera
   
   w
   
   ₁
   
   x
   
   ₁ +
   
   w
   
   ₂
   
   x
   
   ₂ +
   
   b
   
   = 0.

Resultado: z = 0.5 · σ ≈ 0.62 · tanh ≈ 0.46 · ReLU = 0.5 · clase azul.

2

**Contar parámetros**

Una red recibe 3 entradas, tiene una capa oculta de 4 neuronas y una salida de 2 clases. ¿Cuántos parámetros aprende?

**Ver la solución paso a paso**

1. Capa oculta: **W**₁ es de 4 × 3 = 12 pesos, más 4 sesgos = 16.
2. Capa de salida: **W**₂ es de 2 × 4 = 8 pesos, más 2 sesgos = 10.
3. Total: 16 + 10 = 26.

Resultado: 26 parámetros.

En ML: un LLM (*Large Language Model*, modelo de lenguaje grande) hace la misma cuenta con matrices de miles por miles, y por eso llega a miles de millones de parámetros.

3

**Softmax y entropía cruzada**

El clasificador de la foto da los puntajes «gato» = 2, «perro» = 1, «pájaro» = 0. La respuesta correcta es «perro». Calcula las probabilidades y la pérdida. Usa e² ≈ 7.389 y e ≈ 2.718.

**Ver la solución paso a paso**

1. Exponenciales:
   
   e
   
   ² ≈ 7.389,
   
   e
   
   ¹ ≈ 2.718,
   
   e
   
   ⁰ = 1. Total ≈ 11.107.
2. Dividir entre el total:
   
   gato ≈ 0.665 · perro ≈ 0.245 · pájaro ≈ 0.090
   
   Suman 1.
3. Pérdida: −ln(0.245) ≈ 1.41.

Resultado: probabilidades 0.665 / 0.245 / 0.090 y pérdida ≈ 1.41.

En ML: si la respuesta fuera «gato», la pérdida sería −ln(0.665) ≈ 0.41. La pérdida es grande porque el modelo apostó por la clase equivocada.

4

**Una red pequeña con matrices**

Calcula **h** = ReLU(**W**₁**x** + **b**₁) y ŷ = softmax(**W**₂**h**) con **x** = [1, 2], **W**₁ = [[1, 0], [−1, 1]], **b**₁ = [0, −2] y **W**₂ = [[2, 1], [0, 1]]. ¿Qué pérdida tiene si la clase correcta es la primera?

**Ver la solución paso a paso**

1. Cada fila de **W**₁ hace un producto punto con **x** ([módulo 05](https://aaramirez.github.io/mate/05-matrices.html)):
   
   **W**₁**x** = [1·1 + 0·2, −1·1 + 1·2] = [1, 1]
2. Sumar el sesgo: [1 + 0, 1 − 2] = [1, −1]. ReLU apaga lo negativo: **h** = [1, 0].
3. Salida: **W**₂**h** = [2·1 + 1·0, 0·1 + 1·0] = [2, 0].
4. Softmax:
   
   e
   
   ² ≈ 7.389 y
   
   e
   
   ⁰ = 1, total 8.389.
   
   ŷ ≈ [0.881, 0.119]
5. Pérdida con la clase 1 correcta: −ln(0.881) ≈ 0.13.

Resultado: h = [1, 0] · ŷ ≈ [0.88, 0.12] · pérdida ≈ 0.13.

En ML: la segunda neurona oculta quedó apagada (ReLU dio 0). Sus pesos de salida no influyen en esta predicción y no reciben gradiente en este ejemplo.

5

**Un paso de backpropagation**

Usa la neurona del ejercicio 1 (con sigmoide y ŷ ≈ 0.6225), pero ahora la respuesta real es y = 0, es decir, rojo. Con entropía cruzada, la regla de la cadena da ∂L/∂z = ŷ − y. Calcula el gradiente de cada parámetro, da un paso con η = 0.5 y comprueba que la pérdida baja.

**Ver la solución paso a paso**

1. La cadena completa ([módulo 07](https://aaramirez.github.io/mate/07-derivadas.html)): ∂
   
   L
   
   /∂ŷ = 1/(1 − ŷ) ≈ 2.649 y σ′(
   
   z
   
   ) = ŷ(1 − ŷ) ≈ 0.235. Su producto es ≈ 0.6225 = ŷ −
   
   y
   
   .
2. Como
   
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
   
   , se tiene ∂
   
   z
   
   /∂
   
   w
   
   ₁ =
   
   x
   
   ₁ = 2, ∂
   
   z
   
   /∂
   
   w
   
   ₂ =
   
   x
   
   ₂ = 1 y ∂
   
   z
   
   /∂
   
   b
   
   = 1.
   
   ∂
   
   L
   
   /∂
   
   w
   
   ₁ ≈ 1.245 · ∂
   
   L
   
   /∂
   
   w
   
   ₂ ≈ 0.6225 · ∂
   
   L
   
   /∂
   
   b
   
   ≈ 0.6225
3. Paso con η = 0.5:
   
   w
   
   ₁ ≈ 0.5 − 0.6225 = −0.12;
   
   w
   
   ₂ ≈ −1 − 0.31 = −1.31;
   
   b
   
   ≈ 0.5 − 0.31 = 0.19.
4. Nuevo puntaje:
   
   z
   
   ≈ −0.12·2 − 1.31·1 + 0.19 ≈ −1.37, así que ŷ = σ(−1.37) ≈ 0.20.
5. Pérdida antes: −ln(1 − 0.6225) ≈ 0.97. Después: −ln(1 − 0.20) ≈ 0.23.

Resultado: gradiente ≈ (1.245, 0.6225, 0.6225); la pérdida baja de 0.97 a 0.23 y ahora el punto se clasifica rojo.

En ML: este es el ciclo completo (adelante, pérdida, atrás, actualizar) que una red repite millones de veces.
