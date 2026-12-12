# P5 · Texts and lists

**Level:** intermediate · **Time:** 25 minutes · **You need:** just the editor

A variable can hold a **text** (between quotes), and a **list** can hold many numbers in order.

```basic
LET name = "Ana"
PRINT "Hello, " + name
PRINT LENGTH(name)
PRINT UPPER(name)
LIST grades = [7, 9, 6, 10]
PRINT grades
PRINT SUM(grades)
PRINT MAX(grades)
ADD grades, 8
PRINT LENGTH(grades)
PRINT SORT(grades)
```

## Try it

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/). In the **Program** tab, turn on the **Editor** and **Simulator** views.
2. Delete the program in the editor (Ctrl+A, then Delete) and type or paste the one above.
3. In the **Simulation** panel, click **Simulate program**. What `PRINT` writes appears below, line by line.
4. Click **▶ Replay line by line**: the running line lights up, so you can see the order the program works in.

## What happened

**Texts:**

- `"Hello, " + name` joins two texts: `Hello, Ana`.
- `LENGTH(name)` counts the letters: `3`. `UPPER` turns it into capitals: `ANA`.

**Lists:**

- `LIST grades = [7, 9, 6, 10]` creates a list with four numbers. The first position is **1**.
- `SUM` adds them all (`32`), `MAX` gives the largest (`10`) and `MIN` the smallest.
- `ADD grades, 8` adds a number at the end: the list now has `5` items.
- `SORT(grades)` gives a new, sorted list: `[6, 7, 8, 9, 10]`.

Other useful functions: `ITEM(grades, 2)` gives the second item, `FIND(grades, 9)` tells where the 9 is, and `CONTAINS(grades, 5)` works as a condition in an `IF`.

## Challenge

1. Work out the **average** of the list: `SUM(grades) / LENGTH(grades)`. Why is it better to write `SUM(grades) / 5.0`?
2. Go through the list with a `DO WHILE` and `ITEM` to write each grade on its own line.

---

**Previous:** [Repeating with DO](p04-repeating.md) · **Back to the [index](../README.md)** · **Next:** [Procedures with SUB](p06-procedures.md)
