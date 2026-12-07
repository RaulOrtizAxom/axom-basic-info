# 3 · Primer circuito: encender un LED

**Nivel:** principiante · **Tiempo:** 25 minutos · **Necesita:** las lecciones 1 y 2

En la **mesa de circuitos** se arman circuitos arrastrando componentes de un punto a otro, como en una placa de pruebas. El editor calcula voltajes y corrientes mientras usted trabaja.

## La mesa

En la pestaña **Electrónica**, pulse **Armar circuitos**.

- A la izquierda están las **herramientas**: Seleccionar, Medir, y los componentes (cable, pila, resistencia, LED, interruptor, pulsador, potenciómetro, capacitor y zumbador).
- En el centro está la **mesa** con sus puntos.
- A la derecha están el **multímetro**, las propiedades del componente elegido y la guía del ejemplo.

> **Regla de oro:** los componentes que tocan el mismo punto quedan conectados. Un cable también conecta cualquier punta que esté sobre él.

## Armarlo usted mismo

1. Elija **Pila** y arrastre de un punto a otro, de arriba abajo. El **+** marca el polo positivo.
2. Elija **Cable** y una el + de la pila con otro punto a la derecha.
3. Elija **Resistencia** y arrástrela desde el final del cable hacia abajo.
4. Elija **LED** y continúe desde el final de la resistencia. El **+** del LED (ánodo) va hacia el + de la pila.
5. Cierre el circuito con un **cable** hasta el − de la pila.

El LED se enciende. Toque la resistencia con **Seleccionar** para cambiar su valor (por ejemplo `470`) o use **Girar** y **Quitar**.

También puede cargarlo ya armado: **Ejemplos → LED con resistencia**.

## Medir

1. Elija **Medir**.
2. Toque el punto donde quiere la **punta roja** y después el de la **punta negra**.
3. El multímetro muestra el voltaje entre los dos puntos.

![Circuito armado: pila de 9 V, resistencia de 470 Ω y LED rojo; el multímetro mide 2,07 V en el LED](../../imagenes/tutoriales/es-medir.png)

Con 9 V y 470 Ω el LED queda en **2,07 V** y pasan **14,7 mA**. La resistencia se lleva el resto: 6,93 V. Sume las dos: 2,07 + 6,93 = 9 V, el voltaje de la pila.

## ¿Qué pasa sin resistencia?

Cargue **Ejemplos → LED sin resistencia**. Pasa demasiada corriente y el LED **se quema**: el editor lo marca y muestra un aviso.

![Un LED conectado directamente a la pila de 9 V se quema y aparece el aviso](../../imagenes/tutoriales/es-led-quemado.png)

Para arreglarlo, agregue una resistencia de 470 Ω y pulse **Reparar**. En el editor el LED se repara; en la vida real hay que cambiarlo, así que es mejor quemarlo aquí.

**Anterior:** [2 · Ley de Ohm](02-ley-de-ohm.md) · **Siguiente:** [4 · Serie y paralelo](04-serie-y-paralelo.md)
