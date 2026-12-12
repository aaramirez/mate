---
titulo: "Regresión: el error y cómo se reduce"
curso: "Mate para ML"
posicion: "Módulo 11 de 17"
url: https://aaramirez.github.io/mate/11-regresion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Regresión: el error y cómo se reduce

*Cómo se mide qué tan equivocado está un modelo, cómo el entrenamiento baja ese error paso a paso y por qué el error que importa es el de los datos nuevos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/11-regresion.html.

## Qué es el error de una predicción

Una regresión predice un número: el precio de una casa, la nota de un examen, la demanda de mañana. El modelo más simple es una recta, ŷ = m·x + b (la viste en el [módulo 03](https://aaramirez.github.io/mate/03-funciones.html)). Para saber si la recta es buena, comparamos lo que predice con lo que pasó de verdad.

Para cada dato, el **residuo** (*residual*) o error es la distancia vertical entre el punto real y la recta:

e

ᵢ =

y

ᵢ − ŷᵢ (real menos predicho)

Si e es positivo, el modelo se quedó corto; si es negativo, se pasó. Ahora hay que resumir todos los errores en **un solo número**, para poder decir «esta recta es mejor que aquella». Sumarlos tal cual no sirve: un error de +5 y otro de −5 se cancelan y parecería que el modelo es perfecto. Hay dos arreglos:

### MAE (*mean absolute error*): error absoluto medio

MAE = (1/n) Σ |yᵢ − ŷᵢ|

El promedio de los errores sin signo. Se lee fácil: «en promedio me equivoco por 1.2 puntos».

### MSE (*mean squared error*): error cuadrático medio

MSE = (1/n) Σ (yᵢ − ŷᵢ)²

Eleva cada error al cuadrado: castiga mucho más los errores grandes. Es suave, así que se puede derivar; por eso es la pérdida favorita para entrenar.

### RMSE (*root mean squared error*): raíz del error cuadrático medio

RMSE = √MSE

Deshace el cuadrado para volver a las unidades originales (puntos, dólares, metros).

### R²: coeficiente de determinación (*coefficient of determination*)

R² = 1 − MSE / Var(y)

Var(y) es la varianza de los datos reales ([módulo 09](https://aaramirez.github.io/mate/09-probabilidad.html)). Compara tu modelo con el más tonto posible: predecir siempre el promedio. R² = 1 es perfecto y R² = 0 no mejora nada.

> **Laboratorio interactivo: Ajusta la recta a mano y mira los cuadrados**
>
> Cada cuadrado tiene de lado el error de ese punto: su área es el error al cuadrado. El MSE es el área promedio. Mover la recta para que la suma de áreas sea mínima es exactamente el método de **mínimos cuadrados** (*least squares*).

### Práctica (en el navegador): Mínimos cuadrados en Desmos

Pídele a Desmos la mejor recta para los datos de los ejercicios.

1. Abre [Desmos](https://www.desmos.com/calculator).
2. Pulsa el botón **+** de arriba a la izquierda y elige «tabla». Escribe los puntos (1, 2), (2, 4) y (3, 5) en las columnas
   
   x
   
   ₁ e
   
   y
   
   ₁.
3. En una fila nueva escribe `y_1 ~ m x_1 + b`. La tilde `~` le pide a Desmos un ajuste por mínimos cuadrados.
4. Agrega un cuarto punto lejos de la recta, por ejemplo (4, 1).

**Qué observar:** Desmos muestra m = 1.5, b ≈ 0.667 y R² ≈ 0.964, los números del ejercicio 3. Con el punto (4, 1) la pendiente pasa de 1.5 a −0.2 (la recta casi se aplana, con b = 3.5) y R² cae a 0.02: el MSE eleva al cuadrado los errores grandes, así que un solo dato raro pesa muchísimo.

## Cómo disminuye el error: el entrenamiento

Para cada pareja (m, b) hay un MSE. Si dibujamos el MSE de todas las parejas posibles, obtenemos una **superficie de error** con forma de cuenco: el fondo del cuenco es la mejor recta. Entrenar es bajar al fondo, y para eso se usa el [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html): mirar hacia dónde sube el error y dar un paso hacia el lado contrario.

Las derivadas parciales del MSE ([módulo 07](https://aaramirez.github.io/mate/07-derivadas.html)) dicen cuánto cambia el error al mover cada perilla:

∂MSE/∂

m

= −(2/n) Σ

x

ᵢ·

e

ᵢ ∂MSE/∂

b

= −(2/n) Σ

e

ᵢ

Se leen así: si los errores son mayormente positivos (la recta está por debajo de los puntos), la derivada respecto de b es negativa, y el paso b ← b − η·∂MSE/∂b **sube** la recta. Cada paso usa los errores actuales para corregirse un poco.

1. Predecir con los valores actuales: ŷᵢ = m·xᵢ + b.
2. Medir los errores eᵢ = yᵢ − ŷᵢ y el MSE.
3. Calcular el gradiente: las dos derivadas de arriba.
4. Dar un paso: m ← m − η·∂MSE/∂m y b ← b − η·∂MSE/∂b, con η la tasa de aprendizaje.
5. Repetir hasta que el MSE deje de bajar.

> **Laboratorio interactivo: Bajar por la superficie de error**
>
> Empieza desde la recta que dejaste en el laboratorio anterior. Haz clic en el mapa para elegir otro punto de partida. Prueba una η grande: el error rebota y puede crecer sin control.

Para la regresión lineal existe también un atajo exacto, sin pasos: la **ecuación normal** (*normal equation*) θ = (XᵀX)⁻¹Xᵀ**y**, que usa las [matrices](https://aaramirez.github.io/mate/05-matrices.html) del módulo 05. Ahí θ (theta) = (b, m) son los dos parámetros de la recta; X es la matriz de datos, con una columna de unos (para b) y una columna con los xᵢ; **y** es el vector de valores reales; ᵀ es la transpuesta y ⁻¹ la inversa. Es lo que hace el botón «Mostrar la mejor recta». En modelos grandes, como las redes neuronales, no hay atajo y solo queda bajar paso a paso.

### Práctica (en la terminal): El entrenamiento, paso a paso

Programa el bucle de cinco pasos del módulo y compáralo con la respuesta exacta.

1. Guarda este código en un archivo llamado `regresion.py`:
   
   ```
   from statistics import linear_regression   # Python 3.10 o más reciente
   
   x = [1, 2, 3]
   y = [2, 4, 5]
   m, b, eta = 0.0, 0.0, 0.1
   
   for paso in range(1, 1001):
       e = [yi - (m*xi + b) for xi, yi in zip(x, y)]        # errores
       mse = sum(ei**2 for ei in e) / len(e)
       m = m + eta * (2/len(e)) * sum(xi*ei for xi, ei in zip(x, e))
       b = b + eta * (2/len(e)) * sum(e)
       if paso in (1, 10, 100, 1000):
           print(f"paso {paso:4}  MSE = {mse:.4f}  m = {m:.4f}  b = {b:.4f}")
   
   print(linear_regression(x, y))             # la respuesta exacta
   ```
2. En la terminal, dentro de la carpeta del archivo, ejecútalo con el comando de tu sistema:
   
   ```
   # Windows
   py regresion.py
   
   # macOS y Linux
   python3 regresion.py
   ```
3. Cambia `eta` a 0.3 y vuelve a ejecutar.

**Qué observar:** el primer paso lleva m y b a 1.667 y 0.733, como en el ejercicio 4, y en 1000 pasos llegan a 1.5 y 0.667, lo mismo que la fórmula exacta. El MSE se estanca en 0.0556 = 1/18: el fondo del cuenco no es 0. Con η = 0.3 el MSE pasa de 15 a millones en 10 pasos y Python termina con un `OverflowError`: divergió.

## Menos error en entrenamiento no siempre es mejor

Un modelo más flexible, como un polinomio de grado alto, siempre puede bajar más el error con los datos que ya vio. Pero puede estar **memorizando el ruido** en lugar de aprender la tendencia. Por eso se separan los datos: unos para **entrenar** (el conjunto de entrenamiento, *training set*) y otros, que el modelo nunca vio, para **probar** (el conjunto de prueba, *test set*). El error que importa es el de prueba.

> **Laboratorio interactivo: Subajuste y sobreajuste**

### Subajuste (*underfitting*)

error alto en ambos

El modelo es demasiado simple para la forma de los datos: una recta para una curva.

### Buen ajuste

error de prueba mínimo

Captura la tendencia y deja pasar el ruido. Es el punto que buscamos.

### Sobreajuste (*overfitting*)

entrenamiento ≈ 0, prueba alto

Pasa por todos los puntos de entrenamiento y se dispara entre ellos. Memorizó, no aprendió.

### Regularización (*regularization*)

pérdida = MSE + λ·Σ wⱼ²

Suma un castigo a los coeficientes grandes wⱼ, para que el modelo prefiera curvas tranquilas. λ (lambda) dice cuánto pesa el castigo: con λ = 0 no hay castigo.

### Práctica (en el navegador): Sesgo y varianza, de forma interactiva

Recorre una explicación visual del subajuste y el sobreajuste. El **sesgo** (*bias*) es el error que viene de un modelo demasiado simple, que falla igual con cualquier muestra de datos; la **varianza** (*variance*) es cuánto cambia el modelo si lo entrenas con otra muestra. Mucho sesgo es subajuste; mucha varianza, sobreajuste.

1. Abre [The Bias Variance Tradeoff](https://mlu-explain.github.io/bias-variance/), de MLU-Explain (en inglés).
2. Baja con la rueda del ratón: las gráficas cambian a medida que lees.
3. Cuando aparezca el control de complejidad del modelo, muévelo de un extremo al otro.

**Qué observar:** las dos curvas de error son las del laboratorio de este módulo: el error de entrenamiento siempre baja con la complejidad, y el de prueba baja y luego vuelve a subir. El punto más bajo de la curva de prueba es el «buen ajuste».

> **Dónde aparece en ML.** Todo entrenamiento sigue este guion: una **función de pérdida** que mide el error (MSE en regresión; en clasificación, la **entropía cruzada**, *cross-entropy*, que castiga dar poca probabilidad a la clase correcta; [módulo 12](https://aaramirez.github.io/mate/12-modelos.html)), el descenso del gradiente para reducirla y un **conjunto de validación** (*validation set*), datos apartados que no se usan para entrenar, para vigilar el sobreajuste durante el entrenamiento. Las curvas de pérdida de entrenamiento y validación que verás en el curso son la gráfica de la derecha, contada en **épocas** (*epochs*, pasadas completas por los datos de entrenamiento) en lugar de grados.

### Pruébate

- **Errores de un modelo: 2, −2, 1, −1. ¿Cuánto valen la suma, el MAE y el MSE?**
  Respuesta: Suma = 0 (engañosa) · MAE = (2 + 2 + 1 + 1) / 4 = 1.5 · MSE = (4 + 4 + 1 + 1) / 4 = 2.5
- **Si la recta queda por debajo de casi todos los puntos, ¿qué signo tiene ∂MSE/∂b y hacia dónde se mueve b?**
  Respuesta: Los errores son positivos, así que ∂MSE/∂b = −(2/n)Σeᵢ es negativa. Como b ← b − η·(negativo), b aumenta y la recta sube.
- **Error de entrenamiento 0.01 y de prueba 4.7. ¿Qué pasa?**
  Respuesta: Sobreajuste: el modelo memorizó los datos de entrenamiento. Hay que simplificarlo, regularizarlo o conseguir más datos.

### Para investigar

1. ¿Por qué se llama «regresión»? ¿Qué tienen que ver Francis Galton y la estatura de padres e hijos?Pista: busca «Galton regresión a la media».
2. Legendre y Gauss se disputaron el método de mínimos cuadrados. ¿Quién lo publicó primero y para qué lo usaban?Pista: busca «disputa mínimos cuadrados Legendre Gauss».
3. ¿Por qué la ecuación normal se evita cuando hay muchas variables? ¿Cuánto cuesta invertir **X**ᵀ**X**?Pista: busca «ecuación normal costo computacional inversa».
4. El castigo λ·Σw² se llama Ridge. ¿Qué es Lasso y por qué deja algunos coeficientes exactamente en 0?Pista: busca «Ridge vs Lasso regularización L1 L2».
5. ¿Qué es la validación cruzada de k partes y por qué es mejor que una sola división entre entrenamiento y prueba?Pista: busca «validación cruzada k-fold».
6. El módulo dice que R² = 0 no mejora nada. ¿Puede R² ser negativo? ¿Qué significaría?Pista: busca «R cuadrado negativo».

### Para saber más

- [StatQuest · linear regression](https://www.youtube.com/@statquest/search?query=linear%20regression) · EN
- [StatQuest · gradient descent](https://www.youtube.com/@statquest/search?query=gradient%20descent) · EN
- [StatQuest · bias and variance](https://www.youtube.com/@statquest/search?query=bias%20variance) · EN
- [Dot CSV · regresión lineal](https://www.youtube.com/@DotCSV/search?query=regresi%C3%B3n%20lineal)
- [Ringa Tech · regresión](https://www.youtube.com/@RingaTech/search?query=regresi%C3%B3n)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución. Los ejercicios 1 a 4 usan los mismos tres datos:

(

x

,

y

) = (1, 2), (2, 4), (3, 5)

1

**Residuos, MAE y MSE**

Un modelo propone la recta ŷ = x + 1. Calcula los residuos, el MAE, el MSE y el RMSE.

**Ver la solución paso a paso**

1. Predicciones: ŷ = 1 + 1 = 2, 2 + 1 = 3, 3 + 1 = 4.
2. Residuos
   
   e
   
   =
   
   y
   
   − ŷ: 2 − 2 = 0, 4 − 3 = 1, 5 − 4 = 1. Son positivos: la recta se queda corta.
3. MAE = (0 + 1 + 1) / 3 = 2/3 ≈ 0.667.
4. MSE = (0² + 1² + 1²) / 3 = 2/3 ≈ 0.667.
5. RMSE = √0.667 ≈ 0.816.

Resultado: e = 0, 1, 1 · MAE ≈ 0.667 · MSE ≈ 0.667 · RMSE ≈ 0.816.

2

**¿Cuál recta es mejor?**

Otro modelo propone ŷ = 1.5x + 0.5. Calcula su MSE y compáralo con el del ejercicio 1.

**Ver la solución paso a paso**

1. Predicciones: 1.5 + 0.5 = 2, 3 + 0.5 = 3.5, 4.5 + 0.5 = 5.
2. Residuos: 0, 4 − 3.5 = 0.5, 0.
3. MSE = (0 + 0.25 + 0) / 3 ≈ 0.083.

Resultado: MSE ≈ 0.083, ocho veces menor que 0.667. La segunda recta es mejor.

En ML: el MSE convierte «esta recta se ve mejor» en un número que se puede comparar y minimizar.

3

**La mejor recta por mínimos cuadrados**

Calcula la recta de mínimos cuadrados con las fórmulas m = Σ(x − x̄)(y − ȳ) / Σ(x − x̄)² y b = ȳ − m·x̄. Después calcula su MSE y su R².

**Ver la solución paso a paso**

1. Promedios:
   
   x̄
   
   = (1 + 2 + 3)/3 = 2 y
   
   ȳ
   
   = (2 + 4 + 5)/3 = 11/3 ≈ 3.667.
2. Desviaciones de
   
   x
   
   : −1, 0, 1. Desviaciones de
   
   y
   
   : −5/3, 1/3, 4/3.
3. Numerador: (−1)(−5/3) + 0·(1/3) + 1·(4/3) = 5/3 + 4/3 = 3. Denominador: 1 + 0 + 1 = 2.
   
   m
   
   = 3 / 2 = 1.5
   
   b
   
   = 11/3 − 1.5·2 = 2/3 ≈ 0.667
4. Predicciones: 2.167, 3.667, 5.167. Residuos: −1/6, 1/3, −1/6. MSE = (1/36 + 4/36 + 1/36)/3 = (6/36)/3 = 1/18 ≈ 0.056.
5. Var(
   
   y
   
   ) = (25/9 + 1/9 + 16/9)/3 = 14/9 ≈ 1.556.
   
   R² = 1 − 0.056 / 1.556 ≈ 0.964

Resultado: ŷ = 1.5x + 0.667 · MSE ≈ 0.056 (menor que 0.083) · R² ≈ 0.96.

En ML: esta es la misma respuesta que da la ecuación normal θ = (XᵀX)⁻¹Xᵀy y el botón «Mostrar la mejor recta».

4

**Un paso de entrenamiento**

Empieza con m = 0, b = 0 y η = 0.1. Calcula las dos derivadas del MSE, da un paso y mide el MSE nuevo.

**Ver la solución paso a paso**

1. Con
   
   m
   
   =
   
   b
   
   = 0 todas las predicciones son 0, así que los residuos son los propios
   
   y
   
   : 2, 4, 5. MSE = (4 + 16 + 25)/3 = 15.
2. Σ
   
   x
   
   ᵢ
   
   e
   
   ᵢ = 1·2 + 2·4 + 3·5 = 25 y Σ
   
   e
   
   ᵢ = 11.
   
   ∂MSE/∂
   
   m
   
   = −(2/3)·25 ≈ −16.67 ∂MSE/∂
   
   b
   
   = −(2/3)·11 ≈ −7.33
3. Las dos derivadas son negativas, así que los pasos suben
   
   m
   
   y
   
   b
   
   :
   
   m
   
   ← 0 − 0.1·(−16.67) ≈ 1.667
   
   b
   
   ← 0 − 0.1·(−7.33) ≈ 0.733
4. Predicciones nuevas: 2.4, 4.067, 5.733. Residuos: −0.4, −0.067, −0.733.
5. MSE = (0.16 + 0.0044 + 0.5378)/3 ≈ 0.234.

Resultado: m ≈ 1.667, b ≈ 0.733 y el MSE baja de 15 a 0.234 en un solo paso.

En ML: los residuos ahora son negativos (la recta se pasó un poco); el siguiente paso corregirá en sentido contrario, como en el laboratorio de la superficie de error.

5

**Regularización: elegir entre dos modelos**

El modelo A tiene coeficientes (2, −1) y MSE de entrenamiento 0.30. El modelo B tiene coeficientes (8, −7, 5) y MSE 0.20. Con λ = 0.01, calcula la pérdida regularizada MSE + λ·Σ wⱼ² de cada uno. ¿Cuál prefiere?

**Ver la solución paso a paso**

1. Modelo A: Σ
   
   w
   
   ⱼ² = 4 + 1 = 5. Castigo = 0.01·5 = 0.05. Pérdida = 0.30 + 0.05 = 0.35.
2. Modelo B: Σ
   
   w
   
   ⱼ² = 64 + 49 + 25 = 138. Castigo = 0.01·138 = 1.38. Pérdida = 0.20 + 1.38 = 1.58.

Resultado: A = 0.35 y B = 1.58. Gana A, aunque su error de entrenamiento sea mayor.

En ML: coeficientes grandes que se compensan entre sí son la firma del sobreajuste. La regularización los castiga para preferir curvas tranquilas, que suelen dar menos error con datos nuevos.
