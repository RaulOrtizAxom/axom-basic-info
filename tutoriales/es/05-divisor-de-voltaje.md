# 5 · Divisor de voltaje y potenciómetro

**Nivel:** intermedio · **Tiempo:** 20 minutos · **Necesita:** las lecciones 3 y 4

Dos resistencias en serie reparten el voltaje de la pila. En el punto del medio se obtiene un voltaje menor. Así leen muchos sensores las placas Arduino y ESP32.

## Dos resistencias iguales

Cargue **Ejemplos → Divisor de voltaje**. Las puntas del multímetro ya están puestas.

![Divisor de voltaje: dos resistencias de 10 kΩ con 9 V; el multímetro marca 4,5 V en el punto medio](../../imagenes/tutoriales/es-divisor.png)

Con dos resistencias de 10 kΩ y 9 V, el punto medio queda en **4,5 V**: la mitad.

La fórmula es:

> V salida = V pila × R abajo ÷ (R arriba + R abajo)

Cambie la resistencia de abajo a `20k` y compruebe: 9 × 20 ÷ (10 + 20) = **6 V**.

## El potenciómetro

Un potenciómetro es una resistencia con perilla. Cargue **Ejemplos → Potenciómetro y brillo**, toque el potenciómetro y mueva el control **Giro**: el brillo del LED cambia porque cambia la resistencia y, con ella, la corriente.

## Reto

Con una pila de 9 V, elija dos resistencias que den unos **3,3 V**, el voltaje con el que trabaja un ESP32. Pista: pruebe con 10 kΩ arriba y 5,6 kΩ abajo, y mida.

**Anterior:** [4 · Serie y paralelo](04-serie-y-paralelo.md) · **Siguiente:** [6 · Interruptores, zumbador y capacitor](06-interruptores-y-capacitor.md)
