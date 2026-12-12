# P2 · Variables y cuentas

**Nivel:** principiante · **Tiempo:** 20 minutos · **Necesita:** solo el editor

Una **variable** guarda un valor que puede cambiar. Con variables, el programa hace cuentas una sola vez y reutiliza el resultado.

```basic
LET precio = 120
LET cantidad = 3
LET pago = precio * cantidad
PRINT "A pagar: " + pago
LET temperatura = 23.6
PRINT ROUND(temperatura)
PRINT 17 / 5
PRINT 17 MOD 5
PRINT 17 / 5.0
```

## Pruébelo

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/). En la pestaña **Programa**, active las vistas **Editor** y **Simulador**.
2. Borre el programa que haya en el editor (Ctrl+A y Supr) y escriba o pegue el de arriba.
3. En el panel **Simulación**, pulse **Simular programa**. Lo que escribe `PRINT` aparece abajo, línea por línea.
4. Pulse **▶ Reproducir línea a línea**: la línea que se ejecuta se ilumina, así se ve en qué orden trabaja el programa.

## Qué pasó

| Línea | Resultado | Por qué |
|---|---|---|
| `PRINT "A pagar: " + pago` | `A pagar: 360` | `+` entre un texto y un número **une** los dos |
| `PRINT ROUND(temperatura)` | `24` | `ROUND` redondea al entero más cercano |
| `PRINT 17 / 5` | `3` | entre enteros, la división quita los decimales |
| `PRINT 17 MOD 5` | `2` | `MOD` es el **resto** de la división |
| `PRINT 17 / 5.0` | `3.4` | si un número tiene punto, el resultado es decimal |

**Para recordar:**

- Los decimales se escriben **con punto**: `23.6`, no `23,6`. La coma separa datos.
- Una variable se crea con `LET` y después se cambia con `nombre = nuevo valor`, por ejemplo `cantidad = cantidad + 1`.
- Algunas palabras están reservadas por el lenguaje: las órdenes (`PRINT`, `WAIT`…) y palabras como `TOTAL` o `EACH`, que usan las listas. Si el editor dice «El nombre está reservado», elija otro nombre.

## Reto

1. Calcule el área de un rectángulo de 12 × 7 y escríbala con un texto: `Área: 84`.
2. Convierta 100 °F a grados Celsius con `(f - 32) * 5 / 9.0` y redondee a un decimal con `ROUND(x, 1)`.

---

**Anterior:** [Su primer programa](p01-primer-programa.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Decisiones con IF](p03-decisiones.md)
