# P6 · Procedures with SUB

**Level:** intermediate · **Time:** 20 minutes · **You need:** just the editor

When a group of instructions is needed in several places, you give it a name. That is a **procedure**: you define it once with `SUB` and use it as often as you need with `CALL`.

```basic
LET times = 0
SUB greet
    times = times + 1
    PRINT "Hello number " + times
END SUB
CALL greet
CALL greet
CALL greet
```

## Try it

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/). In the **Program** tab, turn on the **Editor** and **Simulator** views.
2. Delete the program in the editor (Ctrl+A, then Delete) and type or paste the one above.
3. In the **Simulation** panel, click **Simulate program**. What `PRINT` writes appears below, line by line.
4. Click **▶ Replay line by line**: the running line lights up, so you can see the order the program works in.

## What happened

- The instructions of the procedure are between `SUB greet` and `END SUB`. Defining it **does not run it**: it is only stored.
- Each `CALL greet` runs it once. The `times` variable is the same in the whole program, so it counts 1, 2, 3.
- A `SUB` goes at the main level of the program, not inside an `IF` or a `DO`.

In the **Program** tab, the **Section** group has **Program** and **Procedures**: **Procedures** shows and orders them when the program grows.

## Challenge

Write a `SUB line` that draws `----------` and use it to frame a title:

```
----------
MY PROGRAM
----------
```

---

**Previous:** [Texts and lists](p05-texts-and-lists.md) · **Back to the [index](../README.md)** · **Next:** [An LED on the virtual board](p07-led-on-the-board.md)
