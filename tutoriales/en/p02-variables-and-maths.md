# P2 · Variables and maths

**Level:** beginner · **Time:** 20 minutes · **You need:** just the editor

A **variable** holds a value that can change. With variables, the program does a calculation once and reuses the result.

```basic
LET price = 120
LET amount = 3
LET cost = price * amount
PRINT "To pay: " + cost
LET temperature = 23.6
PRINT ROUND(temperature)
PRINT 17 / 5
PRINT 17 MOD 5
PRINT 17 / 5.0
```

## Try it

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/). In the **Program** tab, turn on the **Editor** and **Simulator** views.
2. Delete the program in the editor (Ctrl+A, then Delete) and type or paste the one above.
3. In the **Simulation** panel, click **Simulate program**. What `PRINT` writes appears below, line by line.
4. Click **▶ Replay line by line**: the running line lights up, so you can see the order the program works in.

## What happened

| Line | Result | Why |
|---|---|---|
| `PRINT "To pay: " + cost` | `To pay: 360` | `+` between a text and a number **joins** them |
| `PRINT ROUND(temperature)` | `24` | `ROUND` rounds to the nearest whole number |
| `PRINT 17 / 5` | `3` | between whole numbers, division drops the decimals |
| `PRINT 17 MOD 5` | `2` | `MOD` is the **remainder** of the division |
| `PRINT 17 / 5.0` | `3.4` | if a number has a point, the result has decimals |

**Remember:**

- Decimals are written **with a point**: `23.6`. The comma separates values.
- A variable is created with `LET` and changed later with `name = new value`, for example `amount = amount + 1`.
- Some words are reserved by the language: the instructions (`PRINT`, `WAIT`…) and words such as `TOTAL` or `EACH`, which lists use. If the editor says the name is reserved, choose another name.

## Challenge

1. Work out the area of a 12 × 7 rectangle and write it with a label: `Area: 84`.
2. Convert 100 °F to Celsius with `(f - 32) * 5 / 9.0` and round it to one decimal with `ROUND(x, 1)`.

---

**Previous:** [Your first program](p01-first-program.md) · **Back to the [index](../README.md)** · **Next:** [Decisions with IF](p03-decisions.md)
