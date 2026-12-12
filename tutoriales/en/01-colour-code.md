# 1 · Resistor colour code

**Level:** beginner · **Time:** 15 minutes · **You need:** just the editor

A resistor is too small to print a number on. That is why its value is painted as **colour bands**. In this lesson you will learn to read them and to write them.

![Colour code activity: a yellow, violet, red and gold resistor worth 4.7 kΩ](../../imagenes/tutoriales/en-codigo-colores.png)

## Open the activity

1. Open the editor at [axombasic.com/editor](https://axombasic.com/editor/) and go to the **Electronics** tab.
2. In the **Practice** group, click **Colour code**.

## Each colour is a number

| Colour | Number | Colour | Number |
|---|---|---|---|
| Black | 0 | Green | 5 |
| Brown | 1 | Blue | 6 |
| Red | 2 | Violet | 7 |
| Orange | 3 | Grey | 8 |
| Yellow | 4 | White | 9 |

On a **4-band** resistor:

- the **1st and 2nd bands** are the two digits;
- the **3rd band** is the **multiplier** (how many zeros to add);
- the **4th band**, set apart from the others, is the **tolerance**: gold = ±5 %, silver = ±10 %.

**Example:** yellow (4), violet (7), red (×100) → 47 × 100 = **4,700 Ω = 4.7 kΩ**, gold ±5 %.

## Try it

1. Tap the colours of each band and watch the value and the sum under the resistor change.
2. Type a value in **From value to colours**, for example `220`, `2k2` or `1M`, and click **Show colours**. The editor paints the matching bands.
3. Switch to **5 bands**: precision resistors have three digits before the multiplier. `2k2` with 5 bands is red, red, black, brown (and brown for ±1 %).

## Practise

Under **Practice**, click **Start**. The editor shows a random resistor and four answers. Each right answer scores a point.

## Remember

- Read from the end opposite the tolerance band (the gold or silver one).
- `k` means thousand (4.7 kΩ = 4,700 Ω) and `M` means million.
- Very common values in projects: 220 Ω, 330 Ω, 1 kΩ, 10 kΩ.

**Next:** [2 · Ohm's law](02-ohms-law.md)
