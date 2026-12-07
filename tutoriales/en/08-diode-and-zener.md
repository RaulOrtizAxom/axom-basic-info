# 8 · Diode and zener

**Level:** intermediate · **Time:** 20 minutes · **Needs:** lesson 3

## The diode: a one-way street

A diode lets current through **only from the anode to the cathode**. The cathode is the side with the **stripe**.

Load **Examples → Diode: one way only**.

![Two branches: on top the diode faces the right way and the red LED is on; below it is reversed and the green LED is off](../../imagenes/tutoriales/en-diodo.png)

- On top the diode faces the right way: about 13 mA flows and the red LED lights.
- Below it is reversed: the current is 0 and the green LED stays off.

Select the lower diode and click **Flip**: now both light up.

> An LED is a diode too (that is why it has + and −). An ordinary diode is used for **protection**: if someone connects the battery backwards, no current flows.

## The zener: a voltage that stays put

A zener is connected **backwards** (stripe towards +) and holds a fixed voltage across its legs, for example 5.1 V.

Load **Examples → Zener that holds the voltage**.

![5.1 V zener with a 12 V battery; the multimeter reads 5.12 V](../../imagenes/tutoriales/en-zener.png)

1. With the 12 V battery, the multimeter reads about **5.1 V**.
2. Select the battery and change it to 9 V: it still reads about **5.1 V**.
3. Select the zener: you can pick other voltages (3.3 V, 5.1 V, 12 V…).

This gives a steady voltage for a 5 V board even as the battery runs down.

## Challenge

With the 5.1 V zener and the 12 V battery, the series resistor has to take up the difference. How many volts drop across it? Check with the multimeter.

<details><summary>Answer</summary>

12 − 5.1 ≈ **6.9 V**.

</details>

**Previous:** [7 · Capacitors and practice](07-capacitors-and-practice.md) · **Next:** [9 · Transistors](09-transistors.md)
