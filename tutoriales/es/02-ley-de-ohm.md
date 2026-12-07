# 2 · Ley de Ohm y la resistencia de un LED

**Nivel:** principiante · **Tiempo:** 20 minutos · **Necesita:** la lección 1

Voltaje, corriente y resistencia están unidos por una regla sencilla:

> **V = I × R** (voltaje = corriente × resistencia)

- **V**, voltaje, en voltios (V): el «empuje» de la pila.
- **I**, corriente, en amperios (A) o miliamperios (mA): cuánta electricidad pasa.
- **R**, resistencia, en ohmios (Ω): cuánto frena el paso.

![Ley de Ohm: con 9 V y 20 mA la resistencia es 450 Ω; a la derecha, la calculadora de resistencia para un LED](../../imagenes/tutoriales/es-ley-ohm.png)

## El triángulo

En la pestaña **Electrónica**, pulse **Ley de Ohm**. Toque en **Calcular** la letra que busca:

- **V** = I × R
- **I** = V ÷ R
- **R** = V ÷ I

**Ejemplo:** una pila de 9 V y una corriente de 20 mA. ¿Qué resistencia hace falta? R = 9 V ÷ 0,020 A = **450 Ω**. El editor también calcula la **potencia** que se convierte en calor: P = V × I = 180 mW.

## La resistencia de un LED

Un LED necesita una resistencia en serie. Sin ella pasa demasiada corriente y se quema. La cuenta resta el voltaje que «se queda» en el LED:

> R = (voltaje de la fuente − voltaje del LED) ÷ corriente

En **Resistencia para un LED**, con una fuente de 5 V, un LED rojo (1,8 V) y 15 mA:

R = (5 V − 1,8 V) ÷ 15 mA = **213 Ω**

213 Ω no se vende. El editor propone el **valor comercial siguiente**, 220 Ω, y calcula la corriente real: 14,5 mA. Siempre se redondea hacia arriba para no pasar de la corriente elegida.

| Color del LED | Voltaje aproximado |
|---|---|
| Rojo | 1,8 V |
| Amarillo | 2,0 V |
| Verde | 2,1 V |
| Azul o blanco | 3,0 V |

## Pruébelo en la mesa

Pulse **Probarlo en la mesa de circuitos**. El editor arma el circuito con la pila, la resistencia y el LED que calculó, y puede medirlo (lección 3).

**Anterior:** [1 · Código de colores](01-codigo-de-colores.md) · **Siguiente:** [3 · Primer circuito](03-primer-circuito.md)
