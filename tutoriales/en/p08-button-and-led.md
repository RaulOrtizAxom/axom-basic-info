# P8 · A button that lights the LED

**Level:** intermediate · **Time:** 20 minutes · **You need:** just the editor

A board can also **read**: with `DIGITALREAD` it knows whether a button is pressed. Here we join lesson P3 (decisions) and lesson P7 (pins).

```basic
CONST LED = 13
CONST BUTTON = 2
PINMODE LED, OUTPUT
PINMODE BUTTON, INPUT_PULLUP
DO
    IF DIGITALREAD(BUTTON) = LOW THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    WAIT 20
LOOP
```

## Try it

1. With the **Arduino Uno** target and the **Editor** and **Board** views, paste the program and click **Run**.
2. On the virtual board, **hold down the push button** on pin 2: the LED lights while you press it and goes off when you let go.
3. You can also schedule a press in the **Simulation** panel: under "GPIO 2 (BUTTON)", enter from which millisecond to which one the level changes, and click **Simulate program**.

## What happened

- `INPUT_PULLUP` sets the pin as an **input** with an internal resistor that keeps it `HIGH` when nobody touches it.
- The button connects the pin to GND, so **pressed reads `LOW`**. That is why the condition is `= LOW`.
- `WAIT 20` lets the loop breathe: 50 readings a second are plenty for a finger.

## Challenge

1. Reverse it: the LED is on, and it goes off while you press.
2. Count the presses with a variable and write them with `PRINT`. Hint: keep the button's previous value and count only when it goes from `HIGH` to `LOW`. The [glossary](../../GLOSARIO.md#english) has a solution.

---

**Previous:** [An LED on the virtual board](p07-led-on-the-board.md) · **Back to the [index](../README.md)** · **Next:** [Reading a sensor](p09-analog-sensor.md)
