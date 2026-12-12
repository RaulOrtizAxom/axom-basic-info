# P4 · Repeating with DO

**Level:** beginner · **Time:** 20 minutes · **You need:** just the editor

Computers are good at repeating. Instead of writing the same thing ten times, you use a **loop**: `DO … LOOP` repeats the lines inside it.

```basic
LET n = 1
DO WHILE n <= 5
    PRINT n
    n = n + 1
LOOP
LET table = 3
LET i = 1
DO UNTIL i > 10
    PRINT table + " x " + i + " = " + table * i
    i = i + 1
LOOP
```

## Try it

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/). In the **Program** tab, turn on the **Editor** and **Simulator** views.
2. Delete the program in the editor (Ctrl+A, then Delete) and type or paste the one above.
3. In the **Simulation** panel, click **Simulate program**. What `PRINT` writes appears below, line by line.
4. Click **▶ Replay line by line**: the running line lights up, so you can see the order the program works in.

## What happened

- `DO WHILE n <= 5` means "repeat **while** n is less than or equal to 5". Each round writes `n` and adds 1 to it. When `n` reaches 6, the loop ends.
- `DO UNTIL i > 10` is the opposite: "repeat **until** i is greater than 10". The result is the 3 times table.
- The line `n = n + 1` is key: without it, `n` never changes and the loop never ends.

| Loop | Repeats… |
|---|---|
| `DO WHILE condition … LOOP` | while the condition is true |
| `DO UNTIL condition … LOOP` | until the condition is true |
| `DO … LOOP` | forever (used on boards, with a `WAIT` inside) |
| `EXIT DO` | leaves the loop right there |

## Challenge

1. Change the table to show the 7 times table.
2. Add up the numbers from 1 to 100 with a loop and write the result (it should be `5050`).
3. Write only the even numbers from 2 to 20. Hint: `IF n MOD 2 = 0 THEN`.

---

**Previous:** [Decisions with IF](p03-decisions.md) · **Back to the [index](../README.md)** · **Next:** [Texts and lists](p05-texts-and-lists.md)
