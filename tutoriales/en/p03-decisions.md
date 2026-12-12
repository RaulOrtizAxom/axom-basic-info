# P3 · Decisions with IF

**Level:** beginner · **Time:** 20 minutes · **You need:** just the editor

Until now the program always did the same thing. With `IF` it **decides**: it does one thing if a condition is true and another if it is not.

```basic
LET grade = 7
IF grade >= 6 THEN
    PRINT "Passed"
ELSE
    PRINT "Review the topic"
END IF
IF grade >= 6 AND grade < 9 THEN
    PRINT "Good"
END IF
IF grade = 10 OR grade = 9 THEN
    PRINT "Excellent"
END IF
```

## Try it

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/). In the **Program** tab, turn on the **Editor** and **Simulator** views.
2. Delete the program in the editor (Ctrl+A, then Delete) and type or paste the one above.
3. In the **Simulation** panel, click **Simulate program**. What `PRINT` writes appears below, line by line.
4. Click **▶ Replay line by line**: the running line lights up, so you can see the order the program works in.

## What happened

- `IF grade >= 6 THEN` asks: is the grade greater than or equal to 6? It is 7, so the lines inside run and the part after `ELSE` is skipped.
- `END IF` closes the decision. Everything between `IF` and `END IF` is indented so it reads better.
- `AND` needs **both** conditions to be true. `OR` is happy with **one**.

With `grade = 7` the output is `Passed` and `Good`. "Excellent" does not appear because 7 is neither 9 nor 10.

| Comparison | Means |
|---|---|
| `=` | equal |
| `<>` | not equal |
| `<` `>` | less than, greater than |
| `<=` `>=` | less or equal, greater or equal |

## Try other values

Change the first line to `LET grade = 4`, then to `9`, and simulate each time. Before you click, **predict** what will come out: it is the best way to learn to read programs.

## Challenge

Write a program with a `temperature` variable that says "Cold" below 15, "Pleasant" from 15 to 25, and "Hot" above 25.

---

**Previous:** [Variables and maths](p02-variables-and-maths.md) · **Back to the [index](../README.md)** · **Next:** [Repeating with DO](p04-repeating.md)
