<!-- URLs -->
<!-- End URLs -->

<p align="center">
  <img src="https://github.com/user-attachments/assets/e784b247-3bff-4f24-a18f-f8d078b156e4">
</p>

<h2 align = "center"> Configuración del juego </h2>

En este apartado se explican algunos elementos del apartado de configuración. El panel de configuración es accesible desde el **Menú contextual > Configuración**:

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/9d4830fa-6739-4017-8837-75512b70255a" />
</p>
<h6 align="center"> Vista del menú contextual </h6>

Las configuraciones de juego están segmentadas por categorías, distribuidas en 5 pestañas: **Sistema**, **Gráficos**, **Sonido**, **Live Shows** y **Cuenta**. Haremos un desglose de todas estas pestañas para que puedas familiarizarte con los ajustes. Vamos allá...

---

### 1. Pestaña "Sistema".

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/4362ecca-5662-41b7-a8f4-f57128bd78d5" />
</p>
<h6 align="center"> Configuración de juego - Pestaña "Sistema" </h6>

Esta pestaña contiene los ajustes destinados a modificar parámetros de comportamiento de juego, y se listan a continuación:

* **1.1. IDIOMA DE INTERFAZ:**
  
  Selecciona y cambia el idioma de toda la interfaz en tiempo de ejecución. Está disponible el Español (idioma nativo del juego) y el esquema de traducciones al Inglés.

* **1.2. ZONA HORARIA DEL RELOJ:**
  
  Esto modifica la manera en que se muestra la hora y fecha del reloj en el móvil de la pantalla de inicio. Por defecto, el reloj se muestra en la zona horaria UTC 0 (hora mundial). Cambiando a **"Hora local"**, se muestra la zona horaria en la que estás actualmente (según el reloj de la computadora).

* **1.3. PRESENCIA EN DISCORD (DISCORD RPC):**
  
  Esto activa o desactiva la presencia en Discord. La presencia en Discord es aquella tarjeta que se muestra en tu perfil cada vez que abres un juego. Si no quieres mostrar la actividad de juego, puedes desactivar esta opción.

* **1.4. TAMAÑO DE BÚFER DE AUDIO:**
  
  Por defecto, el búfer de audio está fijado en 512 bytes para un arranque y uso más rapido de los canales de audio. Si el sonido se escucha "rasgado" o "robótico", intenta subir el búfer de sonido y reinicia el juego.

* **1.5. SONIDO DE NOTA "MISS":**
  
  Las notas perdidas durante el Gameplay (Juicio "Miss") tienen sonido. Si no quieres escuchar el sonido cada vez que pierdas una nota, puedes inactivarlo o activarlo desde aquí.

* **1.6. DEPURACIÓN:**
  
  Este botón activa o desactiva la superposición de datos de depuración sobre la pantalla (solo estará disponible en las Alpha Builds).

---

### 2. Pestaña "Gráficos".

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/56adf282-f9c8-4fca-b30b-cd06268907f6" />
</p>
<h6 align="center"> Configuración de juego - Pestaña "Gráficos" </h6>

Esta pestaña contiene los ajustes básicos de renderizado del juego, y se listan a continuación:

* **2.1. MODO DE VISUALIZACIÓN:**

  Aquí puedes alternar entre la vista en modo ventana, y en modo pantalla completa. Se recomienda jugar en modo de pantalla completa para una mejor experiencia de juego.

* **2.2. TASA DE FOTOGRAMAS:**

  Aquí puedes seleccionar la tasa de fotogramas que debe tener el juego, permitiendo elegir entre usar la tasa de refresco del monitor, o ajustar una tasa de FPS específica. En algunos casos donde la GPU maneje los FPS por sí misma, este ajuste podría ser ignorado por el sistema.

* **2.3. API GRÁFICA:**

  Este selector permite elegir entre APIs gráficas para el renderizado del juego, entre los disponibles: **OpenGL** y **ANGLE**. También hay una opción para detectar automáticamente la API gráfica para la ejecución del juego.

* **2.4. TEARING (V-SYNC):**

  En caso de que el juego tenga fotogramas divididos (generalmente por la desincronización de los FPS del juego, respecto del máximo permitido por tu monitor), puedes activar esta opción para forzar la tasa de refresco al monitor. Tenga en cuenta que activar V-Sync puede afectar al rendimiento del juego.

> [!IMPORTANT]
> _Los ajustes gráficos aplicados requieren de reiniciar el juego. (No es mi culpa; así funciona el motor Ren'Py)._

---

### 3. Pestaña "Sonido".

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/844cedc5-f468-437c-a22e-75ca21e6148c" />
</p>
<h6 align="center"> Configuración de juego - Pestaña "Sonido" </h6>

Esta pestaña contiene los ajustes de volumen de sonido para todos los mezcladores disponibles en el juego. El mezclador maestro controla el volumen de todos los mezcladores, mientras que los demas controlan el volumen individual de cada mezclador.

---

### 4. Pestaña "Live Shows".

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/7828d5c8-ef2b-447f-9c8f-2c194f13b4f1" />
</p>
<h6 align="center"> Configuración de juego - Pestaña "Live Shows" </h6>

La pestaña "Live Shows" tiene los controles que afectan tanto al apartado visual como en la mecánica interna del sistema rítmico. Estos ajustes son los siguientes:

* **4.1. COMPENSACIÓN DE BEATMAPS:**

  Esto controla si las notas deben llegar con mayor anticipación a la línea de juicio, o con mayor tardanza, respecto de la pista musical. Si la compensación en milisegundos es menor a cero, entonces las notas llegan a la línea de juicio con mayor anticipación, mientras que si es mayor a cero, llegarán con más tardanza.

* **4.2. VELOCIDAD DE CAÍDA DE NOTAS:**

  Esto controla cuán rápido caen las notas desde la parte superior de la pantalla, lo que determina al mismo tiempo el espacio entre ellas mientras caen por la cascada.

* **4.3. CONTRASTE DE FONDOS/2DMV:**

  Esto controla cuán claro u oscuro se ve un MV o la carátula difuminada de la canción mientras juegas. Por defecto está al 100%, pero se recomienda un menor valor para ver las notas con claridad.

* **4.4. OPACIDAD DEL CARRIL DE NOTAS:**

  Esto controla la transparencia del carril de notas respecto del fondo. 100% indica que está con su máxima opacidad, mientras que un 0% hace al carril de notas completamente transparente.

> [!TIP]
> _Para configurar visualmente los parámetros anteriormente mencionados, o cambiar el keymapping, presiona el botón **"Abrir configuración ampliada"**._

---

<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/lovelive-unofficial-project/wiki"> Volver al Inicio </a>
</h5>