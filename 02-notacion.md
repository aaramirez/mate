---
titulo: "Notación sin miedo"
curso: "Mate para ML"
posicion: "Módulo 02 de 17"
url: https://aaramirez.github.io/mate/02-notacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Notación sin miedo

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/02-notacion.html.

La mayoría de las fórmulas de ML asustan por los símbolos, no por las cuentas. Esta tabla es tu diccionario: casi todo lo que verás en el curso se escribe con estas piezas.

| Símbolo | Se lee | Significa | Ejemplo en ML |
|---|---|---|---|
| Σ | sumatoria | Suma todos los términos | Error total = Σ errores |
| ∏ | productoria | Multiplica todos los términos | Probabilidad de todos los datos |
| xᵢ | x sub i | El elemento número i de una lista | x₃ = tercera variable |
| **x** | vector x (negrita) | Una lista de números | Los datos de un ejemplo |
| **W** | matriz W (mayúscula) | Una tabla de números | Los pesos de una capa |
| ŷ | y gorro | Una estimación o predicción | Lo que predice el modelo |
| θ | theta | Los parámetros del modelo | Todos los pesos (*weights*) y sesgos (*biases*) |
| η | eta | Tasa de aprendizaje (*learning rate*) | Tamaño del paso, ej. 0.01 |
| ‖**x**‖ | norma de x | Largo de un vector | Regularización L2 (*L2 regularization*) |
| ∂L/∂w | derivada parcial | Cuánto cambia L si muevo solo w | *Backpropagation* (retropropagación) |
| ∇L | gradiente de L | Todas las derivadas parciales juntas | Descenso del gradiente (*gradient descent*) |
| arg min | argumento mínimo | El valor de entrada que da el mínimo | Los mejores pesos |
| e, ln | e, logaritmo natural | e ≈ 2.718; ln deshace e^x | Softmax, entropía cruzada (*cross-entropy*) |
| ∈, ≈ | pertenece, aproximadamente | x ∈ ℝ: x es un número real | **x** ∈ ℝ³: vector de 3 números |

Los términos de la última columna, en pocas palabras: los pesos y sesgos son los números que el modelo ajusta al aprender; la regularización L2 castiga los pesos muy grandes sumando su norma al error; la retropropagación es cómo la red reparte el error entre sus pesos; el descenso del gradiente mueve los pesos, paso a paso, en la dirección que más baja el error; softmax convierte puntuaciones en probabilidades que suman 1, y la entropía cruzada mide qué tan lejos están esas probabilidades de la respuesta correcta. Los verás con calma más adelante en el curso.

### La sumatoria desarmada

La Σ es solo un ciclo `for` escrito en matemáticas. Con **x** = [2, 5, 1]:

Σ_i=1^3

x

_i =

x

₁ +

x

₂ +

x

₃ = 2 + 5 + 1 = 8total = sum(x)

Con ella se escribe el **error cuadrático medio** (MSE, *Mean Squared Error*), el promedio de los errores al cuadrado, la medida de error más común en regresión. Si los valores reales son y = [3, 5] y el modelo predijo ŷ = [2.5, 6]:

MSE = 1/n Σ (

y

ᵢ − ŷᵢ)² = ½ [(0.5)² + (−1)²] = ½ (0.25 + 1) = 0.625

En el laboratorio, el modelo más simple posible predice el mismo número ŷ para todos los datos. Cambia cuántos datos entran en la suma (n) y el valor de ŷ, y mira la Σ desarrollada término a término.

> **Laboratorio interactivo: La Σ del MSE, término a término**
>
> Lleva ŷ a un extremo: un error de 2 aporta 4, pero uno de 4 aporta 16. Busca el ŷ que deja el MSE más bajo.

### Práctica (en la terminal): La Σ y la ∏ son ciclos

Escribe en Python las mismas sumas y productos de la tabla y confirma los resultados.

