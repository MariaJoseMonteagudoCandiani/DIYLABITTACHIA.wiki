Welcome to the DIYLABITTACHIA wiki!


### 1. ¿Qué pasaría si fuera $\cos(\theta)$ en lugar de $\sin(\theta)$?

Matemáticamente, $\cos(\theta)$ es exactamente igual a $\sin(\theta + \frac{\pi}{2})$.

* **Efecto físico:** Lo único que cambia es el punto de referencia de dónde se mide el ángulo (un desfase de 90 grados).
* **¿Crea caos?:** **Sí, exactamente igual.** La clave del caos en este péndulo no es si es seno o coseno, sino que es una función **trigonométrica periódica y no lineal** que se repite cada $2\pi$ radianes. Las propiedades de estiramiento y plegamiento en el espacio de fases se mantienen idénticas.

---

### 2. ¿Qué pasa con otras funciones (polinomios, exponenciales, logaritmos)?

Para que un sistema dinámico pueda ser caótico, la condición indispensable es que sea **no lineal**. Las funciones lineales (como $2x$ o $3y$) **nunca** generan caos por sí solas.

Dependiendo del tipo de función que pongas, ocurren cosas muy interesantes:

* **Polinomios (Ej: $x^2, x^3$):**
* ¡Son los reyes del caos en muchos sistemas! Por ejemplo, el **Oscilador de Duffing** utiliza un término cúbico ($x^3$) en lugar de seno, y es uno de los sistemas caóticos más estudiados de la física.
* El famoso **Sistema de Lorenz** (el que dio origen a la teoría del caos con el "efecto mariposa") usa multiplicaciones de variables como $x \cdot y$, que también generan no linealidades polinómicas.


* **Exponenciales ($e^x$):**
* Aparecen mucho en modelos de poblaciones (como el crecimiento demográfico no lineal), reacciones químicas complejas o física de plasmas. Pueden generar comportamientos explosivos o caóticos si se combinan con realimentación.


* **Logaritmos ($\ln(x)$):**
* Son menos comunes en ecuaciones físicas fundamentales del movimiento (porque a menudo divergen o se inmutan si $x \le 0$), pero aparecen en economía, teoría de la información y sistemas biológicos donde hay saturación de recursos.



---

### ¿Cuál es la "receta" secreta para que haya caos?

Para que una ecuación diferencial genere caos, generalmente se necesitan dos ingredientes principales:

1. **No linealidad:** Términos donde las variables interactúan de forma compleja (multiplicándose entre sí, potencias como $x^2$, o funciones como $\mathrm{sen}(\theta)$).
2. **Suficiente "espacio" (Dimensiones):**
* En sistemas autónomos (donde el tiempo no aparece explícitamente en las fórmulas), necesitas al menos **3 dimensiones** (por eso el péndulo simple de 2 dimensiones no es caótico, pero el de 3 variables sí).
* En sistemas **no autónomos** (como nuestro péndulo forzado, donde el tiempo entra a través del $\cos(\Omega \tau)$), el tiempo actúa como una "tercera dimensión oculta", permitiendo que con solo dos variables ($\theta$ y $\omega$) ya se pueda producir caos.


---

## 1. ¿Qué es el oscilador de Duffing?

Su ecuación típica es:


$$\ddot{x} + \delta \dot{x} + \alpha x + \beta x^3 = \gamma \cos(\omega t)$$


Representa un sistema mecánico (como una viga flexible o un péndulo magnético) donde la fuerza elástica no es puramente lineal (como en un resorte ideal de Hooke, $\alpha x$), sino que tiene una componente cúbica ($\beta x^3$) que "endurece" o "ablanda" el movimiento a grandes amplitudes.

---

## 2. ¿Qué tienen que ver las simetrías?

En ausencia de amortiguamiento ($\delta = 0$) y de forzante externa ($\gamma = 0$), el sistema es conservativo y tiene una simetría espacial fundamental: **si cambias $x$ por $-x$, la ecuación no cambia** (es invariante ante inversiones espaciales).

* **Pozos de potencial dobles:** Esta simetría se refleja en su energía potencial, que tiene forma de "W" (dos pozos de equilibrio estable separados por una colina inestable en $x=0$).
* **Ruptura de simetría y caos:** Cuando le añades la forzante periódica ($\gamma \cos(\omega t)$), el sistema empieza a oscilar entre los dos pozos. Las simetrías del sistema determinan cómo se organizan las órbitas en el espacio de fases y cómo ocurren las bifurcaciones (por ejemplo, cuando una solución simétrica deja de ser estable).

---

## 3. ¿Qué tiene que ver el álgebra lineal (si es no lineal)?

Aunque el sistema sea no lineal, el **álgebra lineal** es el motor principal que usamos los físicos y matemáticos para estudiarlo localmente. Se aplica de varias formas clave:

* **Linealización alrededor de puntos de equilibrio (Matriz Jacobiana):**
Para saber si un punto fijo es estable o inestable, usamos el cálculo multivariable para aproximar el sistema no lineal a un sistema lineal en un entorno muy pequeño. Esto se hace construyendo la **Matriz Jacobiana** y calculando sus **autovalores (eigenvalues)** y **autovectores (eigenvectors)**.
* Si los autovalores tienen parte real negativa, el punto es un atractor (sumidero).
* Si tienen parte real positiva, es inestable (fuente o punto silla).


* **Teoría de Floquet y estabilidad de órbitas:**
Cuando el sistema ya está en un ciclo periódico (gracias a la forzante), para saber si ese ciclo es estable ante pequeñas perturbaciones se recurre a ecuaciones diferenciales lineales con coeficientes periódicos. Su solución y estabilidad se resuelven utilizando matrices de monodromía y álgebra lineal avanzada.
* **Vectores de estado:**
Una ecuación diferencial de segundo ordre ($\ddot{x}$) se convierte siempre en un sistema de dos ecuaciones de primer orden usando un vector de estado $\mathbf{X} = \begin{pmatrix} x \\ v \end{pmatrix}$. El espacio de fases en sí mismo es un espacio vectorial donde operan conceptos de álgebra lineal.

---