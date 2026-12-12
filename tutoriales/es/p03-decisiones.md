# P3 · Decisiones con IF

**Nivel:** principiante · **Tiempo:** 20 minutos · **Necesita:** solo el editor

Hasta ahora el programa hacía siempre lo mismo. Con `IF` («si») **decide**: hace una cosa si se cumple una condición y otra si no.

```basic
LET nota = 7
IF nota >= 6 THEN
    PRINT "Aprobado"
ELSE
    PRINT "Repasa el tema"
END IF
IF nota >= 6 AND nota < 9 THEN
    PRINT "Bien"
END IF
IF nota = 10 OR nota = 9 THEN
    PRINT "Excelente"
END IF
```

## Pruébelo

1. Abra el editor en [axombasic.com/editor](https://axombasic.com/editor/). En la pestaña **Programa**, active las vistas **Editor** y **Simulador**.
2. Borre el programa que haya en el editor (Ctrl+A y Supr) y escriba o pegue el de arriba.
3. En el panel **Simulación**, pulse **Simular programa**. Lo que escribe `PRINT` aparece abajo, línea por línea.
4. Pulse **▶ Reproducir línea a línea**: la línea que se ejecuta se ilumina, así se ve en qué orden trabaja el programa.

## Qué pasó

- `IF nota >= 6 THEN` pregunta: ¿la nota es mayor o igual que 6? Como es 7, se ejecutan las líneas de dentro y se salta lo que va después de `ELSE`.
- `END IF` cierra la decisión. Todo lo que está entre `IF` y `END IF` va con sangría para que se lea mejor.
- `AND` exige que se cumplan **las dos** condiciones. `OR` se conforma con **una**.

Con `nota = 7` la salida es `Aprobado` y `Bien`. «Excelente» no aparece porque 7 no es ni 9 ni 10.

| Comparación | Significa |
|---|---|
| `=` | igual |
| `<>` | distinto |
| `<` `>` | menor, mayor |
| `<=` `>=` | menor o igual, mayor o igual |

## Pruebe con otros valores

Cambie la primera línea a `LET nota = 4`, luego a `9`, y simule cada vez. Antes de pulsar, **prediga** qué saldrá: es la mejor forma de aprender a leer programas.

## Reto

Escriba un programa con una variable `temperatura` que diga «Hace frío» por debajo de 15, «Agradable» entre 15 y 25, y «Hace calor» por encima de 25.

---

**Anterior:** [Variables y cuentas](p02-variables-y-cuentas.md) · **Volver al [índice](../README.md)** · **Siguiente:** [Repetir con DO](p04-repetir.md)
