---
titulo: "Agentes: decidir, actuar y aprender"
curso: "Mate para ML"
posicion: "Módulo 16 de 17"
url: https://aaramirez.github.io/mate/16-agentes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
