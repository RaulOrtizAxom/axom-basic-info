# P7 · An LED on the virtual board

**Level:** beginner · **Time:** 20 minutes · **You need:** just the editor (a real board is optional)

Now the program does more than write: it **moves a pin** on a board. We start with the virtual board, a drawn Arduino Uno that works in the browser.

```basic
CONST LED = 13
PINMODE LED, OUTPUT
DO
    DIGITALWRITE LED, HIGH
    WAIT 500
    DIGITALWRITE LED, LOW
    WAIT 500
LOOP
```

## Try it

1. In the **Board** tab, under **Target**, choose **Microcontroller · Arduino Uno, Nano, Pro Mini**.
2. In the **Program** tab, turn on the **Editor** and **Board** views.
3. Delete the program in the editor and paste the one above.
4. In the **Board** tab, click **Run** (**Virtual board** group). The LED on pin 13 turns on and off every half second.

## What happened

- `CONST LED = 13` gives pin 13 a name. If you wire the LED to another pin tomorrow, you change a single number.
- `PINMODE LED, OUTPUT` sets the pin as an **output**: the board puts a voltage on it.
- `DIGITALWRITE LED, HIGH` turns it on (5 V) and `LOW` turns it off (0 V).
- `WAIT 500` waits 500 milliseconds, half a second.
- `DO … LOOP` repeats forever. On a board, **every loop needs a `WAIT`**.

Below the board, the **Circuit** panel lists the parts you need and how to wire them: an LED and a 220 Ω resistor between pin 13 and GND.

## Challenge

1. Make the LED blink faster: 100 ms on and 100 ms off.
2. Add a second LED on pin 12 that turns on when the first one turns off.
3. Build a traffic light with three LEDs (pins 11, 12 and 13). **File → Example** has one to compare with.

---

**Previous:** [Procedures with SUB](p06-procedures.md) · **Back to the [index](../README.md)** · **Next:** [A button that lights the LED](p08-button-and-led.md)
