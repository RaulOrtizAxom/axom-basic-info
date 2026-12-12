# P9 · Leer un sensor

**Nivel:** intermedio · **Tiempo:** 25 minutos · **Necesita:** solo el editor

Un botón solo dice sí o no. Un **sensor analógico** (un potenciómetro, una LDR de luz, un sensor de temperatura) da un número. `ANALOGREAD` lo lee: de 0 a 1023 en Arduino.

```basic
CONST SENSOR = 14
CONST LED = 13
PINMODE LED, OUTPUT
LET valor = 0
LET porcentaje = 0
DO
    valor = ANALOGREAD(SENSOR)
    porcentaje = SCALE(valor, 0, 1023, 0, 100)
    PRINT porcentaje
    IF porcentaje > 50 THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    WAIT 500
LOOP
```

## Pruébelo

1. Con el destino **Arduino Uno** y las vistas **Editor**, **Simulador** y **Placa**, pegue el programa y pulse **Ejecutar**.
2. En la placa virtual, el pin A0 (que en Axom BASIC es el **14**) funciona como un potenciómetro: **muévalo con el ratón**.
3. Mire cómo cambia el porcentaje y cómo el LED se enciende por encima del 50 %.

## Qué pasó

- `ANALOGREAD(SENSOR)` da un número de 0 a 1023 según el voltaje del pin (0 V a 5 V).
- `SCALE(valor, 0, 1023, 0, 100)` pasa ese número a un rango más cómodo, de 0 a 100. Es como `map()` de Arduino.
- Las variables `valor` y `porcentaje` se crean con `LET` **antes** del `DO`; dentro del ciclo solo se actualizan.

En el ESP32 la lectura va de 0 a 4095 y los pines analógicos son los GPIO 32 a 39.

## Reto

1. Haga una alarma: si el porcentaje pasa de 80, el LED parpadea rápido.
2. Use `EVERY 1000 … END EVERY` para escribir el porcentaje una vez por segundo sin frenar el resto del programa (vea el [glosario](../../GLOSARIO.md#español)).

---

**Anterior:** [Un botón que enciende el LED](p08-boton-y-led.md) · **Volver al [índice](../README.md)** · **Siguiente:** [De la placa virtual a la real](p10-placa-real.md)
