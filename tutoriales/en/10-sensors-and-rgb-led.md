# 10 · Sensors (LDR and NTC) and RGB LED

**Level:** advanced · **Time:** 25 minutes · **Needs:** lessons 5 and 9

## Resistors that change by themselves

Some resistors change their value with their surroundings. They are in the **Resistors** group of the palette:

- **LDR:** its resistance drops with **light** (from 1 MΩ in the dark to about 200 Ω in full light).
- **NTC:** its resistance drops with **heat** (its value is given at 25 °C).

Placed in a **voltage divider** (lesson 5) with a **transistor** (lesson 9), they let a circuit react on its own.

## Night light with an LDR

Load **Examples → Night light with an LDR**. Select the LDR and move the **Light** slider.

![Night light: at 10 % light the LDR is 427 kΩ and the LED is on](../../imagenes/tutoriales/en-ldr.png)

- In bright light the LDR is low, the transistor's base stays low and the LED is **off**.
- In the dark the LDR is high, the base rises and the LED **lights** (about 12 mA).

## Automatic fan with an NTC

Load **Examples → Automatic fan with an NTC**. Select the NTC and raise the **Temperature**.

![Fan: with the NTC hot the transistor conducts and the motor turns](../../imagenes/tutoriales/en-ntc-motor.png)

- At 25 °C the motor is still.
- Around 45 °C it starts turning slowly (the transistor is **active**).
- With more heat it turns fast (the transistor is **saturated**).

The **diode** next to the motor protects it: when it switches off, the motor produces a voltage spike that the diode drains.

## RGB LED: mixing colours

An RGB LED is three LEDs (red, green and blue) in one package, with one common leg (−).

Load **Examples → RGB LED: mixing colours** and tap the switches.

![RGB LED with all three colours on: it looks white](../../imagenes/tutoriales/en-rgb.png)

| On | Colour |
|---|---|
| red + green | yellow |
| red + blue | magenta |
| green + blue | cyan |
| all three | white |

Each colour has **its own resistor**: red needs less voltage (2 V) than green and blue (3 V).

## Challenge

In the night light, what happens if you change the 47 kΩ resistor to 4.7 kΩ? Does the LED need more or less darkness to light?

<details><summary>Answer</summary>

It needs **more darkness**: the top resistor is smaller, so the LDR has to be much larger to raise the base.

</details>

## What comes next

You now know the parts in an electronics kit. In the **Board** tab, these same sensors, transistors and LEDs connect to an Arduino or ESP32 and are controlled by a program.

**Previous:** [9 · Transistors](09-transistors.md) · **Back to the [index](../README.md)**
