# 9 · Transistores NPN y PNP

**Nivel:** avanzado · **Tiempo:** 25 minutos · **Necesita:** la lección 8

## Un interruptor que se maneja con poca corriente

Un transistor tiene tres patas: **colector (C)**, **base (B)** y **emisor (E)**. Una corriente **pequeña** en la base deja pasar una corriente **grande** del colector al emisor.

En este editor el transistor amplifica unas 100 veces (β = 100).

## NPN

Cargue **Ejemplos → Transistor NPN como interruptor** y mantenga presionado el pulsador.

![Transistor NPN con el pulsador presionado: Ib 834 µA, Ic 14,3 mA y el LED encendido](../../imagenes/tutoriales/es-transistor-npn.png)

Toque el transistor:

- **Ib** ≈ 0,8 mA entra por la base.
- **Ic** ≈ 14 mA pasa por el LED.
- El estado es **saturado**: el transistor está totalmente abierto, como un interruptor cerrado.

Si suelta el pulsador, el estado pasa a **cortado** y el LED se apaga.

> Los tres estados: **cortado** (apagado), **activo** (amplifica: Ic = β × Ib) y **saturado** (encendido del todo).

## PNP

El PNP funciona al revés: el emisor va hacia el **+** y conduce cuando la base queda **más baja** que el emisor.

Cargue **Ejemplos → Transistor PNP** y mantenga presionado el pulsador.

![Transistor PNP con el pulsador presionado y el LED encendido](../../imagenes/tutoriales/es-transistor-pnp.png)

La resistencia de 47 kΩ entre la base y el + mantiene el transistor **apagado** mientras no presiona. Sin ella la base quedaría "al aire" y el transistor podría encenderse solo.

## Armar uno usted mismo

En la paleta, grupo **Semiconductores**, elija **NPN** y arrástrelo: ocupa tres puntos y muestra las letras C, B y E. Con **Girar** pasa la base al otro lado.

> Cuidado: sin resistencia en la base, el transistor se quema. Pruebe con 1 Ω y verá el aviso.

## Reto

En el ejemplo NPN, cambie la resistencia de la base por una de 100 kΩ. ¿Qué estado muestra el transistor? ¿Por qué el LED brilla menos?

<details><summary>Respuesta</summary>

Ib baja a unos 80 µA, el transistor queda **activo** y solo deja pasar unos 8 mA (100 × Ib).

</details>

**Anterior:** [8 · Diodo y zener](08-diodo-y-zener.md) · **Siguiente:** [10 · Sensores y LED RGB](10-sensores-y-led-rgb.md)
