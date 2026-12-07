# 2 · Ohm's law and the resistor for an LED

**Level:** beginner · **Time:** 20 minutes · **You need:** lesson 1

Voltage, current and resistance are tied together by one simple rule:

> **V = I × R** (voltage = current × resistance)

- **V**, voltage, in volts (V): the "push" of the battery.
- **I**, current, in amperes (A) or milliamperes (mA): how much electricity flows.
- **R**, resistance, in ohms (Ω): how much the flow is held back.

![Ohm's law activity: with 9 V and 20 mA the resistance is 450 Ω; on the right, the calculator for an LED resistor](../../imagenes/tutoriales/en-ley-ohm.png)

## The triangle

In the **Electronics** tab, click **Ohm's law**. Under **Solve for**, tap the letter you are looking for:

- **V** = I × R
- **I** = V ÷ R
- **R** = V ÷ I

**Example:** a 9 V battery and a current of 20 mA. What resistor is needed? R = 9 V ÷ 0.020 A = **450 Ω**. The editor also works out the **power** turned into heat: P = V × I = 180 mW.

## The resistor for an LED

An LED needs a resistor in series. Without one, too much current flows and it burns out. The sum subtracts the voltage that "stays" on the LED:

> R = (supply voltage − LED voltage) ÷ current

In **Resistor for an LED**, with a 5 V supply, a red LED (1.8 V) and 15 mA:

R = (5 V − 1.8 V) ÷ 15 mA = **213 Ω**

You cannot buy 213 Ω. The editor suggests the **next standard value**, 220 Ω, and works out the real current: 14.5 mA. Always round up so the current stays below the one you chose.

| LED colour | Approximate voltage |
|---|---|
| Red | 1.8 V |
| Yellow | 2.0 V |
| Green | 2.1 V |
| Blue or white | 3.0 V |

## Try it on the table

Click **Try it on the circuit table**. The editor builds the circuit with the battery, resistor and LED you calculated, ready to measure (lesson 3).

**Previous:** [1 · Colour code](01-colour-code.md) · **Next:** [3 · First circuit](03-first-circuit.md)
