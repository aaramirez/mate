---
titulo: "Matrices: tablas que transforman"
curso: "Mate para ML"
posicion: "Módulo 05 de 17"
url: https://aaramirez.github.io/mate/05-matrices.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Matrices: tablas que transforman

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate/05-matrices.html.

Una matriz es una tabla de números con m filas y n columnas. Tu dataset ya es una matriz: cada fila es un ejemplo y cada columna una variable. Pero la idea poderosa es otra: una matriz es una máquina que transforma vectores.

Para multiplicar, cada casilla del resultado es el producto punto de una **fila** de la primera matriz con una **columna** de la segunda. Por eso las dimensiones internas deben coincidir:

(

m

× **n**) · (**n** ×

p

) = (

m

×

p

)

> **Laboratorio interactivo: Multiplicación de matrices**

> **Laboratorio interactivo: Una matriz deforma el plano**
>
> Las columnas de la matriz dicen a dónde van las flechas base î = [1, 0] y ĵ = [0, 1]. El determinante mide cuánto crece o se encoge el área del cuadrado.

### Práctica (en la terminal): Multiplica matrices con NumPy

Usa NumPy, la librería de arreglos numéricos sobre la que se apoyan PyTorch (librería de Python para redes neuronales) y scikit-learn (librería de Python para ML clásico), para comprobar el ejercicio 1 y provocar un error de forma.

1. Instala NumPy una sola vez, desde la terminal (no dentro de Python) con el comando de tu sistema:
   
   ```
   # Windows
   py -m pip install numpy
   
   # macOS y Linux
   python3 -m pip install numpy
   ```
2. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import numpy as np
   A = np.array([[1, 2], [3, 4]])
   B = np.array([[2, 0], [1, -1]])
   A @ B
   # [[ 4, -2], [10, -4]]
   B @ A
   # [[ 2,  4], [-2, -2]]
   np.linalg.det(np.array([[2, 1], [0, 3]]))
   # 6.0
   np.ones((2, 3)) @ np.ones((2, 3))
   # ValueError
   (np.ones((32, 784)) @ np.ones((784, 128))).shape
   # (32, 128)
   ```

**Qué observar:** `@` es la multiplicación de matrices. `A @ B` y `B @ A` dan resultados distintos: el orden importa. El `ValueError` dice que 3 ≠ 2, la misma regla de las dimensiones internas que provoca los errores de *shape* (forma: las dimensiones del arreglo) en PyTorch. El atributo `.shape` devuelve justamente esas dimensiones.

> **Dónde aparece en ML.** Una capa de una red neuronal es **W****x** + **b**: una matriz de pesos transformando el vector de entrada. Las GPU (*Graphics Processing Unit*, unidad de procesamiento gráfico: chips con miles de núcleos que hacen muchas cuentas a la vez) se usan en ML porque multiplican matrices gigantes muy rápido. Cuando PyTorch se queja de un error de *shape*, casi siempre es la regla de las dimensiones de arriba.

## Autovectores y autovalores: las direcciones que no giran

En el laboratorio de arriba, casi todas las flechas cambian de dirección al aplicar la matriz. Pero muchas matrices tienen unas pocas direcciones especiales que **no giran**: la matriz solo las estira, las encoge o les da la vuelta. Esas direcciones son los **autovectores** (en inglés, *eigenvectors*) y el factor de estiramiento es su **autovalor** (*eigenvalue*, también llamado valor propio), que se escribe con la letra griega λ («lambda»).

A**v** = λ**v**

Se lee: «aplicar la matriz A al vector **v** da lo mismo que multiplicarlo por el número λ». Una matriz, que en general es una máquina complicada, a lo largo de sus autovectores se comporta como un simple número.

### λ > 1

A**v** = 3**v**

La dirección se estira. Si se aplica la matriz muchas veces, crece sin control.

### 0 < λ < 1

A**v** = 0.5**v**

La dirección se encoge. Aplicada muchas veces, se apaga hacia 0.

### λ < 0

A**v** = −**v**

La flecha se da la vuelta y queda sobre la misma recta, apuntando al lado contrario.

### λ = 0

A**v** = **0**

La matriz aplasta esa dirección hasta un punto: se pierde información y el determinante es 0.

> **Laboratorio interactivo: Caza de autovectores**
>
> Gira **v** y mira cuándo A**v** queda sobre la misma recta. Las líneas punteadas marcan los autovectores. La matriz es A = [[a, b], [c, d]]: la primera columna es a dónde va î.

**¿Cómo se calculan?** Si A**v** = λ**v**, entonces (A − λI)**v** = **0** con **v** ≠ **0**. Eso solo pasa si A − λI aplasta el plano, es decir, si su determinante es 0. Para una matriz de 2 × 2 sale una ecuación de segundo grado:

det(A − λI) = λ² − (a + d)·λ + (ad − bc) = 0

Por ejemplo, con A = [[2, 1], [1, 2]]: λ² − 4λ + 3 = 0, así que λ = 3 y λ = 1. Dos atajos útiles: **la suma de los autovalores es la traza** (a + d) y **su producto es el determinante** (ad − bc). Si la ecuación no tiene soluciones reales, como en una rotación, no hay ninguna dirección que se salve de girar.

### Práctica (en la terminal): Autovalores con una línea de NumPy

Pídele a NumPy los autovalores del ejercicio 4 y comprueba que **A****v** = λ**v**.

1. Entra a Python con el comando de tu sistema:
   
   ```
   # Windows
   py
   
   # macOS y Linux
   python3
   ```
   
   Copia cada línea con su botón, pégala en Python y pulsa Enter; debajo, después de `#`, está lo que deberías ver.
   
   ```
   import numpy as np
   A = np.array([[4, 1], [2, 3]])
   valores, vectores = np.linalg.eig(A)
   valores
   # 5 y 2
   vectores
   # cada columna es un autovector
   A @ vectores[:, 0]
   # lo mismo que...
   valores[0] * vectores[:, 0]
   # ...multiplicar por λ = 5
   np.linalg.eig(np.array([[0, -1], [1, 0]]))[0]
   # rotación de 90°
   ```

