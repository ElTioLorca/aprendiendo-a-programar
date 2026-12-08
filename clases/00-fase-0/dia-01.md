# Día 1 — Qué es programar (y tu primera línea de código)

**Formato:** 📘 Clase
**Tiempo:** 60 min
**Objetivo:** entender qué hace un computador cuando "ejecuta" algo, y escribir tu primera línea de código real.
**Entregable:** `ejercicios/fase-0/dia-01.md` completo.

> 🚫 **Regla de hoy:** no abras ninguna IA para los ejercicios. Si te trabas, escribe tu intento igual. Un intento equivocado vale más que una respuesta correcta copiada.

---

## 1. La cocina

Imagina un restaurante. Hay tres cosas:

| En la cocina | En la computadora | Qué hace |
|---|---|---|
| El **cocinero** | **CPU** (procesador) | Ejecuta las órdenes. Es rapidísimo pero no piensa: hace exactamente lo que dice la receta. |
| El **mesón** | **RAM** (memoria) | Espacio de trabajo temporal. Todo lo que estás usando *ahora* está aquí. Se limpia cuando cierras. |
| La **despensa** | **Disco** (SSD) | Guarda todo para siempre. Lento para llegar, pero no se borra. |

Cuando abres un programa, pasa esto: el disco le pasa la receta al mesón, y el cocinero la ejecuta paso a paso.

Y aquí está la idea más importante de hoy:

> **El computador es increíblemente rápido y absolutamente tonto.**
> No adivina. No interpreta. No "sabe lo que querías decir". Hace exactamente lo que dice la instrucción, aunque esté mal.

Por eso programar no es hablarle a una máquina inteligente. Es **escribir instrucciones tan precisas que hasta un tonto veloz las pueda seguir sin equivocarse.**

---

## 2. ¿Qué es un programa, entonces?

Una **lista de instrucciones**, en orden, que produce un resultado.

Piensa en una receta de café:

1. Llena la taza con agua.
2. Mete la taza 2 minutos al microondas.
3. Echa una cucharada de café en el filtro.
4. Vierte el agua caliente sobre el filtro.
5. Espera 3 minutos.
6. Sirve.

Un programa es exactamente eso, pero con dos diferencias:

- Las instrucciones son **mucho más tontas** de lo que crees. "Echa una cucharada" no sirve: ¿cuántos gramos? ¿llena o rasa? El computador necesita el dato exacto.
- El computador **no sabe cocinar**. Solo sabe hacer unas pocas cosas atómicas:

| Lo que sabe hacer | Ejemplo |
|---|---|
| Guardar un valor | `edad = 30` |
| Leer un valor | `console.log(edad)` |
| Hacer cuentas | `30 + 1` |
| Comparar | `30 > 18` |
| Decidir | *si* es mayor de edad, *entonces*… |
| Repetir | haz esto 10 veces |

**Todo lo que existe en el mundo digital —WhatsApp, YouTube, tu banco, los bots de Discord— es una combinación gigante de esas seis cosas.** Nada más. Es como la música: con 12 notas se hace todo, desde una canción de cuna hasta una sinfonía.

---

## 3. ¿Y qué es un lenguaje de programación?

Tú hablas español. El computador "habla" pulsos eléctricos que se representan como ceros y unos (binario).

Nadie escribe en ceros y unos (bueno, casi nadie). Escribimos en un idioma intermedio, y un **traductor** lo convierte:

```
tu código en JavaScript  →  [intérprete]  →  instrucciones de máquina  →  resultado
```

En JavaScript ese traductor se llama **motor** y vive dentro del navegador:
- Chrome / Edge → **V8**
- Firefox → **SpiderMonkey**

Y cuando instalas **Node.js**, lo que haces es llevarte ese mismo motor fuera del navegador, para poder correr JavaScript en tu computadora. Eso es todo lo que es Node: *el motor de Chrome, suelto.*

> ⚠️ **Ojo con la palabra "intérprete":** significa que lee y ejecuta *línea por línea*, al vuelo. Si hay un error en la línea 20, las líneas 1 a 19 ya se ejecutaron. (Esto te va a morder más adelante. Ahora solo siembra la semilla.)

### ¿Y el binario?
Un cero o un uno es un interruptor: apagado o encendido. Con 8 interruptores puedes representar 256 números distintos (2⁸). Con suficientes interruptores, representas letras, fotos, canciones. Todo.

