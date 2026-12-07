# 9 · NPN and PNP transistors

**Level:** advanced · **Time:** 25 minutes · **Needs:** lesson 8

## A switch driven by a small current

A transistor has three legs: **collector (C)**, **base (B)** and **emitter (E)**. A **small** current into the base lets a **large** current flow from collector to emitter.

In this editor the transistor amplifies about 100 times (β = 100).

## NPN

Load **Examples → NPN transistor as a switch** and hold down the push button.

![NPN transistor with the button held: Ib 834 µA, Ic 14.3 mA and the LED on](../../imagenes/tutoriales/en-transistor-npn.png)

Tap the transistor:

- **Ib** ≈ 0.8 mA goes into the base.
- **Ic** ≈ 14 mA flows through the LED.
- The state is **saturated**: the transistor is fully on, like a closed switch.

Release the button and the state becomes **cut off**; the LED goes out.

> The three states: **cut off** (off), **active** (amplifying: Ic = β × Ib) and **saturated** (fully on).

## PNP

A PNP works the other way round: the emitter goes towards **+** and it conducts when the base is **lower** than the emitter.

Load **Examples → PNP transistor** and hold down the push button.

![PNP transistor with the button held and the LED on](../../imagenes/tutoriales/en-transistor-pnp.png)

The 47 kΩ resistor between the base and + keeps the transistor **off** while you are not pressing. Without it the base would be left floating and the transistor could switch on by itself.

## Build one yourself

In the palette, **Semiconductors** group, pick **NPN** and drag it: it takes three dots and shows the letters C, B and E. **Flip** moves the base to the other side.

> Careful: with no base resistor the transistor burns out. Try 1 Ω and you will see the warning.

## Challenge

In the NPN example, change the base resistor to 100 kΩ. What state does the transistor show? Why is the LED dimmer?

<details><summary>Answer</summary>

Ib drops to about 80 µA, the transistor is **active** and lets only about 8 mA through (100 × Ib).

</details>

**Previous:** [8 · Diode and zener](08-diode-and-zener.md) · **Next:** [10 · Sensors and RGB LED](10-sensors-and-rgb-led.md)
