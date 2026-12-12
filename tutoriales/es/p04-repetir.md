# P4 · Repetir con DO

**Nivel:** principiante · **Tiempo:** 20 minutos · **Necesita:** solo el editor

Las computadoras son buenas para repetir. En vez de escribir diez veces lo mismo, se usa un **ciclo**: `DO … LOOP` repite las líneas que tiene dentro.

```basic
LET n = 1
DO WHILE n <= 5
    PRINT n
    n = n + 1
LOOP
LET tabla = 3
LET i = 1
DO UNTIL i > 10
    PRINT tabla + " x " + i + " = " + tabla * i
    i = i + 1
LOOP
```

## Pruébelo

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/). En la pestaña **Programa**, active las vistas **Editor** y **Simulador**.
2. Borre el programa que haya en el editor (Ctrl+A y Supr) y escriba o pegue el de arriba.
3. En el panel **Simulación**, pulse **Simular programa**. Lo que escribe `PRINT` aparece abajo, línea por línea.
4. Pulse **▶ Reproducir línea a línea**: la línea que se ejecuta se ilumina, así se ve en qué orden trabaja el programa.

## Qué pasó

- `DO WHILE n <= 5` significa «repite **mientras** n sea menor o igual que 5». Cada vuelta escribe `n` y le suma 1. Cuando `n` llega a 6, el ciclo termina.
- `DO UNTIL i > 10` es lo contrario: «repite **hasta que** i sea mayor que 10». El resultado es la tabla del 3.
- La línea `n = n + 1` es clave: si la olvida, `n` nunca cambia y el ciclo no termina.

| Ciclo | Se repite… |
|---|---|
| `DO WHILE condición … LOOP` | mientras la condición se cumpla |
| `DO UNTIL condición … LOOP` | hasta que la condición se cumpla |
| `DO … LOOP` | para siempre (se usa en las placas, con un `WAIT` dentro) |
| `EXIT DO` | sale del ciclo en ese momento |

## Reto

1. Cambie la tabla para que muestre la del 7.
2. Sume los números del 1 al 100 con un ciclo y escriba el resultado (debe dar `5050`).
3. Escriba solo los números pares del 2 al 20. Pista: `IF n MOD 2 = 0 THEN`.

---

**Anterior:** [Decisiones con IF](p03-decisiones.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Textos y listas](p05-textos-y-listas.md)
