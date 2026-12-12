# P9 · Reading a sensor

**Level:** intermediate · **Time:** 25 minutes · **You need:** just the editor

A button only says yes or no. An **analog sensor** (a potentiometer, a light-dependent LDR, a temperature sensor) gives a number. `ANALOGREAD` reads it: from 0 to 1023 on an Arduino.

```basic
CONST SENSOR = 14
CONST LED = 13
PINMODE LED, OUTPUT
LET reading = 0
LET percent = 0
DO
    reading = ANALOGREAD(SENSOR)
    percent = SCALE(reading, 0, 1023, 0, 100)
    PRINT percent
    IF percent > 50 THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    WAIT 500
LOOP
```

## Try it

1. With the **Arduino Uno** target and the **Editor**, **Simulator** and **Board** views, paste the program and click **Run**.
2. On the virtual board, pin A0 (which is **14** in Axom BASIC) works as a potentiometer: **move it with the mouse**.
3. Watch the percentage change and the LED turn on above 50 %.

## What happened

- `ANALOGREAD(SENSOR)` gives a number from 0 to 1023 depending on the pin's voltage (0 V to 5 V).
- `SCALE(reading, 0, 1023, 0, 100)` moves that number to a handier range, 0 to 100. It is like Arduino's `map()`.
- The `reading` and `percent` variables are created with `LET` **before** the `DO`; inside the loop they are only updated.

On the ESP32 the reading goes from 0 to 4095 and the analog pins are GPIO 32 to 39.

## Challenge

1. Make an alarm: if the percentage goes above 80, the LED blinks fast.
2. Use `EVERY 1000 … END EVERY` to write the percentage once a second without slowing the rest of the program (see the [glossary](../../GLOSARIO.md#english)).

---

**Previous:** [A button that lights the LED](p08-button-and-led.md) · **Back to the [index](../README.md)** · **Next:** [From the virtual board to the real one](p10-real-board.md)
