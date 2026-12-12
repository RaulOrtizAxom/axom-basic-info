# P8 · Un botón que enciende el LED

**Nivel:** intermedio · **Tiempo:** 20 minutos · **Necesita:** solo el editor

Una placa también **lee**: con `DIGITALREAD` sabe si un botón está presionado. Juntamos lo de la lección P3 (decisiones) con lo de la P7 (pines).

```basic
CONST LED = 13
CONST BOTON = 2
PINMODE LED, OUTPUT
PINMODE BOTON, INPUT_PULLUP
DO
    IF DIGITALREAD(BOTON) = LOW THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    WAIT 20
LOOP
```

## Pruébelo

1. Con el destino **Arduino Uno** y las vistas **Editor** y **Placa**, pegue el programa y pulse **Ejecutar**.
2. En la placa virtual, **mantenga presionado el pulsador** del pin 2: el LED se enciende mientras lo presiona y se apaga al soltarlo.
3. En el panel **Simulación** también puede programar una pulsación: en «GPIO 2 (BOTON)», escriba desde qué milisegundo hasta cuál cambia de nivel y pulse **Simular programa**.

## Qué pasó

- `INPUT_PULLUP` configura el pin como **entrada** con una resistencia interna que lo deja en `HIGH` cuando nadie lo toca.
- El botón conecta el pin a GND, así que **presionado se lee `LOW`**. Por eso la condición es `= LOW`.
- `WAIT 20` deja que el ciclo respire: 50 lecturas por segundo son más que suficientes para un dedo.

## Reto

1. Invierta el comportamiento: el LED encendido, y se apaga al presionar.
2. Cuente las pulsaciones con una variable y escríbalas con `PRINT`. Pista: guarde el valor anterior del botón y cuente solo cuando pasa de `HIGH` a `LOW`. El [glosario](../../GLOSARIO.md#placa-virtual--botón-led-y-registro) tiene la solución.

---

**Anterior:** [Un LED en la placa virtual](p07-led-en-la-placa.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Leer un sensor](p09-sensor-analogico.md)
