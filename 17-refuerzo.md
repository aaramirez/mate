---
titulo: "Aprendizaje por refuerzo: aprender probando"
curso: "Mate para ML"
posicion: "Módulo 17 de 17"
url: https://aaramirez.github.io/mate/17-refuerzo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
