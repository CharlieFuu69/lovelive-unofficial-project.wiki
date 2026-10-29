<!-- URLs -->
<!-- End URLs -->

<p align="center">
  <img src="https://github.com/user-attachments/assets/e784b247-3bff-4f24-a18f-f8d078b156e4">
</p>

<h2 align = "center"> Live Shows </h2>

Los **Live Shows** son el lugar donde se desenvuelve la mayor parte del Gameplay, y sin importar la mecánica de juego dentro de LL!UP, los cimientos de la jugabilidad se ubican en el modo de juego **"Individual"**.

---

### 1. UI de Live Shows (Modo "Individual").

La apariencia de casi cualquier Live Show es igual a esto:

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/da1d8097-52a9-449b-8569-d3648fadc351" />
</p>
<h6 align="center"> UI de Live Show </h6>

El juego de ritmo consiste en beatmaps con 2 carriles de notas. La UI puede tener cambios parciales entre modos de juego, pero las bases van a ser exactamente las mismas que se ven en el Screenshot. Vamos a desglosar cada elemento de la UI:

* **1.1. LÍNEA DE JUICIO:**

  La línea de juicio es el punto exacto de la UI donde las notas deben ser tocadas. Al mismo tiempo, debajo de la línea de juicio se muestran las teclas físicas que utiliza cada carril para interactuar con las notas.

> [!TIP]
> _Si no te gustan las teclas asignadas por defecto, puedes cambiar el Keymapping desde el Menú de Inicio en <u>**Menú Contextual > Configuración > Live Shows > Abrir configuración ampliada**</u>._

<br>

* **1.2. PROGRESO DE LP:**

  La barra de progreso de LP muestra la puntuación total de LP en tiempo real durante un Live Show, segmentado con estrellas para el **Rank C**, **B**, **A** y **S**. Cuando alcances un Rank determinado, la estrella se va a colorear y comenzará a latir.

<br>

* **1.3. BARRA DE HP:**

  La barra de HP en palabras sencillas indica cuántas notas se te pueden escapar antes de que obtengas un **"Show Failed"**. Cuando tu HP sea igual o menor a 5 puntos, el borde de la pantalla brillará de color rojo como advertencia de que, si sigues fallando, el Live Show será interrumpido.

<br>

* **1.4. PROGRESO DE TIEMPO:**

  En el área superior de la pantalla se encuentra la barra de progreso del Live Show, que tiene como duración total, la duración de la pista. En ciertos sectores de la barra de progreso hay unos banderines con las letras **FC**, que indica el inicio del **"FEVER CHALLENGE"** (instancia de apelación donde debes cumplir con un objetivo de LP específico), y el **FT** que indica el inicio del **"FEVER TIME"** cuando se supera el objetivo durante la apelación del FEVER CHALLENGE.

<br>

* **1.5. VISOR DE ESTRATEGIA ACTIVA:**

  El visor de Estrategia Activa se encarga de mostrar qué carta está tocando una nota en tiempo real. Justo debajo de las miniaturas de las cartas se muestra el LP que generó la carta individualmente.

> [!IMPORTANT]
> _El LP generado por una carta se puede ver afectado si es que la carta disparó una habilidad._

<br>

* **1.6. VISOR DE HABILIDADES DISPARADAS:**

  Cuando se dispara una habilidad, esta se muestra al costado izquierdo de la interfaz. Si la habilidad se aplica a un rango específico de notas, se podrá ver el progreso de la habilidad hasta que deje de tener efecto.

<br>

Otra cosa que notaremos en la UI, es que las notas tienen colores distintos. En este caso, cada color en una nota simboliza lo siguiente:

| Nota en la cascada | Tipo de nota |
|--------------------|--------------|
| <img height="90" src="https://github.com/user-attachments/assets/6c775af2-dabe-4a11-bd31-14e0815c27b9" /> | TAP (Nota de toque único)       |
| <img height="90" src="https://github.com/user-attachments/assets/81c5e097-5165-4be0-99de-aad0c12560ae" /> | SYNC (Nota de toque simultáneo) |

Para el caso de las notas de tipo `SYNC`, además de su color, se pueden distinguir del resto porque también poseen una línea que las une, señalando que deben tocarse ambas teclas de los carriles al mismo tiempo:

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/82ad3498-03d8-4fd6-a5b2-f3de912c67a4" />
</p>
<h6 align="center"> UI de Live Show </h6>

---

### 2. Consejos para jugar un Live Show.

* Si sientes que las notas caen a un tiempo distinto respecto de la pista musical, ve a configurar la compensación de beatmaps (Timing) en la configuración del juego. Al configurar la compensación de notas en un valor menor a 0 milisegundos (negativo), las notas llegarán con mayor anticipación a la línea de juicio respecto de la pista musical, mientras que si se configura en un valor mayor a 0 milisegundos (positivo), las notas llegarán con más tardanza.

> [!TIP]
> _Si por defecto sientes que las notas caen de manera sincronizada respecto de la pista, no necesitas hacer ningún ajuste adicional a la compensación de Timing._

* Si juegas pistas en dificultad EXPERT, prueba incrementando la velocidad de caída de las notas para que visualmente no se vean tan juntas en la cascada.

* Es posible que sientas que el brillo del fondo estático o MV sea muy brilloso respecto de los carriles de notas. Puedes controlar el contraste de los fondos/MV desde la configuración del juego.

---

<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/lovelive-unofficial-project/wiki"> Volver al Inicio </a>
</h5>