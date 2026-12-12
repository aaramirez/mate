---
titulo: "Aritmética, razones y proporciones"
curso: "Mate para ML"
posicion: "Módulo 01 de 17"
url: https://aaramirez.github.io/mate/01-aritmetica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
