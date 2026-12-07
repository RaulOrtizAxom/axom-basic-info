# 4 · Circuitos en serie y en paralelo

**Nivel:** principiante · **Tiempo:** 25 minutos · **Necesita:** la lección 3

Hay dos formas básicas de conectar varios componentes.

## En serie: un solo camino

Cargue **Ejemplos → Dos LED en serie**.

![Dos LED en serie, rojo y amarillo, con una resistencia de 220 Ω y una pila de 9 V](../../imagenes/tutoriales/es-serie.png)

- La **corriente es la misma** en todo el camino: 20,3 mA en la resistencia y en los dos LED.
- Los **voltajes se suman**: mida cada LED con **Medir** (unos 2,2 V y 2,4 V) y la resistencia. La suma da los 9 V de la pila.
- Si un componente se abre, **todo se apaga**.

## En paralelo: varios caminos

Cargue **Ejemplos → Dos LED en paralelo**.

![Dos LED en paralelo, azul y verde, cada uno con su resistencia de 220 Ω, alimentados con 5 V](../../imagenes/tutoriales/es-paralelo.png)

- Cada rama tiene **el mismo voltaje**: los 5 V de la pila.
- Cada rama lleva **su propia corriente**: el LED azul, que necesita más voltaje, recibe 8,4 mA; el verde, 12,2 mA.
- La pila entrega la **suma**: unos 20,5 mA.
- Abra el **interruptor** de una rama tocándolo: la otra sigue encendida. Así están conectadas las luces de una casa.

> Cada LED en paralelo necesita **su propia resistencia**. Si dos LED comparten una, el que necesita menos voltaje se lleva casi toda la corriente.

## Reto

Arme tres LED en paralelo con 5 V, cada uno con su resistencia, y calcule con la lección 2 qué resistencia deja unos 15 mA en cada uno.

**Anterior:** [3 · Primer circuito](03-primer-circuito.md) · **Siguiente:** [5 · Divisor de voltaje](05-divisor-de-voltaje.md)
