# 1 · Código de colores de las resistencias

**Nivel:** principiante · **Tiempo:** 15 minutos · **Necesita:** solo el editor

Una resistencia es demasiado pequeña para escribirle un número. Por eso su valor se pinta con **bandas de colores**. En esta lección aprenderá a leerlas y a escribirlas.

![Código de colores: una resistencia amarillo, violeta, rojo y dorado que vale 4,7 kΩ](../../imagenes/tutoriales/es-codigo-colores.png)

## Abrir la actividad

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/) y vaya a la pestaña **Electrónica**.
2. En el grupo **Prácticas**, pulse **Código de colores**.

## Cada color es un número

| Color | Número | Color | Número |
|---|---|---|---|
| Negro | 0 | Verde | 5 |
| Marrón | 1 | Azul | 6 |
| Rojo | 2 | Violeta | 7 |
| Naranja | 3 | Gris | 8 |
| Amarillo | 4 | Blanco | 9 |

En una resistencia de **4 bandas**:

- la **1.ª y la 2.ª banda** son las dos cifras;
- la **3.ª banda** es el **multiplicador** (cuántos ceros se añaden);
- la **4.ª banda**, separada de las demás, es la **tolerancia**: dorado = ±5 %, plateado = ±10 %.

**Ejemplo:** amarillo (4), violeta (7), rojo (×100) → 47 × 100 = **4700 Ω = 4,7 kΩ**, dorado ±5 %.

## Pruébelo

1. Toque los colores de cada banda y mire cómo cambia el valor y la cuenta debajo de la resistencia.
2. Escriba un valor en **Del valor a los colores**, por ejemplo `220`, `2k2` o `1M`, y pulse **Ver colores**. El editor pinta las bandas que corresponden.
3. Cambie a **5 bandas**: las resistencias de precisión tienen tres cifras antes del multiplicador. `2k2` en 5 bandas es rojo, rojo, negro, marrón (y marrón para ±1 %).

## Practique

En **Practicar**, pulse **Empezar**. El editor muestra una resistencia al azar y cuatro respuestas. Cada acierto suma un punto.

## Para recordar

- Lea desde el lado contrario a la banda de tolerancia (la dorada o plateada).
- `k` significa mil (4,7 kΩ = 4700 Ω) y `M` significa un millón.
- Valores muy comunes en proyectos: 220 Ω, 330 Ω, 1 kΩ, 10 kΩ.

**Siguiente:** [2 · Ley de Ohm](02-ley-de-ohm.md)
