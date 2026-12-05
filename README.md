# Axom BASIC

**Aprender y enseñar electrónica programando con bloques** · un proyecto de Axom Technologies LLC

> Versión preliminar en desarrollo. Esta página presenta el proyecto; el código fuente todavía no es público.

![El editor de Axom BASIC con el proyecto del invernadero: bloques a la izquierda y la placa Arduino virtual con sus sensores a la derecha](imagenes/invernadero.png)

## Qué es

Axom BASIC es un editor para programar placas como **Arduino** y **ESP32** con bloques que se encajan. Cada bloque es también una línea de texto: se puede pasar de bloques a texto y de texto a bloques en cualquier momento. Así se empieza sin escribir código y se termina leyendo y escribiendo un programa de verdad.

El objetivo es que aprender y enseñar electrónica sea fácil, en casa o en clase.

## Qué hace

- **Bloques y texto a la vez.** El mismo programa en bloques y en un BASIC sencillo, en español o en inglés.
- **Placa virtual.** El programa corre en el navegador sobre un Arduino Uno o un ESP32 dibujado, con sus LED, resistencias, relés, zumbadores, botones y sensores. Los sensores se mueven en su unidad: humedad en %, temperatura en °C.
- **Circuito y lista de materiales.** Del programa sale la lista de componentes que hay que comprar y la tabla de conexiones pin a pin.
- **Código real para la placa.** Genera C para ESP32 (ESP-IDF), C++ para Arduino y Python para Raspberry Pi.
- **Reconoce la placa** conectada por USB (ESP32 o Arduino) desde Chrome o Edge.
- **App de teléfono de prueba.** La placa envía datos a una app y recibe órdenes de ella.
- **Sin instalar nada.** Todo el editor es un solo archivo que se abre con doble clic, también sin internet.

| Semáforo con Arduino Uno | Decimales y azar con ESP32 |
|---|---|
| ![Bloques del semáforo y la placa Arduino virtual con tres LED](imagenes/semaforo.png) | ![Termómetro con decimales en un ESP32 virtual con un potenciómetro](imagenes/esp32-decimales.png) |

## Hacia dónde va

- Probarlo con placas reales en clase.
- Más componentes: sensor de distancia, temperatura y humedad del aire, servos, pantallas.
- **Kits** con la placa y los componentes de cada proyecto.
- Materiales para **escuelas** y profesores.
- Un **asistente de IA** que ayude con proyectos más complejos.

Pronto habrá videos y demostraciones antes de la primera versión definitiva.

## Apoya el proyecto

Las donaciones ayudan a seguir desarrollándolo: nuevos componentes, pruebas con placas reales, materiales para clase y kits. Puedes apoyarlo con el botón **Sponsor** de esta página o en [GitHub Sponsors](https://github.com/sponsors/RaulOrtizAxom).

---

*In English:* Axom BASIC is a block and text editor to learn and teach electronics with Arduino and ESP32: a virtual board with real components, generated C/C++/Python code, and no installation. It is a preview in development; the source code is not public yet.

Copyright © 2026 Axom Technologies LLC. Todos los derechos reservados. Las imágenes y textos de esta página no pueden reutilizarse sin permiso.
