---
titulo: "Derivadas: cuánto cambia la salida"
curso: "Mate para ML"
posicion: "Módulo 07 de 17"
url: https://aaramirez.github.io/mate/07-derivadas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