**Qué observar:** NumPy entrega los autovectores con largo 1: [0.707, 0.707] es [1, 1] encogido, y [−0.447, 0.894] apunta en la misma recta que [1, −2]. Con la rotación aparecen números con `j` (imaginarios): ninguna dirección real se salva de girar. Según tu versión de NumPy, los valores reales pueden verse como `5.+0.j`; el `+0.j` solo dice que no tienen parte imaginaria.

## Componentes principales (PCA): autovectores de los datos

Imagina una nube de datos con dos variables muy relacionadas, como la estatura y el peso. Los puntos forman una elipse inclinada. El **análisis de componentes principales** (PCA, *Principal Component Analysis*) busca la dirección en la que los datos **más varían**, para describirlos con menos números perdiendo lo mínimo.

La sorpresa es que esa dirección es un autovector. Se resume la forma de la nube en la **matriz de covarianza** Σ: en su diagonal están las varianzas de cada variable y fuera de ella, cuánto varían juntas. Los autovectores de Σ son los ejes de la elipse y cada autovalor es la varianza de los datos a lo largo de su eje.

1. **Centrar:** restar el promedio de cada variable, para que la nube quede alrededor del origen.
2. **Covarianza:** calcular Σ = XᵀX / (n − 1), una matriz simétrica de d × d. Aquí X es la matriz de datos centrados (n filas, una por ejemplo, y d columnas, una por variable) y Xᵀ es X **transpuesta** (*transpose*): sus filas pasan a ser columnas, así que es de d × n y (d × n) · (n × d) = d × d.
3. **Autovectores:** los de Σ son las componentes principales; ordenarlos de mayor a menor autovalor.
4. **Elegir k:** quedarse con las k primeras. La fracción de varianza que conservan es (λ₁ + … + λₖ) / (λ₁ + … + λ_d).
5. **Proyectar:** cada dato se reemplaza por su producto punto con esas k direcciones. Pasa de d números a k.

> **Laboratorio interactivo: Busca la dirección de máxima varianza**
>
> Cada punto cae sobre el eje con una línea fina: eso es proyectar. La curva de la derecha muestra la varianza de las proyecciones para cada ángulo. Su máximo es λ₁ y ocurre justo en el primer autovector; su mínimo es λ₂.

### Práctica (en el navegador): PCA explicado visualmente

Arrastra puntos y mira cómo los ejes de PCA siguen la forma de la nube.

