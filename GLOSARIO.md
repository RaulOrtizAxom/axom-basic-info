# Axom BASIC glossary / Glosario de Axom BASIC

[English](#english) · [Español](#español) · [Kiswahili](#kiswahili) · [Bahasa Indonesia](#bahasa-indonesia)

## English
### Axom BASIC programming terms

- **RUN · Editor action** — Use “Simulate program” or run the virtual board. RUN is the name of the action in this version.

- **PRINT · Output** — Displays a number, text or list. Example: `PRINT 2 + 3`.

- **LET · Assignment** — Stores a value. The first assignment establishes the variable's type. Example: `LET count = 0`.

- **IF … THEN … ELSE … END IF · Decision** — Runs one branch based on a condition. ELSE is optional.

- **DO WHILE, DO UNTIL and EXIT DO · Loops** — WHILE repeats when its condition is true. UNTIL stops when its condition is true. EXIT DO leaves the nearest enclosing loop.

- **SUB … END SUB, CALL and LOCAL** — Use `SUB Show(amount)` and `CALL Show(3)` to pass an integer by value. Declare `LOCAL total = amount * 2` directly inside the procedure. Each call initializes its own local variables. Libraries let you reuse procedures offline.

- **GOTO · Undecided** — A jump to a label or numbered line in traditional BASIC.

- **Comments, strings and names** — Write comments in your preferred language. The editor preserves comments, strings and identifiers exactly when you change the interface language.

### Arduino Uno and ESP32 · wiring, readings, and communication

Select the exact board profile. Verify the physical pins and voltage levels before wiring a circuit.

#### Button and digital output

Connect a button between the input and GND. INPUT_PULLUP makes the idle level HIGH, and pressing the button pulls it LOW. IF translates that level into the LED output. Try it on the virtual board without wiring.

```basic
CONST BOTON = 4
CONST LED = 5
PINMODE BOTON, INPUT_PULLUP
PINMODE LED, OUTPUT
DO
    IF DIGITALREAD(BOTON) = LOW THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    WAIT 20
LOOP
```

#### Analog reading and telemetry

Use A0 for SENSOR on the Uno profile (write 14 in Axom) or GPIO 34 on the ESP32 profile (change 14 to 34). ANALOGREAD returns a raw reading. Conversion to degrees depends on the sensor. EVERY samples once a second and SEND publishes it on the lectura channel.

```basic
CONST SENSOR = 14
LET lectura = 0
EVERY 1000
    lectura = ANALOGREAD(SENSOR)
    SEND "lectura", lectura
END EVERY
DO
    WAIT 100
LOOP
```

#### Procedure and control messages

SUB groups the instructions. CALL turns on the output once at startup. ON RECEIVE then handles serial messages such as salida=0 or salida=1. Test digital inputs, telemetry, and messages in the simulator before using a physical board.

```basic
CONST LED = 5
PINMODE LED, OUTPUT
SUB Encender
    DIGITALWRITE LED, HIGH
END SUB
CALL Encender
ON RECEIVE "salida"
    IF RECEIVED = 0 THEN
        DIGITALWRITE LED, LOW
    ELSE
        CALL Encender
    END IF
END ON
DO
    WAIT 100
LOOP
```

### Test path · from editor to virtual board

- Simulate `PRINT 2 + 3` and check for 5. Edit a value through the blocks, save the project and reopen it.

- Build a conditional loop. Park a nested group and reconnect it, then compare the BASIC and simulation output.

- Open the LED blink example in “Blocks + board” and verify that HIGH and LOW alternate.

- Use the button example to check how a digital input changes an output on the virtual board.

## Español
### Glosario de Axom BASIC 0.9

Las palabras clave y los nombres de constantes se reconocen en mayúsculas o minúsculas. La sangría ayuda a leer el programa y es opcional.

- **CONST nombre = número** — Declara una constante al principio del programa: un entero, con signo si hace falta, o un decimal (`CONST FACTOR = 0.5`). Ejemplo: `CONST LED = 2`. Cambiar el GPIO de arriba actualiza la constante `LED`.

- **PINMODE pin, OUTPUT | INPUT | INPUT_PULLUP | INPUT_PULLDOWN** — Configura un pin como salida o como entrada. El pin puede ser un número o una constante. `INPUT_PULLUP` deja la entrada en `HIGH` en reposo: un botón conectado a GND lee `LOW` al pulsarlo. `INPUT_PULLDOWN` hace lo contrario y `INPUT` no añade resistencia. En muchas placas ESP32 el botón BOOT está en GPIO 0.

- **DIGITALREAD(pin)** — Lee una entrada y vale 1 (`HIGH`) o 0 (`LOW`). Se usa dentro de una expresión o condición: `LET b = DIGITALREAD(BOTON)`, `IF DIGITALREAD(BOTON) = LOW THEN`. El pin debe estar configurado como entrada. Un `DO WHILE` que lee un pin en su condición necesita un `WAIT` directo para no bloquear el ESP32.

- **DIGITALWRITE pin, HIGH | LOW** — Cambia el nivel de una salida previamente configurada. `HIGH` corresponde a 1 y `LOW` a 0.

- **ANALOGREAD(pin)** — Lee un voltaje y vale un número: de 0 a 1023 en Arduino Uno (pines A0 a A5, que son 14 a 19) y de 0 a 4095 en ESP32 (GPIO 32 a 39). Sirve para potenciómetros, sensores de luz o de temperatura analógicos. No necesita `PINMODE`. En la placa virtual cada pin analógico es un potenciómetro que se mueve con el ratón.

- **MILLIS()** — Milisegundos desde que arrancó la placa. `LET inicio = MILLIS()` y más tarde `MILLIS() - inicio` dice cuánto pasó.

- **SUB nombre … END SUB · CALL nombre** — Un procedimiento: instrucciones con un nombre que se ejecutan con `CALL nombre`. Va en el nivel principal del programa, no dentro de otro bloque. Las variables son las mismas de todo el programa. Un SUB no puede llamarse a sí mismo.

- **EVERY milisegundos … END EVERY** — Se ejecuta solo cada tantos milisegundos, sin detener el programa: corre mientras el programa espera en sus `WAIT` o cuando ya terminó. No lleva `WAIT` ni ciclos sin fin, porque debe terminar enseguida. Sirve para leer un sensor cada segundo mientras el resto sigue.

- **SEND "canal", valor** — Envía un número a la app por un canal con nombre. La placa escribe una línea `canal=valor` en el puerto serie (por ejemplo `temp=23`), que la app lee por USB.

- **ON RECEIVE "canal" … END ON · RECEIVED** — Se ejecuta cuando la app envía un dato por ese canal (la línea `led=1` por el puerto serie). Dentro, `RECEIVED` es el número que llegó. Como `EVERY`, no lleva `WAIT`.

- **Placa + teléfono** — Con «Bloques + placa», si el programa usa `SEND` u `ON RECEIVE`, debajo de la placa aparece un teléfono de prueba: muestra cada dato que envía la placa y tiene un control para cada dato que recibe. Funciona sin hardware. Con «Conectar placa por USB» (Chrome o Edge en una PC) el teléfono habla con la placa de verdad por el cable.

- **WAIT milisegundos** — Espera entre 1 y 60000 milisegundos. Acepta un número o una constante.

- **DO … LOOP** — Repite indefinidamente el contenido en la placa. Cada ciclo requiere un `WAIT` directo. En la simulación se repite hasta el tiempo indicado en «Simular hasta».

- **LET nombre = expresión** — Crea una variable en el nivel principal o actualiza una que ya existe. También puedes escribir `nombre = expresión`. Admite números enteros y decimales (ver «Números»), constantes, variables, `HIGH` (1), `LOW` (0), `DIGITALREAD(pin)` y las operaciones de abajo.

- **DO WHILE condición … LOOP** — Comprueba la condición antes de cada vuelta.

- **DO UNTIL condición … LOOP** — Repite hasta que la condición sea verdadera. La comprueba antes de cada vuelta.

- **EXIT DO** — Sale del ciclo DO más cercano. Puede colocarse dentro de un IF que esté en ese ciclo.

- **Operaciones: + − * / MOD ( )** — Suma, resta, multiplicación, división y resto. `*`, `/` y `MOD` se hacen antes que `+` y `-`; los paréntesis cambian el orden: `(a + 1) * 2`. Entre enteros, `/` quita los decimales (`7 / 2` da 3 y `-7 / 2` da -3); si uno de los dos es decimal, el resultado es decimal (`7 / 2.0` da 3.5). Dividir o hacer `MOD` entre 0 da 0, y la simulación lo avisa.

- **Números: enteros y decimales** — Un entero va de -2147483648 a 2147483647; si una cuenta pasa del límite, da la vuelta al otro extremo, igual que en la placa. Un número con punto es decimal: `23.5`, `-0.25` (se escribe con punto porque la coma separa datos). No hace falta declarar nada: una variable es decimal si alguna vez recibe un decimal, y entonces lo es en todo el programa. `PRINT`, `SEND` y los textos muestran hasta 3 decimales sin ceros de sobra: `3.5`, `0.333`, `4`. En Arduino y ESP32 los decimales son `float` (unas 7 cifras) y la simulación redondea igual; en Raspberry Pi y en la app tienen más precisión. Las listas, las posiciones y `RECEIVED` usan enteros: para pasar un decimal a entero usa `ROUND` o `INT`.

- **Funciones de números** — `ROUND(x)` redondea a entero (2.5 da 3, -2.5 da -3) · `ROUND(x, n)` deja n decimales · `INT(x)` quita los decimales (-7.9 da -7) · `ABS(x)` sin signo · `SQRT(x)` raíz cuadrada (de un negativo da 0) · `POWER(x, n)` potencia, siempre decimal · `SCALE(x, 0, 1023, 0, 100)` pasa un valor de un rango a otro, como `map()` de Arduino; con un decimal entre sus datos da decimales · `LIMIT(x, mínimo, máximo)` mantiene el valor entre dos límites, como `constrain()`.

- **RANDOM(mínimo, máximo)** — Un número al azar: `RANDOM(1, 6)` es un dado (entero de 1 a 6, ambos incluidos); si un límite es decimal, da cualquier decimal entre ellos, por ejemplo `RANDOM(0.0, 1.0)`. En la placa, el generador usa una fuente de semilla que depende del destino. En la simulación sale siempre la misma serie para la misma semilla; cambia la semilla en el panel «Simulación» para ver otra.

- **Condiciones: = <> < <= > >= · AND · OR · NOT** — Una comparación da verdadero o falso. `AND` exige que se cumplan las dos, `OR` que se cumpla al menos una y `NOT` invierte la condición. Orden: primero las cuentas, luego las comparaciones, después `NOT`, `AND` y al final `OR`. Así, `a = 1 OR a = 3 AND b = 7` significa `a = 1 OR (a = 3 AND b = 7)`. `AND` y `OR` dejan de evaluar en cuanto saben el resultado. Las condiciones van en `IF` y `DO WHILE`; una variable guarda números, no condiciones.

- **PRINT "texto" | expresión** — Escribe texto o un número en la salida. Usa dos comillas seguidas para representar comillas dentro del texto.

- **IF condición THEN … ELSE … END IF** — Ejecuta el primer grupo de instrucciones si la comparación se cumple y el grupo de `ELSE` si no. `ELSE` es opcional. Usa las mismas comparaciones que `DO WHILE`. Las instrucciones van en líneas propias, nunca en la misma línea que `THEN`. Un pin configurado con `PINMODE` dentro de un IF solo cuenta después si ambas ramas lo configuran.

- **Textos: LET nombre = "Axom"** — Un texto va entre comillas y guarda hasta 100 caracteres (una letra con tilde o la ñ cuentan como uno); para poner comillas dentro se escriben dos: `"Dijo ""hola"""`. La primera vez que asignas una variable decide si guarda números o textos. Con `+` se unen textos, y un número unido a un texto se escribe con sus cifras: `"Temperatura: " + grados + " °C"`. Los textos se comparan con `= <> < >` en orden alfabético por código (las mayúsculas van antes que las minúsculas).

- **Funciones de texto** — `LENGTH(texto)` · `ITEM(texto, posición)` una letra · `FIND(texto, trozo)` posición o 0 · `CONTAINS(texto, trozo)` e `ISEMPTY(texto)` son condiciones · `SLICE(texto, desde, hasta)` · `REVERSE` · `UPPER` y `LOWER` cambian a–z y las letras con tilde, ñ y ü · `TRIM` quita espacios del principio y del final · `REPLACEALL(texto, buscar, poner)` · `TEXT(número)` · `NUMBER(texto)` lee un entero, con signo si lo tiene, y da 0 si el texto no es un entero · `JOIN(lista, separador)` une los números de una lista.

- **Listas: LIST nombre = [1, 2, 3]** — Una lista guarda hasta 100 números en orden; la primera posición es la 1. Se crea fuera de DO e IF, con valores (`[]` para una vacía) o a partir de otra (`LIST b = SORT(a)`). `b = a` copia la lista: cambiar una no cambia la otra. `PRINT lista` la muestra como `[1, 2, 3]`.

- **Cambiar una lista** — `ADD lista, v1, v2…` añade al final · `INSERT lista, posición, valor` mete un valor y corre los demás · `REPLACE lista, posición, valor` cambia uno · `REMOVE lista, posición` quita uno · `APPEND lista, otra` añade todos los de otra lista · `CLEAR lista` la vacía.

- **Números y condiciones de una lista** — `ITEM(lista, posición)` · `LENGTH(lista)` · `FIND(lista, valor)` da la posición o 0 si no está · `MIN`, `MAX`, `SUM` · `RANDOMITEM(lista)` uno al azar · `CONTAINS(lista, valor)` y `ISEMPTY(lista)` son condiciones para IF y DO WHILE.

- **Listas nuevas a partir de otra** — `COPY` · `REVERSE` al revés · `SORT` de menor a mayor · `WITHOUTFIRST` · `WITHOUTLAST` · `SLICE(lista, desde, hasta)` desde una posición sin llegar a la otra. Elemento por elemento, con `EACH` como cada uno: `MAP(lista, EACH * 2)` cambia cada elemento, `FILTER(lista, EACH > 5)` deja los que cumplen, `SORTBY(lista, EACH MOD 10)` ordena por una clave. `REDUCE(lista, 0, TOTAL + EACH)` acumula en un número: `TOTAL` empieza en el valor inicial.

- **Casos límite de las listas** — Se aplican en la simulación y los destinos compatibles: leer fuera de la lista da 0; cambiar una posición que no existe, o añadir a una lista con 100 elementos, no hace nada; `MIN`, `MAX` y `RANDOMITEM` de una lista vacía dan 0. La simulación avisa en cada caso con ⚠. En la simulación, `RANDOMITEM` elige siempre la misma secuencia para que puedas repetir la prueba; en la placa o la app es al azar de verdad.

- **' nota  |  REM nota** — Comentario de una línea completa. No hace nada en la placa, aparece como bloque «Nota» y se copia al código C como `// nota`. Por ahora no se admite un comentario al final de una instrucción.

#### Cómo usar el editor de bloques

- **Expresiones en los bloques** — Cada valor y cada operador de una cuenta o condición es una pieza: haz clic para editarla, desliza sobre un operador para cambiarlo o suelta encima una pieza de la paleta. Las partes anidadas se ven en su propio marco y los paréntesis escritos como ( … ). Suelta «Añadir condición» sobre una condición para unirle otra con AND u OR, «Negar» para ponerle o quitarle NOT y «Ampliar cálculo» sobre una cuenta para seguirla; los paréntesis necesarios se añaden solos.

- **Editar en vivo** — Haz clic en un valor, nombre, texto, nivel o comparador dentro de un bloque. El cambio se aplica mientras escribes si es válido; si no, el campo se marca en rojo y explica por qué. `Enter` confirma y `Esc` deshace la edición.

- **Renombrar** — Editar el nombre de una `CONST` o de la primera asignación de una variable cambia todos sus usos en el programa.

- **Menú del bloque** — Clic derecho (o la tecla de menú) sobre un bloque: duplicar, añadir nota, contraer, desactivar, subir, bajar, eliminar y ayuda. Un bloque desactivado se guarda como `'- instrucción` y no se ejecuta.

- **Teclado** — `Supr` elimina el bloque seleccionado, `Ctrl+D` lo duplica, `Alt+↑/↓` lo mueve, `Ctrl+Z` deshace y `Ctrl+Y` rehace.

- **Bloques sueltos y papelera** — Suelta una instrucción o un grupo en un espacio libre o en la zona de reposo para guardarlo como comentario. Reconéctalo a una guía compatible para reactivarlo. Para eliminarlo, usa la papelera o el menú del bloque.

- **Reproducir en bloques** — Recorre la simulación iluminando cada bloque cuando se ejecuta.

- **Entradas simuladas** — Cada pin configurado como entrada aparece bajo «Simulación». Elige su nivel en reposo y, si quieres, el intervalo en milisegundos en que cambia al nivel contrario (por ejemplo, un botón pulsado de 500 a 800 ms). La simulación y la reproducción usan esos niveles.

#### Destinos

El mismo programa Axom BASIC se traduce para distintos destinos. El destino decide el rango de pines, algunas reglas y el lenguaje del código generado; la simulación es la misma para todos.

- **Microcontrolador · Arduino Uno** — C++ para Arduino (un sketch `.ino` que se abre con el IDE de Arduino). Pines 0 a 13 y A0 a A5 (14 a 19). Tiene `INPUT` e `INPUT_PULLUP`, no `INPUT_PULLDOWN`. El Uno solo tiene 2 KB de memoria: las listas y los textos ocupan mucho.

- **Placa virtual** — Con «Bloques + placa» el programa corre en una placa dibujada (Arduino Uno o ESP32, según el destino) en tiempo real y a la velocidad que elijas. Cada salida enciende un LED y cada entrada es un botón; el LED de la placa (L en el pin 13 del Uno, el azul en el GPIO 2 del ESP32) también se enciende. PRINT aparece en el monitor serie y el bloque que se ejecuta se ilumina. Si cambias el programa mientras corre, la placa vuelve a empezar.

- **Microcontrolador · ESP32** — C para ESP-IDF. GPIO 0 a 48. `WAIT` es obligatorio en los ciclos sin fin para no activar el watchdog.

- **Procesador · Raspberry Pi (Linux)** — Python 3 con gpiozero. GPIO BCM 0 a 27. `WAIT` no es obligatorio porque Linux reparte el procesador, pero un ciclo sin pausa ocupa un núcleo entero. `DIGITALREAD` devuelve el nivel real del pin, igual que en el ESP32.

- **App · navegador o teléfono** — Una página HTML que funciona sin instalar nada. Cada `PINMODE pin, OUTPUT` se dibuja como un LED y cada entrada como un botón táctil, con el nombre que usaste (LED, BOTON…). `WAIT` es obligatorio en los ciclos sin fin para que la página no se congele.

Consulta el perfil físico de tu placa al elegir un GPIO. El editor comprueba el rango del parámetro y la lógica del programa.

### Arduino Uno y ESP32 · conexiones, lecturas y comunicación

Selecciona el perfil de tu placa. Consulta su diagrama de pines y los niveles de voltaje antes de conectar un circuito.

#### Botón y salida digital

Conecta un botón entre la entrada y GND. INPUT_PULLUP deja la entrada en HIGH en reposo y pulsar la lleva a LOW. El IF traduce ese nivel a la salida del LED. En la placa virtual puedes probarlo sin cableado.

```basic
CONST BOTON = 4
CONST LED = 5
PINMODE BOTON, INPUT_PULLUP
PINMODE LED, OUTPUT
DO
    IF DIGITALREAD(BOTON) = LOW THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    WAIT 20
LOOP
```

#### Lectura analógica y telemetría

Para la entrada SENSOR, usa A0 en el perfil Uno (escribe 14 en Axom) o GPIO 34 en el perfil ESP32 (cambia 14 por 34). ANALOGREAD entrega una lectura bruta. La conversión a grados depende del sensor. EVERY toma una muestra por segundo y SEND la publica por el canal lectura.

```basic
CONST SENSOR = 14
LET lectura = 0
EVERY 1000
    lectura = ANALOGREAD(SENSOR)
    SEND "lectura", lectura
END EVERY
DO
    WAIT 100
LOOP
```

#### Procedimiento y mensajes de control

SUB agrupa las instrucciones. CALL enciende la salida una vez al arrancar. Después, ON RECEIVE responde a mensajes serie como salida=0 o salida=1. Las entradas digitales, la telemetría y los mensajes pueden probarse en la simulación antes de pasar a una placa.

```basic
CONST LED = 5
PINMODE LED, OUTPUT
SUB Encender
    DIGITALWRITE LED, HIGH
END SUB
CALL Encender
ON RECEIVE "salida"
    IF RECEIVED = 0 THEN
        DIGITALWRITE LED, LOW
    ELSE
        CALL Encender
    END IF
END ON
DO
    WAIT 100
LOOP
```

### Ruta de pruebas · del editor a la placa virtual

Usa cada ejemplo como un programa completo en un proyecto de prueba. En el editor, selecciona «Bloques + código» para comparar las dos vistas. En ESP32 o Arduino Uno, usa «Bloques + placa» para ver los GPIO simulados.

#### Editor · primera salida

```basic
LET suma = 2
suma = suma + 3
PRINT suma
```

En la simulación debe aparecer `5`. Cambia el `3` por `4` desde un bloque. Comprueba que se actualiza el código, que la salida es `6` y que el cambio se conserva tras guardar y volver a abrir el HTML.

#### Editor · ciclos, decisiones y bloques sueltos

```basic
LET paso = 1
DO UNTIL paso > 4
    IF paso MOD 2 = 0 THEN
        PRINT paso
    END IF
    paso = paso + 1
LOOP
```

La salida de `PRINT` debe ser `2` y `4`. Deja el `IF` completo en reposo y comprueba que se guarda como comentario con su hijo. Reincorpóralo antes de la suma y verifica que recuperas la misma salida.

#### Placa virtual · una salida

```basic
CONST LED = 2
PINMODE LED, OUTPUT
DO
    DIGITALWRITE LED, HIGH
    WAIT 300
    DIGITALWRITE LED, LOW
    WAIT 300
LOOP
```

El GPIO 2 debe alternar encendido y apagado cada 300 ms. Para usar el LED integrado que representa el simulador del Arduino Uno, cambia `LED` a `13`.

#### Placa virtual · botón, LED y registro

```basic
CONST LED = 2
CONST BOTON = 4
PINMODE LED, OUTPUT
PINMODE BOTON, INPUT_PULLUP
LET anterior = HIGH
LET pulsaciones = 0
LET nivel = HIGH
DO
    nivel = DIGITALREAD(BOTON)
    IF nivel = LOW AND anterior = HIGH THEN
        pulsaciones = pulsaciones + 1
        PRINT pulsaciones
    END IF
    IF nivel = LOW THEN
        DIGITALWRITE LED, HIGH
    ELSE
        DIGITALWRITE LED, LOW
    END IF
    anterior = nivel
    WAIT 20
LOOP
```

En la placa virtual, el LED sigue al botón y el monitor aumenta una vez por pulsación sostenida. Para una prueba repetible, configura el GPIO 4 en nivel alto de reposo y una pulsación simulada desde 100 hasta 300 ms. La salida de `PRINT` debe mostrar `1` una sola vez.

**Alcance del piloto.** Estas pruebas cubren control digital, decisiones compuestas, estado y tiempos de espera. También puedes combinar textos y listas con esa lógica. La placa virtual sirve para comprobar el programa y la secuencia de GPIO. La temporización precisa, el rebote de contactos de un botón físico y la comunicación con periféricos requieren pruebas propias.

### Términos de programación de Axom BASIC

El estado de cada término indica cómo se puede usar hoy en el editor.

- **`RUN` · Acción del editor** — Ejecutar un programa. Usa «Simular programa» para ver lo que hace o inicia la placa virtual. En esta versión, `RUN` es el nombre de la acción, fuera del código BASIC.

- **`PRINT` · Disponible** — Muestra un número, un texto o una lista en la salida. Por ejemplo, `PRINT "Total: " + suma`.

- **`LET` · Disponible** — Asigna un valor a una variable. La primera asignación establece el tipo. Por ejemplo, `LET suma = 0` y luego `suma = suma + 1`.

- **`CONST` · Disponible** — Da un nombre a un número fijo. Por ejemplo, `CONST LED = 2` identifica el GPIO en el programa.

- **`IF…THEN…ELSE…END IF` · Disponible** — Ejecuta un grupo si se cumple una condición. Si la condición es falsa, ejecuta `ELSE` cuando existe.

- **`DO…LOOP` y `EXIT DO` · Disponibles** — `DO WHILE` repite mientras la condición sea verdadera y `DO UNTIL` repite hasta que sea verdadera. `EXIT DO` sale del ciclo más cercano.

- **`FOR…NEXT` · Propuesta** — Repite usando un contador. `FOR i = 1 TO 4` abriría el ciclo y `NEXT i` cerraría cada vuelta.

- **`SUB…END SUB` y `CALL` · Disponibles** — `SUB Mostrar(cantidad)` declara un parámetro entero y `CALL Mostrar(3)` pasa un valor. `CALL Encender` sigue disponible para procedimientos sin parámetros.

- **`LOCAL nombre = expresión`** — Declara una variable directamente dentro de un `SUB`, antes de usarla. Puede guardar un número o texto. Se vuelve a inicializar con cada llamada y solo existe dentro de ese procedimiento.

- **Biblioteca de procedimientos `.axom`** — Usa «Exportar biblioteca» para guardar los `SUB` de un proyecto y «Importar biblioteca» para añadirlos a otro. Las rutinas pueden llamarse entre sí y deben declarar sus propios datos locales o recibirlos como parámetros. Los nombres de las rutinas deben ser únicos en el proyecto.

- **`RETURN` · Propuesta** — Terminaría una `SUB` antes de llegar a `END SUB` y devolvería el control al lugar de la llamada.

- **`FUNCTION…END FUNCTION` y `RETURN x` · Propuestas** — Una función produciría un valor. Por ejemplo, `RETURN x * 2` devolvería el doble de `x` y `LET resultado = Doble(5)` guardaría `10`. La sintaxis queda por definir.

- **`GOTO` · Por decidir** — En BASIC clásico, salta a una línea numerada o una etiqueta, según el dialecto. Axom todavía no lo admite. Si se incorpora, habrá que definir cómo se ve el salto y qué destinos son válidos con los niveles de sangría.

- **Expresión, argumento y ámbito** — Una expresión produce un valor o una condición. Un argumento es lo que se entrega en una llamada, como el `2` en `Señal(2)`. El ámbito indica en qué parte del programa se puede usar un nombre.

## Kiswahili

### Mwongozo wa kuanza

Chagua wasifu wa ubao unaotumia. Unaweza kuandika Axom BASIC au kupanga vizuizi. Jaribu programu kwenye kiigaji, kisha linganisha Axom BASIC na msimbo wa ubao.

| Amri | Kazi yake |
| --- | --- |
| `LET` | Huweka thamani kwenye kigeu, kwa mfano `LET idadi = 2`. |
| `PRINT` | Huonyesha maandishi au nambari katika matokeo. |
| `IF … THEN … ELSE … END IF` | Huchagua maagizo kulingana na sharti. |
| `DO WHILE … LOOP` | Hurudia maagizo wakati sharti ni kweli. |
| `SUB … END SUB` na `CALL` | Hufafanua na kuita utaratibu unaoweza kutumiwa tena. |
| `LOCAL` | Hufafanua kigeu cha ndani ya `SUB`. |
| `PINMODE` na `DIGITALWRITE` | Huweka pini kama tokeo na kubadilisha kiwango chake cha kidijitali. |

Jaribu mfano huu kwenye kiigaji. Matokeo yanapaswa kuwa `6`.

```basic
SUB OnyeshaMaraMbili(idadi)
    LOCAL jumla = idadi * 2
    PRINT jumla
END SUB

CALL OnyeshaMaraMbili(3)
```

[Rejea kamili kwa Kiingereza](#english)

## Bahasa Indonesia

### Panduan awal

Pilih profil papan yang kamu gunakan. Kamu dapat menulis Axom BASIC atau menyusun blok. Uji program di simulator, lalu bandingkan Axom BASIC dengan kode untuk papan tujuan.

| Perintah | Kegunaan |
| --- | --- |
| `LET` | Menyimpan nilai dalam variabel, misalnya `LET jumlah = 2`. |
| `PRINT` | Menampilkan teks atau angka pada keluaran. |
| `IF … THEN … ELSE … END IF` | Memilih instruksi berdasarkan kondisi. |
| `DO WHILE … LOOP` | Mengulang instruksi selama kondisi bernilai benar. |
| `SUB … END SUB` dan `CALL` | Mendefinisikan dan memanggil prosedur yang dapat digunakan kembali. |
| `LOCAL` | Mendefinisikan variabel lokal di dalam `SUB`. |
| `PINMODE` dan `DIGITALWRITE` | Mengatur pin sebagai keluaran dan mengubah level digitalnya. |

Coba contoh ini di simulator. Keluaran yang diharapkan adalah `6`.

```basic
SUB TampilkanGanda(jumlah)
    LOCAL hasil = jumlah * 2
    PRINT hasil
END SUB

CALL TampilkanGanda(3)
```

[Referensi lengkap dalam bahasa Inggris](#english)
