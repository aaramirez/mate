---
titulo: "Vectores: flechas y fichas de datos"
curso: "Mate para ML"
posicion: "Módulo 04 de 17"
url: https://aaramirez.github.io/mate/04-vectores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