1. Abre [Principal Component Analysis, Explained Visually](https://setosa.io/ev/principal-component-analysis/) (en inglés).
2. En el ejemplo 2D arrastra los puntos para formar una nube larga e inclinada. Mira cómo se mueven los ejes pc1 y pc2.
3. Baja al ejemplo 3D, gira la nube con el ratón y pulsa «show PCA».

**Qué observar:** pc1 siempre sigue la dirección larga de la nube: es el autovector de mayor autovalor de la covarianza. Si la nube es casi redonda, pc1 y pc2 saltan sin rumbo: los dos autovalores son casi iguales y ninguna dirección domina.

> **Dónde aparecen los autovalores en ML.** **PCA** comprime datos, quita ruido y permite dibujar en 2D datasets de cientos de variables. Los **embeddings** (representaciones vectoriales: cada palabra o imagen se convierte en un vector de cientos de números) se suelen visualizar así. El algoritmo **PageRank** de Google es el autovector con λ = 1 de la matriz de enlaces. En una red recurrente (*RNN*, *Recurrent Neural Network*: una red que aplica la misma matriz de pesos en cada paso de una secuencia), si los autovalores de esa matriz son mayores que 1 los gradientes **explotan**, y si son menores que 1 se **desvanecen**. Los autovalores del hessiano (*Hessian*, la matriz de segundas derivadas) dicen qué tan curva es la pérdida en cada dirección, y de eso depende la tasa de aprendizaje (*learning rate*, el tamaño de cada paso del entrenamiento) que se puede usar.

### Pruébate

- **A = [[3, 0], [0, 1]]. ¿Cuáles son sus autovalores y autovectores?**
  Respuesta: λ = 3 con el eje x, [1, 0], y λ = 1 con el eje y, [0, 1]. En una matriz diagonal se leen directamente.
- **Los autovalores de una covarianza son 9 y 1. ¿Cuánta varianza conserva PCA con una sola componente?**
  Respuesta: 9 / (9 + 1) = 90 %.
- **¿Qué forma tiene el resultado de (32 × 784) · (784 × 128)?**
  Respuesta: 32 × 128 (las 784 del medio coinciden y desaparecen)
- **¿Se puede multiplicar (2 × 3) · (2 × 3)?**
  Respuesta: No: 3 ≠ 2. Habría que transponer la segunda: (2 × 3) · (3 × 2) = 2 × 2

### Para investigar

1. ¿Por qué **AB** casi nunca es igual a **BA**? Piensa en matrices como transformaciones.Pista: busca «multiplicación de matrices no conmutativa composición» y prueba rotar y luego cizallar.
2. ¿Qué es la descomposición en valores singulares (SVD) y por qué las librerías la usan para calcular PCA?Pista: busca «SVD y PCA relación».
3. El módulo dice que PageRank es un autovector. ¿Cómo se calcula ese autovector para una matriz con miles de millones de páginas?Pista: busca «método de la potencia PageRank».
4. ¿De dónde viene el prefijo alemán «eigen» y por qué en español se dice «autovalor» o «valor propio»?Pista: busca «eigen Hilbert etimología».
5. El módulo dice que los autovalores del hessiano limitan la tasa de aprendizaje. ¿Por qué el paso máximo estable es 2 / λ_máx?Pista: busca «tasa de aprendizaje autovalor máximo hessiano».

**Míralo en 3Blue1Brown**En inglés · activa los subtítulos en español

- [Linear transformations and matrices (cap. 3)](https://www.youtube.com/watch?v=kYB8IZa5AuE)Las columnas de la matriz son a dónde van î y ĵ, igual que en el laboratorio.
- [Matrix multiplication as composition (cap. 4)](https://www.youtube.com/watch?v=XkY2DOUCWMU)Multiplicar matrices es aplicar una transformación después de otra.
- [The determinant (cap. 6)](https://www.youtube.com/watch?v=Ip3X9LOh2dk)El determinante como factor de cambio de área.
- [Eigenvectors and eigenvalues (cap. 14)](https://www.youtube.com/watch?v=PFDu9oVAE-g)Las direcciones que una transformación solo estira, con las mismas animaciones del laboratorio.

### Para saber más

- [StatQuest · PCA paso a paso](https://www.youtube.com/watch?v=FgakZw6K1QQ) · EN
- [julioprofe · multiplicación de matrices](https://www.youtube.com/@julioprofe/search?query=multiplicaci%C3%B3n%20de%20matrices)
- [math2me · matrices](https://www.youtube.com/@math2me/search?query=matrices)
- [Steve Brunton · álgebra lineal aplicada](https://www.youtube.com/@Eigensteve/search?query=matrix) · EN

## Ejercicios resueltos

Intenta cada ejercicio con lápiz y papel antes de abrir la solución.

1

**Multiplicar dos matrices**

Calcula **AB** con **A** = [[1, 2], [3, 4]] y **B** = [[2, 0], [1, −1]].

**Ver la solución paso a paso**

1. Cada casilla es fila de **A** · columna de **B**. Las columnas de **B** son [2, 1] y [0, −1].
2. Fila 1 · columna 1: 1·2 + 2·1 = 2 + 2 = 4. Fila 1 · columna 2: 1·0 + 2·(−1) = −2.
3. Fila 2 · columna 1: 3·2 + 4·1 = 6 + 4 = 10. Fila 2 · columna 2: 3·0 + 4·(−1) = −4.

Resultado: **AB** = [[4, −2], [10, −4]]

2

**Una capa de red: Wx + b**

Una capa tiene 2 entradas y 3 neuronas, con **W** = [[1, −1], [2, 0], [0, 1]] y **b** = [0, −1, 1]. Calcula la salida para **x** = [3, 2]. ¿Qué forma tiene **W** y cuántos parámetros tiene la capa?

**Ver la solución paso a paso**

1. Forma: (3 × 2) · (2 × 1) = (3 × 1). Las dimensiones internas (2 y 2) coinciden, así que se puede multiplicar.
2. Neurona 1: 1·3 + (−1)·2 = 1; más el sesgo 0: 1.
3. Neurona 2: 2·3 + 0·2 = 6; más el sesgo −1: 5.
4. Neurona 3: 0·3 + 1·2 = 2; más el sesgo 1: 3.
5. Parámetros: 3 × 2 = 6 pesos más 3 sesgos = 9.

Resultado: **Wx** + **b** = [1, 5, 3]; **W** es de 3 × 2 y la capa tiene 9 parámetros

En ML: en PyTorch es `nn.Linear(2, 3)`, que guarda el peso con forma (3, 2), como aquí.

3

**Leer una transformación**

Sea **A** = [[2, 1], [0, 3]]. ¿A dónde van î y ĵ? ¿Cuánto vale **A**[1, 1]? ¿Por cuánto multiplica las áreas?

**Ver la solución paso a paso**

1. Las columnas dicen a dónde van las flechas base: î = [1, 0] va a la columna 1, [2, 0]; ĵ = [0, 1] va a la columna 2, [1, 3].
2. [1, 1] = î + ĵ, así que va a [2, 0] + [1, 3] = [3, 3]. Con la cuenta directa: [2·1 + 1·1, 0·1 + 3·1] = [3, 3].
3. Determinante:
   
   ad
   
   −
   
   bc
   
   = 2·3 − 1·0 = 6. El cuadrado unidad pasa a tener área 6.

Resultado: î → [2, 0], ĵ → [1, 3], [1, 1] → [3, 3] y las áreas se multiplican por 6

4

**Autovalores y autovectores**

Encuentra los autovalores y un autovector de cada uno para **A** = [[4, 1], [2, 3]].

**Ver la solución paso a paso**

1. Traza = 4 + 3 = 7 y determinante = 4·3 − 1·2 = 10.
2. La ecuación es λ² − 7λ + 10 = 0, que se factoriza (λ − 5)(λ − 2) = 0. Así que λ = 5 y λ = 2. Comprueba: 5 + 2 = 7 (la traza) y 5 · 2 = 10 (el determinante).
3. Para λ = 5: **A** − 5**I** = [[−1, 1], [2, −2]]. La primera fila pide −
   
   v
   
   ₁ +
   
   v
   
   ₂ = 0, así que **v** = [1, 1]. Comprueba: **A**[1, 1] = [4 + 1, 2 + 3] = [5, 5] = 5 · [1, 1].
4. Para λ = 2: **A** − 2**I** = [[2, 1], [2, 1]]. Pide 2
   
   v
   
   ₁ +
   
   v
   
   ₂ = 0, así que **v** = [1, −2]. Comprueba: **A**[1, −2] = [4 − 2, 2 − 6] = [2, −4] = 2 · [1, −2].

Resultado: λ = 5 con [1, 1] y λ = 2 con [1, −2]

5

**PCA a mano**

Los datos centrados tienen covarianza **Σ** = [[5, 2], [2, 2]]. Encuentra la primera componente principal y la varianza que conserva. Después proyecta el dato centrado [3, 1] sobre ella. Usa √5 ≈ 2.236.

**Ver la solución paso a paso**

1. Traza = 5 + 2 = 7 y determinante = 5·2 − 2·2 = 6. La ecuación es λ² − 7λ + 6 = 0, es decir, (λ − 6)(λ − 1) = 0, así que λ₁ = 6 y λ₂ = 1.
2. Autovector de λ₁ = 6: **Σ** − 6**I** = [[−1, 2], [2, −4]]. Pide −
   
   v
   
   ₁ + 2
   
   v
   
   ₂ = 0, así que **v** = [2, 1]. Comprueba: **Σ**[2, 1] = [10 + 2, 4 + 2] = [12, 6] = 6 · [2, 1].
3. Se normaliza para que mida 1: ‖[2, 1]‖ = √5, así que **u** = [2, 1] / √5 ≈ [0.894, 0.447].
4. Varianza conservada con una componente: 6 / (6 + 1) = 6/7 ≈ 85.7 %.
5. Proyección: [3, 1] · **u** = (3·2 + 1·1) / √5 = 7 / 2.236 ≈ 3.13.

Resultado: componente ≈ [0.894, 0.447], conserva ≈ 85.7 % de la varianza, y [3, 1] se resume en un solo número: ≈ 3.13

En ML: así se reduce de 2 variables a 1 perdiendo solo ≈ 14 % de la información. Con 1000 variables la idea es la misma.
