# Mate para ML

> Repaso visual e interactivo de matemáticas para Machine Learning, IA y redes neuronales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate/

---

# Aritmética, razones y proporciones

*Las cuentas de base, la razón entre dos magnitudes, la razón entre dos funciones y cómo las razones miden a un modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/01-aritmetica.html.

## Las cuentas de base

Un modelo de **ML** (*Machine Learning*, aprendizaje automático), un programa que aprende patrones a partir de ejemplos en lugar de seguir reglas escritas a mano, es, en el fondo, una calculadora enorme que hace millones de sumas y multiplicaciones. Antes de hablar de redes conviene tener fresca la aritmética con la que trabaja.

### Orden de operaciones

2 + 3 × 4² = 2 + 3 × 16 = 50

Paréntesis, potencias, multiplicación y división, y al final suma y resta.

### Potencias y raíces

2³ = 8 · √16 = 4 · x⁻¹ = 1/x

La distancia entre dos puntos es la raíz de una suma de cuadrados.

### Notación científica

0.001 = 1 × 10⁻³ = 1e-3

Así verás la tasa de aprendizaje (*learning rate*, `lr`), el tamaño de cada ajuste que el modelo hace al aprender, en el código: `lr = 1e-3`.

### Signos

(−3) × (−2) = 6 · (−3) × 2 = −6

Los pesos de una red pueden ser negativos: en vez de sumar influencia, la restan.

### Práctica (en la terminal): Python como calculadora

Comprueba que la computadora sigue el mismo orden de operaciones que tú y mira qué pasa al dividir entre 0.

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
   2 + 3 * 4**2
   # 50: primero la potencia, luego ×, al final +
   (2 + 3) * 4**2
   # 80: el paréntesis cambia todo
   1e-3
   # 0.001: así se escribe lr = 1e-3
   (-3) * (-2)
   # 6
   5 / 0
   # ZeroDivisionError: no se puede
   5 / (0 + 1e-8)
   # 500000000.0
   ```
3. Cambia el `1e-8` por `1e-3` y vuelve a dividir.

**Qué observar:** en Python la potencia se escribe `**`. Dividir entre 0 es un error, y el truco `b + 1e-8`, que verás más abajo en el recuadro «Cuidado con el denominador», lo evita a cambio de un número enorme: la razón se dispara cuando el denominador se acerca a 0.

## Una razón, tres formas de escribirla

Una razón compara dos cantidades: «3 de cada 4». La fracción 3/4, el decimal 0.75 y el porcentaje 75% son la misma idea escrita de tres maneras. Las probabilidades y casi todas las métricas de un modelo son razones.

> **Laboratorio interactivo: Fracción, decimal y porcentaje**

## La razón entre dos magnitudes

Una razón r = A / B dice **cuántas unidades de A hay por cada unidad de B**. Ejemplo: el precio de un apartamento (A, en miles de dólares) entre su área (B, en m²) da el precio por metro cuadrado.

Mueve las dos magnitudes o usa los botones. Observa tres comportamientos: qué pasa si solo cambia A, si solo cambia B, y si cambian las dos en la misma proporción.

> **Laboratorio interactivo: Precio por metro cuadrado**

### Proporción directa

A × 2 → r × 2

Con B fija, la razón crece al mismo ritmo que A: es una recta.

### Proporción inversa

B × 2 → r ÷ 2

Con A fija, si B crece la razón baja. Es una curva (hipérbola), no una recta.

### Magnitudes proporcionales

A × k y B × k → r igual

Si las dos cambian en la misma proporción, la razón no se mueve: todos esos puntos están sobre la misma recta.

### Cuidado con el denominador

B → 0 ⇒ r → ∞

Cuando B se acerca a 0 la razón se dispara. Por eso en el código se escribe `a / (b + 1e-8)`.

## La razón entre dos funciones

Ahora A y B ya no son números fijos: son dos funciones f(x) y g(x) que cambian con x. Su razón f(x) / g(x) también es una función, y responde una pregunta muy útil: ¿cuál de las dos crece más rápido?

Si la razón se dispara, gana f. Si se acerca a 0, gana g. Si se estabiliza en un número, crecen al mismo ritmo. Elige un par y mueve x.

> **Laboratorio interactivo: ¿Quién crece más rápido?**

### Práctica (en el navegador): ¿Quién crece más rápido? En Desmos

Dibuja dos funciones y su razón, y aléjate para ver hacia dónde va cuando x crece.

1. Abre la calculadora gráfica de [Desmos](https://www.desmos.com/calculator). No necesitas cuenta.
2. Escribe `f(x)=2x^2+3` en la primera fila y `g(x)=x^2+x` en la segunda.
3. En la tercera fila escribe `y=f(x)/g(x)` y en la cuarta `y=2`.
4. Aleja el zoom (rueda del ratón o el botón −) hasta ver x = 100.
5. Cambia `g(x)` por `x^3` y después por `x`.

**Qué observar:** con g(x) = x² + x la razón se pega a la recta y = 2: las dos crecen al mismo ritmo, como en el ejercicio 3. Con x³ la razón se aplasta contra 0 (gana g) y con x se dispara (gana f). Cerca de x = 0 y x = −1 la curva explota: ahí g vale 0.

> **Dónde aparece en ML.** Comparar quién crece más rápido es lo que hace la notación O(n) al medir algoritmos: O(n²) frente a O(n). Los momios (*odds*) p / (1 − p), cuántas veces es más probable que algo ocurra a que no ocurra, y su logaritmo, el *logit*, son la base de la regresión logística (*logistic regression*), el modelo que calcula la probabilidad de un sí o un no. Y softmax, la función que convierte varias puntuaciones en probabilidades que suman 1, compara exponenciales: e^a / e^b = e^a − b.

## Proporciones para poner todo en la misma escala

Si una variable va de 50 a 200 (metros cuadrados) y otra de 1 a 4 (habitaciones), el modelo creerá que la primera importa más solo porque sus números son más grandes. Por eso se **normalizan**: cada valor se convierte en la proporción del camino recorrido entre el mínimo y el máximo.

x

′ = (

x

− mín) / (máx − mín)Resultado siempre entre 0 y 1

| Casa | m² | m² normalizado | Habitaciones | Hab. normalizado |
|---|---|---|---|---|
| A | 50 | 0.000 | 1 | 0.000 |
| B | 80 | 0.200 | 2 | 0.333 |
| C | 120 | 0.467 | 3 | 0.667 |
| D | 200 | 1.000 | 4 | 1.000 |

## Las métricas de un modelo son razones

Imagina un filtro de spam que revisó 1000 correos. La **matriz de confusión** (*confusion matrix*), una tabla que cruza lo que el modelo predijo con lo que era en realidad, cuenta aciertos y errores. Cambia los números y mira cómo se mueven las métricas.

> **Laboratorio interactivo: Matriz de confusión**
>
> Exactitud (*accuracy*) = aciertos / total. Precisión (*precision*) = VP / (VP + FP): de lo que marqué como spam, ¿cuánto lo era? Sensibilidad (*recall*) = VP / (VP + FN): del spam real, ¿cuánto atrapé? F1 (*F1 score*): media armónica de precisión y sensibilidad, un solo número que resume las dos.
>
> Falso amigo: en inglés *accuracy* es la exactitud y *precision* es la precisión; no se traduce *accuracy* como «precisión». En inglés las casillas se llaman TP, FN, FP y TN (*true positive*, *false negative*, *false positive*, *true negative*), que equivalen a VP, FN, FP y VN.

### Práctica (en la terminal): Las métricas en cuatro líneas

Calcula exactitud, precisión, sensibilidad y F1 con los números del laboratorio, y luego rompe el filtro a propósito.

1. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   vp, fn, fp, vn = 40, 5, 10, 945
   exactitud = (vp + vn) / (vp + fn + fp + vn)
   precision = vp / (vp + fp)
   sensibilidad = vp / (vp + fn)
   f1 = 2 * precision * sensibilidad / (precision + sensibilidad)
   print(exactitud, precision, sensibilidad, f1)
   # 0.985 0.8 0.888... 0.842...
   ```
3. Ahora el filtro deja pasar casi todo el spam. Escribe `vp, fn = 5, 40`, repite las cuatro fórmulas (flecha ↑ para recuperarlas) y vuelve a imprimir.

**Qué observar:** la exactitud apenas baja, de 0.985 a 0.95, pero la sensibilidad cae a 0.11: el filtro deja escapar 8 de cada 9 correos de spam. Cuando una clase es rara, la exactitud engaña; por eso se miran las otras razones.

## Repaso del módulo

> **Dónde aparece en ML.** Normalizar datos antes de entrenar, crear variables nuevas como razones (precio por m², clics por visita), leer métricas (exactitud, precisión, sensibilidad), interpretar probabilidades y momios, y comparar el costo de algoritmos.

### Pruébate

- **Un modelo acierta 45 de 60 casos. ¿Cuál es su exactitud?**
  Respuesta: 45 / 60 = 0.75 = 75%
- **Si A se triplica y B se duplica, ¿qué le pasa a la razón A / B?**
  Respuesta: Se multiplica por 3 / 2 = 1.5
- **¿Hacia qué valor tiende (3x + 5) / (x + 2) cuando x crece mucho?**
  Respuesta: Hacia 3: las dos crecen en línea recta y la razón queda en el cociente de sus pendientes, 3 / 1.
- **Normaliza el valor 140 si el mínimo es 100 y el máximo 200.**
  Respuesta: (140 − 100) / (200 − 100) = 40 / 100 = 0.4

### Para investigar

1. El módulo usa la notación O(n) para comparar algoritmos. ¿Cuál es su definición formal y quiénes la introdujeron?Pista: busca «notación O grande» y los nombres Bachmann y Landau.
2. ¿De dónde viene la palabra «logit» y quién la propuso?Pista: busca «logit Berkson 1944».
3. F1 combina precisión y sensibilidad con una fórmula rara. ¿Por qué usa la media armónica y no el promedio de siempre?Pista: busca «media armónica» y prueba qué pasa si una de las dos vale 0.
4. ¿Por qué el truco del denominador usa 1e-8 y no 1e-30? ¿Qué es el «épsilon de máquina»?Pista: busca «épsilon de máquina float32 float64».
5. Uno de los videos habla de sensibilidad y especificidad. ¿Qué mide la especificidad y con qué casilla de la matriz de confusión se calcula?Pista: busca «especificidad tasa de verdaderos negativos».

### Para saber más

