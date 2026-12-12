# P10 · From the virtual board to the real one

**Level:** intermediate · **Time:** 20 minutes · **You need:** the editor in **Chrome or Edge** on a computer, a USB cable and a board: Arduino Uno, Nano or Pro Mini (clones too) or an ESP32

The same program that runs on the virtual board can go onto a real board, **without installing the Arduino IDE**. The editor translates it, prepares it and writes it over USB.

## 1. Detect the board

1. Plug the board in over USB.
2. In the **Board** tab, click **Detect** and choose the port (usually called "USB Serial", "CH340", "CP2102" or similar).
3. The editor asks the board what it is. Two boxes appear:
   - **Chip**: for example `ATmega328P` or `ESP32-S3`.
   - **Module**: its memory and what is installed, for example `N16R8 · MicroPython` (16 MB of flash and 8 MB of PSRAM).
4. The **Target** switches to the detected board by itself.

## 2a. Upload to an Arduino Uno, Nano or Pro Mini

1. Under **Model**, choose **Uno · Nano · Pro Mini 5 V** or **Pro Mini 3.3 V (8 MHz)**.
2. Write the program from [lesson P7](p07-led-on-the-board.md), the blinking LED.
3. Click **Upload** (**Real board** group). The Axom server compiles the program in C++ and the editor writes it to the board. It takes a few seconds.
4. When it says "Program uploaded", the board's LED (pin 13) blinks. The program stays even after you unplug it.

The editor tries both bootloader speeds (115200 and 57600) by itself, so it works with new Nanos, old ones and most clones.

## 2b. Upload to an ESP32

1. **First time only:** click **Prepare board** to install MicroPython on the ESP32. If the board does not enter upload mode, hold **BOOT**, press and release **EN** (or **RST**), then release **BOOT**.
2. Write a program for the ESP32. On many boards the built-in LED is on **GPIO 2**: use `CONST LED = 2`.
3. Click **Upload**. The program is saved on the board as `main.py` and starts right away.

## If something goes wrong

| Message | What to do |
|---|---|
| "The board did not answer" | Try another USB cable (some only charge and carry no data) and detect again |
| The port does not appear | Install the driver for the board's USB chip (CH340 or CP2102) |
| "The program does not fit in the Arduino's memory" | The Uno has 2 KB for variables: use fewer lists and texts |
| "The port is already open" | Close other tabs or programs using the port (for example the IDE's Serial Monitor) |

## Challenge

Upload the button from [lesson P8](p08-button-and-led.md) to your board: wire a push button between pin 2 and GND, and an LED with its 220 Ω resistor on pin 13. The editor's **Circuit** panel has the wiring table.

---

**Previous:** [Reading a sensor](p09-analog-sensor.md) · **Back to the [index](../README.md)**
