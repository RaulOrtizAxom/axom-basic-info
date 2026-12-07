# 10 · Sensores (LDR y NTC) y LED RGB

**Nivel:** avanzado · **Tiempo:** 25 minutos · **Necesita:** las lecciones 5 y 9

## Resistencias que cambian solas

Algunas resistencias cambian su valor con el ambiente. Están en el grupo **Resistencias** de la paleta:

- **LDR:** baja su resistencia con la **luz** (de 1 MΩ a oscuras a unos 200 Ω a plena luz).
- **NTC:** baja su resistencia con el **calor** (su valor se indica a 25 °C).

Puestas en un **divisor de voltaje** (lección 5) junto a un **transistor** (lección 9), sirven para que un circuito reaccione solo.

## Luz nocturna con LDR

Cargue **Ejemplos → Luz nocturna con LDR**. Seleccione la LDR y mueva el control **Luz**.

![Luz nocturna: la LDR con 10 % de luz vale 427 kΩ y el LED se enciende](../../imagenes/tutoriales/es-ldr.png)

- Con mucha luz, la LDR vale poco, la base del transistor queda baja y el LED se **apaga**.
- A oscuras, la LDR vale mucho, la base sube y el LED se **enciende** (unos 12 mA).

## Ventilador automático con NTC

Cargue **Ejemplos → Ventilador automático con NTC**. Seleccione la NTC y suba la **Temperatura**.

![Ventilador: con la NTC caliente el transistor conduce y el motor gira](../../imagenes/tutoriales/es-ntc-motor.png)

- A 25 °C el motor está quieto.
- Hacia 45 °C empieza a girar despacio (el transistor está **activo**).
- Con más calor gira rápido (el transistor está **saturado**).

El **diodo** junto al motor lo protege: al apagarse, el motor produce un pico de voltaje que el diodo descarga.

## LED RGB: mezclar colores

Un LED RGB son tres LED (rojo, verde y azul) en una sola cápsula, con una pata común (−).

Cargue **Ejemplos → LED RGB: mezclar colores** y toque los interruptores.

![LED RGB con los tres colores encendidos: se ve blanco](../../imagenes/tutoriales/es-rgb.png)

| Encendidos | Color |
|---|---|
| rojo + verde | amarillo |
| rojo + azul | magenta |
| verde + azul | cian |
| los tres | blanco |

Cada color lleva **su propia resistencia**: el rojo necesita menos voltaje (2 V) que el verde y el azul (3 V).

## Reto

En la luz nocturna, ¿qué pasa si cambia la resistencia de 47 kΩ por una de 4,7 kΩ? ¿Hace falta más o menos oscuridad para que se encienda el LED?

<details><summary>Respuesta</summary>

Hace falta **más oscuridad**: la resistencia de arriba vale menos, así que la LDR tiene que valer mucho más para subir la base.

</details>

## Lo que sigue

Ya conoce los componentes de los kits de electrónica. En la pestaña **Placa**, estos mismos sensores, transistores y LED se conectan a un Arduino o ESP32 y se controlan con un programa.

**Anterior:** [9 · Transistores](09-transistores.md) · **Volver al [índice](../README.md)**