Pero no vas a escribir binario nunca. Es como preguntarte si para manejar un carro necesitas entender la química del combustible. No. Necesitas saber manejar.

---

## 4. Manos a la obra (10 minutos)

Vamos a ejecutar tu primera línea de código. No necesitas instalar nada.

1. Abre **Chrome** o **Edge**.
2. Presiona **F12** (o `Ctrl + Shift + J`). Se abre el panel de desarrollador.
3. Haz clic en la pestaña **Console** (Consola).
4. Escribe esto y presiona Enter:

```js
console.log("Hola, soy Luis y estoy aprendiendo a programar")
```

5. Deberías ver: `Hola, soy Luis y estoy aprendiendo a programar`

### ¿Qué acaba de pasar?

```js
console.log("...")
```

Se lee: **"consola, imprime esto"**.

- `console` → el objeto "consola" (la pantalla de abajo).
- `.log` → su acción de "registrar / imprimir".
- `"..."` → lo que quieres imprimir. Las comillas le dicen: *esto es texto, no lo interpretes, muéstralo tal cual*.

Y el `;` al final... en JavaScript es opcional, pero se usa por costumbre. Hoy no te preocupes por él.

### Prueba también

```js
2 + 2
```

Sin `console.log`. En la consola del navegador, el último valor se muestra solo. Verás `4`.

Ahora sí: **acabas de programar.**

---

## 5. Predice antes de ejecutar

Esta es la parte más importante de la clase. La diferencia entre alguien que *copia* y alguien que *entiende* es esta: **el que entiende predice.**

Sin ejecutar nada, escribe en tu hoja qué crees que va a salir en cada línea:

```js
1)  console.log(2 + 3 * 4)
2)  console.log("2" + 3)
3)  console.log("Hola" + " " + "mundo")
4)  console.log(10 / 4)
5)  console.log(2 + 3 + "4")
```

Luego ejecútalas en la consola, una por una, y anota si acertaste.

> 💡 **No te sientas mal si fallas.** Si aciertas todo, la clase fue demasiado fácil. Fallar la predicción es literalmente el momento en que aprendes: tu cerebro se da cuenta de que su modelo del mundo estaba mal, y lo corrige.

---

## 6. Los errores son parte del trabajo

Escribe esto a propósito, con un paréntesis faltante:

```js
console.log("hola"
```

Verás algo como:

```
Uncaught SyntaxError: missing ) after argument list
```

Traducción: *"falta un paréntesis para cerrar la lista de argumentos"*.

Ese mensaje no es un castigo, es un **mapa**. Te dice exactamente qué está mal y en qué línea. Un programador profesional lee errores todo el día; la diferencia es que dejó de asustarse.

> 🔑 **Lección para toda la vida:** nunca ignores un mensaje de error. Léelo completo, en voz alta si hace falta. El 80% de las veces te dice qué hacer.

---

## 7. Tu tarea

Abre `ejercicios/fase-0/dia-01.md` y complétalo. Son 3 bloques y un jefe:

- **Bloque A:** predicciones (5)
- **Bloque B:** tus primeros `console.log` (3)
- **Bloque C:** el jefe — describir un algoritmo de tu vida real
- **Bloque D:** bitácora (3 preguntas)

Tiempo estimado: 25-30 min. No lo dejes para mañana: el día 1 termina cuando el día 1 está hecho.

---

## 8. Cierre

Antes de cerrar, respóndete estas dos (no las escribas, solo piénsalas):

1. ¿Por qué el computador "no adivina"? ¿Qué consecuencia tiene eso cuando programo?
2. ¿Cuál fue la predicción que más te sorprendió?

Mañana, Día 2: **la terminal**. Vas a dejar de usar el ratón para mover archivos y empezar a darle órdenes directas a Windows.

---

## 📌 Resumen en 5 líneas

- CPU ejecuta, RAM es el mesón, disco es la despensa.
- Un programa es una lista de instrucciones exactas.
- El computador solo sabe guardar, leer, calcular, comparar, decidir y repetir.
- JavaScript se ejecuta con un motor (V8) que traduce tu código al vuelo.
- `console.log(...)` imprime. Y predecir la salida es la forma más rápida de aprender.
