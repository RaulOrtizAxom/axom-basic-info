# Axom BASIC

[Glossary and examples / Glosario y ejemplos](GLOSARIO.md) · [Tutorials: electronics and programming / Tutoriales: electrónica y programación](tutoriales/README.md)

**Learn electronics and programming in one environment** · **Aprender electrónica y programación en un solo entorno**

### ▶ [Open the editor / Abrir el editor: axombasic.com/editor](https://axombasic.com/editor/)

### ▶ [New: Axom BASIC Studio / Nuevo: Axom BASIC Studio: axombasic.com/studio](https://axombasic.com/studio/)

Free, in the browser, nothing to install · Gratis, en el navegador, sin instalar nada · [axombasic.com](https://axombasic.com)

A project by / Un proyecto de Axom Technologies LLC

[English](#english) · [Español](#español) · [Português](#português) · [Français](#français) · [Kiswahili](#kiswahili) · [Bahasa Indonesia](#bahasa-indonesia)

> **Languages:** English is the default on this page. Spanish, Portuguese, French, Swahili, and Indonesian are also available here. The glossary includes an introductory guide in Swahili and Indonesian.

![The Axom BASIC greenhouse project: the Axom BASIC program on the left and a virtual Arduino with sensors on the right](imagenes/invernadero.png)

---

## English

> Open beta. The editor is free at **[axombasic.com/editor](https://axombasic.com/editor/)**. This page presents the project; the source code is not public yet.

### Start here

1. **Open the editor** at [axombasic.com/editor](https://axombasic.com/editor/) in Chrome, Edge, Firefox or Safari. To upload to a real board over USB, use Chrome or Edge.
2. **Watch the 1½-minute demo.** Follow a program from the editor to the generated code, the virtual board and the circuit table. [English demo video](videos/presentacion-en.mp4)
3. **Read a short program.** In the [glossary and examples](GLOSARIO.md#english), start with the button and LED example to see how an input, an `IF` condition, and an output fit together.
4. **Try a classroom discussion.** In the [greenhouse demo](imagenes/invernadero-en.gif), predict when the relay will turn on. Then compare your prediction with what the virtual board does.

The videos and glossary are available from this public page. Open the same examples in the [editor](https://axombasic.com/editor/) to compare what you expect with what the simulator shows. [Share a question or report a problem](https://github.com/RaulOrtizAxom/axom-basic-info/issues)

### What it is

Axom BASIC is **one learning environment for electronics and programming**. A learner can start by reading a resistor, build circuits with LEDs and transistors without any board, then program an **Arduino** or **ESP32** in a simple text BASIC, and finally combine both in projects with sensors, motors and connected apps.

The goal is that students do not learn electronics *or* programming, but **both together**: the base for **IoT**, **mechatronics**, robotics and any future project that mixes circuits and code, at home or in the classroom.

### One environment, step by step

Every screen has the same layout: tools on the left, the canvas in the middle, values and code on the right, and a status line at the bottom. A teacher can stay in the first steps as long as needed and move on when the class is ready.

| Step | Where | What the learner does |
|---|---|---|
| 1 · Practice | **Electronics → Practice** | Colour code, ceramic capacitors, Ohm's law, identify parts, symbols and circuits |
| 2 · Projects | **Electronics → Projects** | Build circuits without a board: LEDs, resistors, diodes, transistors, sensors, motors; measure with a multimeter |
| 3 · Program | **Program** | Write Axom BASIC with help from the instruction rail; simulate it step by step and see the running line |
| 4 · Board | **Board** | Run it on a virtual Arduino or ESP32 with its circuit, then on the real board |
| 5 · Combine | Projects | Sensors, motors, relays and a phone app: IoT and mechatronics projects |

| Practice: identify parts and circuits | Projects: an automatic fan with an NTC and a transistor |
|---|---|
| ![Identify activity: which circuit is it? with four answers](imagenes/electronica-aprender-en.png) | ![Circuit design without a board: the NTC heats up, the transistor conducts and the motor turns](imagenes/electronica-disenar-en.png) |

### From BASIC to C, C++ and Python

Axom BASIC is the starting language, simple enough to read on day one. The editor translates each program into **C for ESP32**, **C++ for Arduino** and **Python for Raspberry Pi**, and the **Translation** view shows them next to the Axom BASIC text. Learners see that an `IF`, a loop or a pin is the same idea in every language, so moving on to C, C++ or Python later is a next step, not a fresh start. Every change in the Axom BASIC text shows up at once in the C, C++ or Python code, and the lines that match the line you are editing are highlighted.

![Axom BASIC and the generated Python shown side by side in the Translation view, with the matching line highlighted](imagenes/comparar-python-en.png)

### What it does

- **Electronics without a board.** Colour code, Ohm's law, identify activity and a circuit designer with 17 parts: resistors, potentiometer, LDR, NTC, capacitors, diodes, zener, LEDs, RGB LED, NPN and PNP transistors, buzzer and motor. [Step-by-step tutorials](tutoriales/README.md), plus a 10-lesson programming course from the first PRINT to a real board.
- **A text editor made for learning.** Line numbers, automatic indentation and an instruction rail: one click inserts an instruction with its template at the cursor, and a right-click opens its help.
- **Four languages.** The editor, help and messages are in English, Spanish, Portuguese and French, and you switch with one click.
- **Virtual board.** The program runs in the browser on a drawn Arduino Uno or ESP32, with its LEDs, resistors, relays, buzzers, buttons and sensors. Sensors move in their own units: humidity in %, temperature in °C.
- **Circuit and parts list.** The program gives the list of parts to buy and a pin-by-pin wiring table.
- **Real code for the board.** It generates C for ESP32 (ESP-IDF), C++ for Arduino and Python for Raspberry Pi.
- **Recognizes the board** plugged in by USB from Chrome or Edge, and shows its chip and module: for example ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) or ATmega328P.
- **Uploads to the real board** over USB, with no IDE: ESP32 (with MicroPython) and Arduino Uno, Nano and Pro Mini, clones included.
- **Test phone app.** The board sends data to an app and receives commands from it.
- **Nothing to install.** The editor opens in the browser at [axombasic.com/editor](https://axombasic.com/editor/).

### See it in action

🎬 **[Download the presentation video (MP4, 1½ minutes)](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-en.mp4)** · silent, with English captions. The animations below show the same without downloading anything.

**30-second videos:** [an Arduino traffic light](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/led-en.mp4) · [BASIC next to its C++, line by line](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/codigo-en.mp4) · [a greenhouse with sensors and a burnt LED](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/sensores-en.mp4)

**Write with the instruction rail:** pick an instruction on the left and it is inserted where the cursor is, already indented. When you simulate, the line that is running is highlighted.

![The Axom BASIC editor with the instruction rail on the left, line numbers and the running line highlighted](imagenes/editor-en.png)

**Type, see the real code, test line by line:**

![A traffic light program is typed, its C++ for Arduino appears beside it, and the simulation lights each line](imagenes/programa-en.gif)

**The virtual board runs the program** and the editor generates real code for Arduino.

![The traffic light runs on the virtual Arduino and each running line lights up](imagenes/semaforo-en.gif)

**With sensors:** the soil dries out, the red LED and the pump turn on; someone comes near the proximity sensor.

![Greenhouse: soil moisture drops, the red LED and the pump turn on, and the IR sensor detects someone](imagenes/invernadero-en.gif)


### New: Axom BASIC Studio

**[Axom BASIC Studio](https://axombasic.com/studio/)** is the second editor of the same language, for software without boards: console programs, apps with screens, games and small databases for PC, tablet and phone. Everything below is free; only the AI help will be PRO.

- **Databases in the style of dBase.** A bar with inverted colours moves through the list. Use the physical keyboard like a professional program (↑ ↓, Home, End, Page Up, Page Down, Enter, Esc) or the mouse: one click picks the row, a second click opens it. Students program their own lists with `ON KEY "DOWN"` and `HIGHLIGHT row`.
- **Old style or modern.** The same program looks like a green-on-black terminal or like a modern app. Each record is edited with fields and written to a file with `SAVE` and `LOAD`.
- **Games and graphics.** A maze with buttons, a ball bouncing down a staircase and drawings with `DRAW`.
- **Four languages.** Studio, its glossary and its 14 examples are in English, Spanish, Portuguese (Brazil) and French, comments and variable names included.

![The car dealership example: the green bar moves with the arrow keys, jumps with End, Home and Page Down, and Enter opens the record](imagenes/studio-teclado-en.gif)

| Old style: the list | Modern: a record |
|---|---|
| ![Car dealership list in green on black, with row 4 marked](imagenes/studio-dbase-en.png) | ![Record 8 of the car dealership with its fields](imagenes/studio-ficha-en.png) |

![The ant and the maze example in Axom BASIC Studio](imagenes/studio-juego-en.png)

### Where it is going

- Testing with real boards in classrooms.
- **Combined projects:** IoT and mechatronics lessons that join the circuit, the program and the board.
- More parts: 555 timer, relays, distance sensor, air temperature and humidity, servos, displays.
- **More languages** for the editor and its help.
- **Kits** with the board and the parts for each project.
- Materials for **schools** and teachers.
- An **AI assistant** to help with more complex projects.

Videos and demos are coming before the first final version.

### Support the project

Donations help keep it growing: new parts, more languages, testing with real boards, classroom materials and kits. You can support it with the **Sponsor** button on this page or on [GitHub Sponsors](https://github.com/sponsors/RaulOrtizAxom).

---

## Español

> Beta abierta. El editor es gratis en **[axombasic.com/editor](https://axombasic.com/editor/)**. Esta página presenta el proyecto; el código fuente todavía no es público.

### Por dónde empezar

1. **Abre el editor** en [axombasic.com/editor](https://axombasic.com/editor/) con Chrome, Edge, Firefox o Safari. Para cargar programas en una placa real por USB, usa Chrome o Edge.
2. **Mira la demostración de minuto y medio.** Sigue un programa desde el editor hasta el código generado, la placa virtual y la mesa de circuitos. [Video en español](videos/presentacion-es.mp4)
3. **Lee un programa corto.** Empieza por el botón y el LED del [glosario con ejemplos](GLOSARIO.md#español) para ver cómo se relacionan una entrada, una condición `IF` y una salida.
4. **Úsalo en clase.** En la [demostración del invernadero](imagenes/invernadero-es.gif), predice cuándo se encenderá el relé y compara tu respuesta con lo que hace la placa virtual.

Los videos y el glosario se pueden consultar desde esta página pública. Abre los mismos ejemplos en el [editor](https://axombasic.com/editor/) para contrastar tu predicción con lo que muestra el simulador. [Comparte una pregunta o reporta un problema](https://github.com/RaulOrtizAxom/axom-basic-info/issues)

### Qué es

Axom BASIC es **un solo entorno para aprender electrónica y programación**. El estudiante puede empezar leyendo una resistencia, armar circuitos con LED y transistores sin ninguna placa, después programar un **Arduino** o un **ESP32** en un BASIC de texto sencillo y, al final, combinar las dos cosas en proyectos con sensores, motores y apps conectadas.

El objetivo es que no se aprenda electrónica *o* programación, sino **las dos juntas**: la base para **IoT**, **mecatrónica**, robótica y cualquier proyecto futuro que una circuitos y código, en casa o en clase.

### Un solo entorno, paso a paso

Todas las pantallas tienen la misma forma: las herramientas a la izquierda, el lienzo en el centro, los valores y el código a la derecha y una línea de estado abajo. El profesor puede quedarse en los primeros pasos el tiempo que haga falta y avanzar cuando la clase esté lista.

| Paso | Dónde | Qué hace el estudiante |
|---|---|---|
| 1 · Prácticas | **Electrónica → Prácticas** | Código de colores, capacitores cerámicos, ley de Ohm, identificar componentes, símbolos y circuitos |
| 2 · Proyectos | **Electrónica → Proyectos** | Armar circuitos sin placa: LED, resistencias, diodos, transistores, sensores, motores; medir con el multímetro |
| 3 · Programar | **Programa** | Escribir Axom BASIC con ayuda de la barra de instrucciones; simularlo paso a paso viendo la línea que se ejecuta |
| 4 · Placa | **Placa** | Ejecutarlo en un Arduino o ESP32 virtual con su circuito y después en la placa real |
| 5 · Combinar | Proyectos | Sensores, motores, relés y una app de teléfono: proyectos de IoT y mecatrónica |

| Prácticas: identificar componentes y circuitos | Proyectos: un ventilador automático con NTC y transistor |
|---|---|
| ![Actividad Identificar: ¿qué circuito es?, con cuatro respuestas](imagenes/electronica-aprender-es.png) | ![Diseño de circuitos sin placa: la NTC se calienta, el transistor conduce y el motor gira](imagenes/electronica-disenar-es.png) |

### De BASIC a C, C++ y Python

Axom BASIC es el lenguaje de partida, tan sencillo que se lee desde el primer día. El editor traduce cada programa a **C para ESP32**, **C++ para Arduino** y **Python para Raspberry Pi**, y la vista **Traducción** lo muestra junto al texto Axom BASIC. El estudiante ve que un `IF`, un ciclo o un pin son la misma idea en todos los lenguajes; así, pasar después a C, C++ o Python es un paso más y no empezar de cero. Cada cambio en el texto Axom BASIC se ve al instante en el código C, C++ o Python, y se resaltan las líneas que corresponden a la línea que estás editando.

![Axom BASIC y el Python generado, uno al lado del otro en la vista Traducción, con la línea correspondiente resaltada](imagenes/comparar-python-es.png)

### Qué hace

- **Electrónica sin placa.** Código de colores, ley de Ohm, actividad Identificar y un diseñador de circuitos con 17 componentes: resistencias, potenciómetro, LDR, NTC, capacitores, diodos, zener, LED, LED RGB, transistores NPN y PNP, zumbador y motor. [Tutoriales paso a paso](tutoriales/README.md), y un curso de programación de 10 lecciones, del primer PRINT a una placa real.
- **Un editor de texto pensado para aprender.** Números de línea, sangría automática y una barra de instrucciones: con un clic se inserta la instrucción con su plantilla donde está el cursor, y con clic derecho se abre su ayuda.
- **En cuatro idiomas.** El editor, la ayuda y los mensajes están en español, inglés, portugués y francés, y se cambia de idioma con un clic.
- **Placa virtual.** El programa corre en el navegador sobre un Arduino Uno o un ESP32 dibujado, con sus LED, resistencias, relés, zumbadores, botones y sensores. Los sensores se mueven en su unidad: humedad en %, temperatura en °C.
- **Circuito y lista de materiales.** Del programa sale la lista de componentes que hay que comprar y la tabla de conexiones pin a pin.
- **Código real para la placa.** Genera C para ESP32 (ESP-IDF), C++ para Arduino y Python para Raspberry Pi.
- **Reconoce la placa** conectada por USB desde Chrome o Edge, y muestra su chip y su módulo: por ejemplo ESP32-S3 N16R8 (16 MB de flash y 8 MB de PSRAM) o ATmega328P.
- **Carga el programa en la placa real** por USB, sin IDE: ESP32 (con MicroPython) y Arduino Uno, Nano y Pro Mini, también los compatibles.
- **App de teléfono de prueba.** La placa envía datos a una app y recibe órdenes de ella.
- **Sin instalar nada.** El editor se abre en el navegador, en [axombasic.com/editor](https://axombasic.com/editor/).

### Véalo en acción

🎬 **[Descargar el video de presentación (MP4, 1 minuto y medio)](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-es.mp4)** · sin sonido, con subtítulos en español. Las animaciones de abajo muestran lo mismo sin descargar nada.

**Videos de 30 segundos:** [un semáforo con Arduino](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/led-es.mp4) · [BASIC junto a su C++, línea por línea](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/codigo-es.mp4) · [un invernadero con sensores y un LED quemado](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/sensores-es.mp4)

**Escribe con la barra de instrucciones:** eliges una instrucción a la izquierda y se inserta donde está el cursor, ya con su sangría. Al simular, se resalta la línea que se está ejecutando.

![El editor de Axom BASIC con la barra de instrucciones a la izquierda, números de línea y la línea en ejecución resaltada](imagenes/editor-es.png)

**Escriba, vea el código real y pruébelo línea a línea:**

![Se escribe un programa de semáforo, aparece su C++ para Arduino al lado y la simulación ilumina cada línea](imagenes/programa-es.gif)

**La placa virtual ejecuta el programa** y el editor genera el código real para Arduino.

![El semáforo corre en el Arduino virtual y cada línea que se ejecuta se ilumina](imagenes/semaforo-es.gif)

**Con sensores:** se seca el suelo, se enciende el LED rojo y la bomba; alguien se acerca al sensor de proximidad.

![Invernadero: el sensor de humedad baja, se encienden el LED rojo y la bomba, y el sensor IR detecta a alguien](imagenes/invernadero-es.gif)

| Semáforo con Arduino Uno | Decimales y azar con ESP32 |
|---|---|
| ![Programa del semáforo en Axom BASIC y la placa Arduino virtual con tres LED](imagenes/semaforo.png) | ![Programa de decimales y azar en Axom BASIC y un ESP32 virtual con un potenciómetro y un LED](imagenes/esp32-decimales.png) |

### Nuevo: Axom BASIC Studio

**[Axom BASIC Studio](https://axombasic.com/studio/)** es el segundo editor del mismo lenguaje, para software sin placas: programas de consola, apps con pantallas, juegos y pequeñas bases de datos para PC, tablet y teléfono. Todo lo de abajo es gratis; solo la ayuda con IA será PRO.

- **Bases de datos al estilo dBase.** Una barra con los colores invertidos recorre la lista. Se maneja con el teclado físico, como un programa profesional (↑ ↓, Inicio, Fin, Re Pág, Av Pág, Enter, Esc), o con el mouse: un clic elige la fila y un segundo clic la abre. Los estudiantes programan sus propias listas con `ON KEY "DOWN"` y `HIGHLIGHT fila`.
- **Estilo antiguo o moderno.** El mismo programa se ve como una terminal verde sobre negro o como una app de hoy. Cada ficha se edita con campos y se graba en un archivo con `SAVE` y `LOAD`.
- **Juegos y gráficos.** Un laberinto con botones, una pelota que rebota por una escalera y dibujos con `DRAW`.
- **En cuatro idiomas.** Studio, su glosario y sus 14 ejemplos están en español, inglés, portugués (Brasil) y francés, con los comentarios y los nombres de las variables traducidos.

![El ejemplo del concesionario: la barra verde baja con las flechas, salta con Fin, Inicio y Av Pág, y Enter abre la ficha](imagenes/studio-teclado-es.gif)

| Estilo antiguo: la lista | Moderno: una ficha |
|---|---|
| ![Lista del concesionario en verde sobre negro, con la fila 4 marcada](imagenes/studio-dbase-es.png) | ![La ficha 8 del concesionario con sus campos](imagenes/studio-ficha-es.png) |

| Studio em português | Studio en français |
|---|---|
| ![Axom BASIC Studio em português: a concessionária de carros](imagenes/studio-lista-pt.png) | ![Axom BASIC Studio en français : le glossaire](imagenes/studio-glosario-fr.png) |

![El ejemplo La hormiga y el laberinto en Axom BASIC Studio](imagenes/studio-juego-es.png)

### Hacia dónde va

- Probarlo con placas reales en clase.
- **Proyectos combinados:** lecciones de IoT y mecatrónica que unen el circuito, el programa y la placa.
- Más componentes: temporizador 555, relés, sensor de distancia, temperatura y humedad del aire, servos, pantallas.
- **Más idiomas** para el editor y la ayuda.
- **Kits** con la placa y los componentes de cada proyecto.
- Materiales para **escuelas** y profesores.
- Un **asistente de IA** que ayude con proyectos más complejos.

Pronto habrá videos y demostraciones antes de la primera versión definitiva.

### Apoya el proyecto

Las donaciones ayudan a seguir desarrollándolo: nuevos componentes, más idiomas, pruebas con placas reales, materiales para clase y kits. Puedes apoyarlo con el botón **Sponsor** de esta página o en [GitHub Sponsors](https://github.com/sponsors/RaulOrtizAxom).

---

## Português

Axom BASIC é um único ambiente para aprender **eletrônica e programação**: ler componentes, montar circuitos sem placa e depois programar **Arduino** e **ESP32** em um BASIC de texto simples. Tem uma placa virtual com LEDs, sensores e relés, gera código real em C, C++ e Python e funciona sem instalar nada. É a base para projetos de IoT e mecatrônica.

▶ **[Abrir o editor: axombasic.com/editor](https://axombasic.com/editor/)** · grátis, no navegador. O editor já está em **português**, espanhol, inglês e francês. Beta aberto. Você pode apoiar o projeto com o botão **Sponsor** desta página.

**Novo: [Axom BASIC Studio](https://axombasic.com/studio/)**, o mesmo idioma para programas sem placa: telas, jogos e bancos de dados no estilo dBase, que se percorrem com o teclado (↑ ↓, Home, End, Page Up, Page Down, Enter, Esc) ou com o mouse. O Studio, o glossário e os 14 exemplos já estão em português. Grátis.

![Axom BASIC Studio em português: a concessionária de carros](imagenes/studio-lista-pt.png)

🎬 Vídeo de apresentação (1 minuto e meio, legendas em inglês): [MP4](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-en.mp4)

## Français

Axom BASIC est un environnement unique pour apprendre **l'électronique et la programmation** : lire les composants, monter des circuits sans carte, puis programmer **Arduino** et **ESP32** dans un BASIC textuel simple. Il propose une carte virtuelle avec des LED, des capteurs et des relais, génère du vrai code en C, C++ et Python et fonctionne sans rien installer. C'est la base pour des projets d'IoT et de mécatronique.

▶ **[Ouvrir l'éditeur : axombasic.com/editor](https://axombasic.com/editor/)** · gratuit, dans le navigateur. L'éditeur est disponible en **français**, espagnol, anglais et portugais. Bêta ouverte. Vous pouvez soutenir le projet avec le bouton **Sponsor** de cette page.

**Nouveau : [Axom BASIC Studio](https://axombasic.com/studio/)**, le même langage pour des programmes sans carte : écrans, jeux et bases de données à la manière de dBase, que l'on parcourt au clavier (↑ ↓, Début, Fin, Page préc., Page suiv., Entrée, Échap) ou à la souris. Studio, son glossaire et ses 14 exemples sont déjà en français. Gratuit.

![Axom BASIC Studio en français : le glossaire](imagenes/studio-glosario-fr.png)

🎬 Vidéo de présentation (1 minute 30, sous-titres en anglais) : [MP4](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-en.mp4)

---

## Kiswahili

Axom BASIC ni kihariri cha kujifunzia programu za Arduino na ESP32. Unaandika maagizo kwa Axom BASIC rahisi, unaona msimbo wa C, C++ au Python unaotokana nayo, na kujaribu programu kwenye ubao pepe kabla ya kutumia ubao halisi.

▶ [Fungua kihariri: axombasic.com/editor](https://axombasic.com/editor/) · [Soma mwongozo wa kuanza kwa Kiswahili](GLOSARIO.md#kiswahili)

## Bahasa Indonesia

Axom BASIC adalah editor untuk belajar memprogram Arduino dan ESP32. Tulis perintah dalam Axom BASIC yang sederhana, lihat kode C, C++ atau Python yang dihasilkan, lalu uji program pada papan virtual sebelum menggunakan perangkat fisik.

▶ [Buka editor: axombasic.com/editor](https://axombasic.com/editor/) · [Baca panduan awal Bahasa Indonesia](GLOSARIO.md#bahasa-indonesia)

Copyright © 2026 Axom Technologies LLC. Todos los derechos reservados · All rights reserved. Las imágenes y textos de esta página no pueden reutilizarse sin permiso · The images and text on this page may not be reused without permission.
