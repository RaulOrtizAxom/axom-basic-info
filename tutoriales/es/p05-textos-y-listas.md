# P5 · Textos y listas

**Nivel:** intermedio · **Tiempo:** 25 minutos · **Necesita:** solo el editor

Una variable puede guardar un **texto** (entre comillas) y una **lista** puede guardar muchos números en orden.

```basic
LET nombre = "Ana"
PRINT "Hola, " + nombre
PRINT LENGTH(nombre)
PRINT UPPER(nombre)
LIST notas = [7, 9, 6, 10]
PRINT notas
PRINT SUM(notas)
PRINT MAX(notas)
ADD notas, 8
PRINT LENGTH(notas)
PRINT SORT(notas)
```

## Pruébelo

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/). En la pestaña **Programa**, active las vistas **Editor** y **Simulador**.
2. Borre el programa que haya en el editor (Ctrl+A y Supr) y escriba o pegue el de arriba.
3. En el panel **Simulación**, pulse **Simular programa**. Lo que escribe `PRINT` aparece abajo, línea por línea.
4. Pulse **▶ Reproducir línea a línea**: la línea que se ejecuta se ilumina, así se ve en qué orden trabaja el programa.

## Qué pasó

**Textos:**

- `"Hola, " + nombre` une dos textos: `Hola, Ana`.
- `LENGTH(nombre)` cuenta las letras: `3`. `UPPER` lo pasa a mayúsculas: `ANA`.

**Listas:**

- `LIST notas = [7, 9, 6, 10]` crea una lista con cuatro números. La primera posición es la **1**.
- `SUM` suma todos (`32`), `MAX` da el mayor (`10`) y `MIN` el menor.
- `ADD notas, 8` agrega un número al final: la lista pasa a tener `5` elementos.
- `SORT(notas)` da una lista nueva ordenada: `[6, 7, 8, 9, 10]`.

Otras funciones útiles: `ITEM(notas, 2)` da el segundo elemento, `FIND(notas, 9)` dice en qué posición está el 9, y `CONTAINS(notas, 5)` sirve como condición en un `IF`.

## Reto

1. Calcule el **promedio** de la lista: `SUM(notas) / LENGTH(notas)`. ¿Por qué conviene escribir `SUM(notas) / 5.0`?
2. Recorra la lista con un `DO WHILE` y `ITEM` para escribir cada nota en una línea.

---

**Anterior:** [Repetir con DO](p04-repetir.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Procedimientos con SUB](p06-procedimientos.md)
