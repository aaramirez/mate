---
titulo: "Integrales: sumar infinitas tiras"
curso: "Mate para ML"
posicion: "Módulo 08 de 17"
url: https://aaramirez.github.io/mate/08-integrales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
