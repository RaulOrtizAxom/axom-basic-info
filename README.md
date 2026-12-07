# Axom BASIC

[Glossary and examples / Glosario y ejemplos](GLOSARIO.md) · [Electronics tutorials / Tutoriales de electrónica](tutoriales/README.md)

**Learn and teach electronics by programming with blocks** · **Aprender y enseñar electrónica programando con bloques**

A project by / Un proyecto de Axom Technologies LLC

[English](#english) · [Español](#español) · [Português](#português) · [Français](#français) · [Kiswahili](#kiswahili) · [Bahasa Indonesia](#bahasa-indonesia)

> **Languages:** English is the default on this page. Spanish, Portuguese, French, Swahili, and Indonesian are also available here. The glossary includes an introductory guide in Swahili and Indonesian.

![The Axom BASIC greenhouse project: blocks on the left and a virtual Arduino with sensors on the right](imagenes/invernadero.png)

---

## English

> Preview version in development. This page presents the project; the source code is not public yet.

### Start here

1. **Watch the one-minute demo.** Follow a program from blocks to text and then to the virtual board. [English demo video](videos/presentacion-en.mp4)
2. **Read a short program.** In the [glossary and examples](GLOSARIO.md#english), start with the button and LED example to see how an input, an `IF` condition, and an output fit together.
3. **Try a classroom discussion.** In the [greenhouse demo](imagenes/invernadero-en.gif), predict when the relay will turn on. Then compare your prediction with what the virtual board does.

The videos and glossary are available from this public page. If you are testing a preview of the editor, use the same examples to compare what you expect with what the simulator shows. [Share a question or report a problem](https://github.com/RaulOrtizAxom/axom-basic-info/issues)

### What it is

Axom BASIC is an editor for programming boards such as **Arduino** and **ESP32** with blocks that snap together. Every block is also a line of text: you can switch from blocks to text and from text to blocks at any time. Learners start without typing code and end up reading and writing a real program.

The goal is to make learning and teaching electronics easy, at home or in the classroom.

### What it does

- **Blocks and text at the same time.** The same program as blocks and as a simple BASIC.
- **Two languages.** The editor, help and messages are in Spanish and English, and you switch with one click. More languages are planned.
- **Virtual board.** The program runs in the browser on a drawn Arduino Uno or ESP32, with its LEDs, resistors, relays, buzzers, buttons and sensors. Sensors move in their own units: humidity in %, temperature in °C.
- **Circuit and parts list.** The program gives the list of parts to buy and a pin-by-pin wiring table.
- **Real code for the board.** It generates C for ESP32 (ESP-IDF), C++ for Arduino and Python for Raspberry Pi.
- **Recognizes the board** plugged in by USB (ESP32 or Arduino) from Chrome or Edge.
- **Test phone app.** The board sends data to an app and receives commands from it.
- **Nothing to install.** The whole editor is a single file that opens with a double click, even offline.

### See it in action

🎬 **[Download the presentation video (MP4, 1 minute)](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-en.mp4)** · silent, with English captions. The animations below show the same without downloading anything.

**Blocks and text are the same program:** change the text and the block changes.

![WAIT 3000 is changed to 1000 in the text and the Wait block becomes 1000 ms](imagenes/texto-en.gif)

**The virtual board runs the program** and the editor generates real code for Arduino.

![The traffic light runs on the virtual Arduino, then the generated C++ code is shown](imagenes/semaforo-en.gif)

**With sensors:** the soil dries out, the red LED and the pump turn on; someone comes near the proximity sensor.

![Greenhouse: soil moisture drops, the red LED and the pump turn on, and the IR sensor detects someone](imagenes/invernadero-en.gif)


### Where it is going

- Testing with real boards in classrooms.
- More parts: distance sensor, air temperature and humidity, servos, displays.
- **More languages** for the editor and its help.
- **Kits** with the board and the parts for each project.
- Materials for **schools** and teachers.
- An **AI assistant** to help with more complex projects.

Videos and demos are coming before the first final version.

### Support the project

Donations help keep it growing: new parts, more languages, testing with real boards, classroom materials and kits. You can support it with the **Sponsor** button on this page or on [GitHub Sponsors](https://github.com/sponsors/RaulOrtizAxom).

---

## Español

> Versión preliminar en desarrollo. Esta página presenta el proyecto; el código fuente todavía no es público.

### Por dónde empezar

1. **Mira la demostración de un minuto.** Sigue un programa desde los bloques hasta el texto y la placa virtual. [Video en español](videos/presentacion-es.mp4)
2. **Lee un programa corto.** Empieza por el botón y el LED del [glosario con ejemplos](GLOSARIO.md#español) para ver cómo se relacionan una entrada, una condición `IF` y una salida.
3. **Úsalo en clase.** En la [demostración del invernadero](imagenes/invernadero-es.gif), predice cuándo se encenderá el relé y compara tu respuesta con lo que hace la placa virtual.

Los videos y el glosario se pueden consultar desde esta página pública. Si estás probando una versión preliminar del editor, usa los mismos ejemplos para contrastar tu predicción con lo que muestra el simulador. [Comparte una pregunta o reporta un problema](https://github.com/RaulOrtizAxom/axom-basic-info/issues)

### Qué es

Axom BASIC es un editor para programar placas como **Arduino** y **ESP32** con bloques que se encajan. Cada bloque es también una línea de texto: se puede pasar de bloques a texto y de texto a bloques en cualquier momento. Así se empieza sin escribir código y se termina leyendo y escribiendo un programa de verdad.

El objetivo es que aprender y enseñar electrónica sea fácil, en casa o en clase.

### Qué hace

- **Bloques y texto a la vez.** El mismo programa en bloques y en un BASIC sencillo.
- **En dos idiomas.** El editor, la ayuda y los mensajes están en español y en inglés, y se cambia de idioma con un clic. Se añadirán más idiomas.
- **Placa virtual.** El programa corre en el navegador sobre un Arduino Uno o un ESP32 dibujado, con sus LED, resistencias, relés, zumbadores, botones y sensores. Los sensores se mueven en su unidad: humedad en %, temperatura en °C.
- **Circuito y lista de materiales.** Del programa sale la lista de componentes que hay que comprar y la tabla de conexiones pin a pin.
- **Código real para la placa.** Genera C para ESP32 (ESP-IDF), C++ para Arduino y Python para Raspberry Pi.
- **Reconoce la placa** conectada por USB (ESP32 o Arduino) desde Chrome o Edge.
- **App de teléfono de prueba.** La placa envía datos a una app y recibe órdenes de ella.
- **Sin instalar nada.** Todo el editor es un solo archivo que se abre con doble clic, también sin internet.

### Véalo en acción

🎬 **[Descargar el video de presentación (MP4, 1 minuto)](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-es.mp4)** · sin sonido, con subtítulos en español. Las animaciones de abajo muestran lo mismo sin descargar nada.

**Bloques y texto son el mismo programa:** cambias el texto y el bloque cambia.

![Se cambia WAIT 3000 por 1000 en el texto y el bloque Esperar pasa a 1000 ms](imagenes/texto-es.gif)

**La placa virtual ejecuta el programa** y el editor genera el código real para Arduino.

![El semáforo corre en el Arduino virtual y después se muestra el código C++ generado](imagenes/semaforo-es.gif)

**Con sensores:** se seca el suelo, se enciende el LED rojo y la bomba; alguien se acerca al sensor de proximidad.

![Invernadero: el sensor de humedad baja, se encienden el LED rojo y la bomba, y el sensor IR detecta a alguien](imagenes/invernadero-es.gif)

| Semáforo con Arduino Uno | Decimales y azar con ESP32 |
|---|---|
| ![Bloques del semáforo y la placa Arduino virtual con tres LED](imagenes/semaforo.png) | ![Termómetro con decimales en un ESP32 virtual con un potenciómetro](imagenes/esp32-decimales.png) |

### Hacia dónde va

- Probarlo con placas reales en clase.
- Más componentes: sensor de distancia, temperatura y humedad del aire, servos, pantallas.
- **Más idiomas** para el editor y la ayuda.
- **Kits** con la placa y los componentes de cada proyecto.
- Materiales para **escuelas** y profesores.
- Un **asistente de IA** que ayude con proyectos más complejos.

Pronto habrá videos y demostraciones antes de la primera versión definitiva.

### Apoya el proyecto

Las donaciones ayudan a seguir desarrollándolo: nuevos componentes, más idiomas, pruebas con placas reales, materiales para clase y kits. Puedes apoyarlo con el botón **Sponsor** de esta página o en [GitHub Sponsors](https://github.com/sponsors/RaulOrtizAxom).

---

## Português

Axom BASIC é um editor para programar placas **Arduino** e **ESP32** com blocos que também são texto. Tem uma placa virtual com LEDs, sensores e relés, gera código real para a placa e funciona sem instalar nada. O objetivo é tornar fácil aprender e ensinar eletrônica.

🌐 Por enquanto o editor está em **espanhol e inglês**; o suporte a mais idiomas, incluindo o português, está planejado. Versão preliminar em desenvolvimento. Você pode apoiar o projeto com o botão **Sponsor** desta página.

🎬 Vídeo de apresentação (1 minuto, legendas em inglês): [MP4](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-en.mp4)

## Français

Axom BASIC est un éditeur pour programmer des cartes **Arduino** et **ESP32** avec des blocs qui sont aussi du texte. Il propose une carte virtuelle avec des LED, des capteurs et des relais, génère du vrai code pour la carte et fonctionne sans rien installer. Le but : rendre facile l'apprentissage et l'enseignement de l'électronique.

🌐 Pour l'instant, l'éditeur est disponible en **espagnol et en anglais** ; d'autres langues, dont le français, sont prévues. Version préliminaire en cours de développement. Vous pouvez soutenir le projet avec le bouton **Sponsor** de cette page.

🎬 Vidéo de présentation (1 minute, sous-titres en anglais) : [MP4](https://github.com/RaulOrtizAxom/axom-basic-info/raw/main/videos/presentacion-en.mp4)

---

## Kiswahili

Axom BASIC ni kihariri cha kujifunzia programu za Arduino na ESP32. Unaweza kupanga vizuizi, kuona maagizo yake katika Axom BASIC, na kujaribu programu kwenye ubao pepe kabla ya kutumia ubao halisi.

[Soma mwongozo wa kuanza kwa Kiswahili](GLOSARIO.md#kiswahili)

## Bahasa Indonesia

Axom BASIC adalah editor untuk belajar memprogram Arduino dan ESP32. Susun blok, lihat perintahnya dalam Axom BASIC, lalu uji program pada papan virtual sebelum menggunakan perangkat fisik.

[Baca panduan awal Bahasa Indonesia](GLOSARIO.md#bahasa-indonesia)

Copyright © 2026 Axom Technologies LLC. Todos los derechos reservados · All rights reserved. Las imágenes y textos de esta página no pueden reutilizarse sin permiso · The images and text on this page may not be reused without permission.
