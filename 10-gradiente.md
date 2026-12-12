---
titulo: "Descenso del gradiente: bajar la montaña a ciegas"
curso: "Mate para ML"
posicion: "Módulo 10 de 17"
url: https://aaramirez.github.io/mate/10-gradiente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
