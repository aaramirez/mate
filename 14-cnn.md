---
titulo: "Redes convolucionales: cómo ve una red"
curso: "Mate para ML"
posicion: "Módulo 14 de 17"
url: https://aaramirez.github.io/mate/14-cnn.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