1. Abre una terminal (PowerShell en Windows, Terminal en macOS o Linux) y entra a Python: escribe el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/). Necesitas Python 3.8 o más reciente (por `math.prod`).
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   x = [2, 5, 1]
   sum(x)
   # 8 = x₁ + x₂ + x₃
   sum(i**2 for i in range(1, 5))
   # 30: la pregunta de «Pruébate»
   y = [3, 5]
   y_gorro = [2.5, 6]
   sum((a - b)**2 for a, b in zip(y, y_gorro)) / len(y)
   # 0.625: el MSE
   import math
   math.prod([0.5, 0.4, 0.5])
   # 0.1 = ∏ pᵢ
   sum(math.log(p) for p in [0.5, 0.4, 0.5])
   # -2.302... = Σ ln pᵢ
   math.log(0.1)
   # el mismo número
   ```

**Qué observar:** `range(1, 5)` recorre 1, 2, 3 y 4: el límite de arriba de Σ se incluye y el de `range` no. Y el logaritmo del producto coincide con la suma de los logaritmos, como en el ejercicio 4.

### Práctica (en el navegador): Pídele la notación a WolframAlpha

Escribe las fórmulas en palabras y mira cómo las devuelve en notación matemática.

1. Abre [WolframAlpha](https://www.wolframalpha.com/). Funciona sin cuenta.
2. Escribe `sum i^2, i=1 to 4` y pulsa Enter.
3. Escribe `sum (2i-1), i=1 to n`.
4. Escribe `minimize (x-3)^2`.

**Qué observar:** la primera respuesta aparece con la Σ dibujada: es la traducción de tu frase a notación. La segunda da n²: la suma de los primeros n impares es un cuadrado (en el ejercicio 1 salió 16 = 4²). La tercera separa los dos números del ejercicio 5: el valor mínimo, 0 (min), y el punto donde ocurre, x = 3 (arg min).

> **Dónde aparece en ML.** En cada paper, cada documentación de PyTorch o scikit-learn y cada diapositiva del curso. Si un símbolo te frena, vuelve a esta tabla.

### Pruébate

- **¿Cuánto vale Σ_i=1^4 i² ?**
  Respuesta: 1 + 4 + 9 + 16 = 30
- **Si y = [1, 4] y ŷ = [2, 2], ¿cuál es el MSE?**
  Respuesta: ½ [(−1)² + 2²] = ½ (1 + 4) = 2.5

### Para investigar

1. ¿Por qué la sumatoria se escribe con la sigma griega (Σ) y la productoria con la pi mayúscula (∏)? ¿Quién popularizó la Σ?Pista: busca «Euler notación sigma 1755».
2. La derivada parcial usa ∂ y no la d de siempre. ¿De dónde salió ese símbolo y quién lo impuso?Pista: busca «historia del símbolo ∂ Legendre Jacobi».
3. ¿Por qué el símbolo ∇ se llama «nabla»?Pista: busca «nabla arpa Hamilton Tait».
4. ¿Por qué los números reales se escriben ℝ, con una letra de doble trazo? ¿Qué son ℕ, ℤ y ℚ?Pista: busca «negrita de pizarra» y «conjuntos numéricos».
5. Si dos entradas distintas dan el mismo valor mínimo, ¿qué devuelve arg min: un número o un conjunto?Pista: busca «argmin conjunto de minimizadores» y piensa en L(θ) = (θ² − 1)².

### Para saber más

- [Notación sigma · búsqueda](https://www.youtube.com/results?search_query=notaci%C3%B3n+sumatoria+sigma+explicaci%C3%B3n)
- [julioprofe · sumatorias](https://www.youtube.com/@julioprofe/search?query=sumatoria)
- [StatQuest · error cuadrático](https://www.youtube.com/@statquest/search?query=mean%20squared%20error) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Desarmar una sumatoria**

Calcula Σ_i=1^4 (2i − 1).

**Ver la solución paso a paso**

1. Reemplaza
   
   i
   
   por 1, 2, 3 y 4, como en un ciclo for: 2·1 − 1 = 1, 2·2 − 1 = 3, 2·3 − 1 = 5 y 2·4 − 1 = 7.
2. Suma los cuatro términos: 1 + 3 + 5 + 7 = 16.

Resultado: 16

En código: `sum(2*i - 1 for i in range(1, 5))`.

2

**Leer una predicción**

Un modelo lineal predice ŷ = Σ_i=1^3 w_i x_i + b. Con **w** = [2, −1, 0.5], **x** = [3, 4, 2] y b = 1, ¿cuánto vale ŷ? ¿Qué es x₂?

**Ver la solución paso a paso**

1. x
   
   ₂ es el segundo elemento de **x**:
   
   x
   
   ₂ = 4.
2. Términos de la suma:
   
   w
   
   ₁
   
   x
   
   ₁ = 2 · 3 = 6,
   
   w
   
   ₂
   
   x
   
   ₂ = (−1) · 4 = −4,
   
   w
   
   ₃
   
   x
   
   ₃ = 0.5 · 2 = 1.
3. Σ = 6 − 4 + 1 = 3.
4. Se suma el sesgo:
   
   ŷ
   
   = 3 + 1 = 4.

Resultado: x₂ = 4 y ŷ = 4

En ML: esta es la cuenta de una neurona antes de la activación (módulo [13](https://aaramirez.github.io/mate/13-neurona.html)).

3

**Error cuadrático medio**

Los valores reales son **y** = [2, 4, 6] y el modelo predijo **ŷ** = [3, 4, 4]. Calcula MSE = 1/n Σ (y_i − ŷ_i)².

**Ver la solución paso a paso**

1. Diferencias
   
   y_i
   
   −
   
   ŷ_i
   
   : 2 − 3 = −1, 4 − 4 = 0, 6 − 4 = 2.
2. Cuadrados: (−1)² = 1, 0² = 0, 2² = 4.
3. Suma: 1 + 0 + 4 = 5. Hay
   
   n
   
   = 3 datos.
4. MSE = 5 / 3 ≈ 1.667.

Resultado: MSE ≈ 1.667

En ML: el error de 2 en el tercer dato aporta 4 de los 5 puntos. Al elevar al cuadrado, los errores grandes pesan mucho más.

4

**Productoria y logaritmos**

Un modelo asigna probabilidades 0.5, 0.4 y 0.5 a tres datos independientes. Calcula ∏ p_i y después Σ ln p_i. Usa ln 0.5 ≈ −0.693 y ln 0.4 ≈ −0.916.

**Ver la solución paso a paso**

1. ∏
   
   p_i
   
   = 0.5 × 0.4 × 0.5 = 0.2 × 0.5 = 0.1.
2. Σ ln
   
   p_i
   
   = −0.693 + (−0.916) + (−0.693) = −2.302.
3. Comprobación: ln 0.1 ≈ −2.303. El logaritmo de un producto es la suma de los logaritmos.

Resultado: ∏ = 0.1 y Σ ln ≈ −2.30 = ln 0.1

En ML: con miles de datos el producto se vuelve 0 en la computadora. Por eso se usa la log-verosimilitud, que es una suma.

5

**θ, η, ∂ y arg min en una línea**

La pérdida es L(θ) = (θ − 3)². (a) ¿Cuánto vale arg min L? ¿Y min L? (b) En θ = 2 la derivada vale ∂L/∂θ = −2. Con η = 0.1, calcula un paso θ ← θ − η · ∂L/∂θ.

**Ver la solución paso a paso**

1. (a) Un cuadrado nunca es negativo, así que lo menor que puede valer
   
   L
   
   es 0. Eso ocurre cuando
   
   θ
   
   − 3 = 0, es decir, en
   
   θ
   
   = 3.
2. arg min es la **entrada** que da el mínimo (3); min es el **valor** mínimo (0).
3. (b)
   
   θ
   
   ← 2 − 0.1 · (−2) = 2 + 0.2 = 2.2.

Resultado: arg min L = 3, min L = 0, y el paso lleva θ de 2 a 2.2, más cerca del 3

En ML: esta línea es el descenso del gradiente completo (módulo [10](https://aaramirez.github.io/mate/10-gradiente.html)).
