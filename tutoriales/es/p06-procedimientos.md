# P6 · Procedimientos con SUB

**Nivel:** intermedio · **Tiempo:** 20 minutos · **Necesita:** solo el editor

Cuando un grupo de órdenes se repite en varios lugares, se le pone un nombre. Eso es un **procedimiento**: se define una vez con `SUB` y se usa las veces que haga falta con `CALL`.

```basic
LET veces = 0
SUB saludar
    veces = veces + 1
    PRINT "Hola número " + veces
END SUB
CALL saludar
CALL saludar
CALL saludar
```

## Pruébelo

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/). En la pestaña **Programa**, active las vistas **Editor** y **Simulador**.
2. Borre el programa que haya en el editor (Ctrl+A y Supr) y escriba o pegue el de arriba.
3. En el panel **Simulación**, pulse **Simular programa**. Lo que escribe `PRINT` aparece abajo, línea por línea.
4. Pulse **▶ Reproducir línea a línea**: la línea que se ejecuta se ilumina, así se ve en qué orden trabaja el programa.

## Qué pasó

- Entre `SUB saludar` y `END SUB` están las órdenes del procedimiento. Al definirlo **no se ejecuta**: solo queda guardado.
- Cada `CALL saludar` lo ejecuta una vez. La variable `veces` es la misma en todo el programa, por eso cuenta 1, 2, 3.
- Los `SUB` se escriben en el nivel principal del programa, no dentro de un `IF` o un `DO`.

En la pestaña **Programa**, el grupo **Sección** tiene **Programa** y **Rutinas**: en **Rutinas** se ven y se ordenan los procedimientos cuando el programa crece.

## Reto

Escriba un `SUB linea` que dibuje `----------` y úselo para enmarcar un título:

```
----------
MI PROGRAMA
----------
```

---

**Anterior:** [Textos y listas](p05-textos-y-listas.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Un LED en la placa virtual](p07-led-en-la-placa.md)
