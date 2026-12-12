---
titulo: "Funciones: la máquina de entrada y salida"
curso: "Mate para ML"
posicion: "Módulo 03 de 17"
url: https://aaramirez.github.io/mate/03-funciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
