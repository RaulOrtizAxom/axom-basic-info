# P7 · Un LED en la placa virtual

**Nivel:** principiante · **Tiempo:** 20 minutos · **Necesita:** solo el editor (la placa real es opcional)

Ahora el programa no solo escribe: **mueve un pin** de una placa. Empezamos con la placa virtual, un Arduino Uno dibujado que funciona en el navegador.

```basic
CONST LED = 13
PINMODE LED, OUTPUT
DO
    DIGITALWRITE LED, HIGH
    WAIT 500
    DIGITALWRITE LED, LOW
    WAIT 500
LOOP
```

## Pruébelo

1. En la pestaña **Placa**, en **Destino**, elija **Microcontrolador · Arduino Uno, Nano, Pro Mini**.
2. En la pestaña **Programa**, active las vistas **Editor** y **Placa**.
3. Borre el programa del editor y pegue el de arriba.
4. En la pestaña **Placa**, pulse **Ejecutar** (grupo **Placa virtual**). El LED del pin 13 se enciende y se apaga cada medio segundo.

## Qué pasó

- `CONST LED = 13` le da un nombre al pin 13. Si mañana conecta el LED en otro pin, cambia un solo número.
- `PINMODE LED, OUTPUT` configura el pin como **salida**: la placa pone voltaje en él.
- `DIGITALWRITE LED, HIGH` enciende (5 V) y `LOW` apaga (0 V).
- `WAIT 500` espera 500 milisegundos, medio segundo.
- `DO … LOOP` repite para siempre. En una placa, **cada ciclo debe tener un `WAIT`**.

Debajo de la placa, el panel **Circuito** dice qué componentes hacen falta y cómo conectarlos: un LED y una resistencia de 220 Ω entre el pin 13 y GND.

## Reto

1. Haga que el LED parpadee más rápido: 100 ms encendido y 100 ms apagado.
2. Agregue un segundo LED en el pin 12 que se encienda cuando el primero se apaga.
3. Arme un semáforo con tres LED (pines 11, 12 y 13). En **Archivo → Ejemplo** hay uno para comparar.

---

**Anterior:** [Procedimientos con SUB](p06-procedimientos.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Un botón que enciende el LED](p08-boton-y-led.md)
