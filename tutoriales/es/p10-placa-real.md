# P10 · De la placa virtual a la real

**Nivel:** intermedio · **Tiempo:** 20 minutos · **Necesita:** el editor en **Chrome o Edge** de computadora, un cable USB y una placa: Arduino Uno, Nano o Pro Mini (también compatibles) o un ESP32

El mismo programa que corre en la placa virtual se carga en una placa de verdad, **sin instalar el IDE de Arduino**. El editor lo traduce, lo prepara y lo escribe por USB.

## 1. Detectar la placa

1. Conecte la placa por USB.
2. En la pestaña **Placa**, pulse **Detectar** y elija el puerto (suele llamarse «USB Serial», «CH340», «CP2102» o similar).
3. El editor pregunta a la placa qué es. Aparecen dos recuadros:
   - **Chip**: por ejemplo `ATmega328P` o `ESP32-S3`.
   - **Módulo**: la memoria y lo que tiene instalado, por ejemplo `N16R8 · MicroPython` (16 MB de flash y 8 MB de PSRAM).
4. El **Destino** se ajusta solo a la placa detectada.

## 2a. Cargar en un Arduino Uno, Nano o Pro Mini

1. En **Modelo**, elija **Uno · Nano · Pro Mini 5 V** o **Pro Mini 3,3 V (8 MHz)**.
2. Escriba el programa de la [lección P7](p07-led-en-la-placa.md), el LED que parpadea.
3. Pulse **Cargar** (grupo **Placa real**). El servidor de Axom compila el programa en C++ y el editor lo escribe en la placa. Tarda unos segundos.
4. Al terminar dice «Programa cargado»: el LED de la placa (pin 13) parpadea. El programa queda guardado aunque la desconecte.

El editor prueba por sí solo las dos velocidades de los cargadores (115200 y 57600), así que funciona con los Nano nuevos, los antiguos y la mayoría de los compatibles.

## 2b. Cargar en un ESP32

1. **Solo la primera vez:** pulse **Preparar placa** para instalar MicroPython en el ESP32. Si la placa no entra en modo de carga, mantenga **BOOT**, pulse y suelte **EN** (o **RST**) y suelte **BOOT**.
2. Escriba un programa para el ESP32. En muchas placas el LED integrado está en el **GPIO 2**: use `CONST LED = 2`.
3. Pulse **Cargar**. El programa se guarda en la placa como `main.py` y arranca enseguida.

## Si algo falla

| Mensaje | Qué hacer |
|---|---|
| «La placa no respondió» | Pruebe otro cable USB (algunos solo cargan, no transmiten datos) y vuelva a detectar |
| El puerto no aparece | Instale el controlador del chip USB de la placa (CH340 o CP2102) |
| «El programa no cabe en la memoria del Arduino» | El Uno tiene 2 KB para variables: use menos listas y textos |
| «The port is already open» | Cierre otras pestañas o programas que usen el puerto (por ejemplo el Monitor Serie del IDE) |

## Reto

Cargue el botón de la [lección P8](p08-boton-y-led.md) en su placa: conecte un pulsador entre el pin 2 y GND, y un LED con su resistencia de 220 Ω en el pin 13. El panel **Circuito** del editor tiene la tabla de conexiones.

---

**Anterior:** [Leer un sensor](p09-sensor-analogico.md) · **Volver al [índice](../README.md)**
