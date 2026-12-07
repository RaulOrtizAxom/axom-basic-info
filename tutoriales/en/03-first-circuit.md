# 3 · First circuit: light an LED

**Level:** beginner · **Time:** 25 minutes · **You need:** lessons 1 and 2

On the **circuit table** you build circuits by dragging parts from one dot to another, as on a breadboard. The editor works out voltages and currents while you build.

## The table

In the **Electronics** tab, click **Build circuits**.

- On the left are the **tools**: Select, Measure, and the parts (wire, battery, resistor, LED, switch, push button, potentiometer, capacitor and buzzer).
- In the middle is the **table** with its dots.
- On the right are the **multimeter**, the properties of the chosen part and the example's guide.

> **Golden rule:** parts that touch the same dot are connected. A wire also connects any end that lies on it.

## Build it yourself

1. Pick **Battery** and drag from one dot to another, top to bottom. The **+** marks the positive terminal.
2. Pick **Wire** and join the battery's + to a dot further right.
3. Pick **Resistor** and drag it down from the end of the wire.
4. Pick **LED** and carry on from the end of the resistor. The LED's **+** (anode) points towards the battery's +.
5. Close the circuit with a **wire** back to the battery's −.

The LED lights up. Tap the resistor with **Select** to change its value (for example `470`), or use **Flip** and **Remove**.

You can also load it ready-made: **Examples → LED with a resistor**.

## Measure

1. Pick **Measure**.
2. Tap the dot for the **red probe**, then the dot for the **black probe**.
3. The multimeter shows the voltage between the two dots.

![Finished circuit: 9 V battery, 470 Ω resistor and red LED; the multimeter reads 2.07 V across the LED](../../imagenes/tutoriales/en-medir.png)

With 9 V and 470 Ω the LED sits at **2.07 V** and **14.7 mA** flows. The resistor takes the rest: 6.93 V. Add them up: 2.07 + 6.93 = 9 V, the battery voltage.

## What happens without a resistor?

Load **Examples → LED without a resistor**. Too much current flows and the LED **burns out**: the editor marks it and shows a warning.

![An LED wired straight to the 9 V battery burns out and a warning appears](../../imagenes/tutoriales/en-led-quemado.png)

To fix it, add a 470 Ω resistor and click **Repair**. In the editor the LED is repaired; in real life you would have to replace it, so it is better to burn it here.

**Previous:** [2 · Ohm's law](02-ohms-law.md) · **Next:** [4 · Series and parallel](04-series-and-parallel.md)
