# P1 · Your first program

**Level:** beginner · **Time:** 15 minutes · **You need:** just the editor

A program is a list of instructions that the computer (or the board) carries out **from top to bottom, one at a time**. In Axom BASIC each instruction takes one line and uses plain English words: `PRINT` means "write", `LET` means "let it be".

```basic
PRINT "Hello, Axom"
LET a = 7
LET b = 5
PRINT a + b
PRINT a * b
```

## Try it

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/). In the **Program** tab, turn on the **Editor** and **Simulator** views.
2. Delete the program in the editor (Ctrl+A, then Delete) and type or paste the one above.
3. In the **Simulation** panel, click **Simulate program**. What `PRINT` writes appears below, line by line.
4. Click **▶ Replay line by line**: the running line lights up, so you can see the order the program works in.

## What happened

- `PRINT "Hello, Axom"` writes the text **between quotes** exactly as it is.
- `LET a = 7` stores the number 7 under the name `a`. That is a **variable**: a labelled box that holds a value.
- `PRINT a + b` does not write "a + b": it **does the maths** and writes `12`. Without quotes, the editor calculates.

The output should be:

```
Hello, Axom
12
35
```

## Look at the translation

Also turn on the **Translation** view. On the right you see the same program in **C for the ESP32**, the language professionals use. Click a line of your program: the matching line in C lights up. Every Axom BASIC instruction is an idea that exists in every language.

## Challenge

1. Add `PRINT a - b` and `PRINT a / b`. Why does `7 / 5` give `1`? (Hint: the next lesson explains it.)
2. Write a program that shows your name and your age in 10 years.

---

**Back to the [index](../README.md)** · **Next:** [Variables and maths](p02-variables-and-maths.md)
