# 5 · Voltage divider and potentiometer

**Level:** intermediate · **Time:** 20 minutes · **You need:** lessons 3 and 4

Two resistors in series share the battery's voltage. At the point between them you get a lower voltage. This is how Arduino and ESP32 boards read many sensors.

## Two equal resistors

Load **Examples → Voltage divider**. The multimeter probes are already in place.

![Voltage divider: two 10 kΩ resistors on 9 V; the multimeter reads 4.5 V at the middle point](../../imagenes/tutoriales/en-divisor.png)

With two 10 kΩ resistors and 9 V, the middle point sits at **4.5 V**: half.

The formula is:

> V out = V battery × R bottom ÷ (R top + R bottom)

Change the bottom resistor to `20k` and check: 9 × 20 ÷ (10 + 20) = **6 V**.

## The potentiometer

A potentiometer is a resistor with a knob. Load **Examples → Potentiometer and brightness**, tap the potentiometer and move its **Turn** slider: the LED's brightness changes because the resistance, and with it the current, changes.

## Challenge

With a 9 V battery, choose two resistors that give about **3.3 V**, the voltage an ESP32 runs on. Hint: try 10 kΩ on top and 5.6 kΩ at the bottom, and measure.

**Previous:** [4 · Series and parallel](04-series-and-parallel.md) · **Next:** [6 · Switches, buzzer and capacitor](06-switches-and-capacitor.md)
