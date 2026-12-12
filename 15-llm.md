---
titulo: "Cómo funciona un LLM: predecir la siguiente palabra"
curso: "Mate para ML"
posicion: "Módulo 15 de 17"
url: https://aaramirez.github.io/mate/15-llm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
