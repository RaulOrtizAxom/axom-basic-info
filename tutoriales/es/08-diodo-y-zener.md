# 8 · Diodo y zener

**Nivel:** intermedio · **Tiempo:** 20 minutos · **Necesita:** la lección 3

## El diodo: una calle de un solo sentido

Un diodo deja pasar la corriente **solo del ánodo al cátodo**. El cátodo es el lado de la **franja**.

Cargue **Ejemplos → Diodo: un solo sentido**.

![Dos ramas: arriba el diodo a favor y el LED rojo encendido; abajo el diodo al revés y el LED verde apagado](../../imagenes/tutoriales/es-diodo.png)

- Arriba el diodo está a favor: pasan unos 13 mA y el LED rojo enciende.
- Abajo está al revés: la corriente es 0 y el LED verde queda apagado.

Seleccione el diodo de abajo y pulse **Girar**: ahora encienden los dos.

> Un LED también es un diodo (por eso tiene + y −). El diodo común se usa para **proteger**: si alguien conecta la pila al revés, no pasa corriente.

## El zener: un voltaje que no se mueve

El zener se conecta **al revés** (franja hacia el +) y mantiene un voltaje fijo entre sus patas, por ejemplo 5,1 V.

Cargue **Ejemplos → Zener que mantiene el voltaje**.

![Zener de 5,1 V con pila de 12 V; el multímetro marca 5,12 V](../../imagenes/tutoriales/es-zener.png)

1. Con la pila de 12 V, el multímetro marca unos **5,1 V**.
2. Seleccione la pila y cámbiela a 9 V: sigue marcando unos **5,1 V**.
3. Seleccione el zener: puede elegir otros voltajes (3,3 V, 5,1 V, 12 V…).

Así se obtiene un voltaje estable para una placa de 5 V aunque la pila se vaya gastando.

## Reto

Con el zener de 5,1 V y la pila de 12 V, la resistencia en serie tiene que absorber la diferencia. ¿Cuántos voltios caen en ella? Compruébelo con el multímetro.

<details><summary>Respuesta</summary>

12 − 5,1 ≈ **6,9 V**.

</details>

**Anterior:** [7 · Capacitores y práctica](07-capacitores-y-practica.md) · **Siguiente:** [9 · Transistores](09-transistores.md)
