<!-- URLs -->
<!-- End URLs -->

<p align="center">
  <img src="https://github.com/user-attachments/assets/e784b247-3bff-4f24-a18f-f8d078b156e4">
</p>

<h2 align = "center">Game Settings</h2>

This page explains some of the options available in the Settings menu. You can open the settings panel from **Context Menu > Settings**:

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/9d4830fa-6739-4017-8837-75512b70255a" />
</p>
<h6 align="center">Context menu view</h6>

The game settings are divided into five tabs: **System**, **Graphics**, **Sound**, **Live Shows**, and **Account**. We'll go through each tab to help you get familiar with the available options. Let's begin...

---

### 1. "System" tab

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/4362ecca-5662-41b7-a8f4-f57128bd78d5" />
</p>
<h6 align="center">Game settings — "System" tab</h6>

This tab contains settings that change the game's behavior:

* **1.1. INTERFACE LANGUAGE:**
  Select and change the language used throughout the interface at runtime. Spanish (the game's native language) and the English translation are available.

* **1.2. CLOCK TIME ZONE:**
  This changes how the time and date are displayed on the phone's clock on the Main Menu. By default, the clock displays UTC 0 (world time). Switching to **"Local Time"** displays the time zone currently used by your computer's clock.

* **1.3. DISCORD RICH PRESENCE:**
  This enables or disables Discord Rich Presence. Rich Presence is the activity card displayed on your Discord profile when you launch a game. Disable this option if you don't want your game activity to be shown.

* **1.4. AUDIO BUFFER SIZE:**
  The audio buffer is set to 512 bytes by default to help audio channels start and run quickly. If the sound becomes "crackly" or "robotic", try increasing the buffer size and restarting the game.

* **1.5. "MISS" NOTE SOUND:**
  Missed notes (the "Miss" judgment) produce a sound during Gameplay. You can enable or disable that sound here.

* **1.6. DEBUGGING:**
  This button enables or disables the on-screen debugging overlay (available only in Alpha Builds).

---

### 2. "Graphics" tab

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/56adf282-f9c8-4fca-b30b-cd06268907f6" />
</p>
<h6 align="center">Game settings — "Graphics" tab</h6>

This tab contains the game's basic rendering settings:

* **2.1. DISPLAY MODE:**
  Switch between windowed and fullscreen modes. Fullscreen mode is recommended for a better gameplay experience.

* **2.2. FRAME RATE:**
  Select the game's frame rate. You can use your monitor's refresh rate or set a specific FPS limit. In some cases, if the GPU manages the FPS on its own, this setting may be ignored by the system.

* **2.3. GRAPHICS API:**
  Choose the graphics API used to render the game: **OpenGL** or **ANGLE**. You can also let the game detect the graphics API automatically at launch.

* **2.4. TEARING (V-SYNC):**
  If you experience screen tearing (usually caused by the game's FPS being out of sync with your monitor's refresh rate), enable this option to synchronize the frame rate with the monitor. Keep in mind that enabling V-Sync may affect performance.

> [!IMPORTANT]
> _Changes to graphics settings require restarting the game. (Not my fault; that's how the Ren'Py engine works.)_

---

### 3. "Sound" tab

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/844cedc5-f468-437c-a22e-75ca21e6148c" />
</p>
<h6 align="center">Game settings — "Sound" tab</h6>

This tab contains volume controls for all mixers available in the game. The master mixer controls the volume of every mixer, while the others control each mixer's volume individually.

---

### 4. "Live Shows" tab

<p align="center">
    <img width=80% height=80% src="https://github.com/user-attachments/assets/7828d5c8-ef2b-447f-9c8f-2c194f13b4f1" />
</p>
<h6 align="center">Game settings — "Live Shows" tab</h6>

The **"Live Shows"** tab contains options that affect both the visuals and the internal mechanics of the rhythm system:

* **4.1. BEATMAP OFFSET:**
  This controls whether notes reach the judgment line earlier or later relative to the music track. A negative offset (less than zero milliseconds) makes notes reach the judgment line earlier, while a positive offset makes them arrive later.

* **4.2. NOTE FALLING SPEED:**
  This controls how quickly notes fall from the top of the screen and therefore how much space there is between them as they move down the note stream.

* **4.3. BACKGROUND/2DMV CONTRAST:**
  This controls how bright or dark the MV or blurred song cover appears while you play. It is set to 100% by default, but a lower value is recommended to make the notes easier to see.

* **4.4. NOTE LANE OPACITY:**
  This controls the transparency of the note lane against the background. At 100%, the lane is fully opaque; at 0%, it is completely transparent.

> [!TIP]
> _To visually configure the options above or change the key mapping, press **"Open extended settings"**._

---

<h5 align = "center">
    <a href="https://github.com/CharlieFuu69/lovelive-unofficial-project/wiki">Back to Home</a>
</h5>
