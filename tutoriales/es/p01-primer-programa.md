# P1 · Su primer programa

**Nivel:** principiante · **Tiempo:** 15 minutos · **Necesita:** solo el editor

Un programa es una lista de órdenes que la computadora (o la placa) cumple **de arriba abajo, una por una**. En Axom BASIC cada orden ocupa una línea y se escribe en palabras sencillas en inglés: `PRINT` significa «escribir», `LET` significa «que sea».

```basic
PRINT "Hola, Axom"
LET a = 7
LET b = 5
PRINT a + b
PRINT a * b
```

## Pruébelo

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/). En la pestaña **Programa**, active las vistas **Editor** y **Simulador**.
2. Borre el programa que haya en el editor (Ctrl+A y Supr) y escriba o pegue el de arriba.
3. En el panel **Simulación**, pulse **Simular programa**. Lo que escribe `PRINT` aparece abajo, línea por línea.
4. Pulse **▶ Reproducir línea a línea**: la línea que se ejecuta se ilumina, así se ve en qué orden trabaja el programa.

## Qué pasó

- `PRINT "Hola, Axom"` escribe el texto que va **entre comillas**, tal cual.
- `LET a = 7` guarda el número 7 con el nombre `a`. A eso se le llama **variable**: una cajita con nombre que guarda un valor.
- `PRINT a + b` no escribe «a + b»: **hace la cuenta** y escribe `12`. Sin comillas, el editor calcula.

La salida debe ser:

```
Hola, Axom
12
35
```

## Mire la traducción

Active también la vista **Traducción**. A la derecha aparece el mismo programa en **C para ESP32**, el lenguaje que usan los profesionales. Haga clic en una línea de su programa: se ilumina la línea que le corresponde en C. Cada orden de Axom BASIC es una idea que existe en todos los lenguajes.

## Reto

1. Agregue `PRINT a - b` y `PRINT a / b`. ¿Por qué `7 / 5` da `1`? (Pista: la lección siguiente lo explica.)
2. Escriba un programa que muestre su nombre y su edad dentro de 10 años.

---

**Volver al [índice](../README.md)** · **Siguiente:** [Variables y cuentas](p02-variables-y-cuentas.md)
