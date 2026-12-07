# 4 · Series and parallel circuits

**Level:** beginner · **Time:** 25 minutes · **You need:** lesson 3

There are two basic ways to connect several parts.

## In series: one single path

Load **Examples → Two LEDs in series**.

![Two LEDs in series, red and yellow, with a 220 Ω resistor and a 9 V battery](../../imagenes/tutoriales/en-serie.png)

- The **current is the same** along the whole path: 20.3 mA in the resistor and in both LEDs.
- The **voltages add up**: measure each LED with **Measure** (about 2.2 V and 2.4 V) and the resistor. The total is the battery's 9 V.
- If one part opens, **everything goes off**.

## In parallel: several paths

Load **Examples → Two LEDs in parallel**.

![Two LEDs in parallel, blue and green, each with its own 220 Ω resistor, powered from 5 V](../../imagenes/tutoriales/en-paralelo.png)

- Each branch has **the same voltage**: the battery's 5 V.
- Each branch carries **its own current**: the blue LED, which needs more voltage, gets 8.4 mA; the green one, 12.2 mA.
- The battery delivers the **sum**: about 20.5 mA.
- Open one branch's **switch** by tapping it: the other stays lit. That is how the lights in a house are wired.

> Each LED in parallel needs **its own resistor**. If two LEDs share one, the LED that needs less voltage takes almost all the current.

## Challenge

Build three LEDs in parallel on 5 V, each with its own resistor, and use lesson 2 to work out which resistor gives about 15 mA to each one.

**Previous:** [3 · First circuit](03-first-circuit.md) · **Next:** [5 · Voltage divider](05-voltage-divider.md)