- [julioprofe · fracciones](https://www.youtube.com/@julioprofe/search?query=fracciones)
- [math2me · razones y proporciones](https://www.youtube.com/@math2me/search?query=razones%20y%20proporciones)
- [julioprofe · proporcionalidad inversa](https://www.youtube.com/@julioprofe/search?query=proporcionalidad%20inversa)
- [Khan Academy Español · porcentajes](https://www.youtube.com/results?search_query=khan+academy+espa%C3%B1ol+porcentajes)
- [StatQuest · sensibilidad y especificidad](https://www.youtube.com/@statquest/search?query=sensitivity%20and%20specificity) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Orden de operaciones**

Calcula 3 + 2 × (5 − 1)² ÷ 4.

**Ver la solución paso a paso**

1. Primero el paréntesis: 5 − 1 = 4.
2. Después la potencia: 4² = 16.
3. Multiplicación y división, de izquierda a derecha: 2 × 16 = 32 y 32 ÷ 4 = 8.
4. Al final, la suma: 3 + 8 = 11.

Resultado: 11

En ML: un error en el orden de operaciones dentro de la función de pérdida (*loss*), que mide cuánto se equivoca el modelo, cambia por completo lo que aprende el modelo.

2

**Precio por metro cuadrado**

El apartamento P cuesta 150 mil $ y mide 60 m². El apartamento Q cuesta 240 mil $ y mide 120 m². ¿Cuál es más caro por metro cuadrado? Si P duplicara a la vez su precio y su área, ¿cambiaría su razón?

**Ver la solución paso a paso**

1. Razón de P:
   
   r
   
   = 150 / 60 = 2.5 mil $ por m².
2. Razón de Q:
   
   r
   
   = 240 / 120 = 2 mil $ por m².
3. 2.5 > 2, así que P es más caro por metro cuadrado, aunque Q cueste más en total.
4. Si P duplica las dos magnitudes: 300 / 120 = 2.5. Es la misma razón, porque las dos se multiplicaron por el mismo número.

Resultado: P (2.5 mil $/m²) es más caro que Q (2 mil $/m²); duplicar ambas no cambia la razón.

En ML: el precio por m² es una variable nueva creada como razón, un truco muy común en la ingeniería de variables (*feature engineering*), el trabajo de crear con los datos crudos variables que le sirvan más al modelo.

3

**¿Quién crece más rápido?**

Sea f(x) = 2x² + 3 y g(x) = x² + x. Calcula la razón f(x) / g(x) en x = 10 y en x = 100. ¿Hacia qué valor tiende cuando x crece mucho?

**Ver la solución paso a paso**

1. En
   
   x
   
   = 10:
   
   f
   
   = 2 · 100 + 3 = 203 y
   
   g
   
   = 100 + 10 = 110. Razón = 203 / 110 ≈ 1.845.
2. En
   
   x
   
   = 100:
   
   f
   
   = 2 · 10 000 + 3 = 20 003 y
   
   g
   
   = 10 000 + 100 = 10 100. Razón = 20 003 / 10 100 ≈ 1.980.
3. Cuando
   
   x
   
   es enorme, el 3 y el
   
   x
   
   pesan muy poco frente a
   
   x
   
   ². Queda 2
   
   x
   
   ² /
   
   x
   
   ² = 2.

Resultado: 1.845, después 1.980; tiende a 2. Crecen al mismo ritmo (las dos son cuadráticas).

En ML: así se comparan los costos de algoritmos con la notación O(n): solo importa el término que más crece.

4

**Normalizar edades**

Las edades de cuatro clientes son 20, 35, 50 y 80. Normalízalas entre 0 y 1 con x′ = (x − mín) / (máx − mín).

**Ver la solución paso a paso**

1. mín = 20, máx = 80, así que máx − mín = 60.
2. 20 → (20 − 20) / 60 = 0 / 60 = 0.
3. 35 → (35 − 20) / 60 = 15 / 60 = 0.25.
4. 50 → (50 − 20) / 60 = 30 / 60 = 0.5.
5. 80 → (80 − 20) / 60 = 60 / 60 = 1.

Resultado: [0, 0.25, 0.5, 1]

En ML: después de normalizar, la edad y cualquier otra variable quedan en la misma escala y ninguna domina solo por tener números grandes.

5

**Métricas de un filtro de spam**

Un filtro revisó 100 correos: VP = 30, FN = 10, FP = 5 y VN = 55. Calcula la exactitud, la precisión, la sensibilidad y F1.

**Ver la solución paso a paso**

1. Exactitud = (VP + VN) / total = (30 + 55) / 100 = 85 / 100 = 0.85.
2. Precisión = VP / (VP + FP) = 30 / (30 + 5) = 30 / 35 = 6/7 ≈ 0.857.
3. Sensibilidad = VP / (VP + FN) = 30 / (30 + 10) = 30 / 40 = 3/4 = 0.75.
4. F1 = 2 · P · S / (P + S). Con fracciones: 2 · (6/7) · (3/4) = 36/28 y (6/7) + (3/4) = 24/28 + 21/28 = 45/28. Así que F1 = (36/28) / (45/28) = 36 / 45 = 0.8.

Resultado: exactitud 85 %, precisión ≈ 85.7 %, sensibilidad 75 %, F1 = 0.8

En ML: la sensibilidad baja dice que se escapa 1 de cada 4 correos de spam, aunque la exactitud parezca buena.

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

---

# Funciones: la máquina de entrada y salida

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/03-funciones.html.

Una función es una máquina: entra un número y sale otro. Si f(x) = 2x + 1, entonces f(3) = 7. Un modelo de ML es una función con muchas perillas; entrenarlo es girar esas perillas hasta que la salida se parezca a la realidad.

Estas seis funciones aparecen en todo el curso. Elige una y mueve sus parámetros.

> **Laboratorio interactivo: Explorador de funciones**

### Exponencial

e ≈ 2.718 · e⁰ = 1 · eˣ siempre > 0

Crece muy rápido. Convierte cualquier número en uno positivo.

### Logaritmo

ln(eˣ) = x · ln(1) = 0

Es la operación inversa de la exponencial: responde «¿a qué potencia elevé e?».

### La regla de oro del log

ln(a·b) = ln a + ln b

Convierte multiplicaciones en sumas. Multiplicar mil probabilidades pequeñas da un número que la computadora redondea a cero; sumar sus logaritmos no.

### Práctica (en el navegador): Tu propio explorador en Desmos

Arma en Desmos las funciones del laboratorio y descubre la relación entre la exponencial y el logaritmo.

1. Abre [Desmos](https://www.desmos.com/calculator).
2. Escribe `y=mx+b`. Desmos ofrece crear deslizadores para
   
   m
   
   y
   
   b
   
   : acéptalos y muévelos.
3. Agrega `y=1/(1+e^(-x))` (la sigmoide) y `y=max(0,x)` (ReLU, *Rectified Linear Unit*, unidad lineal rectificada: deja pasar los positivos y cambia los negativos por 0).
4. Agrega `y=e^x`, `y=ln(x)` y la recta `y=x`.

**Qué observar:** la sigmoide nunca toca 0 ni 1, y ReLU tiene una esquina en 0. La curva de ln(x) es el reflejo de e^x sobre la recta y = x: así se ve que una deshace a la otra.

### Práctica (en la terminal): El logaritmo te salva del cero

Multiplica muchas probabilidades pequeñas y comprueba la «regla de oro del log».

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
   import math
   math.e
   # 2.718281828459045
   math.log(math.e)
   # 1.0: ln deshace eˣ
   math.prod([0.001] * 200)
   # 0.0: ¡se perdió todo!
   sum(math.log(0.001) for _ in range(200))
   # -1381.55...
   ```

**Qué observar:** el producto real es 10^−600, más chico que el menor número que la computadora puede guardar, así que lo redondea a 0. La suma de logaritmos, −1381.55, sí cabe y conserva toda la información.

> **Dónde aparece en ML.** Regresión lineal (recta), funciones de pérdida (*loss functions*, que miden cuánto se equivoca el modelo; parábola), funciones de activación (*activation functions*, la curva que cada neurona aplica a su suma antes de pasarla a la siguiente: sigmoide, ReLU, tanh o tangente hiperbólica), softmax (exponencial; convierte puntuaciones en probabilidades que suman 1) y entropía cruzada (*cross-entropy*, que mide qué tan lejos está una probabilidad de la respuesta correcta; logaritmo).

## ¿Se puede deshacer? Inyectiva, sobreyectiva y biyectiva

A veces necesitamos recorrer la máquina al revés: saber qué entrada produjo una salida. Eso solo es posible si la función no «mezcla» entradas distintas en la misma salida y si alcanza todas las salidas posibles. Hay dos pruebas visuales que se hacen con una regla.

### Recta vertical: ¿es función?

x fija → una sola y

Si una recta vertical corta la gráfica en dos puntos, una entrada tendría dos salidas y eso no es una función. Una circunferencia, por ejemplo, no lo es.

### Inyectiva (uno a uno)

f(a) = f(b) ⇒ a = b

Entradas distintas dan salidas distintas. **Prueba de la recta horizontal:** ninguna recta horizontal corta la gráfica en más de un punto.

### Sobreyectiva

para toda y hay alguna x

La función alcanza todas las salidas del conjunto de llegada. Con la regla: **toda** recta horizontal corta la gráfica al menos una vez.

### Biyectiva

inyectiva + sobreyectiva

Cada recta horizontal corta la gráfica **exactamente una vez**. Solo entonces existe la función inversa f⁻¹, que deshace lo que hizo f.

La clave: si una recta horizontal corta la curva en dos lugares distintos, la función no es inyectiva y por lo tanto no es biyectiva. Esos dos cortes son dos entradas, x₁ ≠ x₂, con la misma salida. Al ver solo la salida no hay forma de saber de cuál de las dos vino.

> **Laboratorio interactivo: La prueba de la recta horizontal**

| Función (de ℝ en ℝ) | Inyectiva | Sobreyectiva | Biyectiva | Inversa |
|---|---|---|---|---|
| 2x + 1 | Sí | Sí | Sí | (y − 1) / 2 |
| x³ | Sí | Sí | Sí | ∛y |
| x² | No: f(−2) = f(2) | No: nunca es negativa | No | √y, solo si x ≥ 0 |
| x³ − 3x | No: sube, baja y sube | Sí | No | — |
| eˣ | Sí | No: siempre > 0 | Sobre (0, ∞) | ln y |
| σ(x), sigmoide | Sí | No: queda entre 0 y 1 | Sobre (0, 1) | logit: ln(y / (1 − y)) |
| ReLU | No: todo negativo da 0 | No: nunca es negativa | No | — |
| sen x | No: se repite cada 2π | No: queda entre −1 y 1 | No | arcsen, solo en [−π/2, π/2] |

Fíjate en dos trucos. Si una función no es inyectiva, se puede **recortar el dominio** hasta quedarse con un tramo donde sí lo es: x² con x ≥ 0 tiene inversa √y. Y si no es sobreyectiva, se puede **achicar el conjunto de llegada** a las salidas que de verdad alcanza: la sigmoide es biyectiva de ℝ en (0, 1), y por eso el logit la deshace.

### Práctica (en la terminal): Ida y vuelta: sigmoide, logit y ReLU

Comprueba que el logit deshace la sigmoide y que ReLU no se puede deshacer.

1. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import math
   sig = lambda z: 1 / (1 + math.exp(-z))
   logit = lambda p: math.log(p / (1 - p))
   sig(0)
   # 0.5
   logit(0.8)
   # 1.386...: el z del ejercicio 4
   sig(logit(0.8))
   # 0.8: ida y vuelta
   logit(1)
   # ZeroDivisionError
   relu = lambda z: max(0, z)
   [relu(z) for z in [-3, -1, 0, 1, 3]]
   # [0, 0, 0, 1, 3]
   ```

**Qué observar:** `sig(logit(p))` devuelve el mismo p, porque la sigmoide es biyectiva de ℝ en (0, 1). El logit de 1 falla: 1 no está en (0, 1). Y ReLU manda −3, −1 y 0 al mismo 0: viendo ese 0 no hay forma de saber de dónde vino.

> **Por qué importa en ML.** Del logit (lo que calcula la red) se pasa a la probabilidad con la sigmoide, y de vuelta con su inversa. Estandarizar datos con z = (x − μ) / σ, donde μ (mu) es la media y σ (sigma) la desviación estándar (aquí σ no es la sigmoide), es biyectivo, así que siempre se puede volver a las unidades originales. ReLU no es inyectiva: todas las entradas negativas terminan en 0, y esa información se pierde. Los modelos generativos de tipo *normalizing flow* (flujo normalizador) están hechos a propósito solo con funciones biyectivas, para poder ir y volver entre los datos y el ruido.

### Pruébate

- **Una recta horizontal corta la gráfica de f en x = −1 y en x = 3. ¿Puede f ser biyectiva?**
  Respuesta: No. f(−1) = f(3): dos entradas distintas con la misma salida, así que f no es inyectiva y por lo tanto no es biyectiva. No tiene inversa en todo su dominio.
- **¿Cuánto vale la sigmoide en x = 0?**
  Respuesta: σ(0) = 1 / (1 + e⁰) = 1 / 2 = 0.5
- **¿Cuánto vale ReLU(−2)? ¿Y ReLU(3)?**
  Respuesta: ReLU(−2) = 0 · ReLU(3) = 3

### Para investigar

1. ¿Por qué el número e vale 2.718…? ¿De qué problema de intereses bancarios salió?Pista: busca «Jacob Bernoulli interés compuesto número e».
2. El recuadro de ML nombra la activación tanh, pero el módulo no la dibuja. ¿Qué relación exacta hay entre tanh y la sigmoide?Pista: busca «tanh sigmoide relación» o grafica las dos en Desmos.
3. ReLU tiene variantes como Leaky ReLU y GELU. ¿Qué problema de ReLU intentan resolver?Pista: busca «dying ReLU».
4. ¿Qué es un normalizing flow y por qué tiene que calcular un determinante en cada paso?Pista: busca «normalizing flows jacobiano».
5. El tramo [π/2, 3π/2] también pasa la prueba de la recta horizontal para el seno. ¿Por qué la convención para arcsen es [−π/2, π/2]?Pista: busca «rama principal del arcoseno».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [What's so special about Euler's number e?](https://www.youtube.com/watch?v=m2MIpDrF7Es)Por qué la exponencial con base e es su propia derivada.

### Para saber más

- [julioprofe · funciones](https://www.youtube.com/@julioprofe/search?query=funciones)
- [julioprofe · logaritmos](https://www.youtube.com/@julioprofe/search?query=logaritmos)
- [math2me · función exponencial](https://www.youtube.com/@math2me/search?query=funci%C3%B3n%20exponencial)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Evaluar y deshacer una recta**

Sea f(x) = 3x − 2. Calcula f(4). Encuentra la inversa f⁻¹ y comprueba que f⁻¹(f(4)) = 4.

**Ver la solución paso a paso**

1. f
   
   (4) = 3 · 4 − 2 = 12 − 2 = 10.
2. Para invertir, escribe
   
   y
   
   = 3
   
   x
   
   − 2 y despeja
   
   x
   
   :
   
   y
   
   + 2 = 3
   
   x
   
   , así que
   
   x
   
   = (
   
   y
   
   + 2) / 3.
3. La inversa es
   
   f
   
   ⁻¹(
   
   y
   
   ) = (
   
   y
   
   + 2) / 3.
4. Comprobación:
   
   f
   
   ⁻¹(10) = (10 + 2) / 3 = 12 / 3 = 4.

Resultado: f(4) = 10 y f⁻¹(y) = (y + 2) / 3

2

**La prueba de la recta horizontal**

Sea f(x) = x² − 4x. ¿En qué puntos corta la recta horizontal y = −3 a la gráfica? ¿Es f biyectiva? ¿Cómo se recorta el dominio para que tenga inversa?

**Ver la solución paso a paso**

1. Iguala:
   
   x
   
   ² − 4
   
   x
   
   = −3, es decir,
   
   x
   
   ² − 4
   
   x
   
   + 3 = 0.
2. Factoriza: (
   
   x
   
   − 1)(
   
   x
   
   − 3) = 0, así que
   
   x
   
   = 1 o
   
   x
   
   = 3.
3. Comprueba:
   
   f
   
   (1) = 1 − 4 = −3 y
   
   f
   
   (3) = 9 − 12 = −3. Son dos entradas distintas con la misma salida.
4. Como la recta corta en dos lugares,
   
   f
   
   no es inyectiva y por lo tanto no es biyectiva.
5. La parábola tiene su vértice en
   
   x
   
   = 2, a mitad de camino entre 1 y 3. Si se restringe a
   
   x
   
   ≥ 2, solo sube y cada recta horizontal la corta una sola vez.

Resultado: corta en x = 1 y x = 3; no es biyectiva; con x ≥ 2 sí es inyectiva

3

**Una red neuronal minúscula con ReLU**

Calcula h(x) = ReLU(2x − 1) para x = −1, 0, 1 y 2. ¿Es h inyectiva?

**Ver la solución paso a paso**

1. ReLU(
   
   z
   
   ) = máx(0,
   
   z
   
   ): deja pasar los positivos y cambia los negativos por 0.
2. x
   
   = −1: 2(−1) − 1 = −3, y ReLU(−3) = 0.
3. x
   
   = 0: 2(0) − 1 = −1, y ReLU(−1) = 0.
4. x
   
   = 1: 2(1) − 1 = 1, y ReLU(1) = 1.
5. x
   
   = 2: 2(2) − 1 = 3, y ReLU(3) = 3.
6. h
   
   (−1) =
   
   h
   
   (0) = 0: dos entradas distintas con la misma salida, así que no es inyectiva.

Resultado: 0, 0, 1, 3; no es inyectiva

En ML: es una neurona con peso 2, sesgo −1 y activación ReLU. Todo lo que cae por debajo de 0 se pierde y no se puede recuperar mirando la salida.

4

**De probabilidad a logit**

Una neurona con sigmoide entregó la probabilidad σ(z) = 0.8. ¿Qué valor de z calculó la red? Usa ln 4 ≈ 1.386.

**Ver la solución paso a paso**

1. La sigmoide es biyectiva de ℝ en (0, 1), y su inversa es el logit:
   
   z
   
   = ln(
   
   y
   
   / (1 −
   
   y
   
   )).
2. y
   
   / (1 −
   
   y
   
   ) = 0.8 / 0.2 = 4.
3. z
   
   = ln 4 ≈ 1.386.
4. Comprobación: σ(1.386) = 1 / (1 +
   
   e
   
   ^−1.386) = 1 / (1 + 0.25) = 1 / 1.25 = 0.8, porque
   
   e
   
   ^−ln 4 = 1/4.

Resultado: z ≈ 1.386

En ML: ese z es el «logit» que aparece en PyTorch antes de la sigmoide o del softmax.

5

**La regla de oro del logaritmo**

Calcula ln(0.5 × 0.25 × 0.5) de dos formas: multiplicando primero y sumando logaritmos. Usa ln 0.5 ≈ −0.693 y ln 0.25 ≈ −1.386.

**Ver la solución paso a paso**

1. Multiplicando: 0.5 × 0.25 = 0.125 y 0.125 × 0.5 = 0.0625. ln 0.0625 ≈ −2.773.
2. Sumando: ln 0.5 + ln 0.25 + ln 0.5 = −0.693 − 1.386 − 0.693 = −2.772.
3. Coinciden (la diferencia es solo de redondeo), porque ln(
   
   a
   
   ·
   
   b
   
   ) = ln
   
   a
   
   + ln
   
   b
   
   .

Resultado: ≈ −2.77 por los dos caminos

En ML: la entropía cruzada suma logaritmos de probabilidades en vez de multiplicarlas.

---

# Vectores: flechas y fichas de datos

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/04-vectores.html.

Un vector es una lista ordenada de números. Se puede ver de dos formas: como una **flecha** en el espacio o como una **ficha de datos**. Una casa con 120 m², 3 habitaciones y 2 baños es el vector [120, 3, 2], una flecha en un espacio de 3 dimensiones.

La operación estrella es el producto punto (*dot product*): multiplicas posición por posición y sumas. Mide cuánto apuntan dos vectores hacia el mismo lado.

**a** · **b** =

a

₁

b

₁ +

a

₂

b

₂ = ‖**a**‖ ‖**b**‖ cos θθ es el ángulo entre **a** y **b** · ‖**a**‖ = √(a₁² + a₂²), el largo de **a**

> **Laboratorio interactivo: Arrastra las puntas de las flechas**
>
> Pon las flechas en ángulo recto: el producto punto da 0. Ponlas en sentidos opuestos: da negativo.

### Suma

[1, 2] + [3, 1] = [4, 3]

Posición por posición. Gráficamente, una flecha a continuación de la otra.

### Por un número

2 · [1, 2] = [2, 4]

Estira o encoge la flecha sin cambiar su dirección.

### Similitud coseno

cos θ = a·b / (‖a‖‖b‖)

En inglés, *cosine similarity*: compara solo la dirección, sin importar el largo. 1 = misma dirección, 0 = sin relación, −1 = opuestos.

### Práctica (en la terminal): Producto punto, largo y coseno en Python

Repite las cuentas del módulo, incluida la similitud entre «gato», «perro» y «auto».

1. Abre una terminal (PowerShell en Windows, Terminal en macOS o Linux) y entra a Python: escribe el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/). Necesitas Python 3.8 o más reciente.
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import math
   a = [1, 2, 3]
   b = [4, 0, -1]
   sum(x * y for x, y in zip(a, b))
   # 1: producto punto
   math.hypot(3, 4)
   # 5.0: largo de [3, 4]
   math.dist([1, 2], [4, 6])
   # 5.0: distancia entre puntos
   coseno = lambda u, v: sum(x*y for x, y in zip(u, v)) / (math.hypot(*u) * math.hypot(*v))
   gato, perro, auto = [2, 1, 0], [2, 2, 1], [0, 1, 2]
   coseno(gato, perro)
   # 0.894...
   coseno(gato, auto)
   # 0.19999999999999996
   coseno([1, 2], [-4, 2])
   # 0.0: perpendiculares
   ```

**Qué observar:** salen los mismos números del ejercicio 4. El 0.19999999999999996 es 0.2 con un error de redondeo diminuto: la computadora guarda los decimales en binario y algunos no caben exactos.

### Práctica (en el navegador): Embeddings reales en el Embedding Projector

Un ***embedding*** (incrustación o representación vectorial) es la lista de números con que un modelo representa una palabra, una imagen o un producto, de modo que lo parecido quede cerca. Explora miles de palabras convertidas en vectores y busca sus vecinas por similitud coseno.

1. Abre el [Embedding Projector](https://projector.tensorflow.org/) de TensorFlow. Al abrirse carga solo el conjunto «Word2Vec 10K», de 10 000 palabras en inglés.
2. En el panel de la derecha, en el buscador («Search»), escribe `king` y haz clic en la palabra.
3. Mira la lista «Nearest points in the original space»: las palabras más cercanas y su distancia.
4. Prueba con `paris`, `dog` o `happy`.

**Qué observar:** las vecinas de «king» son palabras de realeza y las de «paris», otras ciudades. La distancia que muestra es la distancia coseno: 1 menos la similitud coseno. Cuanto más pequeña, más parecidas. La nube 3D es una proyección con PCA (*Principal Component Analysis*, análisis de componentes principales), la técnica del módulo 05.

> **Dónde aparece en ML.** Cada ejemplo de un *dataset* (conjunto de datos) es un vector. Los buscadores, los recomendadores y los sistemas **RAG** (*Retrieval-Augmented Generation*, generación aumentada por recuperación), que buscan documentos parecidos a la pregunta antes de responder, comparan *embeddings* con similitud coseno. Y una neurona calcula exactamente un producto punto: **w** · **x**.

### Pruébate

- **¿Cuánto vale [1, 2, 3] · [4, 0, −1]?**
  Respuesta: 1·4 + 2·0 + 3·(−1) = 4 + 0 − 3 = 1
- **¿Qué largo tiene el vector [3, 4]?**
  Respuesta: √(9 + 16) = √25 = 5

### Para investigar

1. ¿De dónde sale la fórmula **a** · **b** = ‖**a**‖ ‖**b**‖ cos θ? ¿Qué teorema de geometría la demuestra?Pista: busca «ley de los cosenos producto punto demostración».
2. ¿Cuándo conviene usar el producto punto sin normalizar en lugar de la similitud coseno?Pista: busca «dot product vs cosine similarity embeddings».
3. ¿Qué es la «maldición de la dimensionalidad»? ¿Qué le pasa a la distancia entre puntos al azar cuando hay 1000 dimensiones?Pista: busca «maldición de la dimensionalidad distancias».
4. ¿Cómo se entrenó word2vec y de dónde sale la famosa analogía rey − hombre + mujer ≈ reina?Pista: busca «word2vec Mikolov 2013».
5. El video del cap. 2 habla de bases. ¿Qué es una base de un espacio vectorial? ¿Es [1, 0], [0, 1] la única base del plano?Pista: busca «base e independencia lineal».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Vectors (Essence of linear algebra, cap. 1)](https://www.youtube.com/watch?v=fNk_zzaMoSs)Un vector como flecha y como lista de números, las dos miradas del módulo.
- [Linear combinations, span, and basis vectors (cap. 2)](https://www.youtube.com/watch?v=k7RM-ot2NWY)Qué significa que î y ĵ «generen» el plano.
- [Dot products and duality (cap. 9)](https://www.youtube.com/watch?v=LyGKycYT2v0)Por qué el producto punto mide proyecciones.

### Para saber más

- [julioprofe · vectores](https://www.youtube.com/@julioprofe/search?query=vectores)
- [Serrano.Academy · embeddings](https://www.youtube.com/@SerranoAcademy/search?query=embeddings) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Sumar y escalar**

Con **a** = [2, −1] y **b** = [1, 3], calcula **a** + **b** y 3**a** − **b**.

**Ver la solución paso a paso**

1. **a** + **b** = [2 + 1, −1 + 3] = [3, 2].
2. 3**a** = [3 · 2, 3 · (−1)] = [6, −3].
3. 3**a** − **b** = [6 − 1, −3 − 3] = [5, −6].

Resultado: **a** + **b** = [3, 2] y 3**a** − **b** = [5, −6]

2

**Largo y distancia**

Calcula ‖[6, 8]‖ y la distancia entre los puntos **p** = [1, 2] y **q** = [4, 6].

**Ver la solución paso a paso**

1. ‖[6, 8]‖ = √(6² + 8²) = √(36 + 64) = √100 = 10.
2. La distancia es el largo de la diferencia: **q** − **p** = [4 − 1, 6 − 2] = [3, 4].
3. ‖[3, 4]‖ = √(9 + 16) = √25 = 5.

Resultado: 10 y 5

En ML: k vecinos más cercanos (*k-nearest neighbors*, k-NN; módulo [12](https://aaramirez.github.io/mate/12-modelos.html)) usa exactamente esta distancia para decidir quién se parece a quién.

3

**¿Perpendiculares?**

¿Qué ángulo forman **a** = [1, 2] y **b** = [−4, 2]? ¿Y **a** con **c** = [−1, −2]?

**Ver la solución paso a paso**

1. **a** · **b** = 1 · (−4) + 2 · 2 = −4 + 4 = 0. Si el producto punto es 0, cos θ = 0 y θ = 90°.
2. **c** = −1 · **a**: es la misma flecha dada vuelta. **a** · **c** = −1 − 4 = −5.
3. ‖**a**‖ = ‖**c**‖ = √5, así que cos θ = −5 / (√5 · √5) = −5 / 5 = −1, y θ = 180°.

Resultado: **a** y **b** forman 90°; **a** y **c** forman 180° (opuestos)

4

**Embeddings y similitud coseno**

Tres palabras tienen estos embeddings de juguete: gato = [2, 1, 0], perro = [2, 2, 1] y auto = [0, 1, 2]. ¿Qué palabra se parece más a «gato»? Usa √5 ≈ 2.236.

**Ver la solución paso a paso**

1. Largos: ‖gato‖ = √(4 + 1 + 0) = √5 ≈ 2.236; ‖perro‖ = √(4 + 4 + 1) = √9 = 3; ‖auto‖ = √(0 + 1 + 4) = √5 ≈ 2.236.
2. gato · perro = 2·2 + 1·2 + 0·1 = 4 + 2 + 0 = 6. Coseno = 6 / (2.236 · 3) = 6 / 6.708 ≈ 0.894.
3. gato · auto = 2·0 + 1·1 + 0·2 = 1. Coseno = 1 / (2.236 · 2.236) = 1 / 5 = 0.2.
4. 0.894 está mucho más cerca de 1 que 0.2.

Resultado: «perro» (≈ 0.894) se parece mucho más a «gato» que «auto» (0.2)

En ML: un buscador semántico o un sistema RAG hace esta misma cuenta con vectores de cientos de dimensiones.

5

**Una neurona es un producto punto**

Una neurona tiene pesos (*weights*) **w** = [0.5, −1, 2] y sesgo (*bias*) b = −1, un número que se suma al final para subir o bajar el resultado. Recibe la ficha de datos **x** = [4, 1, 0.5]. Calcula z = **w** · **x** + b y su salida con ReLU.

**Ver la solución paso a paso**

1. Posición por posición: 0.5 · 4 = 2, (−1) · 1 = −1, 2 · 0.5 = 1.
2. **w** · **x** = 2 − 1 + 1 = 2.
3. z
   
   = 2 + (−1) = 1.
4. ReLU(1) = 1, porque es positivo.

Resultado: z = 1 y la salida es 1

En ML: el peso negativo hace que la segunda variable reste en vez de sumar. Lo verás completo en el módulo [13](https://aaramirez.github.io/mate/13-neurona.html).

---

# Matrices: tablas que transforman

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/05-matrices.html.

Una matriz es una tabla de números con m filas y n columnas. Tu dataset ya es una matriz: cada fila es un ejemplo y cada columna una variable. Pero la idea poderosa es otra: una matriz es una máquina que transforma vectores.

Para multiplicar, cada casilla del resultado es el producto punto de una **fila** de la primera matriz con una **columna** de la segunda. Por eso las dimensiones internas deben coincidir:

(

m

× **n**) · (**n** ×

p

) = (

m

×

p

)

> **Laboratorio interactivo: Multiplicación de matrices**

> **Laboratorio interactivo: Una matriz deforma el plano**
>
> Las columnas de la matriz dicen a dónde van las flechas base î = [1, 0] y ĵ = [0, 1]. El determinante mide cuánto crece o se encoge el área del cuadrado.

### Práctica (en la terminal): Multiplica matrices con NumPy

Usa NumPy, la librería de arreglos numéricos sobre la que se apoyan PyTorch (librería de Python para redes neuronales) y scikit-learn (librería de Python para ML clásico), para comprobar el ejercicio 1 y provocar un error de forma.

1. Instala NumPy una sola vez, desde la terminal (no dentro de Python) con el comando de tu sistema:
   
   ```
   # Windows
   py -m pip install numpy
   
   # macOS y Linux
   python3 -m pip install numpy
   ```
2. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import numpy as np
   A = np.array([[1, 2], [3, 4]])
   B = np.array([[2, 0], [1, -1]])
   A @ B
   # [[ 4, -2], [10, -4]]
   B @ A
   # [[ 2,  4], [-2, -2]]
   np.linalg.det(np.array([[2, 1], [0, 3]]))
   # 6.0
   np.ones((2, 3)) @ np.ones((2, 3))
   # ValueError
   (np.ones((32, 784)) @ np.ones((784, 128))).shape
   # (32, 128)
   ```

**Qué observar:** `@` es la multiplicación de matrices. `A @ B` y `B @ A` dan resultados distintos: el orden importa. El `ValueError` dice que 3 ≠ 2, la misma regla de las dimensiones internas que provoca los errores de *shape* (forma: las dimensiones del arreglo) en PyTorch. El atributo `.shape` devuelve justamente esas dimensiones.

> **Dónde aparece en ML.** Una capa de una red neuronal es **W****x** + **b**: una matriz de pesos transformando el vector de entrada. Las GPU (*Graphics Processing Unit*, unidad de procesamiento gráfico: chips con miles de núcleos que hacen muchas cuentas a la vez) se usan en ML porque multiplican matrices gigantes muy rápido. Cuando PyTorch se queja de un error de *shape*, casi siempre es la regla de las dimensiones de arriba.

## Autovectores y autovalores: las direcciones que no giran

En el laboratorio de arriba, casi todas las flechas cambian de dirección al aplicar la matriz. Pero muchas matrices tienen unas pocas direcciones especiales que **no giran**: la matriz solo las estira, las encoge o les da la vuelta. Esas direcciones son los **autovectores** (en inglés, *eigenvectors*) y el factor de estiramiento es su **autovalor** (*eigenvalue*, también llamado valor propio), que se escribe con la letra griega λ («lambda»).

A**v** = λ**v**

Se lee: «aplicar la matriz A al vector **v** da lo mismo que multiplicarlo por el número λ». Una matriz, que en general es una máquina complicada, a lo largo de sus autovectores se comporta como un simple número.

### λ > 1

A**v** = 3**v**

La dirección se estira. Si se aplica la matriz muchas veces, crece sin control.

### 0 < λ < 1

A**v** = 0.5**v**

La dirección se encoge. Aplicada muchas veces, se apaga hacia 0.

### λ < 0

A**v** = −**v**

La flecha se da la vuelta y queda sobre la misma recta, apuntando al lado contrario.

### λ = 0

A**v** = **0**

La matriz aplasta esa dirección hasta un punto: se pierde información y el determinante es 0.

> **Laboratorio interactivo: Caza de autovectores**
>
> Gira **v** y mira cuándo A**v** queda sobre la misma recta. Las líneas punteadas marcan los autovectores. La matriz es A = [[a, b], [c, d]]: la primera columna es a dónde va î.

**¿Cómo se calculan?** Si A**v** = λ**v**, entonces (A − λI)**v** = **0** con **v** ≠ **0**. Eso solo pasa si A − λI aplasta el plano, es decir, si su determinante es 0. Para una matriz de 2 × 2 sale una ecuación de segundo grado:

det(A − λI) = λ² − (a + d)·λ + (ad − bc) = 0

Por ejemplo, con A = [[2, 1], [1, 2]]: λ² − 4λ + 3 = 0, así que λ = 3 y λ = 1. Dos atajos útiles: **la suma de los autovalores es la traza** (a + d) y **su producto es el determinante** (ad − bc). Si la ecuación no tiene soluciones reales, como en una rotación, no hay ninguna dirección que se salve de girar.

### Práctica (en la terminal): Autovalores con una línea de NumPy

Pídele a NumPy los autovalores del ejercicio 4 y comprueba que **A****v** = λ**v**.

1. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import numpy as np
   A = np.array([[4, 1], [2, 3]])
   valores, vectores = np.linalg.eig(A)
   valores
   # 5 y 2
   vectores
   # cada columna es un autovector
   A @ vectores[:, 0]
   # lo mismo que...
   valores[0] * vectores[:, 0]
   # ...multiplicar por λ = 5
   np.linalg.eig(np.array([[0, -1], [1, 0]]))[0]
   # rotación de 90°
   ```

**Qué observar:** NumPy entrega los autovectores con largo 1: [0.707, 0.707] es [1, 1] encogido, y [−0.447, 0.894] apunta en la misma recta que [1, −2]. Con la rotación aparecen números con `j` (imaginarios): ninguna dirección real se salva de girar. Según tu versión de NumPy, los valores reales pueden verse como `5.+0.j`; el `+0.j` solo dice que no tienen parte imaginaria.

## Componentes principales (PCA): autovectores de los datos

Imagina una nube de datos con dos variables muy relacionadas, como la estatura y el peso. Los puntos forman una elipse inclinada. El **análisis de componentes principales** (PCA, *Principal Component Analysis*) busca la dirección en la que los datos **más varían**, para describirlos con menos números perdiendo lo mínimo.

La sorpresa es que esa dirección es un autovector. Se resume la forma de la nube en la **matriz de covarianza** Σ: en su diagonal están las varianzas de cada variable y fuera de ella, cuánto varían juntas. Los autovectores de Σ son los ejes de la elipse y cada autovalor es la varianza de los datos a lo largo de su eje.

1. **Centrar:** restar el promedio de cada variable, para que la nube quede alrededor del origen.
2. **Covarianza:** calcular Σ = XᵀX / (n − 1), una matriz simétrica de d × d. Aquí X es la matriz de datos centrados (n filas, una por ejemplo, y d columnas, una por variable) y Xᵀ es X **transpuesta** (*transpose*): sus filas pasan a ser columnas, así que es de d × n y (d × n) · (n × d) = d × d.
3. **Autovectores:** los de Σ son las componentes principales; ordenarlos de mayor a menor autovalor.
4. **Elegir k:** quedarse con las k primeras. La fracción de varianza que conservan es (λ₁ + … + λₖ) / (λ₁ + … + λ_d).
5. **Proyectar:** cada dato se reemplaza por su producto punto con esas k direcciones. Pasa de d números a k.

> **Laboratorio interactivo: Busca la dirección de máxima varianza**
>
> Cada punto cae sobre el eje con una línea fina: eso es proyectar. La curva de la derecha muestra la varianza de las proyecciones para cada ángulo. Su máximo es λ₁ y ocurre justo en el primer autovector; su mínimo es λ₂.

### Práctica (en el navegador): PCA explicado visualmente

Arrastra puntos y mira cómo los ejes de PCA siguen la forma de la nube.

1. Abre [Principal Component Analysis, Explained Visually](https://setosa.io/ev/principal-component-analysis/) (en inglés).
2. En el ejemplo 2D arrastra los puntos para formar una nube larga e inclinada. Mira cómo se mueven los ejes pc1 y pc2.
3. Baja al ejemplo 3D, gira la nube con el ratón y pulsa «show PCA».

**Qué observar:** pc1 siempre sigue la dirección larga de la nube: es el autovector de mayor autovalor de la covarianza. Si la nube es casi redonda, pc1 y pc2 saltan sin rumbo: los dos autovalores son casi iguales y ninguna dirección domina.

> **Dónde aparecen los autovalores en ML.** **PCA** comprime datos, quita ruido y permite dibujar en 2D datasets de cientos de variables. Los **embeddings** (representaciones vectoriales: cada palabra o imagen se convierte en un vector de cientos de números) se suelen visualizar así. El algoritmo **PageRank** de Google es el autovector con λ = 1 de la matriz de enlaces. En una red recurrente (*RNN*, *Recurrent Neural Network*: una red que aplica la misma matriz de pesos en cada paso de una secuencia), si los autovalores de esa matriz son mayores que 1 los gradientes **explotan**, y si son menores que 1 se **desvanecen**. Los autovalores del hessiano (*Hessian*, la matriz de segundas derivadas) dicen qué tan curva es la pérdida en cada dirección, y de eso depende la tasa de aprendizaje (*learning rate*, el tamaño de cada paso del entrenamiento) que se puede usar.

### Pruébate

- **A = [[3, 0], [0, 1]]. ¿Cuáles son sus autovalores y autovectores?**
  Respuesta: λ = 3 con el eje x, [1, 0], y λ = 1 con el eje y, [0, 1]. En una matriz diagonal se leen directamente.
- **Los autovalores de una covarianza son 9 y 1. ¿Cuánta varianza conserva PCA con una sola componente?**
  Respuesta: 9 / (9 + 1) = 90 %.
- **¿Qué forma tiene el resultado de (32 × 784) · (784 × 128)?**
  Respuesta: 32 × 128 (las 784 del medio coinciden y desaparecen)
- **¿Se puede multiplicar (2 × 3) · (2 × 3)?**
  Respuesta: No: 3 ≠ 2. Habría que transponer la segunda: (2 × 3) · (3 × 2) = 2 × 2

### Para investigar

1. ¿Por qué **AB** casi nunca es igual a **BA**? Piensa en matrices como transformaciones.Pista: busca «multiplicación de matrices no conmutativa composición» y prueba rotar y luego cizallar.
2. ¿Qué es la descomposición en valores singulares (SVD) y por qué las librerías la usan para calcular PCA?Pista: busca «SVD y PCA relación».
3. El módulo dice que PageRank es un autovector. ¿Cómo se calcula ese autovector para una matriz con miles de millones de páginas?Pista: busca «método de la potencia PageRank».
4. ¿De dónde viene el prefijo alemán «eigen» y por qué en español se dice «autovalor» o «valor propio»?Pista: busca «eigen Hilbert etimología».
5. El módulo dice que los autovalores del hessiano limitan la tasa de aprendizaje. ¿Por qué el paso máximo estable es 2 / λ_máx?Pista: busca «tasa de aprendizaje autovalor máximo hessiano».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Linear transformations and matrices (cap. 3)](https://www.youtube.com/watch?v=kYB8IZa5AuE)Las columnas de la matriz son a dónde van î y ĵ, igual que en el laboratorio.
- [Matrix multiplication as composition (cap. 4)](https://www.youtube.com/watch?v=XkY2DOUCWMU)Multiplicar matrices es aplicar una transformación después de otra.
- [The determinant (cap. 6)](https://www.youtube.com/watch?v=Ip3X9LOh2dk)El determinante como factor de cambio de área.
- [Eigenvectors and eigenvalues (cap. 14)](https://www.youtube.com/watch?v=PFDu9oVAE-g)Las direcciones que una transformación solo estira, con las mismas animaciones del laboratorio.

### Para saber más

- [StatQuest · PCA paso a paso](https://www.youtube.com/watch?v=FgakZw6K1QQ) · EN
- [julioprofe · multiplicación de matrices](https://www.youtube.com/@julioprofe/search?query=multiplicaci%C3%B3n%20de%20matrices)
- [math2me · matrices](https://www.youtube.com/@math2me/search?query=matrices)
- [Steve Brunton · álgebra lineal aplicada](https://www.youtube.com/@Eigensteve/search?query=matrix) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Multiplicar dos matrices**

Calcula **AB** con **A** = [[1, 2], [3, 4]] y **B** = [[2, 0], [1, −1]].

**Ver la solución paso a paso**

1. Cada casilla es fila de **A** · columna de **B**. Las columnas de **B** son [2, 1] y [0, −1].
2. Fila 1 · columna 1: 1·2 + 2·1 = 2 + 2 = 4. Fila 1 · columna 2: 1·0 + 2·(−1) = −2.
3. Fila 2 · columna 1: 3·2 + 4·1 = 6 + 4 = 10. Fila 2 · columna 2: 3·0 + 4·(−1) = −4.

Resultado: **AB** = [[4, −2], [10, −4]]

2

**Una capa de red: Wx + b**

Una capa tiene 2 entradas y 3 neuronas, con **W** = [[1, −1], [2, 0], [0, 1]] y **b** = [0, −1, 1]. Calcula la salida para **x** = [3, 2]. ¿Qué forma tiene **W** y cuántos parámetros tiene la capa?

**Ver la solución paso a paso**

1. Forma: (3 × 2) · (2 × 1) = (3 × 1). Las dimensiones internas (2 y 2) coinciden, así que se puede multiplicar.
2. Neurona 1: 1·3 + (−1)·2 = 1; más el sesgo 0: 1.
3. Neurona 2: 2·3 + 0·2 = 6; más el sesgo −1: 5.
4. Neurona 3: 0·3 + 1·2 = 2; más el sesgo 1: 3.
5. Parámetros: 3 × 2 = 6 pesos más 3 sesgos = 9.

Resultado: **Wx** + **b** = [1, 5, 3]; **W** es de 3 × 2 y la capa tiene 9 parámetros

En ML: en PyTorch es `nn.Linear(2, 3)`, que guarda el peso con forma (3, 2), como aquí.

3

**Leer una transformación**

Sea **A** = [[2, 1], [0, 3]]. ¿A dónde van î y ĵ? ¿Cuánto vale **A**[1, 1]? ¿Por cuánto multiplica las áreas?

**Ver la solución paso a paso**

1. Las columnas dicen a dónde van las flechas base: î = [1, 0] va a la columna 1, [2, 0]; ĵ = [0, 1] va a la columna 2, [1, 3].
2. [1, 1] = î + ĵ, así que va a [2, 0] + [1, 3] = [3, 3]. Con la cuenta directa: [2·1 + 1·1, 0·1 + 3·1] = [3, 3].
3. Determinante:
   
   ad
   
   −
   
   bc
   
   = 2·3 − 1·0 = 6. El cuadrado unidad pasa a tener área 6.

Resultado: î → [2, 0], ĵ → [1, 3], [1, 1] → [3, 3] y las áreas se multiplican por 6

4

**Autovalores y autovectores**

Encuentra los autovalores y un autovector de cada uno para **A** = [[4, 1], [2, 3]].

**Ver la solución paso a paso**

1. Traza = 4 + 3 = 7 y determinante = 4·3 − 1·2 = 10.
2. La ecuación es λ² − 7λ + 10 = 0, que se factoriza (λ − 5)(λ − 2) = 0. Así que λ = 5 y λ = 2. Comprueba: 5 + 2 = 7 (la traza) y 5 · 2 = 10 (el determinante).
3. Para λ = 5: **A** − 5**I** = [[−1, 1], [2, −2]]. La primera fila pide −
   
   v
   
   ₁ +
   
   v
   
   ₂ = 0, así que **v** = [1, 1]. Comprueba: **A**[1, 1] = [4 + 1, 2 + 3] = [5, 5] = 5 · [1, 1].
4. Para λ = 2: **A** − 2**I** = [[2, 1], [2, 1]]. Pide 2
   
   v
   
   ₁ +
   
   v
   
   ₂ = 0, así que **v** = [1, −2]. Comprueba: **A**[1, −2] = [4 − 2, 2 − 6] = [2, −4] = 2 · [1, −2].

Resultado: λ = 5 con [1, 1] y λ = 2 con [1, −2]

5

**PCA a mano**

Los datos centrados tienen covarianza **Σ** = [[5, 2], [2, 2]]. Encuentra la primera componente principal y la varianza que conserva. Después proyecta el dato centrado [3, 1] sobre ella. Usa √5 ≈ 2.236.

**Ver la solución paso a paso**

1. Traza = 5 + 2 = 7 y determinante = 5·2 − 2·2 = 6. La ecuación es λ² − 7λ + 6 = 0, es decir, (λ − 6)(λ − 1) = 0, así que λ₁ = 6 y λ₂ = 1.
2. Autovector de λ₁ = 6: **Σ** − 6**I** = [[−1, 2], [2, −4]]. Pide −
   
   v
   
   ₁ + 2
   
   v
   
   ₂ = 0, así que **v** = [2, 1]. Comprueba: **Σ**[2, 1] = [10 + 2, 4 + 2] = [12, 6] = 6 · [2, 1].
3. Se normaliza para que mida 1: ‖[2, 1]‖ = √5, así que **u** = [2, 1] / √5 ≈ [0.894, 0.447].
4. Varianza conservada con una componente: 6 / (6 + 1) = 6/7 ≈ 85.7 %.
5. Proyección: [3, 1] · **u** = (3·2 + 1·1) / √5 = 7 / 2.236 ≈ 3.13.

Resultado: componente ≈ [0.894, 0.447], conserva ≈ 85.7 % de la varianza, y [3, 1] se resume en un solo número: ≈ 3.13

En ML: así se reduce de 2 variables a 1 perdiendo solo ≈ 14 % de la información. Con 1000 variables la idea es la misma.

---

# Límites y continuidad

*La idea que sostiene todo el cálculo: a qué valor se acerca una función, aunque no pueda tocarlo. Sin límites no hay derivadas ni integrales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/06-limites.html.

## ¿A qué valor se acerca?

Toma f(x) = (x² − 1) / (x − 1). Si intentas calcular f(1) obtienes 0 / 0, que no significa nada. Pero puedes preguntar otra cosa: cuando x se acerca mucho a 1, ¿a qué valor se acerca f(x)?

Prueba con x = 0.9, 0.99, 0.999: obtienes 1.9, 1.99, 1.999. Y desde el otro lado, con 1.1, 1.01, 1.001: obtienes 2.1, 2.01, 2.001. Los dos lados se acercan a 2. Eso se escribe así:

lím_x→1 (

x

² − 1) / (

x

− 1) = 2Se lee: «el límite cuando x tiende a 1 es 2»

El límite no pregunta qué pasa **en** el punto, sino **cerca** del punto. Por eso existe aunque f(1) no esté definida. Se miran los dos lados: el **límite por la izquierda** (valores menores que el punto) y el **límite por la derecha** (valores mayores). Si coinciden, el límite existe.

> **Laboratorio interactivo: Acércate al punto desde los dos lados**
>
> Desliza el control hacia la derecha para acercarte: δ va de 1 a 0.001. Los puntos naranjas son f(a − δ) y f(a + δ). Un círculo vacío marca un valor que la función no toma. El caso «ReLU» es la función ReLU (*Rectified Linear Unit*, unidad lineal rectificada), f(x) = máx(0, x): deja pasar los positivos y convierte los negativos en 0. Es la más usada en redes neuronales.

### Práctica (en la terminal): Acércate al punto en Python

Calcula la función del módulo cada vez más cerca de 1, desde los dos lados.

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
   f = lambda x: (x**2 - 1) / (x - 1)
   f(1)
   # ZeroDivisionError: division by zero
   f(0.9), f(1.1)
   # (1.9, 2.1)
   f(0.999), f(1.001)
   # (1.998..., 2.000...)
   f(0.999999), f(1.000001)
   # (1.999999..., 2.000001...)
   ```

**Qué observar:** en 1 la función no existe, pero los dos lados se acercan a 2: eso es el límite. Los dígitos raros del final, como 1.9989999999999712, son redondeo de la computadora, no matemática.

## La definición precisa: ε y δ

«Acercarse» suena vago. La definición formal lo vuelve un desafío entre dos personas. Una dice: «quiero que f(x) quede a menos de ε del límite L». La otra responde: «basta con tomar x a menos de δ del punto a». Si la segunda siempre puede responder, por pequeño que sea ε, el límite es L.

lím_x→a

f

(

x

) =

L

⇔ para todo ε > 0 existe δ > 0 tal que 0 < |

x

−

a

| < δ ⇒ |

f

(

x

) −

L

| < ε

> **Laboratorio interactivo: Pide un margen ε y mira qué δ hace falta**
>
> Función: f(x) = 0.5x² + 1, con a = 2 y L = 3. La franja azul es el margen ε alrededor de L. La franja naranja es la distancia δ alrededor de a. Mientras la curva dentro de la franja naranja no se salga de la azul, el desafío está ganado.

## Límites al infinito y límites de sucesiones

También se puede preguntar qué pasa cuando x crece sin parar, o cuando avanzamos en una lista infinita de números. Esta segunda idea es la que convierte las sumas en [integrales](https://aaramirez.github.io/mate/08-integrales.html).

### Cuando x crece

lím (x→∞) 1/x = 0

La fracción se hace tan pequeña como quieras, aunque nunca llega exactamente a 0.

### La sigmoide

σ(x) → 1 si x → ∞; σ(x) → 0 si x → −∞

La sigmoide (*sigmoid*) es σ(x) = 1 / (1 + e^−x), una curva en forma de S. Por eso sus salidas sirven como probabilidades: nunca se salen de (0, 1).

### Razón de funciones

lím (x→∞) (2x+1)/(x+1) = 2

El comportamiento que viste en el [módulo 01](https://aaramirez.github.io/mate/01-aritmetica.html), escrito como límite.

### Una sucesión

1, 1/2, 1/3, 1/4, … → 0

Una lista infinita de números puede acercarse a un valor. Las sumas de Riemann S₁, S₂, S₃… (sumas de rectángulos cada vez más angostos que aproximan un área, [módulo 08](https://aaramirez.github.io/mate/08-integrales.html)) hacen lo mismo con el área.

### Práctica (en el navegador): Límites con WolframAlpha

Pide límites en palabras y compara con los resultados del módulo.

1. Abre [WolframAlpha](https://www.wolframalpha.com/).
2. Escribe `limit (x^2-1)/(x-1) as x->1`.
3. Escribe `limit (3x^2+5)/(x^2+1) as x->infinity`.
4. Escribe `limit 1/x as x->0`.
5. Escribe `limit (1+1/n)^n as n->infinity`.

**Qué observar:** los dos primeros dan 2 y 3, como el primer laboratorio y el ejercicio 4. Con 1/x en 0 te dirá que el límite no existe y mostrará los dos límites laterales: −∞ por la izquierda y +∞ por la derecha. El último es una sucesión que converge a un número famoso: e.

## Continuidad: dibujar sin levantar el lápiz

Una función es **continua** en un punto a cuando no tiene saltos, huecos ni explosiones allí. En términos de límites, se piden tres cosas a la vez:

1. f(a) existe: la función tiene un valor en el punto.
2. El límite cuando x → a existe: los dos lados se acercan al mismo número.
3. Los dos coinciden: lím_x→a f(x) = f(a).

### Discontinuidad removible

un agujero

El límite existe pero no coincide con f(a), o f(a) no existe. Se arregla rellenando un solo punto.

### De salto

izquierda ≠ derecha

Los límites laterales existen pero son distintos. Ejemplo: la función escalón.

### Infinita

una asíntota vertical

La función crece sin límite al acercarse al punto. Ejemplo: 1/x en 0.

Vuelve al primer laboratorio: los casos «Continua» y «ReLU» cumplen las tres condiciones; los demás fallan al menos una. La lectura de abajo te dice cuál.

### Práctica (en el navegador): Cierra el salto en Desmos

Arma la función por tramos del ejercicio 2 y busca el valor de k que la vuelve continua.

1. Abre [Desmos](https://www.desmos.com/calculator).
2. Escribe `f(x)={x<2: x^2, kx}` y acepta el deslizador para
   
   k
   
   .
3. Mueve
   
   k
   
   hasta que los dos tramos se unan en
   
   x
   
   = 2.
4. En otra fila escribe `y=1/x`.

**Qué observar:** solo con k = 2 los tramos se juntan en el punto (2, 4); con cualquier otro valor hay un salto. 1/x muestra el tercer tipo: una discontinuidad infinita, con su asíntota vertical en 0.

## Repaso del módulo

> **Dónde aparece en ML.** La [derivada](https://aaramirez.github.io/mate/07-derivadas.html) se define con un límite, y la [integral](https://aaramirez.github.io/mate/08-integrales.html) también. Para entrenar con descenso del gradiente (*gradient descent*: ajustar los pesos con pasos pequeños en la dirección que más reduce el error, [módulo 10](https://aaramirez.github.io/mate/10-gradiente.html)) la red debe ser continua: la función escalón del perceptrón (*perceptron*, uno de los primeros modelos de neurona artificial) original tiene un salto y su derivada vale 0 en casi todas partes, así que no da ninguna señal para aprender. Por eso se reemplazó por la sigmoide, que es continua y suave. ReLU es continua, aunque tiene una esquina en 0. Y el ε que ves en el código, como `log(p + 1e-9)` o `a / (b + 1e-8)`, existe para esquivar asíntotas.

### Pruébate

- **¿Cuánto vale lím (x→3) (x² − 9) / (x − 3)?**
  Respuesta: (x − 3)(x + 3) / (x − 3) = x + 3 → 6
- **¿Es continua f(x) = |x| en x = 0?**
  Respuesta: Sí: los dos límites laterales valen 0 y f(0) = 0. Tiene una esquina, pero no un salto.
- **¿Cuánto vale lím (x→∞) (3x + 2) / (x − 1)?**
  Respuesta: 3 (el cociente de las pendientes)

### Para investigar

1. Newton y Leibniz usaron derivadas sin una definición precisa de límite. ¿Quiénes escribieron la definición ε-δ, casi dos siglos después?Pista: busca «Cauchy Weierstrass definición épsilon delta».
2. El video de 3Blue1Brown nombra la regla de L'Hôpital. ¿Qué dice y cuándo se puede usar para resolver un 0/0?Pista: busca «regla de L'Hôpital condiciones».
3. ¿Existe una función continua en todas partes que no tenga pendiente en ningún punto?Pista: busca «función de Weierstrass».
4. 0/0 es una «forma indeterminada». ¿Cuáles son las otras y por qué se llaman así?Pista: busca «formas indeterminadas lista».
5. El módulo dice que el perceptrón original usaba una función escalón. ¿Quién lo inventó y cómo aprendía sin derivadas?Pista: busca «perceptrón Rosenblatt 1958 regla de aprendizaje».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Limits, L'Hôpital's rule, and epsilon delta definitions (cap. 7)](https://www.youtube.com/watch?v=kfF40MiS7zA)Límites, el juego ε-δ y cómo resolver un 0/0.

### Para saber más

- [julioprofe · límites](https://www.youtube.com/@julioprofe/search?query=l%C3%ADmites)
- [julioprofe · continuidad](https://www.youtube.com/@julioprofe/search?query=continuidad)
- [math2me · límites](https://www.youtube.com/@math2me/search?query=l%C3%ADmites)
- [Khan Academy Español · límites laterales](https://www.youtube.com/results?search_query=khan+academy+espa%C3%B1ol+l%C3%ADmites+laterales)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Un 0 / 0 que sí tiene respuesta**

Calcula lím_x→3 (x² − 9) / (x − 3).

**Ver la solución paso a paso**

1. Si reemplazas
   
   x
   
   = 3 obtienes (9 − 9) / (3 − 3) = 0 / 0. Eso no es una respuesta: hay que reescribir la expresión.
2. El numerador es una diferencia de cuadrados:
   
   x
   
   ² − 9 = (
   
   x
   
   − 3)(
   
   x
   
   + 3).
3. Para
   
   x
   
   ≠ 3 se puede cancelar el factor (
   
   x
   
   − 3), y el límite solo mira valores cercanos a 3, nunca el 3 mismo:
   
   (
   
   x
   
   − 3)(
   
   x
   
   + 3) / (
   
   x
   
   − 3) =
   
   x
   
   + 3
4. Ahora sí se reemplaza: 3 + 3 = 6. Comprueba con números:
   
   x
   
   = 2.99 da 5.99 y
   
   x
   
   = 3.01 da 6.01.

Resultado: el límite es 6, aunque la función no está definida en 3.

2

**Elegir k para que no haya salto**

Sea f(x) = x² si x < 2, y f(x) = k·x si x ≥ 2. ¿Qué valor de k hace que f sea continua en x = 2? ¿Qué pasa si k = 3?

**Ver la solución paso a paso**

1. Límite por la izquierda (
   
   x
   
   < 2, se usa
   
   x
   
   ²): 2² = 4.
2. Límite por la derecha (
   
   x
   
   ≥ 2, se usa
   
   k
   
   ·
   
   x
   
   ):
   
   k
   
   ·2 = 2
   
   k
   
   . Además
   
   f
   
   (2) = 2
   
   k
   
   .
3. Continua significa que los dos lados coinciden entre sí y con el valor de la función:
   
   4 = 2
   
   k
   
   →
   
   k
   
   = 2
4. Con
   
   k
   
   = 3, por la derecha se llega a 6 y por la izquierda a 4. Los lados no coinciden: el límite no existe y hay una **discontinuidad de salto** de altura 2.

Resultado: k = 2. Con k = 3 la función salta de 4 a 6.

3

**Ganar el juego ε-δ**

Para lím_x→1 (2x + 1) = 3, el retador pide ε = 0.1. ¿Qué δ le respondes? ¿Y para cualquier ε?

**Ver la solución paso a paso**

1. Queremos que la salida esté a menos de ε de 3: |(2
   
   x
   
   + 1) − 3| < ε.
2. Simplifica: |2
   
   x
   
   − 2| = 2·|
   
   x
   
   − 1|. La condición queda 2·|
   
   x
   
   − 1| < ε.
3. Divide entre 2:
   
   |
   
   x
   
   − 1| < ε / 2
4. Con ε = 0.1 basta δ = 0.05. Comprueba:
   
   x
   
   = 1.04 da 2·1.04 + 1 = 3.08, que está a 0.08 de 3, menos que 0.1.

Resultado: δ = 0.05; en general δ = ε / 2 siempre gana.

4

**Hacia el infinito**

Calcula lím_x→∞ (3x² + 5) / (x² + 1), y luego los límites de la sigmoide σ(x) = 1 / (1 + e^−x) cuando x → ∞ y cuando x → −∞.

**Ver la solución paso a paso**

1. Divide arriba y abajo entre
   
   x
   
   ², la potencia más alta:
   
   (3 + 5/
   
   x
   
   ²) / (1 + 1/
   
   x
   
   ²)
2. Cuando
   
   x
   
   crece, 5/
   
   x
   
   ² y 1/
   
   x
   
   ² se acercan a 0. Queda 3 / 1 = 3.
3. Sigmoide con
   
   x
   
   → ∞:
   
   e
   
   ^−x → 0, así que σ → 1 / (1 + 0) = 1.
4. Sigmoide con
   
   x
   
   → −∞:
   
   e
   
   ^−x crece sin límite, el denominador se hace enorme y σ → 0.

Resultado: 3; la sigmoide tiende a 1 y a 0, sin tocarlos nunca.

En ML: por eso la sigmoide sirve para dar probabilidades. Su salida siempre queda entre 0 y 1 ([módulo 03](https://aaramirez.github.io/mate/03-funciones.html)).

5

**El piso del error**

Al entrenar un modelo, el error después de n épocas (*epochs*, pasadas completas por los datos) sigue la sucesión e_n = 2 + 8 / n. Calcula e_1, e_4 y e_100. ¿A qué valor converge el error?

**Ver la solución paso a paso**

1. e
   
   _1 = 2 + 8/1 = 10.
   
   e
   
   _4 = 2 + 8/4 = 4.
   
   e
   
   _100 = 2 + 8/100 = 2.08.
2. Cuando
   
   n
   
   → ∞, 8/
   
   n
   
   → 0:
   
   lím_n→∞ (2 + 8/
   
   n
   
   ) = 2
3. El error baja cada vez menos: de 10 a 4 en tres épocas, y de 4 a 2.08 en noventa y seis más. Nunca baja de 2.

Resultado: 10, 4 y 2.08; el error converge a 2.

En ML: las curvas de pérdida se ven así. Cuando la curva se aplana cerca de su límite, entrenar más casi no ayuda, y ese es el momento de detenerse ([módulo 11](https://aaramirez.github.io/mate/11-regresion.html)).

---

# Derivadas: cuánto cambia la salida

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/07-derivadas.html.

La derivada responde una sola pregunta: si muevo un poquito la entrada, ¿cuánto se mueve la salida? Gráficamente es la pendiente de la recta que toca la curva en un punto (la tangente).

Se calcula con un [límite](https://aaramirez.github.io/mate/06-limites.html): acercando dos puntos de la curva hasta que casi se tocan. Achica h y mira cómo la recta secante (punteada) se convierte en la tangente.

f

′(

x

) = lím_h→0 [

f

(

x

+

h

) −

f

(

x

)] /

h

> **Laboratorio interactivo: De la secante a la tangente**

| Función | Derivada | Comentario |
|---|---|---|
| c (constante) | 0 | Lo que no cambia no tiene pendiente |
| xⁿ | n·xⁿ⁻¹ | x² → 2x, x³ → 3x² |
| eˣ | eˣ | La función que es su propia derivada y vale 1 en 0 |
| ln x | 1/x | Aparece al derivar la entropía cruzada (*cross-entropy*, la pérdida de clasificación: castiga dar poca probabilidad a la clase correcta) |
| σ(x) | σ(x)·(1 − σ(x)) | La sigmoide (*sigmoid*), σ(x) = 1 / (1 + e^−x), curva en S entre 0 y 1. Su derivada sale de ella misma: por eso es cómoda en redes |
| ReLU(x) = máx(0, x) | 1 si x > 0; 0 si x < 0; no existe en 0 | ReLU (*Rectified Linear Unit*, unidad lineal rectificada) deja pasar los positivos y anula los negativos. Su derivada es la más barata de calcular |

### Regla de la cadena: el corazón de la retropropagación

Cuando una función está dentro de otra, las derivadas se **multiplican** a lo largo de la cadena. Es la base de *backpropagation* (retropropagación), la regla de la cadena aplicada desde el error hacia atrás para entrenar redes neuronales. Ejemplo: y = (3x + 1)² en x = 1.

x

= 1entrada

→

u

= 3

x

+1 →**du/dx = 3**

u

= 4intermedio

→

y

=

u

² →**dy/du = 2u = 8**

y

= 16salida

dy/dx = dy/du · du/dx = 8 · 3 = 24Mover x un poquito mueve y 24 veces más

### Derivadas parciales

Si la función tiene varias perillas, la derivada parcial mueve una sola y deja las demás quietas. Para f(w, b) = w² + 3b: ∂f/∂w = 2w y ∂f/∂b = 3.

### Práctica (en la terminal): La secante se vuelve tangente

Achica h en Python y mira cómo la pendiente de la secante se acerca a la derivada.

1. Abre una terminal (PowerShell en Windows, Terminal en macOS o Linux) y entra a Python: escribe el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/).
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver. Después de la línea del `for`, pulsa Enter dos veces.
   
   ```
   f = lambda x: x**2
   for h in [1, 0.1, 0.01, 0.001, 1e-6, 1e-12]: print(h, (f(3 + h) - f(3)) / h)
   ```

**Qué observar:** la pendiente baja de 7 a 6.1, 6.01, 6.001…: es el 6 + h del ejercicio 1. Pero con h = 1e-12 el resultado empeora (6.0005): al restar dos números casi iguales la computadora pierde dígitos.

### Práctica (en la terminal): Comprueba la cadena y la sigmoide

Usa una diferencia centrada, (f(x + h) − f(x − h)) / (2h), que mira a los dos lados del punto y es más precisa que la secante de un solo lado, para confirmar dos resultados del módulo.

1. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import math
   y = lambda x: (3*x + 1)**2
   h = 1e-6
   (y(1 + h) - y(1 - h)) / (2*h)
   # ≈ 24
   sig = lambda z: 1 / (1 + math.exp(-z))
   (sig(h) - sig(-h)) / (2*h)
   # ≈ 0.25
   sig(2.2)
   # ≈ 0.9
   (sig(2.2 + h) - sig(2.2 - h)) / (2*h)
   # ≈ 0.09
   ```

**Qué observar:** el 24 es el 8 · 3 de la regla de la cadena del módulo. La pendiente de la sigmoide vale 0.25 en 0 y cae a 0.09 donde σ ≈ 0.9: es σ(1 − σ) = 0.9 · 0.1, la sigmoide «cansada» del ejercicio 4.

### Práctica (en el navegador): Una tangente que se mueve, en Desmos

Dibuja la recta tangente en cualquier punto y busca dónde queda horizontal.

1. Abre [Desmos](https://www.desmos.com/calculator).
2. Escribe `f(x)=x^3-3x`.
3. Escribe `a=0.5` para crear un deslizador.
4. Escribe `y=f'(a)(x-a)+f(a)`. Desmos entiende la comilla como derivada.
5. Mueve
   
   a
   
   de −2 a 2.

**Qué observar:** en a = −1 y a = 1 la tangente queda horizontal: la derivada 3x² − 3 vale 0. En esos puntos el descenso del gradiente (*gradient descent*: bajar por la curva dando pasos en contra de la derivada, [módulo 10](https://aaramirez.github.io/mate/10-gradiente.html)) se detiene; en a = 1 hay un mínimo local.

> **Dónde aparece en ML.** Una red es una cadena de funciones: capa tras capa. **Backpropagation** recorre esa cadena desde el error hacia atrás para saber cuánta culpa tiene cada peso. PyTorch y TensorFlow (librerías de Python para redes neuronales) lo hacen automáticamente (`loss.backward()`), pero entender la idea te permite depurar.

### Pruébate

- **¿Cuál es la derivada de 3x² en x = 2?**
  Respuesta: f′(x) = 6x → f′(2) = 12
- **Si y = (2x)³, ¿cuánto vale dy/dx en x = 1? (usa la cadena)**
  Respuesta: u = 2x = 2; dy/du = 3u² = 12; du/dx = 2 → 12 · 2 = 24

### Para investigar

1. Leibniz escribía dy/dx y Newton ponía un punto encima de la letra. ¿Por qué ganó la notación de Leibniz? ¿Quién introdujo f′(x)?Pista: busca «notación de Leibniz Newton Lagrange derivada».
2. El módulo dice que PyTorch deriva solo con `loss.backward()`. ¿Qué es la diferenciación automática en «modo inverso» y por qué una sola pasada hacia atrás por el grafo de cómputo da la derivada respecto de millones de pesos a la vez?Pista: busca «diferenciación automática modo inverso grafo de cómputo».
3. La tabla dice que e^x es la función que es su propia derivada y vale 1 en 0. ¿Qué pasa con 5e^x? ¿Qué funciones cumplen f′ = f y por qué hace falta la condición «vale 1 en 0» para quedarse con una sola?Pista: busca «ecuación diferencial y′ = y soluciones».
4. El video del cap. 4 menciona la regla del producto. ¿Qué dice, y cuál es la regla del cociente?Pista: busca «regla del producto y del cociente derivadas».
5. ReLU no tiene derivada en 0. ¿Qué valor usan PyTorch y TensorFlow en ese punto?Pista: busca «subgradiente ReLU en cero».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [The essence of calculus (cap. 1)](https://www.youtube.com/watch?v=WUvTyaaNkzM)El panorama completo: derivadas e integrales como dos caras de la misma idea.
- [The paradox of the derivative (cap. 2)](https://www.youtube.com/watch?v=9vKqVkMQHKk)Qué significa una «tasa de cambio instantánea».
- [Derivative formulas through geometry (cap. 3)](https://www.youtube.com/watch?v=S0_qX4VJhMQ)De dónde salen las reglas como xⁿ → n·xⁿ⁻¹.
- [Visualizing the chain rule and product rule (cap. 4)](https://www.youtube.com/watch?v=YG15m2VwSjA)La regla de la cadena que usa backpropagation.

### Para saber más

- [julioprofe · derivadas](https://www.youtube.com/@julioprofe/search?query=derivadas)
- [julioprofe · regla de la cadena](https://www.youtube.com/@julioprofe/search?query=regla%20de%20la%20cadena)
- [StatQuest · chain rule](https://www.youtube.com/@statquest/search?query=chain%20rule) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**La derivada desde la definición**

Usa f′(x) = lím_h→0 [f(x + h) − f(x)] / h para calcular la derivada de f(x) = x² en x = 3.

**Ver la solución paso a paso**

1. f
   
   (3 +
   
   h
   
   ) = (3 +
   
   h
   
   )² = 9 + 6
   
   h
   
   +
   
   h
   
   ². Y
   
   f
   
   (3) = 9.
2. Pendiente de la secante:
   
   (9 + 6
   
   h
   
   +
   
   h
   
   ² − 9) /
   
   h
   
   = (6
   
   h
   
   +
   
   h
   
   ²) /
   
   h
   
   = 6 +
   
   h
3. Prueba con
   
   h
   
   = 0.1: (3.1² − 9) / 0.1 = (9.61 − 9) / 0.1 = 6.1. Coincide con 6 + 0.1.
4. Cuando
   
   h
   
   → 0, la pendiente 6 +
   
   h
   
   → 6. La regla
   
   x
   
   ² → 2
   
   x
   
   da lo mismo: 2·3 = 6.

Resultado: f′(3) = 6.

2

**Reglas básicas**

Deriva f(x) = 4x³ − 2x + 7 y calcula la pendiente en x = 1.

**Ver la solución paso a paso**

1. Término a término. 4
   
   x
   
   ³ → 4·3
   
   x
   
   ² = 12
   
   x
   
   ².
2. −2
   
   x
   
   → −2 (la derivada de
   
   x
   
   es 1). La constante 7 → 0.
3. Junta los términos:
   
   f
   
   ′(
   
   x
   
   ) = 12
   
   x
   
   ² − 2
4. En
   
   x
   
   = 1: 12·1 − 2 = 10.

Resultado: f′(x) = 12x² − 2 y f′(1) = 10. Cerca de x = 1, la salida sube unas 10 veces lo que sube la entrada.

3

**Regla de la cadena**

Si y = (2x − 1)³, ¿cuánto vale dy/dx en x = 2?

**Ver la solución paso a paso**

1. Llama
   
   u
   
   = 2
   
   x
   
   − 1 a la función de adentro. En
   
   x
   
   = 2,
   
   u
   
   = 3.
2. Afuera:
   
   y
   
   =
   
   u
   
   ³, así que
   
   dy
   
   /
   
   du
   
   = 3
   
   u
   
   ² = 3·9 = 27.
3. Adentro:
   
   du
   
   /
   
   dx
   
   = 2.
4. Multiplica a lo largo de la cadena:
   
   dy
   
   /
   
   dx
   
   = 27 · 2 = 54

Resultado: dy/dx = 54 en x = 2.

4

**La sigmoide se cansa**

Con σ′(x) = σ(x)·(1 − σ(x)), calcula la pendiente de la sigmoide en x = 0, donde σ = 0.5, y en un punto donde σ = 0.9. ¿En cuál aprende más rápido una neurona?

**Ver la solución paso a paso**

1. En
   
   x
   
   = 0: σ′ = 0.5 · (1 − 0.5) = 0.5 · 0.5 = 0.25. Es la pendiente máxima de la sigmoide.
2. Donde σ = 0.9: σ′ = 0.9 · 0.1 = 0.09.
3. 0.09 / 0.25 = 0.36: la pendiente cae a poco más de un tercio.

Resultado: 0.25 frente a 0.09. Cerca de 0 la neurona aprende casi 3 veces más rápido.

En ML: cuando la sigmoide se satura, la derivada es casi 0 y el gradiente que llega a los pesos se apaga. A esto se le llama «gradiente que se desvanece», y es una de las razones por las que se usa ReLU ([módulo 13](https://aaramirez.github.io/mate/13-neurona.html)).

5

**Cuánta culpa tiene cada perilla**

Un modelo predice ŷ = w·x + b y su error es L = (ŷ − y)². Con x = 2, y = 3, w = 1 y b = 0, calcula ∂L/∂w y ∂L/∂b. Después da un paso de aprendizaje con tasa de aprendizaje (*learning rate*) η = 0.1 (η es la letra griega «eta»: el tamaño del paso).

**Ver la solución paso a paso**

1. Predicción:
   
   ŷ
   
   = 1·2 + 0 = 2. Error:
   
   L
   
   = (2 − 3)² = 1.
2. Cadena: ∂
   
   L
   
   /∂
   
   ŷ
   
   = 2(
   
   ŷ
   
   −
   
   y
   
   ) = 2·(−1) = −2.
3. ∂
   
   ŷ
   
   /∂
   
   w
   
   =
   
   x
   
   = 2, así que ∂
   
   L
   
   /∂
   
   w
   
   = −2 · 2 = −4. ∂
   
   ŷ
   
   /∂
   
   b
   
   = 1, así que ∂
   
   L
   
   /∂
   
   b
   
   = −2.
4. Paso de aprendizaje: se va en contra de la derivada.
   
   w
   
   = 1 − 0.1·(−4) = 1.4
   
   b
   
   = 0 − 0.1·(−2) = 0.2
5. Comprueba:
   
   ŷ
   
   = 1.4·2 + 0.2 = 3.0, y el error baja de 1 a (3 − 3)² = 0.

Resultado: ∂L/∂w = −4 y ∂L/∂b = −2; con un solo paso el error pasa de 1 a 0.

En ML: esto es backpropagation en miniatura. Una red hace lo mismo con millones de pesos, y la siguiente parada es el [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html).

---

# Integrales: sumar infinitas tiras

*Primero, cuándo se puede integrar. Después, cómo una suma de rectángulos se convierte en un área exacta gracias a un límite.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/08-integrales.html.

## La integral acumula

La [derivada](https://aaramirez.github.io/mate/07-derivadas.html) responde «¿qué tan rápido cambia?». La integral responde la pregunta opuesta: «¿cuánto se acumuló?». Si un auto va a 60 km/h durante 2 horas, recorre 60 × 2 = 120 km: el área de un rectángulo de alto 60 y ancho 2. Pero si la velocidad cambia a cada instante, ya no hay un solo rectángulo. Hay que partir el tiempo en pedacitos, multiplicar en cada uno y sumar.

Esa es la idea completa: **el área bajo una curva se calcula sumando tiras muy delgadas**. Se escribe así:

∫_a^b

f

(

x

)

dx

∫ es una S alargada de «suma», y dx es el ancho de cada tira, infinitamente delgado

## Antes de integrar: ¿se puede? La integrabilidad

Antes de calcular un área conviene saber si el área existe. Para eso se aproxima la región con rectángulos de dos maneras extremas:

**Suma inferior**: en cada tira, el rectángulo usa la altura **más baja** que toma la función en ese tramo. Siempre queda por debajo del área real. 
**Suma superior**: cada rectángulo usa la altura **más alta** del tramo. Siempre queda por encima.

El área real está atrapada entre las dos. Si al hacer las tiras más finas la brecha entre la suma superior y la inferior se puede hacer tan pequeña como quieras, las dos se encuentran en un único número. Entonces la función es **integrable** (en el sentido de Riemann) y ese número es su integral.

> **Laboratorio interactivo: Suma inferior contra suma superior**

### Continua en [a, b]

siempre integrable

Sin saltos ni explosiones, la brecha siempre se cierra.

### Acotada con algunos saltos

integrable

Cada salto solo afecta a una tira, y esa tira se vuelve cada vez más delgada.

### No acotada

1/x en (0, 1]: no integrable

La suma superior es infinita para cualquier n. Hace falta otra herramienta, la integral impropia.

### Salta en todas partes

Dirichlet: no integrable

Vale 1 en los números racionales y 0 en los irracionales. Toda tira contiene de ambos, así que la suma superior siempre da 1 y la inferior 0.

### Práctica (en el navegador): Suma inferior y superior en GeoGebra

Dibuja las dos sumas del laboratorio y mira cómo se cierra la brecha.

1. Abre la [calculadora de GeoGebra](https://www.geogebra.org/calculator). No necesitas cuenta.
2. Escribe `f(x)=x^2`.
3. Escribe `n=Slider(1,100,1)` para crear un deslizador.
4. Escribe `LowerSum(f,0,2,n)` y `UpperSum(f,0,2,n)`.
5. Escribe `Integral(f,0,2)` y mueve
   
   n
   
   .

**Qué observar:** la suma inferior queda por debajo de 2.667 y la superior por encima. Para esta curva, que solo sube, la brecha mide exactamente (f(2) − f(0)) · Δx = 8/n: con n = 4 es 2 (3.75 − 1.75, el ejercicio 1) y con n = 100, solo 0.08.

## De la suma al límite: así nace la integral

Ya sabemos cuándo existe el área. Ahora, cómo se calcula. La receta tiene cinco pasos, y el último es un [límite](https://aaramirez.github.io/mate/06-limites.html):

1. **Divide** el intervalo [a, b] en n tiras iguales de ancho Δx = (b − a) / n.
2. **Elige un punto** xᵢ* dentro de cada tira (el borde izquierdo, el derecho o el centro) y usa f(xᵢ*) como altura.
3. **Suma** las áreas de los rectángulos. El resultado es la suma de Riemann S_n = Σ f(xᵢ*) · Δx. Es una aproximación.
4. **Repite con más tiras.** S₄, S₁₆, S₆₄… forman una sucesión de números cada vez más cercanos entre sí.
5. **Toma el límite** cuando n → ∞. El número al que se acerca esa sucesión es la integral.

∫_a^b

f

(

x

)

dx

= lím_n→∞ Σ_i=1^n

f

(

x

ᵢ*) Δ

x

### ¿Por qué hace falta el límite?

Con cualquier número finito de tiras siempre sobra o falta un pedacito: las esquinas de los rectángulos que se salen de la curva, o los huecos que no alcanzan a cubrir. Ese error se achica al aumentar n, pero **nunca llega a cero con un número finito de tiras**. Ningún S_n es exactamente el área.

El límite resuelve el problema. No pide calcular «infinitas tiras», cosa imposible. Pide encontrar el único número al que las aproximaciones se acercan tanto como quieras. Es la misma idea del juego ε-δ del módulo 06: dame cualquier margen de error, y te digo cuántas tiras hacen falta para quedar dentro.

Piensa en cubrir un terreno curvo con baldosas cuadradas. Con baldosas grandes sobra o falta mucho; con baldosas más pequeñas el error baja. El área exacta del terreno es el valor al que tiende el conteo cuando las baldosas se vuelven infinitamente pequeñas.

> **Laboratorio interactivo: Suma de Riemann y su límite**
>
> Fíjate en la tabla: con el borde izquierdo o derecho, multiplicar n por 4 divide el error más o menos entre 4. Con el punto medio o el trapecio lo divide entre 16. Por eso las computadoras usan esos métodos.

|  | Derivada | Integral |
|---|---|---|
| Pregunta | ¿Qué tan rápido cambia? | ¿Cuánto se acumula? |
| Aproximación | Una razón: la pendiente de una secante, Δy / Δx | Una suma de rectángulos: Σ f(xᵢ) Δx |
| Qué se achica | La distancia h entre dos puntos | El ancho Δx de cada tira |
| El límite | h → 0 | Δx → 0, es decir, n → ∞ |
| Resultado | f′(x) | ∫ f(x) dx |

### Práctica (en la terminal): Sumas de Riemann en una línea

Calcula la sucesión S₄, S₁₆, S₆₄… con tres formas de elegir la altura.

1. Abre una terminal (PowerShell en Windows, Terminal en macOS o Linux) y entra a Python: escribe el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Si no lo tienes, descárgalo de [python.org](https://www.python.org/downloads/).
2. Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver. Después de la línea del `for`, pulsa Enter dos veces.
   
   ```
   f = lambda x: x**2
   riemann = lambda n, d: sum(f((i + d) * 2 / n) for i in range(n)) * 2 / n
   8 / 3
   # 2.6666...: el valor exacto
   for n in [4, 16, 64, 256]: print(n, riemann(n, 0), riemann(n, 1), riemann(n, 0.5))
   ```
3. La `d` elige el punto dentro de cada tira: 0 es el borde izquierdo, 1 el derecho y 0.5 el centro.

**Qué observar:** con n = 4 salen 1.75 y 3.75, los del ejercicio 1. Cada vez que n se multiplica por 4, el error del punto medio se divide entre 16 (0.042, 0.0026, 0.00016), como dice el laboratorio. Ningún S_n da 8/3 exacto: hace falta el límite.

## El teorema fundamental del cálculo

Calcular límites de sumas cada vez sería agotador. El teorema fundamental da un atajo: integrar y derivar son operaciones inversas. Si encuentras una función F cuya derivada es f, el área es simplemente F(b) − F(a).

∫_0^2

x

²

dx

= [

x

³ / 3]_0^2 = 8/3 − 0 ≈ 2.667Compáralo con lo que se acercaban las sumas del laboratorio

### Potencias

∫ xⁿ dx = xⁿ⁺¹ / (n + 1) + C

La regla de la derivada, al revés (vale para n ≠ −1). La **+ C** es la constante de integración: cualquier número, porque su derivada es 0.

### Exponencial

∫ eˣ dx = eˣ + C

Su propia derivada y su propia integral.

### Recíproco

∫ 1/x dx = ln|x| + C

El caso n = −1 que faltaba. Las barras |x| (valor absoluto) hacen que valga también para x < 0. El logaritmo, que reaparece en la entropía cruzada (*cross-entropy*, la pérdida de clasificación), es la integral de 1/x.

## Repaso del módulo

> **Dónde aparece en ML.** En probabilidad, **el área es la probabilidad**: P(a < X < b), que se lee «la probabilidad de que la variable aleatoria X caiga entre a y b», es la integral de la función de densidad ([módulo 09](https://aaramirez.github.io/mate/09-probabilidad.html)). El valor esperado (*expected value*) es otra integral: E[X] = ∫ x·p(x) dx, que se lee «el promedio de X»: cada valor x pesado por su densidad p(x). La métrica AUC (*Area Under the Curve*, área bajo la curva) de la curva ROC (*Receiver Operating Characteristic*), que evalúa clasificadores, es literalmente un área, y scikit-learn (librería de Python para ML clásico) la calcula con trapecios, una variante de la suma de Riemann. En la práctica casi todas las integrales de ML se aproximan con sumas.

### Pruébate

- **Suma de Riemann por la izquierda de f(x) = x en [0, 2] con n = 2. ¿Cuánto da y cuál es el área real?**
  Respuesta: Δx = 1; f(0)·1 + f(1)·1 = 0 + 1 = 1. El área real es 2 (un triángulo de base 2 y alto 2).
- **¿Es integrable la función escalón en [−1, 1]? ¿Cuánto vale?**
  Respuesta: Sí: tiene un solo salto y está acotada. Vale 1 (un rectángulo de 1 × 1).
- **¿Cuánto vale ∫₀³ 2x dx?**
  Respuesta: [x²]₀³ = 9 − 0 = 9

### Para investigar

1. ¿Quién inventó el símbolo ∫ y en qué año? ¿Y quién empezó a escribir los extremos a y b abajo y arriba?Pista: busca «Leibniz símbolo integral 1675» y «Fourier límites de integración».
2. ¿Qué es la integral de Lebesgue y por qué sí puede integrar la función de Dirichlet?Pista: busca «integral de Lebesgue función de Dirichlet».
3. El módulo nombra la integral impropia. ¿Qué es? ¿Cuánto vale el área bajo 1/x² desde 1 hasta infinito?Pista: busca «integral impropia» y compara 1/x con 1/x².
4. ¿Qué es la integración de Monte Carlo y por qué se usa cuando hay muchas dimensiones?Pista: busca «integración Monte Carlo dimensiones».
5. El recuadro de ML nombra la métrica AUC de la curva ROC. ¿Qué curva es la ROC y qué significa que su área valga 0.5?Pista: busca «curva ROC AUC interpretación».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Integration and the fundamental theorem of calculus (cap. 8)](https://www.youtube.com/watch?v=rfG8ce4nNh0)El área como suma de rectángulos cada vez más finos, y el límite que la convierte en integral.
- [What does area have to do with slope? (cap. 9)](https://www.youtube.com/watch?v=FnJqaIESC2s)Por qué integrar y derivar son operaciones inversas.

### Para saber más

- [julioprofe · sumas de Riemann](https://www.youtube.com/@julioprofe/search?query=sumas%20de%20riemann)
- [julioprofe · integral definida](https://www.youtube.com/@julioprofe/search?query=integral%20definida)
- [math2me · integrales](https://www.youtube.com/@math2me/search?query=integral)
- [Khan Academy Español · sumas de Riemann](https://www.youtube.com/results?search_query=khan+academy+espa%C3%B1ol+sumas+de+riemann)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Una suma de Riemann a mano**

Aproxima el área bajo f(x) = x² entre 0 y 2 con 4 rectángulos, primero con la altura del borde derecho y luego con la del borde izquierdo.

**Ver la solución paso a paso**

1. Ancho de cada tira: Δ
   
   x
   
   = (2 − 0) / 4 = 0.5. Los bordes son 0, 0.5, 1, 1.5 y 2.
2. Borde derecho (0.5, 1, 1.5 y 2): alturas 0.25, 1, 2.25 y 4. Suman 7.5, y 7.5 · 0.5 = 3.75.
3. Borde izquierdo (0, 0.5, 1 y 1.5): alturas 0, 0.25, 1 y 2.25. Suman 3.5, y 3.5 · 0.5 = 1.75.
4. El área exacta es [
   
   x
   
   ³/3]_0^2 = 8/3 ≈ 2.67, y queda entre las dos aproximaciones. Con más tiras, las dos se acercan a 2.67.

Resultado: 3.75 (por exceso) y 1.75 (por defecto); el valor exacto es 8/3 ≈ 2.67.

2

**El teorema fundamental en acción**

Calcula ∫_0^3 (2x + 1) dx con una antiderivada y compruébalo con geometría.

**Ver la solución paso a paso**

1. Una antiderivada de 2
   
   x
   
   + 1 es
   
   F
   
   (
   
   x
   
   ) =
   
   x
   
   ² +
   
   x
   
   , porque su derivada es 2
   
   x
   
   + 1.
2. Teorema fundamental:
   
   F
   
   (3) −
   
   F
   
   (0) = (9 + 3) − 0 = 12
3. Con geometría: bajo la recta queda un trapecio de alturas
   
   f
   
   (0) = 1 y
   
   f
   
   (3) = 7 y de ancho 3. Su área es (1 + 7) / 2 · 3 = 12.

Resultado: 12, por los dos caminos.

3

**Antiderivada de una potencia**

Calcula ∫_1^2 3x² dx.

**Ver la solución paso a paso**

1. Busca una función cuya derivada sea 3
   
   x
   
   ². Es
   
   x
   
   ³, porque (
   
   x
   
   ³)′ = 3
   
   x
   
   ².
2. Evalúa en los extremos y resta:
   
   [
   
   x
   
   ³]_1^2 = 2³ − 1³ = 8 − 1 = 7

Resultado: 7.

4

**¿Se puede integrar?**

Decide si cada función se puede integrar en el intervalo indicado y, si se puede, calcula el área. (a) f(x) = 1 si x < 1, y f(x) = 3 si x ≥ 1, en [0, 2]. (b) g(x) = 1/x en [0, 1].

**Ver la solución paso a paso**

1. (a)
   
   f
   
   es acotada y tiene un solo salto, en
   
   x
   
   = 1. Un número finito de saltos no impide integrar: al afinar las tiras, el error de la tira del salto se va a 0.
2. (a) El área son dos rectángulos: 1·1 + 3·1 = 4.
3. (b) Cerca de 0, 1/
   
   x
   
   crece sin límite (1/0.01 = 100 y 1/0.001 = 1000). La función no es acotada, así que no es integrable en el sentido de Riemann: la tira que toca el 0 puede tener altura tan grande como quieras.

Resultado: (a) sí, con área 4; (b) no, porque no es acotada en [0, 1].

5

**Una densidad de probabilidad**

Un tiempo de espera X, en minutos, tiene densidad p(x) = x/2 entre 0 y 2. Comprueba que el área total es 1 y calcula P(X ≤ 1).

**Ver la solución paso a paso**

1. Una antiderivada de
   
   x
   
   /2 es
   
   x
   
   ²/4.
2. Área total: [
   
   x
   
   ²/4]_0^2 = 4/4 − 0 = 1. Es una densidad válida.
3. Probabilidad de esperar un minuto o menos:
   
   P
   
   (
   
   X
   
   ≤ 1) = [
   
   x
   
   ²/4]_0^1 = 1/4 = 0.25
4. La primera mitad del intervalo acumula solo el 25 %, porque la densidad es baja cerca de 0 y alta cerca de 2.

Resultado: área total 1; P(X ≤ 1) = 0.25.

En ML: así se convierte una densidad en probabilidad. La integral desde el inicio hasta x es la función de distribución acumulada del [módulo 09](https://aaramirez.github.io/mate/09-probabilidad.html).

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

---

# Descenso del gradiente: bajar la montaña a ciegas

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/10-gradiente.html.

## Bajar por la pendiente de la pérdida

Imagina que estás en una montaña con niebla y quieres llegar al valle. No ves nada, pero sientes la inclinación bajo tus pies. Das un paso cuesta abajo, vuelves a sentir y repites. Eso es entrenar un modelo.

La montaña es la **función de pérdida** (*loss function*) L: mide qué tan mal predice el modelo. La inclinación es la derivada. El **gradiente** (*gradient*) ∇L (el símbolo ∇ se lee «nabla») junta todas las derivadas parciales y apunta cuesta arriba, así que caminamos en sentido contrario. Repetir ese paso es el **descenso del gradiente** (*gradient descent*):

w

←

w

− η · ∂

L

/∂

w

η (eta) = tasa de aprendizaje (*learning rate*), el tamaño del paso; la flecha ← significa «reemplaza w por»

> **Laboratorio interactivo: Entrena un peso**
>
> Experimenta: en el cuenco, η = 0.1 llega lento, η = 1.0 llega en un solo paso, η = 1.9 rebota y η = 2.1 se escapa. En los dos valles, empieza en w₀ = 3 y quedarás atrapado en el valle menos profundo (un **mínimo local**, *local minimum*: más bajo que sus vecinos, pero no el más bajo de todos).

### Práctica (en la terminal): Entrena un peso en la terminal

Escribe el bucle del descenso del gradiente y prueba las tasas de aprendizaje del laboratorio.

1. Guarda este código en un archivo llamado `gradiente.py`:
   
   ```
   eta = 0.3     # tasa de aprendizaje: prueba 0.1, 1.0, 1.9 y 2.1
   w = -2.0      # peso inicial
   
   for paso in range(1, 11):
       pendiente = w - 2                  # derivada de L(w) = 0.5·(w − 2)² + 0.5
       w = w - eta * pendiente
       L = 0.5 * (w - 2) ** 2 + 0.5
       print(f"paso {paso:2}  w = {w:9.4f}  L = {L:9.4f}")
   ```
2. En la terminal, dentro de la carpeta del archivo, ejecútalo con el comando de tu sistema:
   
   ```
   # Windows
   py gradiente.py
   
   # macOS y Linux
   python3 gradiente.py
   ```
   
   Si no tienes Python, descárgalo de [python.org](https://www.python.org/downloads/).
3. Cambia el valor de `eta`, guarda y vuelve a ejecutar.

**Qué observar:** con η = 0.3, w se acerca a 2 y la pérdida a 0.5. Con η = 1.0 llega en un paso. Con η = 1.9, w salta de un lado al otro del mínimo (5.6, −1.24…) y con η = 2.1 la pérdida crece sin parar hasta 54: divergió, como en el ejercicio 3.

### Práctica (en el navegador): Por qué funciona el momentum (impulso)

Juega con la tasa de aprendizaje y el *momentum* (impulso: cada paso arrastra parte del anterior) en un artículo interactivo.

1. Abre [Why Momentum Really Works](https://distill.pub/2017/momentum/), de la revista Distill (en inglés).
2. En la primera figura, pon el momentum β en 0 y mueve el tamaño del paso α.
3. Ahora sube β poco a poco, hasta cerca de 0.99.

**Qué observar:** con β = 0 es el descenso del gradiente de este módulo: si α es chico avanza lento, y si es grande zigzaguea o se escapa. El momentum suma una parte del paso anterior, como una pelota con inercia: llega más rápido por el valle largo. Es una de las «formas más inteligentes de elegir el paso» que nombra el recuadro.

> **Dónde aparece en ML.** Todo modelo entrenable (regresión lineal, logística, redes neuronales, *transformers*, la arquitectura de los modelos de lenguaje del [módulo 15](https://aaramirez.github.io/mate/15-llm.html)) aprende así. Una red grande tiene millones de pesos w, pero la regla es la misma para cada uno. Variantes como SGD (*stochastic gradient descent*, descenso del gradiente estocástico), el momentum y Adam (*adaptive moment estimation*, el optimizador más usado hoy) son formas más inteligentes de elegir el paso.

### Pruébate

- **Si w = 4, la derivada de la pérdida es 2 y η = 0.1, ¿cuál es el nuevo w?**
  Respuesta: 4 − 0.1 · 2 = 3.8
- **¿Qué pasa si la tasa de aprendizaje es demasiado grande?**
  Respuesta: Los pasos se pasan del mínimo, rebotan de un lado al otro y la pérdida puede crecer sin control (divergencia).

### Para investigar

1. ¿Quién propuso el descenso del gradiente y en qué año?Pista: busca «Cauchy 1847 método del gradiente».
2. El recuadro nombra Adam. ¿Qué hace distinto del descenso simple y qué controlan sus parámetros β₁ y β₂?Pista: busca «optimizador Adam Kingma Ba 2014».
3. ¿Qué tiene de «estocástico» (aleatorio) el SGD y qué es un mini-lote (*mini-batch*)? ¿Por qué su ruido puede ayudar a salir de un mínimo local?Pista: busca «descenso del gradiente estocástico mini-batch».
4. En redes con millones de pesos, ¿el gran obstáculo son los mínimos locales o los puntos de silla?Pista: busca «puntos de silla redes profundas Dauphin 2014».
5. ¿Qué es un calendario de tasa de aprendizaje (learning rate schedule) y por qué muchos entrenamientos empiezan con un «calentamiento»?Pista: busca «learning rate warmup cosine schedule».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Gradient descent, how neural networks learn (Deep learning, cap. 2)](https://www.youtube.com/watch?v=IHZwWFHWa-w)El descenso del gradiente en una red real de reconocimiento de dígitos.

### Para saber más

- [StatQuest · Gradient Descent, paso a paso](https://www.youtube.com/@statquest/search?query=gradient%20descent) · EN
- [Dot CSV · descenso del gradiente](https://www.youtube.com/@DotCSV/search?query=descenso%20del%20gradiente)

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución. Los ejercicios 1 a 3 usan la pérdida del «cuenco simple» del laboratorio: L(w) = 0.5·(w − 2)² + 0.5, cuya derivada es L′(w) = w − 2.

1

**Un paso a mano**

Empiezas en w = 6 con tasa de aprendizaje η = 0.5. Da un paso de descenso del gradiente. ¿Cuánto vale la pérdida antes y después?

**Ver la solución paso a paso**

1. La pendiente en el punto actual:
   
   L
   
   ′(6) = 6 − 2 = 4
   
   Es positiva: la pérdida sube hacia la derecha, así que hay que moverse a la izquierda.
2. El paso:
   
   w
   
   ← 6 − 0.5 · 4 = 6 − 2 = 4
3. Pérdida antes: 0.5·(6 − 2)² + 0.5 = 0.5·16 + 0.5 = 8.5.
4. Pérdida después: 0.5·(4 − 2)² + 0.5 = 0.5·4 + 0.5 = 2.5.

Resultado: w pasa de 6 a 4 y la pérdida baja de 8.5 a 2.5.

2

**Tres pasos y un patrón**

Sigue desde w = 6 con η = 0.5 durante tres pasos. ¿Qué le pasa a la distancia entre w y el mínimo, que está en w = 2?

**Ver la solución paso a paso**

1. Paso 1:
   
   w
   
   = 6 − 0.5·(6 − 2) = 4.
2. Paso 2:
   
   w
   
   = 4 − 0.5·(4 − 2) = 4 − 1 = 3.
3. Paso 3:
   
   w
   
   = 3 − 0.5·(3 − 2) = 3 − 0.5 = 2.5.
4. Las distancias al mínimo son 4, 2, 1 y 0.5: se reducen a la mitad en cada paso. Restando 2 a los dos lados de la regla se ve por qué:
   
   (
   
   w
   
   − 2) ← (1 − η) · (
   
   w
   
   − 2)
   
   Con η = 0.5 el factor es 0.5.

Resultado: w = 4, 3, 2.5; la distancia al mínimo se divide entre 2 en cada paso.

En ML: por eso los primeros pasos bajan mucho la pérdida y los últimos casi nada: cerca del fondo la pendiente es pequeña y el paso también.

3

**Una tasa demasiado grande**

Ahora empieza en w = 3 con η = 2.5. Da dos pasos y calcula la pérdida en cada punto. ¿Converge?

**Ver la solución paso a paso**

1. Paso 1:
   
   L
   
   ′(3) = 1, así que
   
   w
   
   = 3 − 2.5·1 = 0.5. Saltó al otro lado del mínimo.
2. Paso 2:
   
   L
   
   ′(0.5) = 0.5 − 2 = −1.5, así que
   
   w
   
   = 0.5 − 2.5·(−1.5) = 0.5 + 3.75 = 4.25.
3. Pérdidas:
   
   L
   
   (3) = 0.5·1 + 0.5 = 1;
   
   L
   
   (0.5) = 0.5·2.25 + 0.5 = 1.625;
   
   L
   
   (4.25) = 0.5·5.0625 + 0.5 ≈ 3.03.
4. Con la fórmula del ejercicio 2, el factor es 1 − η = −1.5: la distancia cambia de signo (rebota) y crece 1.5 veces en cada paso.

Resultado: w = 0.5 y luego 4.25; la pérdida sube 1 → 1.625 → 3.03. Diverge.

En ML: si la pérdida de entrenamiento crece o salta a «NaN» (*Not a Number*, «no es un número»: el valor que queda cuando las cuentas se desbordan), lo primero que se revisa es la tasa de aprendizaje.

4

**Dos pesos a la vez**

La pérdida es L(w₁, w₂) = w₁² + 3w₂². Estás en (2, 1) y η = 0.1. Calcula el gradiente, da un paso y compara la pérdida.

**Ver la solución paso a paso**

1. Las derivadas parciales ([módulo 07](https://aaramirez.github.io/mate/07-derivadas.html)): ∂
   
   L
   
   /∂
   
   w
   
   ₁ = 2
   
   w
   
   ₁ = 4 y ∂
   
   L
   
   /∂
   
   w
   
   ₂ = 6
   
   w
   
   ₂ = 6.
   
   ∇
   
   L
   
   (2, 1) = (4, 6)
2. Cada peso da su propio paso, con la misma η:
   
   w
   
   ₁ ← 2 − 0.1·4 = 1.6
   
   w
   
   ₂ ← 1 − 0.1·6 = 0.4
3. Pérdida antes: 2² + 3·1² = 4 + 3 = 7.
4. Pérdida después: 1.6² + 3·0.4² = 2.56 + 0.48 = 3.04.

Resultado: (w₁, w₂) = (1.6, 0.4) y la pérdida baja de 7 a 3.04.

En ML: una red con millones de pesos hace exactamente esto, solo que el gradiente tiene millones de componentes.

5

**Atrapado en un mínimo local**

Con la pérdida de «dos valles», L(w) = 0.05w⁴ − 0.5w² + 0.3w + 2, su derivada es L′(w) = 0.2w³ − w + 0.3. Empiezas en w = 3 con η = 0.1. Da un paso. Después compara L(2) con L(−2.4). ¿A qué valle llegarás?

**Ver la solución paso a paso**

1. L
   
   ′(3) = 0.2·27 − 3 + 0.3 = 5.4 − 3 + 0.3 = 2.7. Positiva: hay que ir a la izquierda.
2. w
   
   ← 3 − 0.1·2.7 = 3 − 0.27 = 2.73.
3. Cerca de 2 la derivada casi se anula:
   
   L
   
   ′(2) = 1.6 − 2 + 0.3 = −0.1. Ahí está el fondo del valle derecho, y los pasos se detienen.
4. L
   
   (2) = 0.05·16 − 0.5·4 + 0.6 + 2 = 0.8 − 2 + 0.6 + 2 = 1.4.
5. L
   
   (−2.4) = 0.05·33.18 − 0.5·5.76 − 0.72 + 2 ≈ 1.66 − 2.88 − 0.72 + 2 ≈ 0.06.

Resultado: llega al valle de la derecha (pérdida ≈ 1.4), aunque el de la izquierda es mucho más profundo (≈ 0.06).

En ML: el gradiente solo ve la pendiente local. Por eso importan el punto de partida y trucos como el momentum o el ruido de SGD.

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

---

# Redes convolucionales: cómo ve una red

*Una imagen es una tabla de números. Una red convolucional la recorre con filtros pequeños que deslizan un producto punto y aprende sola qué patrones buscar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/14-cnn.html.

## Una imagen es una matriz de números

Para una computadora, una foto en blanco y negro es una **tabla de números**: una casilla por píxel, con 0 para el vacío y 1 para el trazo (o de 0 a 255). Una foto a color son **tres** tablas apiladas, una por canal: rojo, verde y azul. Es decir, una imagen es una [matriz](https://aaramirez.github.io/mate/05-matrices.html), o varias.

Podríamos «aplanar» esa tabla en un vector largo y dárselo a la red del [módulo 13](https://aaramirez.github.io/mate/13-neurona.html). Funciona para imágenes diminutas, pero tiene dos problemas: al aplanar se pierde quién es vecino de quién, y el número de pesos se dispara.

### Dígito escrito a mano

28 × 28 = 784 números

El clásico conjunto MNIST (*Modified National Institute of Standards and Technology*): 70 000 dígitos del 0 al 9 escritos a mano, en gris. Ya son 784 entradas para cada neurona de la primera capa.

### Foto a color pequeña

224 × 224 × 3 = 150 528

Una capa densa (*dense layer*, donde cada neurona se conecta con todas las entradas) de solo 1000 neuronas necesitaría ¡más de 150 millones de pesos!

### La idea de la CNN

mirar por una ventanita

Una CNN (*Convolutional Neural Network*, red neuronal convolucional), en vez de conectar todo con todo, revisa la imagen por trozos pequeños con el mismo «detector».

## La convolución: deslizar un filtro

Un **filtro** (o *kernel*) es una matriz pequeña, típicamente de 3 × 3. Se coloca sobre una esquina de la imagen, se multiplica casilla por casilla y se suman los 9 resultados. Eso es exactamente un [producto punto](https://aaramirez.github.io/mate/04-vectores.html): mide cuánto se parece ese trozo de imagen al filtro. Luego se desliza una casilla y se repite.

(I ∗ K)[i, j] = Σ_m Σ_n I[i + m, j + n] · K[m, n]

1. **Colocar** el filtro sobre una ventana de 3 × 3 de la imagen.
2. **Multiplicar** cada píxel por el peso del filtro que tiene encima.
3. **Sumar** los 9 productos. Ese número es una casilla del resultado.
4. **Deslizar** el filtro una casilla y repetir hasta recorrer toda la imagen. La tabla de resultados se llama **mapa de activación** (*activation map* o *feature map*).

> **Laboratorio interactivo: Convolución sobre una imagen de 12 × 12**

### Borde vertical

[−1 0 1] en cada fila

Resta la izquierda de la derecha: da un número grande donde la imagen cambia de vacío a trazo de izquierda a derecha.

### Desenfoque

todos 1/9

Es el promedio de la ventana: suaviza y borra los detalles finos.

### Nitidez

5 al centro, −1 en la cruz

Refuerza el píxel central frente a sus vecinos: resalta los contornos.

Aquí está el truco que convierte esto en aprendizaje automático (*machine learning*): en una red convolucional nadie escribe los números del filtro; la red los aprende con el [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html), igual que los pesos de cualquier neurona. Empiezan al azar y terminan siendo detectores de bordes, de texturas o de ojos, según lo que ayude a reducir el error.

### Práctica (en el navegador): Filtros sobre una foto real

Aplica los filtros del módulo (desenfoque, nitidez, bordes) a una imagen de verdad y edita sus números.

1. Abre [Image Kernels, Explained Visually](https://setosa.io/ev/image-kernels/) (en inglés).
2. Pasa el ratón sobre la imagen de la derecha: verás la ventana de 3 × 3, los 9 productos y su suma.
3. Elige en el menú otros filtros, como «blur», «sharpen» u «outline».
4. Más abajo, edita los números del filtro y mira el resultado en vivo.

**Qué observar:** cada píxel nuevo es un producto punto entre el filtro y una ventana de la imagen. «blur» es un desenfoque parecido al del módulo, pero pesa más el centro que las esquinas, y «sharpen» es la nitidez con 5 al centro. Si todos los números suman 0, como en «outline», las zonas planas quedan negras y solo sobreviven los bordes.

## Paso (stride), relleno (padding) y tamaño de salida

Un filtro de 3 × 3 no puede centrarse en el borde de la imagen, así que el resultado sale un poco más chico: de 12 × 12 pasamos a 10 × 10. Dos perillas controlan el tamaño:

- **Padding (p):** agregar un marco de ceros alrededor para que el filtro también revise los bordes.
- **Stride (s):** cuántas casillas salta el filtro en cada paso. Con
  
  s
  
  = 2 el resultado queda a la mitad.

salida = (

n

+ 2

p

−

k

) /

s

+ 1

> **Laboratorio interactivo: Tamaño de salida y número de pesos**

La gran diferencia está en la última línea. Un filtro **comparte sus pesos**: los mismos 9 números revisan cada rincón de la imagen. Un detector de bordes que funciona arriba a la izquierda también funciona abajo a la derecha. Por eso una CNN necesita miles de pesos donde una red densa necesitaría millones.

### Práctica (en la terminal): Convolución y tamaños en Python

Comprueba el ejercicio 1 y la fórmula del tamaño de salida.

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
   img = [[0, 0, 1, 1, 1], [0, 0, 0, 1, 1], [0, 0, 0, 1, 1]]
   K = [[-1, 0, 1], [-1, 0, 1], [-1, 0, 1]]
   [sum(img[i][j + n] * K[i][n] for i in range(3) for n in range(3)) for j in range(3)]
   # [1, 3, 2]
   salida = lambda n, k, p, s: (n + 2*p - k) // s + 1
   salida(32, 5, 0, 1), salida(32, 5, 2, 1), salida(32, 3, 1, 2)
   # (28, 32, 16)
   salida(28, 3, 0, 1) // 2
   # 13: conv 3 × 3 y pooling, como en el ejercicio 5
   ```

**Qué observar:** el mapa [1, 3, 2] es el del ejercicio 1. La doble barra `//` divide y redondea hacia abajo, que es justo lo que pide la fórmula cuando la división no es exacta: el filtro nunca se sale de la imagen.

## ReLU y pooling: quedarse con lo importante

Después de cada convolución se aplica **ReLU** (*Rectified Linear Unit*, unidad lineal rectificada, del [módulo 13](https://aaramirez.github.io/mate/13-neurona.html)) casilla por casilla: los negativos pasan a 0 y quedan solo las coincidencias positivas (prueba el botón «Aplicar ReLU» de arriba). Luego viene el **pooling** (agrupamiento o submuestreo): se parte el mapa en bloques de 2 × 2 y de cada bloque se guarda solo el máximo.

El *max pooling* (agrupamiento por máximo) reduce el mapa a la cuarta parte y dice, en resumen, «por esta zona sí había un borde», sin importar en qué píxel exacto. Eso hace a la red más tolerante a que el objeto se mueva un poco.

> **Laboratorio interactivo: Max pooling 2 × 2 sobre el mapa de activación**
>
> El mapa viene del laboratorio de convolución: cambia ahí la imagen o el filtro y este se actualiza.

## De bordes a objetos: la red completa

Una CNN apila varias veces el mismo bloque. Las primeras capas aprenden filtros de **bordes y colores**; las siguientes combinan bordes en **formas** (esquinas, círculos, texturas); las últimas combinan formas en **partes de objetos** (ojos, ruedas, letras). Al final, una red normal toma la decisión.

1. **Convolución:** muchos filtros a la vez, cada uno produce su propio mapa de activación.
2. **ReLU:** apagar los negativos.
3. **Pooling:** reducir el tamaño. Se repiten los pasos 1 a 3 varias veces.
4. **Aplanar:** convertir los mapas finales en un vector.
5. **Capa densa + softmax:** la neurona del [módulo 13](https://aaramirez.github.io/mate/13-neurona.html) convierte ese vector en probabilidades: «92 % gato, 6 % perro, 2 % zorro».

| Pieza | Matemática | Qué hace |
|---|---|---|
| Convolución | productos punto con un filtro que se desliza | Detecta un patrón local en cualquier lugar |
| ReLU | máx(0, z) | Se queda con las coincidencias |
| Max pooling | máx de cada bloque 2 × 2 | Resume y reduce el tamaño |
| Aplanar + densa | **W****x** + **b** | Combina todos los rasgos |
| Softmax | e^zᵢ / Σ e^zⱼ | Convierte puntajes en probabilidades |

### Práctica (en el navegador): Por dentro de una CNN real

Recorre capa por capa una red convolucional pequeña que clasifica fotos.

1. Abre [CNN Explainer](https://poloclub.github.io/cnn-explainer/) (en inglés).
2. Elige una de las fotos de arriba. Verás todos los mapas de activación de la red, de izquierda a derecha.
3. Haz clic en un mapa de la primera capa convolucional para ver el filtro deslizándose.
4. Haz clic en un mapa de una capa de max pooling y luego en la salida.

**Qué observar:** la red sigue la receta del módulo: convolución, ReLU y pooling repetidos, y al final un softmax con las probabilidades de cada clase. Los mapas se encogen capa tras capa mientras se vuelven más abstractos.

> **Dónde aparece en ML.** Reconocimiento de imágenes y rostros, lectura de radiografías, autos que ven la carretera, lectura de cheques y matrículas. La misma idea de «ventana que se desliza» funciona en una dimensión, para audio y series de tiempo, y en tres, para video. Los modelos de visión modernos (los transformadores de visión, *Vision Transformers* o ViT) cambian la convolución por la atención del [módulo 15](https://aaramirez.github.io/mate/15-llm.html), que deja que cada trozo de la imagen se compare con todos los demás, pero siguen partiendo la imagen en trozos.

### Pruébate

- **Imagen de 32 × 32, filtro 5 × 5, sin padding y stride 1. ¿Tamaño de salida?**
  Respuesta: (32 + 0 − 5) / 1 + 1 = 28, o sea 28 × 28.
- **¿Y con padding 1 y filtro 3 × 3 sobre la misma imagen?**
  Respuesta: (32 + 2 − 3) / 1 + 1 = 32: el padding conserva el tamaño.
- **¿Cuántos pesos tiene un filtro 3 × 3 sobre una imagen a color?**
  Respuesta: 3 · 3 · 3 = 27 pesos, más 1 sesgo = 28. Y sirven para toda la imagen, sea del tamaño que sea.
- **Max pooling 2 × 2 sobre un mapa de 28 × 28. ¿Qué queda?**
  Respuesta: 14 × 14: un cuarto de las casillas.

### Para investigar

1. La fórmula del módulo no voltea el filtro, así que en rigor es una «correlación cruzada», no una convolución. ¿Cuál es la diferencia y por qué no importa en una red?Pista: busca «convolución vs correlación cruzada CNN».
2. ¿Qué fueron LeNet y AlexNet, y por qué AlexNet cambió la visión por computadora en 2012?Pista: busca «LeNet LeCun» y «AlexNet ImageNet 2012».
3. ¿Qué es el «campo receptivo» de una neurona y cómo crece con cada capa?Pista: busca «campo receptivo CNN».
4. El recuadro dice que los Vision Transformers parten la imagen en trozos. ¿De qué tamaño son esos trozos y qué hacen con ellos?Pista: busca «Vision Transformer patches 16x16».
5. ¿Qué es el filtro de Sobel y en qué se diferencia del filtro de borde vertical del módulo?Pista: busca «operador de Sobel».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [But what is a convolution?](https://www.youtube.com/watch?v=KuXjwB4LzSA)La convolución explicada con dados, imágenes y desenfoque: la misma operación que hace cada filtro de una CNN.

### Para saber más

- [Dot CSV · redes convolucionales](https://www.youtube.com/@DotCSV/search?query=redes%20neuronales%20convolucionales)
- [Ringa Tech · redes convolucionales](https://www.youtube.com/@RingaTech/search?query=convolucional)
- [StatQuest · CNNs, paso a paso](https://www.youtube.com/@statquest/search?query=convolutional%20neural%20network) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Una convolución a mano**

Aplica el filtro de borde vertical **K** = [[−1, 0, 1], [−1, 0, 1], [−1, 0, 1]] a esta imagen de 3 × 5, sin padding y con stride 1:

fila 1: 0 0 1 1 1 · fila 2: 0 0 0 1 1 · fila 3: 0 0 0 1 1

¿Cuánto vale el mapa de activación?

**Ver la solución paso a paso**

1. El filtro mide 3 × 3 y la imagen 3 × 5, así que caben 5 − 3 + 1 = **3 posiciones** en horizontal y 1 en vertical: el resultado es de 1 × 3.
2. En cada fila, el filtro calcula −(izquierda) + 0·(centro) + (derecha). Basta con mirar la primera y la tercera columna de la ventana.
3. Ventana 1 (columnas 1 a 3): fila 1 → −0 + 1 = 1; fila 2 → −0 + 0 = 0; fila 3 → −0 + 0 = 0. Suma = **1**.
4. Ventana 2 (columnas 2 a 4): fila 1 → −0 + 1 = 1; fila 2 → −0 + 1 = 1; fila 3 → −0 + 1 = 1. Suma = **3**.
5. Ventana 3 (columnas 3 a 5): fila 1 → −1 + 1 = 0; fila 2 → −0 + 1 = 1; fila 3 → −0 + 1 = 1. Suma = **2**.

Resultado: mapa de activación = [1, 3, 2]. El máximo (3) está justo donde las tres filas pasan de 0 a 1.

En ML: cada número del mapa es un producto punto ([módulo 04](https://aaramirez.github.io/mate/04-vectores.html)) entre el filtro y una ventana de la imagen.

2

**El tamaño de salida**

Una imagen mide 32 × 32. Calcula el tamaño de salida en tres casos: (a) filtro 5 × 5, p = 0, s = 1; (b) filtro 5 × 5, p = 2, s = 1; (c) filtro 3 × 3, p = 1, s = 2.

**Ver la solución paso a paso**

1. Fórmula:
   
   salida = (
   
   n
   
   + 2
   
   p
   
   −
   
   k
   
   ) /
   
   s
   
   + 1
   
   Si la división no es exacta, se redondea hacia abajo: el filtro no puede salirse de la imagen.
2. (a) (32 + 0 − 5) / 1 + 1 = 27 + 1 = **28**.
3. (b) (32 + 4 − 5) / 1 + 1 = 31 + 1 = **32**. El padding compensó lo que se comía el filtro.
4. (c) (32 + 2 − 3) / 2 + 1 = 31 / 2 + 1 = 15.5 + 1 → se redondea 15.5 a 15 → 15 + 1 = **16**.

Resultado: (a) 28 × 28 · (b) 32 × 32 · (c) 16 × 16.

En ML: el caso (b) se llama padding «same» y es el más común; el caso (c) reduce la imagen a la mitad sin pooling.

3

**ReLU y max pooling**

Un mapa de activación de 4 × 4 es:

[1, −3, 0, 2] · [4, 2, −1, 0] · [0, 1, −5, 6] · [−2, 0, 3, 1]

Aplica ReLU y después max pooling de 2 × 2. ¿Qué queda?

**Ver la solución paso a paso**

1. ReLU cambia cada negativo por 0:
   
   [1, 0, 0, 2] · [4, 2, 0, 0] · [0, 1, 0, 6] · [0, 0, 3, 1]
2. Se parte el mapa en 4 bloques de 2 × 2 y de cada uno se toma el mayor.
3. Arriba a la izquierda: {1, 0, 4, 2} → **4**. Arriba a la derecha: {0, 2, 0, 0} → **2**.
4. Abajo a la izquierda: {0, 1, 0, 0} → **1**. Abajo a la derecha: {0, 6, 3, 1} → **6**.

Resultado: [[4, 2], [1, 6]]. De 16 números quedan 4.

En ML: el pooling guarda «aquí hubo una señal fuerte» sin importar en qué píxel exacto estaba.

4

**Contar parámetros**

Una imagen a color de 32 × 32 × 3 entra a (a) una capa convolucional con 16 filtros de 3 × 3, o a (b) una capa densa de 100 neuronas. Cada filtro y cada neurona tiene un sesgo. ¿Cuántos parámetros tiene cada capa?

**Ver la solución paso a paso**

1. (a) Un filtro cubre 3 × 3 píxeles en los 3 canales: 3 · 3 · 3 = 27 pesos, más 1 sesgo = 28.
2. Con 16 filtros: 16 · 28 = **448** parámetros. No dependen del tamaño de la imagen.
3. (b) La imagen aplanada tiene 32 · 32 · 3 = 3072 números. Cada neurona tiene 3072 pesos + 1 sesgo = 3073.
4. Con 100 neuronas: 100 · 3073 = **307 300** parámetros.

Resultado: 448 contra 307 300. La capa densa tiene unas 686 veces más parámetros.

En ML: compartir los pesos del filtro es lo que permite entrenar redes de visión con imágenes grandes.

5

**Seguir el tamaño por toda la red**

Un dígito de MNIST (28 × 28, gris) pasa por: conv 3 × 3 con 8 filtros (p = 0, s = 1) → max pool 2 × 2 → conv 3 × 3 con 8 filtros → max pool 2 × 2 → aplanar. ¿Cuántos números tiene el vector final?

**Ver la solución paso a paso**

1. Conv 1: (28 − 3) / 1 + 1 = 26 → 26 × 26 × 8 (un mapa por filtro).
2. Pool 1: 26 / 2 = 13 → 13 × 13 × 8.
3. Conv 2: (13 − 3) / 1 + 1 = 11 → 11 × 11 × 8.
4. Pool 2: 11 / 2 = 5.5 → se redondea hacia abajo → 5 × 5 × 8 (la última fila y columna se descartan).
5. Aplanar: 5 · 5 · 8 = 200.

Resultado: un vector de 200 números, que entra a la capa densa con softmax.

En ML: de 784 píxeles se pasa a 200 rasgos aprendidos. Esa capa final es la neurona del [módulo 13](https://aaramirez.github.io/mate/13-neurona.html).

---

# Cómo funciona un LLM: predecir la siguiente palabra

*Un modelo de lenguaje solo hace una cosa: calcular qué tan probable es cada palabra posible como continuación de un texto. Aquí se arma esa idea paso a paso con vectores, matrices, softmax y probabilidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/15-llm.html.

## La idea completa en una frase

Un modelo de lenguaje grande (LLM, por *Large Language Model*), como el que hay detrás de ChatGPT o Claude, hace una sola cosa: mira un texto y calcula qué tan probable es cada palabra posible como continuación. Elige una, la pega al final y vuelve a empezar. Escribir un párrafo entero es repetir ese paso cientos de veces.

Todo lo que viste en este repaso aparece aquí: vectores para representar palabras, matrices para transformarlos, la función softmax para convertir puntajes en probabilidades, la entropía cruzada para medir el error y el descenso del gradiente para aprender.

1. **Tokenizar:** partir el texto en pedazos (tokens) y darle a cada uno un número.
2. **Embeddings** (representaciones vectoriales): convertir cada número en un vector que representa su significado.
3. **Atención y capas:** mezclar los vectores entre sí para que cada palabra entienda su contexto.
4. **Puntajes:** calcular un puntaje (logit) para cada token del vocabulario.
5. **Softmax y muestreo** (*sampling*): convertir los puntajes en probabilidades y elegir el siguiente token.

## Paso 1 y 2: de texto a números, y de números a vectores

Una computadora no entiende letras, solo números. El **tokenizador** (*tokenizer*) corta el texto en pedazos frecuentes, que pueden ser palabras completas, partes de palabras o signos, y reemplaza cada pedazo por su posición en un diccionario fijo, el **vocabulario** (*vocabulary*). Un vocabulario típico tiene entre 30 000 y 200 000 tokens.

> **Laboratorio interactivo: Un tokenizador de juguete**
>
> Este tokenizador separa las terminaciones frecuentes del español, como «-s» o «-ron», y les da números inventados. Los tokenizadores reales, como BPE (*Byte Pair Encoding*, codificación por pares de bytes), aprenden sus pedazos contando qué combinaciones de letras se repiten más en millones de textos.

Un número suelto no dice nada del significado: que «gato» sea el 4721 y «perro» el 4722 es casualidad. Por eso cada token se cambia por un **embedding**, un [vector](https://aaramirez.github.io/mate/04-vectores.html) de cientos o miles de números que el modelo aprende durante el entrenamiento. Palabras con significados parecidos terminan con vectores que apuntan en direcciones parecidas, y eso se mide con la **similitud coseno** (*cosine similarity*, el coseno del ángulo entre dos vectores).

### Token → entero

«gato» → 4721

Una consulta en una tabla. No hay ninguna matemática todavía.

### Entero → vector

4721 → [0.21, −1.3, …, 0.08]

Es la fila 4721 de una matriz enorme de embeddings, de tamaño vocabulario × dimensión.

### Cercanía = parecido

cos(gato, perro) ≈ 0.8

Los vectores de palabras relacionadas quedan cerca. cos(gato, impuesto) estaría cerca de 0.

### Práctica (en el navegador): Un tokenizador de verdad

Mira cómo un tokenizador real parte tu texto y cuántos tokens cobra.

1. Abre el [tokenizador de OpenAI](https://platform.openai.com/tokenizer). Si te pide iniciar sesión, usa [Tiktokenizer](https://tiktokenizer.vercel.app/), que muestra lo mismo.
2. Escribe una frase en español, por ejemplo «Los gatos persiguieron al ratón».
3. Escribe la misma frase en inglés y compara el número de tokens.
4. Prueba con un número largo, como 1234567, y con una palabra inventada.

**Qué observar:** cada color es un token. Las palabras frecuentes son un solo token y las raras se parten en pedazos, como en el tokenizador de juguete. En español suelen salir más tokens que en inglés para la misma idea, y por eso cuesta más por API (*Application Programming Interface*, interfaz de programación de aplicaciones: la vía para usar el modelo desde un programa).

## Paso 4 y 5: de puntajes a probabilidades

Al final de la red sale un puntaje z para cada token del vocabulario: el **logit**. Un puntaje alto significa «esta palabra encaja bien aquí». La función **softmax**, la misma de la [neurona](https://aaramirez.github.io/mate/13-neurona.html), los convierte en una [distribución de probabilidad](https://aaramirez.github.io/mate/09-probabilidad.html): todos positivos y sumando 1.

P(siguiente = i | contexto) = e^z_i / T / Σ_j e^z_j / T

La T es la **temperatura**. Con T = 1 es el softmax normal. Con T pequeña, las diferencias entre puntajes se agrandan y el modelo casi siempre elige la palabra favorita: es predecible. Con T grande, las probabilidades se emparejan y el modelo se arriesga más: es creativo, pero también puede decir disparates.

> **Laboratorio interactivo: Temperatura y muestreo**
>
> Los logits son fijos e inventados. Con k = 1 y cualquier temperatura el modelo es **codicioso** (*greedy*): siempre toma la favorita. Top-k descarta todo menos los k mejores candidatos y reparte la probabilidad entre ellos.

### Práctica (en la terminal): Temperatura y muestreo en Python

Calcula softmax con temperatura y saca 1000 palabras al azar con esas probabilidades.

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
   import math, random
   from collections import Counter
   softmax = lambda z, T=1: [math.exp(v / T) / sum(math.exp(u / T) for u in z) for v in z]
   softmax([2, 1, 0])
   # ≈ [0.665, 0.245, 0.090]
   softmax([2, 1, 0], T=0.5)
   # ≈ [0.867, 0.117, 0.016]
   softmax([2, 1, 0], T=2)
   # ≈ [0.506, 0.307, 0.186]
   palabras = ['gato', 'cartero', 'mesa']
   Counter(random.choices(palabras, weights=softmax([2, 1, 0], T=2), k=1000))
   Counter(random.choices(palabras, weights=softmax([2, 1, 0], T=0.2), k=1000))
   ```

**Qué observar:** las probabilidades son las de los ejercicios 1 y 2. Con T = 2 «mesa» sale unas 190 veces de cada 1000; con T = 0.2 casi nunca, y el modelo se vuelve predecible. Cada vez que repites la línea los conteos cambian un poco: es muestreo al azar.

## Escribir es predecir, una palabra a la vez

¿Cómo asigna un modelo probabilidad a una frase entera? Con la **regla de la cadena** de la probabilidad: la probabilidad de toda la secuencia es el producto de las probabilidades de cada token dado todo lo anterior.

P(t_1, t_2, …, t_n) = P(t_1) · P(t_2 | t_1) · P(t_3 | t_1, t_2) ⋯ = Π_i P(t_i | t_<i)

Por eso la generación es **autorregresiva** (*autoregressive*): el modelo produce un token, lo agrega al contexto y lo usa para predecir el siguiente. El ejemplo más simple posible es un **modelo de bigramas**, que solo mira la última palabra y cuenta, en un texto de entrenamiento, qué palabras la siguieron. Un LLM hace lo mismo, pero mirando miles de tokens hacia atrás y con una red neuronal en lugar de una tabla de conteos.

> **Laboratorio interactivo: Un modelo de bigramas de juguete**
>
> Las probabilidades salen de contar: P(siguiente | actual) = veces que aparece «actual siguiente» / veces que aparece «actual». Con solo una palabra de memoria el texto suena gramatical a ratos, pero no tiene rumbo. Para eso hace falta la atención.

## Paso 3: la atención, o cómo cada palabra mira a las demás

La palabra «banco» significa cosas distintas en «el banco me dio un préstamo» y en «el banco del río estaba lleno». Su embedding inicial es el mismo en las dos frases. La **atención** es el mecanismo que permite que cada palabra tome información de las otras para ajustar su significado.

Cada token produce tres vectores, multiplicando su embedding por tres [matrices](https://aaramirez.github.io/mate/05-matrices.html) aprendidas:

### Q: la pregunta (*query*)

q = W_Q·x

Lo que esta palabra está buscando. «Banco» pregunta: ¿hay algo cerca que me diga de qué tipo de banco se trata?

### K: la etiqueta (*key*)

k = W_K·x

Cómo se anuncia cada palabra ante las demás. «Río» dice: soy un lugar con agua y naturaleza.

### V: el contenido (*value*)

v = W_V·x

La información que la palabra entrega si alguien le presta atención.

Atención(Q, K, V) = softmax( Q·Kᵀ / √d ) · V

Se lee en tres pasos. **Primero**, el [producto punto](https://aaramirez.github.io/mate/04-vectores.html) q·k mide qué tan compatible es la pregunta de una palabra con la etiqueta de otra. **Segundo**, se divide entre √d (la dimensión de los vectores) para que los números no crezcan demasiado, y el softmax los vuelve pesos que suman 1. **Tercero**, la nueva representación de la palabra es el promedio de los contenidos v, ponderado por esos pesos. Es un promedio ponderado, donde los pesos los decide la compatibilidad.

> **Laboratorio interactivo: Un mapa de atención**
>
> Los vectores q y k son de 3 dimensiones, inventados a mano para que se entienda la idea. Las columnas significan, grosso modo: «finanzas», «naturaleza» y «es un sustantivo». En un modelo real tienen 64 o 128 dimensiones y nadie las elige: salen del entrenamiento. Para simplificar, el laboratorio usa los mismos vectores k como contenidos v; en un modelo real, v sale de su propia matriz W_V. La tabla de la derecha muestra los pesos de todas las palabras: cada fila suma 1.

Un **transformer** (transformador) es esto repetido: una capa de atención (en realidad varias en paralelo, las «cabezas», *attention heads*) seguida de una capa densa como las del [módulo 13](https://aaramirez.github.io/mate/13-neurona.html), y eso apilado decenas de veces. En cada piso las representaciones se vuelven más abstractas, y la última se usa para calcular los logits del siguiente token.

### Práctica (en el navegador): Un transformer abierto en el navegador

Mira la atención y las probabilidades del siguiente token en GPT-2 (*Generative Pre-trained Transformer 2*), un modelo de lenguaje abierto que OpenAI publicó en 2019, pequeño para los estándares de hoy.

1. Abre [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) (en inglés). La primera vez descarga el modelo y puede tardar.
2. Escribe una frase en inglés en el cuadro de texto y pulsa «Generate».
3. Haz clic en el bloque de atención para ver los vectores Q, K y V y la matriz de pesos.
4. Mueve la temperatura y vuelve a generar.

**Qué observar:** el recorrido es el del módulo: tokens, embeddings, atención con softmax(Q·Kᵀ / √d)·V, puntajes y softmax. Las filas de la matriz de atención suman 1, y con temperatura baja la palabra favorita se lleva casi toda la probabilidad.

## Cómo aprende: entropía cruzada a escala gigante

El entrenamiento no necesita etiquetas hechas a mano: cualquier texto sirve. Se toma una frase, se le tapa el final y se le pide al modelo que prediga el siguiente token. El error es la **entropía cruzada**: menos el logaritmo de la probabilidad que el modelo le dio al token correcto.

pérdida = −ln P(token correcto | contexto)

| Probabilidad dada al token correcto | Pérdida −ln p | Lectura |
|---|---|---|
| 0.9 | 0.11 | Casi perfecto: castigo pequeño. |
| 0.5 | 0.69 | Dudaba entre dos opciones. |
| 0.1 | 2.30 | Le daba poca chance a la respuesta correcta. |
| 0.001 | 6.91 | Estaba seguro de otra cosa: castigo enorme. |

Se promedia esa pérdida sobre billones de tokens y se ajustan todos los parámetros con [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html), usando retropropagación (*backpropagation*) para calcular las derivadas. Una medida que se reporta mucho es la **perplejidad** (*perplexity*) = e^pérdida promedio: se interpreta como «entre cuántas palabras, en promedio, sigue dudando el modelo». Una perplejidad de 10 equivale a dudar entre 10 opciones igual de probables.

### Parámetros

de 10⁹ a 10¹² números

Todas las matrices: embeddings, W_Q, W_K, W_V y las capas densas. «Un modelo de 70B» tiene 70 mil millones de perillas.

### Ventana de contexto

de miles a millones de tokens

La *context window*: cuántos tokens hacia atrás puede mirar la atención. Lo que queda fuera, el modelo no lo ve.

### Ajuste posterior

instrucciones + preferencias humanas

Después del preentrenamiento (*pre-training*, la etapa de predecir el siguiente token en enormes cantidades de texto) se le enseña a seguir instrucciones y a responder de forma útil, con ejemplos y con retroalimentación de personas.

> **En la práctica.** Cuando usas un LLM por API, los parámetros `temperature` y `top_k` (o `top_p`) son exactamente los del laboratorio. Los costos se cobran por **token**, no por palabra: en español una palabra suele ocupar entre 1 y 2 tokens. Las búsquedas semánticas y los sistemas RAG (*Retrieval-Augmented Generation*, generación aumentada por recuperación: buscan documentos y se los pasan al modelo como contexto) usan los **embeddings** y la similitud coseno para encontrar los documentos más parecidos a una pregunta. Y cuando un modelo «alucina» (*hallucination*, inventa datos con aparente seguridad), está haciendo lo único que sabe hacer: elegir una continuación probable, aunque no sea verdadera.

### Pruébate

- **Si los logits son [2, 1, 0], ¿qué palabra gana con T = 0.1? ¿Y qué pasa con T = 100?**
  Respuesta: Con T = 0.1 los puntajes se vuelven [20, 10, 0] y la primera se lleva casi el 100 %. Con T = 100 quedan [0.02, 0.01, 0] y las tres tienen casi un tercio cada una.
- **¿Por qué los pesos de atención de una palabra suman 1?**
  Respuesta: Porque salen de un softmax. La nueva representación es un promedio ponderado de los vectores V de las demás palabras.
- **El modelo le dio probabilidad 0.25 al token correcto. ¿Cuál es la pérdida? ¿Y la perplejidad si todos los tokens fueran así?**
  Respuesta: −ln 0.25 ≈ 1.39. La perplejidad es e^1.39 = 4: es como dudar entre 4 opciones.

### Para investigar

1. BPE nació como un algoritmo de compresión de datos en los años 90. ¿Quién lo propuso, qué comprimía y cómo decide un tokenizador BPE qué par fusionar en cada paso y cuándo dejar de fusionar?Pista: busca «Byte Pair Encoding Gage 1994» y «Sennrich subword units BPE».
2. La atención divide entre √d «para que los números no crezcan demasiado». ¿Por qué exactamente √d y no d?Pista: busca «scaled dot-product attention varianza √d».
3. El recuadro nombra top_p. ¿Qué es el muestreo de núcleo y en qué se diferencia de top-k?Pista: busca «nucleus sampling top-p».
4. Si la atención solo hace promedios ponderados, ¿cómo sabe el modelo en qué orden van las palabras?Pista: busca «codificación posicional transformer» y «RoPE».
5. ¿De qué artículo de 2017 sale el transformer y qué quiere decir su título?Pista: busca «Attention Is All You Need».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs)El panorama completo en pocos minutos: predecir la siguiente palabra, repetido.
- [Transformers, the tech behind LLMs (Deep learning, cap. 5)](https://www.youtube.com/watch?v=wjZofJX0v4M)Embeddings, softmax con temperatura y cómo se apilan las capas de un transformer.
- [Attention in transformers, step-by-step (Deep learning, cap. 6)](https://www.youtube.com/watch?v=eMlx5fFNoYc)Las matrices de consulta, clave y valor, con el mismo ejemplo de palabras que cambian de significado.

### Para saber más

- [Dot CSV · transformers y GPT](https://www.youtube.com/@DotCSV/search?query=transformers)
- [Ringa Tech · cómo funcionan los transformers](https://www.youtube.com/@RingaTech/search?query=transformers)
- [Andrej Karpathy · construye un GPT desde cero](https://www.youtube.com/@AndrejKarpathy/search?query=GPT) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel (y una calculadora para e^x) antes de abrir la solución.

1

**De logits a probabilidades**

Después de «el perro persigue al…», el modelo da estos logits: «gato» 2, «cartero» 1, «mesa» 0. Calcula las probabilidades con softmax (T = 1).

**Ver la solución paso a paso**

1. Exponencial de cada logit:
   
   e
   
   ² ≈ 7.389,
   
   e
   
   ¹ ≈ 2.718,
   
   e
   
   ⁰ = 1.
2. Suma: 7.389 + 2.718 + 1 = 11.107.
3. Dividir cada una entre la suma:
   
   7.389 / 11.107 ≈ 0.665 · 2.718 / 11.107 ≈ 0.245 · 1 / 11.107 ≈ 0.090

Resultado: gato 66.5 %, cartero 24.5 %, mesa 9.0 % (suman 100 %).

En ML: una diferencia de solo 1 en el logit multiplica la probabilidad por e ≈ 2.7.

2

**Mover la temperatura**

Con los mismos logits [2, 1, 0], repite el cálculo con T = 2 y con T = 0.5. ¿Qué le pasa a la probabilidad de «gato»?

**Ver la solución paso a paso**

1. T
   
   = 2: se divide cada logit entre 2 → [1, 0.5, 0]. Exponenciales: 2.718, 1.649, 1. Suma = 5.367.
2. Probabilidades: 2.718 / 5.367 ≈ 0.506 · 1.649 / 5.367 ≈ 0.307 · 1 / 5.367 ≈ 0.186.
3. T
   
   = 0.5: se divide entre 0.5, o sea se multiplica por 2 → [4, 2, 0]. Exponenciales: 54.598, 7.389, 1. Suma = 62.987.
4. Probabilidades: 54.598 / 62.987 ≈ 0.867 · 7.389 / 62.987 ≈ 0.117 · 1 / 62.987 ≈ 0.016.

Resultado: «gato» baja a 50.6 % con T = 2 y sube a 86.7 % con T = 0.5 (con T = 1 era 66.5 %).

En ML: temperatura baja = respuestas predecibles; temperatura alta = más variedad y más riesgo de disparates.

3

**Una cabeza de atención**

En «el banco del río», calcula a quién atiende «banco». Usa vectores de 3 dimensiones (finanzas, naturaleza, sustantivo): **q**_banco = [1, 1, 0]; claves **k**_el = [0, 0, 1], **k**_banco = [1, 0, 1], **k**_río = [0, 3, 1]. Valores de 2 dimensiones (finanzas, naturaleza): **v**_el = [0, 0], **v**_banco = [1, 1], **v**_río = [0, 2].

**Ver la solución paso a paso**

1. Puntajes **q**·**k**: el → 1·0 + 1·0 + 0·1 = 0; banco → 1·1 + 1·0 + 0·1 = 1; río → 1·0 + 1·3 + 0·1 = 3.
2. Dividir entre √
   
   d
   
   = √3 ≈ 1.732: [0, 0.577, 1.732].
3. Softmax:
   
   e
   
   ⁰ = 1,
   
   e
   
   ^0.577 ≈ 1.781,
   
   e
   
   ^1.732 ≈ 5.652. Suma = 8.433. Pesos:
   
   1 / 8.433 ≈ 0.119 · 1.781 / 8.433 ≈ 0.211 · 5.652 / 8.433 ≈ 0.670
4. Salida = suma de los valores pesada por la atención:
   
   0.119·[0, 0] + 0.211·[1, 1] + 0.670·[0, 2] = [0.211, 0.211 + 1.340] = [0.211, 1.551]

Resultado: «banco» presta 67 % de su atención a «río» y su nuevo vector [0.21, 1.55] apunta a «naturaleza», no a «finanzas».

En ML: esto es una fila de softmax(Q·Kᵀ / √d)·V. Un transformer hace lo mismo para todas las palabras a la vez y con decenas de cabezas.

4

**La entropía cruzada de un token**

La palabra correcta era «gato». Calcula la pérdida −ln P(gato) si el modelo le dio (a) 0.665, como en el ejercicio 1, o (b) 0.090, como si se hubiera equivocado y prefiriera «mesa».

**Ver la solución paso a paso**

1. La pérdida solo mira la probabilidad que el modelo le dio a la palabra correcta:
   
   pérdida = −ln
   
   P
   
   (correcta)
2. (a) −ln 0.665 ≈ −(−0.408) = **0.408**.
3. (b) −ln 0.090 ≈ −(−2.408) = **2.408**.
4. Si el modelo hubiera dado 1.0, la pérdida sería −ln 1 = 0: no hay nada que corregir.

Resultado: 0.41 contra 2.41. Equivocarse con confianza cuesta casi 6 veces más.

En ML: el preentrenamiento de un LLM es bajar este número promediado sobre billones de tokens, con descenso del gradiente ([módulo 10](https://aaramirez.github.io/mate/10-gradiente.html)).

5

**La probabilidad de una frase**

Un modelo da P(el) = 0.2, P(gato | el) = 0.1 y P(duerme | el gato) = 0.5. ¿Cuál es la probabilidad de «el gato duerme»? ¿Y la pérdida total y promedio por token?

**Ver la solución paso a paso**

1. Regla de la cadena:
   
   P
   
   (el, gato, duerme) = 0.2 · 0.1 · 0.5 = 0.01
2. Pérdida de cada token: −ln 0.2 ≈ 1.609; −ln 0.1 ≈ 2.303; −ln 0.5 ≈ 0.693.
3. Total: 1.609 + 2.303 + 0.693 = 4.605. Es lo mismo que −ln 0.01 ≈ 4.605, porque el logaritmo convierte el producto en suma.
4. Promedio por token: 4.605 / 3 ≈ 1.535.

Resultado: P = 0.01 (1 %); pérdida total 4.605; promedio 1.535 por token.

En ML: por eso se suman logaritmos en vez de multiplicar probabilidades: con miles de tokens el producto sería tan pequeño que la computadora lo redondearía a 0.

---

# Agentes: decidir, actuar y aprender

*Un agente observa, decide, actúa y recibe una recompensa. Aquí lo escribimos con matemática (estados, acciones, política, retorno y la ecuación de Bellman) y vemos que un asistente con un modelo de lenguaje grande (LLM, *large language model*) que usa herramientas es exactamente lo mismo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/16-agentes.html.

## ¿Qué es un agente?

Un **agente** es cualquier cosa que **observa** una situación, **decide** qué hacer, **actúa** y luego **ve qué pasó**. Un termostato, un robot aspiradora, un programa que juega ajedrez y un asistente de inteligencia artificial (IA) que busca en internet cumplen esa descripción. Lo que cambia es qué tan inteligente es la decisión.

La matemática de los agentes viene del **aprendizaje por refuerzo** (*reinforcement learning*). La idea es la de entrenar a una mascota: nadie le dice la respuesta correcta, solo recibe premios o castigos y aprende qué conviene hacer en cada situación.

1. **Observar:** el agente ve el estado del mundo, sₜ.
2. **Decidir:** su **política** (*policy*) π, la regla con la que decide, elige una acción aₜ.
3. **Actuar:** el entorno reacciona y pasa a un nuevo estado sₜ₊₁.
4. **Recibir:** el entorno le devuelve una **recompensa** (*reward*) rₜ (un número: positivo es bueno, negativo es malo). Y se vuelve al paso 1.

*Diagrama: El bucle agente–entorno. Arriba, el agente actúa; abajo, el entorno responde con el nuevo estado y la recompensa. Cada vuelta es un paso de tiempo.*

El subíndice t es el tiempo, contado en pasos: 0, 1, 2, … Todo el juego consiste en elegir acciones que junten la mayor recompensa posible **a largo plazo**, no solo en el próximo paso. Una partida completa, desde el inicio hasta que la tarea termina, se llama **episodio** (*episode*).

## La definición formal: un proceso de decisión de Markov

Para escribirlo con matemática, el mundo del agente se describe con cinco piezas. A esa quíntupla se le llama **proceso de decisión de Markov** (MDP, *Markov decision process*):

MDP = (S, A, P, R, γ)

### S: estados

s ∈ S

Todas las situaciones posibles. En un tablero, cada casilla donde puede estar el agente.

### A: acciones

a ∈ A

Lo que el agente puede hacer: ↑, ↓, ←, →; o «responder», «buscar», «calcular».

### P: transición

P(s′ | s, a)

La [probabilidad](https://aaramirez.github.io/mate/09-probabilidad.html) de llegar a s′ si estoy en s y hago a. El mundo puede ser imprevisible: a veces uno resbala.

### R: recompensa

R(s, a)

El premio o castigo inmediato. Es la única señal de «lo hiciste bien» que recibe el agente.

### γ: descuento

0 ≤ γ < 1

El factor de descuento (*discount factor*): cuánto valen las recompensas futuras frente a las de hoy. Con γ = 0.9, un premio dentro de un paso vale el 90 %.

«De Markov» significa que el futuro solo depende del estado actual, no de cómo se llegó a él. El estado tiene que resumir todo lo importante.

**La política** es el cerebro del agente. Es una [función](https://aaramirez.github.io/mate/03-funciones.html) que recibe un estado y devuelve una acción, o mejor, una **distribución de probabilidad** sobre las acciones:

π(a | s) = probabilidad de hacer a estando en s

Si el agente juega, deja un rastro llamado **trayectoria** (*trajectory*): τ = (s₀, a₀, r₀, s₁, a₁, r₁, …). Y lo que se quiere hacer grande es el **retorno** (*return*), la suma de las recompensas con descuento:

G = r₀ + γ·r₁ + γ²·r₂ + γ³·r₃ + … = Σₜ γᵗ·rₜ

¿Por qué el descuento? Primero, porque «más vale pájaro en mano»: un premio seguro hoy vale más que uno incierto mañana. Segundo, por una razón matemática: si la tarea no termina nunca, la suma tiene infinitos términos. Con γ < 1 los pesos γᵗ se achican tan rápido que la suma tiene un [límite](https://aaramirez.github.io/mate/06-limites.html) finito. Es una serie geométrica: si todas las recompensas valen 1, G = 1 + γ + γ² + … = 1 / (1 − γ). Con γ = 0.9 eso da 10.

El **objetivo** del agente se escribe en una línea: encontrar la política que, en promedio, consigue el mayor retorno.

π* = argmax_π 𝔼_π[G]

Se lee: «π* es la política que hace más grande el valor esperado (𝔼, el promedio) del retorno». Hay que hablar de promedio porque tanto el mundo como la política pueden tener azar.

### Práctica (en la terminal): El retorno y la serie geométrica

Calcula retornos con descuento y comprueba que la suma infinita se queda en 1 / (1 − γ).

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
   r = [-1, -1, -1, 10]
   sum(0.9**t * rt for t, rt in enumerate(r))
   # ≈ 4.58: el ejercicio 1 (Python muestra 4.580000000000001 por el redondeo binario)
   sum(0.5**t * rt for t, rt in enumerate(r))
   # -0.5: agente miope
   sum(0.9**t for t in range(1000))
   # 10.000000000000002
   1 / (1 - 0.9)
   # el mismo 10
   sum(0.99**t for t in range(10000))
   # casi 100
   ```

**Qué observar:** con mil términos la suma ya no se mueve de 10: la serie geométrica tiene un límite finito. Con γ = 0.99 el límite sube a 100: cuanto más cerca de 1 está γ, más lejos mira el agente.

## El valor de un estado y la ecuación de Bellman

¿Cómo sabe el agente qué tan buena es una casilla? Con la **función de valor** (*value function*): V(s) es el retorno que se espera conseguir si se empieza en s y se juega bien desde ahí. Su prima, Q(s, a), es lo mismo pero fijando la primera acción: «¿cuánto espero ganar si estoy en s y hago a?».

Richard Bellman notó algo que lo simplifica todo: el valor de donde estoy es lo que gano ahora más el valor, descontado, de donde llegaré.

V(s) = max_a [ R(s, a) + γ · Σ_s′ P(s′ | s, a) · V(s′) ]

En palabras: prueba cada acción; para cada una suma el premio inmediato y el promedio de los valores de las casillas a las que puedes llegar, multiplicado por γ; quédate con la mejor. Lo que está dentro del corchete es justamente Q(s, a), y la política óptima es elegir la acción con mayor Q.

La ecuación usa V en los dos lados, pero eso no es problema. Se arranca con V = 0 en todas partes y se aplica la fórmula una y otra vez: cada vuelta corrige los valores un poco. A eso se le llama **iteración de valores** (*value iteration*), y los valores [convergen](https://aaramirez.github.io/mate/06-limites.html) a los verdaderos.

> **Laboratorio interactivo: Mundo de cuadrícula: iteración de valores**
>
> Cada paso cuesta −1, llegar a la meta da +10 y caer en la trampa, −10. Toca una casilla para ver la ecuación de Bellman con sus números. Con resbalones, la acción elegida solo se cumple a veces y el agente prefiere alejarse de la trampa.

### Práctica (en el navegador): Iteración de valores en GridWorld

Resuelve la ecuación de Bellman en una cuadrícula más grande que la del laboratorio.

1. Abre [GridWorld: Dynamic Programming Demo](https://cs.stanford.edu/people/karpathy/reinforcejs/gridworld_dp.html), de REINFORCEjs (en inglés).
2. Pulsa varias veces «Policy Evaluation (one sweep)» y luego «Policy Update».
3. Pulsa «Reset» y después «Toggle Value Iteration».
4. Haz clic en una casilla y cambia su recompensa con el deslizador de abajo.

**Qué observar:** cada barrido aplica la ecuación de Bellman a todas las casillas y el valor de la meta se propaga hacia atrás, una casilla por vez. Las flechas son la política: apuntan a la vecina con mayor valor. Si pones un premio nuevo, las flechas se reorganizan solas.

## Explorar o explotar

En el laboratorio anterior el agente conocía el mapa: P y R eran datos. En la vida real casi nunca es así, y el agente tiene que **aprender probando**. Ahí aparece un dilema: ¿uso lo que ya sé que funciona (**explotar**) o pruebo algo nuevo que podría ser mejor (**explorar**)? Es como elegir restaurante: siempre al favorito, o de vez en cuando uno nuevo.

La solución más simple se llama **ε-greedy** (ε-codiciosa): con probabilidad ε elige una acción al azar; el resto del tiempo, la que hasta ahora le dio mejor promedio. El promedio se actualiza con cada jugada:

Q(a) ← Q(a) + (1 / n) · (r − Q(a))

Es la misma idea del [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html): corregir la estimación un poquito en la dirección del error (r − Q). Lo que en ese módulo era la tasa de aprendizaje η, aquí es 1/n.

> **Laboratorio interactivo: Cuatro máquinas tragamonedas (bandido multibrazo)**
>
> Este juego es el problema del **bandido multibrazo** (*multi-armed bandit*), por las tragamonedas, a las que en inglés llaman «bandidos de un brazo». Cada máquina paga en promedio una cantidad distinta, con ruido. El agente no lo sabe. Con ε = 0 suele quedarse pegado a la primera máquina que le pareció buena; con ε grande explora tanto que desperdicia jugadas.

### Práctica (en la terminal): Cuatro tragamonedas en la terminal

Programa el agente ε-greedy del laboratorio y compara cuánto gana según ε.

1. Guarda este código en un archivo llamado `bandido.py`:
   
   ```
   import random
   
   verdad = [1.0, 1.5, 3.0, 2.0]    # lo que paga cada máquina en promedio (el agente no lo sabe)
   epsilon = 0.1                    # prueba 0, 0.1 y 0.5
   
   Q = [0.0] * 4                    # lo que el agente cree
   n = [0] * 4                      # cuántas veces jugó cada máquina
   total = 0
   for jugada in range(1000):
       if random.random() < epsilon:
           a = random.randrange(4)                  # explorar
       else:
           a = Q.index(max(Q))                      # explotar
       r = random.gauss(verdad[a], 1)               # premio con ruido
       n[a] += 1
       Q[a] += (r - Q[a]) / n[a]                    # Q ← Q + (1/n)·(r − Q)
       total += r
   
   print("Q aprendido:", [round(q, 2) for q in Q])
   print("veces jugada:", n)
   print("premio promedio:", round(total / 1000, 2))
   ```
2. En la terminal, dentro de la carpeta del archivo, ejecútalo con el comando de tu sistema:
   
   ```
   # Windows
   py bandido.py
   
   # macOS y Linux
   python3 bandido.py
   ```
3. Cambia `epsilon` a 0 y a 0.5, y ejecuta cada versión varias veces.

**Qué observar:** con ε = 0 el agente se queda pegado a una de las primeras máquinas que prueba y gana entre 1 y 1.5 por jugada. Con ε = 0.1 descubre la tercera máquina, la que paga 3, y gana cerca de 2.8. Con ε = 0.5 la encuentra, pero desperdicia tantas jugadas explorando que gana menos, unos 2.4.

## Un agente con LLM es el mismo esquema

Los asistentes basados en un LLM (modelo de lenguaje grande) que usan herramientas (buscan en la web, ejecutan código, leen archivos) son agentes en el sentido exacto de este módulo. Solo cambian las piezas:

| Pieza | Aprendizaje por refuerzo clásico | Agente con LLM |
|---|---|---|
| Estado s | La casilla del tablero | El **contexto**: instrucciones, mensajes y resultados de herramientas hasta ahora |
| Acción a | ↑, ↓, ←, → | Escribir una respuesta o **llamar una herramienta** con ciertos argumentos |
| Política π | Una tabla o una red pequeña | El propio LLM: π_θ(acción \| contexto), con θ sus miles de millones de pesos |
| Entorno y P | Las reglas del tablero | Las herramientas y el mundo: lo que devuelve la búsqueda, el resultado del código |
| Recompensa r | +10, −10, −1 | Si la tarea quedó bien hecha; durante el entrenamiento, la calificación de personas o de pruebas automáticas |
| Fin del episodio | Llegar a la meta o a la trampa | El modelo decide responder y parar |

Como viste en el [módulo 15](https://aaramirez.github.io/mate/15-llm.html), un LLM solo sabe hacer una cosa: dar la probabilidad del **siguiente token** dado el texto anterior. Un agente aprovecha eso en un bucle: la acción es un trozo de texto con un formato especial («llama a la calculadora con 240 × 0.15»), un programa ejecuta esa acción y pega el resultado al final del contexto. El nuevo contexto es el nuevo estado, y el LLM vuelve a decidir.

> **Laboratorio interactivo: El bucle de un agente con LLM**

> **Dónde aparece en ML.** El aprendizaje por refuerzo entrenó a AlphaGo, a robots que caminan y a sistemas que ajustan la temperatura de centros de datos. En los LLM aparece dos veces: en el **RLHF** (*reinforcement learning from human feedback*, aprendizaje por refuerzo con retroalimentación humana), donde la recompensa es la preferencia de una persona entre dos respuestas, y en los **agentes**, donde el modelo actúa en bucle con herramientas. La exploración, el descuento y el valor de los estados siguen siendo las mismas ideas de este módulo.

### Pruébate

- **Con γ = 0.9, un agente recibe las recompensas 1, 1, 10. ¿Cuál es su retorno?**
  Respuesta: G = 1 + 0.9·1 + 0.9²·10 = 1 + 0.9 + 8.1 = 10
- **¿Qué pasa si γ = 0?**
  Respuesta: G = r₀: el agente es «miope» y solo le importa el premio inmediato. En la cuadrícula, solo las casillas vecinas a la meta saben a dónde ir.
- **Si todas las recompensas valen 1 y γ = 0.99, ¿a cuánto tiende el retorno?**
  Respuesta: 1 / (1 − 0.99) = 100: una serie geométrica con límite finito.
- **En un agente con LLM, ¿qué es el estado?**
  Respuesta: El contexto completo: instrucciones, mensajes del usuario, las acciones que ya tomó el modelo y los resultados de las herramientas.

### Para investigar

1. ¿Quién fue Andréi Márkov y qué estudió contando letras en un poema de Pushkin?Pista: busca «Márkov Eugenio Oneguin cadenas».
2. ¿Por qué Richard Bellman llamó a su método «programación dinámica», si no tiene que ver con programar?Pista: busca «Bellman origen del nombre programación dinámica».
3. El módulo dice que la iteración de valores converge. ¿Por qué? ¿Qué papel juega que γ sea menor que 1?Pista: busca «operador de Bellman contracción punto fijo de Banach».
4. ¿Qué es UCB (cota superior de confianza) y por qué suele explorar mejor que ε-greedy?Pista: busca «Upper Confidence Bound bandido multibrazo».
5. ¿Qué es un POMDP, la versión del MDP en la que el agente no ve el estado completo?Pista: busca «proceso de decisión de Markov parcialmente observable».
6. ¿Qué es el patrón ReAct y cómo describe el bucle de un agente con LLM?Pista: busca «ReAct reasoning acting Yao 2022».

### Para saber más

- [Dot CSV · aprendizaje por refuerzo](https://www.youtube.com/@DotCSV/search?query=aprendizaje%20por%20refuerzo)
- [Dot CSV · agentes de IA](https://www.youtube.com/@DotCSV/search?query=agentes)
- [Ringa Tech · aprendizaje por refuerzo](https://www.youtube.com/@RingaTech/search?query=aprendizaje%20por%20refuerzo)
- [StatQuest · reinforcement learning](https://www.youtube.com/@statquest/search?query=reinforcement%20learning) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**El retorno con descuento**

Un agente da tres pasos que cuestan −1 cada uno y en el cuarto llega a la meta: r₀ = −1, r₁ = −1, r₂ = −1, r₃ = +10. Calcula G con γ = 0.9 y con γ = 0.5.

**Ver la solución paso a paso**

1. Fórmula:
   
   G
   
   =
   
   r
   
   ₀ + γ·
   
   r
   
   ₁ + γ²·
   
   r
   
   ₂ + γ³·
   
   r
   
   ₃
2. γ = 0.9: potencias 1, 0.9, 0.81, 0.729.
   
   G
   
   = −1 − 0.9 − 0.81 + 0.729·10 = −2.71 + 7.29 = **4.58**.
3. γ = 0.5: potencias 1, 0.5, 0.25, 0.125.
   
   G
   
   = −1 − 0.5 − 0.25 + 0.125·10 = −1.75 + 1.25 = **−0.5**.

Resultado: G = 4.58 con γ = 0.9 y G = −0.5 con γ = 0.5.

En ML: con γ pequeño el agente es miope; la meta lejana casi no cuenta y el viaje parece no valer la pena.

2

**El valor de una política con azar**

En el estado s la política es π(→ | s) = 0.7 y π(↑ | s) = 0.3. Se sabe que Q(s, →) = 5 y Q(s, ↑) = 2. ¿Cuánto vale V^π(s)? ¿Y si la política fuera codiciosa?

**Ver la solución paso a paso**

1. El valor de un estado es el promedio de los
   
   Q
   
   , pesado por las probabilidades de la política:
   
   V
   
   ^π(
   
   s
   
   ) = Σ_a π(
   
   a
   
   |
   
   s
   
   ) ·
   
   Q
   
   (
   
   s
   
   ,
   
   a
   
   )
2. 0.7 · 5 + 0.3 · 2 = 3.5 + 0.6 = 4.1.
3. La política codiciosa siempre elige → (el
   
   Q
   
   más alto):
   
   V
   
   (
   
   s
   
   ) = máx(5, 2) = 5.

Resultado: V^π(s) = 4.1; con la política codiciosa, 5.

En ML: es un valor esperado ([módulo 09](https://aaramirez.github.io/mate/09-probabilidad.html)). Cambiar el promedio por el máximo es lo que convierte la evaluación en la ecuación de Bellman óptima.

3

**Iteración de valores en un pasillo**

Un pasillo tiene tres casillas: A — B — Meta. Las acciones son ← y →. Moverse de A a B cuesta −1, y entrar a la Meta da +10 y termina el juego (V(Meta) = 0). Ir de B hacia A cuesta −1, y en A la acción ← choca con la pared y cuesta −1. Con γ = 0.9 y empezando con V = 0, haz dos iteraciones de valores.

**Ver la solución paso a paso**

1. Bellman en un mundo sin azar:
   
   V
   
   (
   
   s
   
   ) = máx_a [
   
   R
   
   (
   
   s
   
   ,
   
   a
   
   ) + γ ·
   
   V
   
   (
   
   s
   
   ′) ]
2. Iteración 1 (todo vale 0 por dentro):
   
   V
   
   (A) = máx(−1 + 0.9·0 por ←, −1 + 0.9·0 por →) = −1.
   
   V
   
   (B) = máx(−1 + 0.9·0 por ←, 10 + 0.9·0 por →) = 10.
3. Iteración 2, con
   
   V
   
   (A) = −1 y
   
   V
   
   (B) = 10:
   
   V
   
   (A) = máx(−1 + 0.9·(−1) = −1.9, −1 + 0.9·10 = 8) = **8**.
4. V
   
   (B) = máx(−1 + 0.9·(−1) = −1.9, 10 + 0 = 10) = **10**.
5. Una tercera iteración ya no cambia nada: los valores convergieron.

Resultado: V(A) = 8, V(B) = 10, y la mejor acción en las dos casillas es →.

En ML: el +10 de la meta «viaja hacia atrás» una casilla por iteración, igual que en el laboratorio de la cuadrícula.

4

**Bellman cuando uno resbala**

En el mismo pasillo, la acción → desde B ahora solo funciona el 80 % de las veces. El otro 20 % el agente resbala, se queda en B y paga −1. Con γ = 0.9, ¿cuánto vale V(B) si siempre intenta →?

**Ver la solución paso a paso**

1. Recompensa esperada al intentar →: 0.8 · 10 + 0.2 · (−1) = 8 − 0.2 = 7.8.
2. Valor esperado del estado siguiente: 0.8 ·
   
   V
   
   (Meta) + 0.2 ·
   
   V
   
   (B) = 0.8 · 0 + 0.2 ·
   
   V
   
   (B).
3. Bellman:
   
   V
   
   (B) = 7.8 + 0.9 · 0.2 ·
   
   V
   
   (B) = 7.8 + 0.18 ·
   
   V
   
   (B)
4. Despejar:
   
   V
   
   (B) − 0.18·
   
   V
   
   (B) = 7.8 → 0.82·
   
   V
   
   (B) = 7.8 →
   
   V
   
   (B) = 7.8 / 0.82 ≈ 9.51.

Resultado: V(B) ≈ 9.51, un poco menos que el 10 sin resbalones.

En ML: el término Σ P(s′ | s, a)·V(s′) es un promedio sobre lo que puede pasar; el azar del mundo siempre baja un poco el valor.

5

**Tragamonedas y ε-greedy**

Un agente jugó 4 veces la máquina 2 y su promedio es Q(2) = 2. En la quinta jugada recibe r = 7. (a) ¿Cuál es el nuevo Q(2)? (b) Hay 4 máquinas y ε = 0.1. Si la máquina 2 es la mejor, ¿con qué probabilidad la elige en la siguiente jugada?

**Ver la solución paso a paso**

1. (a) Ahora
   
   n
   
   = 5.
   
   Q
   
   (2) ← 2 + (1/5)·(7 − 2) = 2 + 0.2·5 = 3
   
   Comprobación: los 4 primeros sumaban 4·2 = 8; con el 7 son 15, y 15 / 5 = 3.
2. (b) Con probabilidad 1 − ε = 0.9 explota y elige la mejor, la máquina 2.
3. Con probabilidad ε = 0.1 elige al azar entre las 4, y una de cada 4 veces vuelve a caer en la 2: 0.1 · 1/4 = 0.025.
4. Total: 0.9 + 0.025 = 0.925. Cada una de las otras 3 máquinas: 0.025.

Resultado: (a) Q(2) = 3; (b) 92.5 % para la mejor y 2.5 % para cada una de las otras.

En ML: la regla (a) es «estimación + paso · error», la misma forma del descenso del gradiente con η = 1/n.

---

# Aprendizaje por refuerzo: aprender probando

*Cómo un agente aprende a decidir sin conocer las reglas del mundo: solo con recompensas, la sorpresa de cada paso y muchas repeticiones. De Q-learning al RLHF (aprendizaje por refuerzo con retroalimentación humana, *reinforcement learning from human feedback*) de los modelos de lenguaje grandes (LLM, *large language models*).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/17-refuerzo.html.

## Aprender sin conocer las reglas

En el [módulo 16](https://aaramirez.github.io/mate/16-agentes.html) resolvimos la ecuación de Bellman **conociendo el mundo**: sabíamos la probabilidad de cada transición P(s′ | s, a) y cada recompensa R(s, a). Eso es **planificar**. En la vida real casi nunca se conocen esas tablas. Un robot no sabe de antemano cómo responde el piso, y un juego no te entrega sus reglas en una matriz.

El **aprendizaje por refuerzo** (*reinforcement learning*, RL) resuelve el mismo problema solo con experiencia: probar, ver qué pasa y corregir. El agente nunca ve P ni R; solo ve tuplas (s, a, r, s′), es decir, (estado, acción, recompensa, siguiente estado), una tras otra.

|  | Aprendizaje supervisado (*supervised learning*) | Aprendizaje por refuerzo |
|---|---|---|
| Qué recibe | La respuesta correcta para cada ejemplo | Solo una recompensa: buena o mala, a veces mucho después |
| Datos | Un conjunto de datos (*dataset*) fijo | Los genera el propio agente al actuar |
| Qué aprende | Una función entrada → salida | Una política π(a \| s): qué hacer en cada situación |
| Dificultad típica | Sobreajuste | Recompensa retrasada y equilibrio entre explorar y explotar |

### Basado en valores

aprende Q(s, a)

Estima qué tan buena es cada acción en cada estado y elige la mejor. Ejemplo: Q-learning, DQN (*Deep Q-Network*, red Q profunda).

### Basado en política

aprende π_θ(a | s)

Ajusta directamente las probabilidades de actuar. Ejemplo: REINFORCE, PPO (*Proximal Policy Optimization*, optimización de política proximal).

### Actor-crítico

π_θ y V_w a la vez

En inglés, *actor-critic*. El actor decide y el crítico le dice si la jugada fue mejor o peor de lo esperado.

### Con o sin modelo

aprender P o no

Algunos agentes planifican con un modelo del mundo. AlphaZero usa las reglas del juego, que le dan; MuZero aprende además su propio modelo y planifica dentro de él.

## La idea clave: corregir con la sorpresa

Todo el RL descansa en una regla de actualización que ya conoces del [descenso del gradiente](https://aaramirez.github.io/mate/10-gradiente.html): tomar la estimación actual y moverla un poco hacia un objetivo mejor.

estimación ← estimación + α · (objetivo − estimación)

α es la tasa de aprendizaje. La diferencia (objetivo − estimación) es el **error** o, más intuitivo, la **sorpresa**: si el resultado fue mejor de lo que esperabas, subes tu estimación; si fue peor, la bajas. Si α = 1/n, esta regla calcula exactamente el promedio de lo que has visto. El truco del RL está en **qué se usa como objetivo**.

## Q-learning: aprender el valor de cada acción

Q(s, a) es el retorno que esperas si en el estado s haces la acción a y después juegas lo mejor posible. Si conocieras Q, actuar sería trivial: en cada estado, elegir la acción con el Q más alto. Q-learning la aprende con un paso a la vez:

Q(s, a) ← Q(s, a) + α · [ r + γ · máx_a′ Q(s′, a′) − Q(s, a) ]

1. Estás en s, eliges a (con ε-greedy: casi siempre la mejor, a veces al azar), recibes la recompensa r y llegas a s′.
2. El **objetivo** (en verde) es lo que acabas de ganar más lo mejor que crees que puedes ganar desde s′, descontado por γ. Es la ecuación de Bellman, pero con una muestra real en vez de las probabilidades.
3. La diferencia δ = objetivo − Q(s, a) se llama **error de diferencia temporal** (error TD, de *temporal difference*): la sorpresa de este paso.
4. Mueves Q(s, a) una fracción α de esa sorpresa. Repites miles de veces y Q converge al valor verdadero.

> **Laboratorio interactivo: Q-learning en el borde del acantilado**
>
> Cada paso cuesta −1. Caer al acantilado cuesta −20 y te devuelve a la salida S. El agente no sabe nada de esto al empezar: todos sus Q valen 0. Con «Un paso» verás la cuenta exacta de cada actualización.

### Práctica (en el navegador): Q-learning en una cuadrícula

Mira a un agente aprender con diferencias temporales, paso a paso o a toda velocidad.

1. Abre [Temporal Difference Learning Gridworld Demo](https://cs.stanford.edu/people/karpathy/reinforcejs/gridworld_td.html), de REINFORCEjs (en inglés).
2. Pulsa «Toggle TD Learning» y luego «Go fast».
3. Cuando las flechas se estabilicen, baja el deslizador de exploración ε a 0.
4. Haz clic en una casilla del camino, cámbiale la recompensa y mira cómo el agente rehace su política.

**Qué observar:** al principio el agente vaga al azar; después el valor de la meta «viaja» hacia atrás y las flechas apuntan a ella. Cada actualización es la regla Q ← Q + α·δ del módulo. En el cuadro de configuración puedes cambiar `'qlearn'` por `'sarsa'` (SARSA, una variante de Q-learning) y pulsar «Reinit agent» para que el cambio tome efecto; luego compara.

## Gradiente de política: ajustar las probabilidades directamente

Otra familia de métodos no aprende valores: aprende la política misma. La política es una función con parámetros θ que da probabilidades de cada acción, normalmente con un [softmax](https://aaramirez.github.io/mate/13-neurona.html). La idea de **REINFORCE** se dice en una línea: si una acción salió mejor que el promedio, súbele la probabilidad; si salió peor, bájasela.

θ ← θ + α · (G − b) · ∇_θ ln π_θ(a | s)

G es el retorno que se obtuvo y b una **línea base** (*baseline*), como el retorno promedio. El factor (G − b) es la **ventaja** (*advantage*): positivo empuja hacia la acción, negativo la aleja. ∇ ln π apunta en la dirección que más aumenta la probabilidad de la acción tomada. Es descenso del gradiente al revés: **ascenso**, porque queremos maximizar la recompensa, no minimizar un error.

> **Laboratorio interactivo: Una política que aprende a elegir**
>
> Tres botones dan premios con ruido: en promedio A da 1, B da 2 y C da 1.5. El agente no conoce esos promedios. Con cada intento actualiza sus preferencias h con la regla de arriba y la probabilidad se va concentrando en la mejor acción.

### Práctica (en la terminal): REINFORCE con tres botones

Programa el laboratorio de gradiente de política y mira cómo la probabilidad se concentra en el mejor botón.

1. Guarda este código en un archivo llamado `reinforce.py`:
   
   ```
   import math, random
   
   promedio = {"A": 1.0, "B": 2.0, "C": 1.5}   # el agente no conoce estos números
   botones = list(promedio)
   h = [0.0, 0.0, 0.0]                          # preferencias
   alfa = 0.1
   base = 0.0                                   # línea base b: el retorno promedio
   
   for intento in range(1, 501):
       e = [math.exp(v) for v in h]
       pi = [v / sum(e) for v in e]                         # π = softmax(h)
       i = random.choices(range(3), weights=pi)[0]          # elegir un botón
       G = random.gauss(promedio[botones[i]], 1)            # premio con ruido
       base += (G - base) / intento
       for j in range(3):                                   # θ ← θ + α·(G − b)·∇ ln π
           h[j] += alfa * (G - base) * ((1 if j == i else 0) - pi[j])
       if intento in (1, 10, 50, 100, 500):
           print(intento, {b: round(p, 2) for b, p in zip(botones, pi)})
   ```
2. En la terminal, dentro de la carpeta del archivo, ejecútalo con el comando de tu sistema:
   
   ```
   # Windows
   py reinforce.py
   
   # macOS y Linux
   python3 reinforce.py
   ```
3. Ejecútalo varias veces. Después cambia `alfa` a 1.0.

**Qué observar:** las probabilidades empiezan en 1/3 y a los 500 intentos B pasa del 95 %. La línea `(1 if j == i else 0) - pi[j]` es la derivada de ln π del ejercicio 4. Con α = 1.0 aprende más rápido, pero a veces se apura y se queda con C.

## Deep RL y RLHF: cuando la tabla no alcanza

En el acantilado hay 28 estados y cabe una tabla. En el go hay unas 10^170 posiciones legales, muchísimas más que los cerca de 10^80 átomos del universo observable, y en un videojuego el estado es una imagen. La solución es reemplazar la tabla por una **red neuronal**: Q_θ(s, a) o π_θ(a | s). Eso es el **aprendizaje por refuerzo profundo** (*deep reinforcement learning*, deep RL).

### DQN

pérdida = (r + γ máx Q′ − Q_θ)²

La regla de Q-learning convertida en un [error cuadrático](https://aaramirez.github.io/mate/11-regresion.html) que se baja con descenso del gradiente. Aprendió a jugar Atari a partir de los píxeles.

### PPO

gradiente de política con freno

Como REINFORCE, pero recorta cada actualización para que la política no cambie demasiado de golpe. Es uno de los métodos más usados en la práctica.

### AlphaGo / AlphaZero

red + búsqueda + autojuego

Una red que propone jugadas y evalúa posiciones, entrenada jugando millones de partidas contra sí misma.

**RLHF** (*reinforcement learning from human feedback*, aprendizaje por refuerzo con retroalimentación humana) es cómo se pule un [LLM](https://aaramirez.github.io/mate/15-llm.html) (modelo de lenguaje grande) para que sea útil y seguro. Las piezas encajan una por una:

1. **La política** es el propio LLM: el estado es el texto hasta ahora y la acción es el siguiente token.
2. **El modelo de recompensa** (*reward model*): personas comparan dos respuestas y eligen la mejor. Se entrena una red r(x, y) para que P(A gana a B) = σ(r_A − r_B), la sigmoide de la diferencia de puntajes (modelo de Bradley-Terry).
3. **La optimización:** se ajusta el LLM con PPO para maximizar E[r] − β·KL(π_θ ‖ π_ref), donde KL es la divergencia de Kullback-Leibler y π_ref, el modelo de referencia, es una copia congelada del LLM original. El segundo término castiga alejarse demasiado del modelo original, para que no aprenda a «engañar» al juez con texto raro.
4. **Recompensas verificables** (*verifiable rewards*): en matemáticas y programación la recompensa puede ser automática (¿la respuesta es correcta?, ¿pasan las pruebas?). Así se entrenan los modelos que «razonan» paso a paso.

*Diagrama: El RLHF como flujo. En la fase 1, las preferencias de las personas entrenan al juez. En la fase 2, el juez califica respuestas nuevas y PPO ajusta los pesos θ del LLM, frenado por el término β·KL que lo mantiene cerca del modelo de referencia π_ref. En la práctica las dos fases se repiten varias veces.*

> **Dónde aparece en ML.** RL entrena a los agentes del [módulo 16](https://aaramirez.github.io/mate/16-agentes.html), a los LLM con RLHF y con recompensas verificables, a robots, a sistemas de recomendación que optimizan a largo plazo y a controladores industriales. Los ingredientes son siempre los mismos: una política, una recompensa, una estimación del valor y una actualización que corrige con la sorpresa.

### Pruébate

- **Q(s, →) = 2, r = −1, γ = 0.9, máx Q(s′, ·) = 5, α = 0.5. ¿Cuál es el nuevo Q(s, →)?**
  Respuesta: Objetivo = −1 + 0.9·5 = 3.5. Sorpresa δ = 3.5 − 2 = 1.5. Nuevo Q = 2 + 0.5·1.5 = 2.75.
- **¿Qué pasa si ε = 0 desde el principio?**
  Respuesta: El agente nunca explora: repite la primera acción que le pareció aceptable y puede quedarse para siempre con una política mala.
- **En REINFORCE, una acción dio G = 3 y la línea base es b = 5. ¿Su probabilidad sube o baja?**
  Respuesta: Baja: la ventaja G − b = −2 es negativa. Salió peor de lo esperado aunque la recompensa fuera positiva.
- **En RLHF, ¿para qué sirve el término β·KL?**
  Respuesta: Mantiene al modelo cerca del original. Sin él, la política puede explotar los defectos del modelo de recompensa y producir textos con puntaje alto pero sin sentido.

### Para investigar

1. Q-learning lo propuso Chris Watkins en 1989. ¿Por qué se dice que es un método «off-policy»? ¿Qué es SARSA, su pariente «on-policy»?Pista: busca «Q-learning vs SARSA on-policy off-policy».
2. RLHF usa la divergencia KL(π_θ ‖ π_ref). ¿Qué mide y por qué no es simétrica?Pista: busca «divergencia de Kullback-Leibler».
3. ¿Qué dos trucos hicieron estable a DQN cuando aprendió a jugar Atari?Pista: busca «DQN experience replay target network».
4. ¿Qué es DPO y cómo alinea un LLM sin entrenar aparte un modelo de recompensa?Pista: busca «Direct Preference Optimization 2023».
5. ¿Por qué a la derivada ∇ ln π se le llama el «truco de la razón de verosimilitud»?Pista: busca «log-derivative trick policy gradient».

### Para saber más

- [Dot CSV · aprendizaje por refuerzo](https://www.youtube.com/@DotCSV/search?query=aprendizaje%20por%20refuerzo)
- [Ringa Tech · aprendizaje por refuerzo](https://www.youtube.com/@RingaTech/search?query=aprendizaje%20por%20refuerzo)
- [Steve Brunton · reinforcement learning](https://www.youtube.com/@Eigensteve/search?query=reinforcement%20learning) · EN
- [StatQuest · reinforcement learning](https://www.youtube.com/@statquest/search?query=reinforcement%20learning) · EN
- [Andrej Karpathy · RLHF](https://www.youtube.com/@AndrejKarpathy/search?query=RLHF) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Corregir con la sorpresa**

Tu estimación es 4 y el objetivo observado es 10. Aplica estimación ← estimación + α·(objetivo − estimación) con α = 0.1, α = 0.5 y α = 1.

**Ver la solución paso a paso**

1. La sorpresa es la misma en los tres casos: 10 − 4 = 6.
2. α = 0.1: 4 + 0.1·6 = 4 + 0.6 = **4.6**.
3. α = 0.5: 4 + 0.5·6 = 4 + 3 = **7**.
4. α = 1: 4 + 1·6 = **10**. Se olvida todo lo anterior y se copia el último dato.

Resultado: 4.6, 7 y 10.

En ML: un α chico aprende lento pero estable; uno grande reacciona a cada dato con ruido. Es el mismo dilema de η en el [módulo 10](https://aaramirez.github.io/mate/10-gradiente.html).

2

**Un paso de Q-learning**

En el acantilado, el agente está en s con Q(s, →) = −2. Va a la derecha, paga r = −1 y llega a s′, cuyos Q son [−3, −4, −5, −6]. Con α = 0.5 y γ = 0.9, ¿cuál es el nuevo Q(s, →)?

**Ver la solución paso a paso**

1. Lo mejor que cree poder hacer desde
   
   s
   
   ′: máx(−3, −4, −5, −6) = −3.
2. Objetivo:
   
   r
   
   + γ·máx
   
   Q
   
   (
   
   s
   
   ′, ·) = −1 + 0.9·(−3) = −1 − 2.7 = −3.7.
3. Sorpresa (error TD): δ = −3.7 − (−2) = −1.7. Salió peor de lo que esperaba.
4. Nuevo valor: −2 + 0.5·(−1.7) = −2 − 0.85 = −2.85.

Resultado: Q(s, →) baja de −2 a −2.85.

En ML: con el botón «Un paso» del laboratorio verás exactamente esta cuenta.

3

**Caer al acantilado**

Desde la casilla s, junto al borde, el agente explora con ↓ (Q(s, ↓) = 0), cae y paga r = −20. Vuelve a la salida S, donde el mejor Q es −5. Con α = 0.5 y γ = 0.9, actualiza Q(s, ↓). ¿Y si vuelve a caer otra vez desde ahí?

**Ver la solución paso a paso**

1. Objetivo: −20 + 0.9·(−5) = −20 − 4.5 = −24.5.
2. Sorpresa: δ = −24.5 − 0 = −24.5. Nuevo
   
   Q
   
   = 0 + 0.5·(−24.5) = **−12.25**.
3. Segunda caída (el objetivo es el mismo, −24.5): δ = −24.5 − (−12.25) = −12.25. Nuevo
   
   Q
   
   = −12.25 + 0.5·(−12.25) = −12.25 − 6.125 = **−18.375**.
4. Cada vez se acerca la mitad de lo que falta: −12.25, −18.375, −21.44, … → −24.5.

Resultado: −12.25 tras la primera caída y −18.375 tras la segunda.

En ML: una sola mala experiencia ya hace que la acción ↓ quede muy por debajo de las demás, y la política codiciosa deja de elegirla.

4

**Un paso de gradiente de política**

Tres botones A, B y C tienen preferencias h = [0, 0, 0], así que π = softmax(h) = [1/3, 1/3, 1/3]. El agente pulsa B y obtiene G = 2. La línea base es b = 1 y α = 0.1. Para un softmax, la derivada de ln π(B) respecto a h_j vale 1 − π_j si j = B y −π_j si no. Calcula las nuevas probabilidades.

**Ver la solución paso a paso**

1. Ventaja:
   
   G
   
   −
   
   b
   
   = 2 − 1 = 1. Es positiva, así que B debe subir.
2. h
   
   _B ← 0 + 0.1·1·(1 − 1/3) = 0.0667.
   
   h
   
   _A y
   
   h
   
   _C ← 0 + 0.1·1·(−1/3) = −0.0333.
3. Exponenciales:
   
   e
   
   ^0.0667 ≈ 1.0689;
   
   e
   
   ^−0.0333 ≈ 0.9672. Suma = 1.0689 + 2·0.9672 = 3.0034.
4. Probabilidades: π(B) = 1.0689 / 3.0034 ≈ 0.356; π(A) = π(C) = 0.9672 / 3.0034 ≈ 0.322.

Resultado: π pasa de [33.3 %, 33.3 %, 33.3 %] a [32.2 %, 35.6 %, 32.2 %].

En ML: si G hubiera sido 0 (ventaja −1), las mismas cuentas con signo contrario habrían bajado B. Esa es toda la idea de REINFORCE.

5

**El juez del RLHF**

(a) El modelo de recompensa da r_A = 2.0 y r_B = 0.5. ¿Qué probabilidad le da a que una persona prefiera A? ¿Cuál es su pérdida si la persona eligió A, y cuál si eligió B? (b) Con β = 0.1, compara dos respuestas: una con r = 3 y KL = 5, y otra con r = 3.5 y KL = 20. ¿Cuál prefiere el objetivo r − β·KL?

**Ver la solución paso a paso**

1. (a) Bradley-Terry:
   
   P
   
   (A gana) = σ(
   
   r
   
   _A −
   
   r
   
   _B) = σ(1.5) = 1 / (1 +
   
   e
   
   ^−1.5) = 1 / (1 + 0.2231) ≈ 0.818
2. Si la persona eligió A, la pérdida es −ln 0.818 ≈ 0.201. Si eligió B, la probabilidad que el juez le daba era 1 − 0.818 = 0.182 y la pérdida es −ln 0.182 ≈ 1.70.
3. (b) Respuesta 1: 3 − 0.1·5 = 3 − 0.5 = 2.5. Respuesta 2: 3.5 − 0.1·20 = 3.5 − 2 = 1.5.

Resultado: (a) 81.8 %; pérdida 0.20 si acertó y 1.70 si falló. (b) Gana la respuesta 1 (2.5 > 1.5), aunque su recompensa sea menor.

En ML: (a) es la entropía cruzada de una neurona sigmoide ([módulo 13](https://aaramirez.github.io/mate/13-neurona.html)); (b) muestra cómo β·KL frena al LLM cuando intenta «engañar» al juez alejándose demasiado del modelo original.

---

# Canales recomendados y plan de estudio

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/recursos.html.

## Canales de YouTube

Estos canales explican los mismos temas con animaciones y ejemplos. Los que están en inglés tienen subtítulos automáticos en español.

[Inglés · subtítulos**3Blue1Brown**Las mejores animaciones de álgebra lineal, cálculo y redes neuronales. Empieza por «Essence of linear algebra».](https://www.youtube.com/@3blue1brown) [Inglés**StatQuest with Josh Starmer**Estadística y aprendizaje automático (ML, *machine learning*) explicados paso a paso, con calma y con números concretos.](https://www.youtube.com/@statquest) [Español**julioprofe**Ejercicios resueltos de aritmética, álgebra, matrices, derivadas y probabilidad.](https://www.youtube.com/@julioprofe) [Español**math2me**Videos cortos para repasar bases: fracciones, proporciones, funciones y matrices.](https://www.youtube.com/@math2me) [Español**Khan Academy Español**Curso completo desde aritmética hasta cálculo y estadística, con práctica.](https://www.youtube.com/results?search_query=Khan+Academy+Espa%C3%B1ol) [Español**Dot CSV**Divulgación de inteligencia artificial (IA) en español: intuición de redes neuronales y modelos actuales.](https://www.youtube.com/@DotCSV) [Español**Ringa Tech**Redes neuronales explicadas con código y ejemplos visuales.](https://www.youtube.com/@RingaTech) [Inglés**Serrano.Academy**Luis Serrano explica ML con dibujos sencillos: *embeddings* (vectores que representan palabras), atención y probabilidad.](https://www.youtube.com/@SerranoAcademy) [Inglés · avanzado**Andrej Karpathy**«Neural Networks: Zero to Hero»: construye la retropropagación (*backpropagation*) y un GPT (*generative pre-trained transformer*, el tipo de modelo de lenguaje detrás de ChatGPT) desde cero.](https://www.youtube.com/@AndrejKarpathy)

## La ruta de 3Blue1Brown

Grant Sanderson (3Blue1Brown) explica con animaciones la intuición geométrica de casi todos los temas de este repaso. Estos son los capítulos que acompañan a cada módulo. Están en inglés, con subtítulos en español: actívalos en el engranaje del reproductor.

### 03 Funciones

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [What's so special about Euler's number e?](https://www.youtube.com/watch?v=m2MIpDrF7Es)Por qué la exponencial con base e es su propia derivada.

### 04 Vectores

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Vectors (Essence of linear algebra, cap. 1)](https://www.youtube.com/watch?v=fNk_zzaMoSs)Un vector como flecha y como lista de números, las dos miradas del módulo.
- [Linear combinations, span, and basis vectors (cap. 2)](https://www.youtube.com/watch?v=k7RM-ot2NWY)Qué significa que î y ĵ «generen» el plano.
- [Dot products and duality (cap. 9)](https://www.youtube.com/watch?v=LyGKycYT2v0)Por qué el producto punto mide proyecciones.

### 05 Matrices

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Linear transformations and matrices (cap. 3)](https://www.youtube.com/watch?v=kYB8IZa5AuE)Las columnas de la matriz son a dónde van î y ĵ, igual que en el laboratorio.
- [Matrix multiplication as composition (cap. 4)](https://www.youtube.com/watch?v=XkY2DOUCWMU)Multiplicar matrices es aplicar una transformación después de otra.
- [The determinant (cap. 6)](https://www.youtube.com/watch?v=Ip3X9LOh2dk)El determinante como factor de cambio de área.
- [Eigenvectors and eigenvalues (cap. 14)](https://www.youtube.com/watch?v=PFDu9oVAE-g)Las direcciones que una transformación solo estira, con las mismas animaciones del laboratorio.

### 06 Límites y continuidad

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Limits, L'Hôpital's rule, and epsilon delta definitions (cap. 7)](https://www.youtube.com/watch?v=kfF40MiS7zA)Límites, el juego ε-δ y cómo resolver un 0/0.

### 07 Derivadas

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [The essence of calculus (cap. 1)](https://www.youtube.com/watch?v=WUvTyaaNkzM)El panorama completo: derivadas e integrales como dos caras de la misma idea.
- [The paradox of the derivative (cap. 2)](https://www.youtube.com/watch?v=9vKqVkMQHKk)Qué significa una «tasa de cambio instantánea».
- [Derivative formulas through geometry (cap. 3)](https://www.youtube.com/watch?v=S0_qX4VJhMQ)De dónde salen las reglas como xⁿ → n·xⁿ⁻¹.
- [Visualizing the chain rule and product rule (cap. 4)](https://www.youtube.com/watch?v=YG15m2VwSjA)La regla de la cadena que usa la retropropagación.

### 08 Integrales

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Integration and the fundamental theorem of calculus (cap. 8)](https://www.youtube.com/watch?v=rfG8ce4nNh0)El área como suma de rectángulos cada vez más finos, y el límite que la convierte en integral.
- [What does area have to do with slope? (cap. 9)](https://www.youtube.com/watch?v=FnJqaIESC2s)Por qué integrar y derivar son operaciones inversas.

### 09 Probabilidad

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Why "probability of 0" does not mean "impossible"](https://www.youtube.com/watch?v=ZA4JkHKZM50)La función de densidad: por qué un valor exacto tiene probabilidad 0 y el área sí es probabilidad.
- [Binomial distributions | Probabilities of probabilities](https://www.youtube.com/watch?v=8idr1WZ1A7Q)Una distribución discreta en acción, paso a paso.
- [But what is the Central Limit Theorem?](https://www.youtube.com/watch?v=zeJD6dqJ5lo)Por qué al sumar dados aparece una campana.
- [Why π is in the normal distribution](https://www.youtube.com/watch?v=cy8r7WSuT1I)De dónde sale la fórmula de la densidad normal.
- [Bayes theorem, the geometry of changing beliefs](https://www.youtube.com/watch?v=HZGCoVF3YvM)Bayes con áreas, sin memorizar fórmulas.

### 10 Descenso del gradiente

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Gradient descent, how neural networks learn (Deep learning, cap. 2)](https://www.youtube.com/watch?v=IHZwWFHWa-w)El descenso del gradiente en una red real de reconocimiento de dígitos.

### 13 La neurona y la red

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [But what is a neural network? (Deep learning, cap. 1)](https://www.youtube.com/watch?v=aircAruvnKk)Neuronas, pesos, sesgos y capas como matrices.
- [Backpropagation, intuitively (cap. 3)](https://www.youtube.com/watch?v=Ilg3gGewQ5U)Cómo el error viaja hacia atrás por la red.
- [Backpropagation calculus (cap. 4)](https://www.youtube.com/watch?v=tIeHLnjs5U8)La regla de la cadena aplicada a una red, con las derivadas escritas.

### 14 Redes convolucionales

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [But what is a convolution?](https://www.youtube.com/watch?v=KuXjwB4LzSA)La convolución explicada con dados, imágenes y desenfoque: la misma operación que hace cada filtro de una red convolucional (CNN).

### 15 Cómo funciona un LLM (modelo de lenguaje grande)

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs)El panorama completo en pocos minutos: predecir la siguiente palabra, repetido.
- [Transformers, the tech behind LLMs (Deep learning, cap. 5)](https://www.youtube.com/watch?v=wjZofJX0v4M)*Embeddings*, softmax con temperatura y cómo se apilan las capas de un transformer.
- [Attention in transformers, step-by-step (Deep learning, cap. 6)](https://www.youtube.com/watch?v=eMlx5fFNoYc)Las matrices de consulta, clave y valor, con el mismo ejemplo de palabras que cambian de significado.

## Plan sugerido de 6 semanas

| Semana | Módulos | Videos de apoyo |
|---|---|---|
| 1 | 01 Aritmética y razones · 02 Notación · 03 Funciones | julioprofe, math2me, Khan Academy Español; 3Blue1Brown sobre el número e |
| 2 | 04 Vectores · 05 Matrices | 3Blue1Brown, «Essence of linear algebra»: capítulos 1, 2, 3, 4, 6, 9 y 14 (autovalores); StatQuest, PCA (análisis de componentes principales, *principal component analysis*) |
| 3 | 06 Límites y continuidad · 07 Derivadas · 08 Integrales · 09 Probabilidad | 3Blue1Brown, «Essence of calculus»: capítulos 1 a 4, 7, 8 y 9, y sus videos de probabilidad y Bayes; julioprofe, límites y sumas de Riemann |
| 4 | 10 Descenso del gradiente · 11 Regresión y error · 12 Modelos clásicos de ML | 3Blue1Brown, deep learning cap. 2; StatQuest (regresión, gradiente, árboles, k-means, SVM); Dot CSV; Ringa Tech |
| 5 | 13 La neurona y la red · 14 Redes convolucionales · 15 Cómo funciona un LLM | 3Blue1Brown, deep learning capítulos 1, 3 a 6 y el video de convolución; Andrej Karpathy; Dot CSV |
| 6 | 16 Agentes · 17 Aprendizaje por refuerzo | Steve Brunton (reinforcement learning); Dot CSV; Ringa Tech; Andrej Karpathy (RLHF, el aprendizaje por refuerzo con retroalimentación humana; ver el [módulo 17](https://aaramirez.github.io/mate/17-refuerzo.html)) |
