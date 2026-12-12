# Hoja de respuestas — Día 6

**Nombre:** Helyeser
**Fecha:** __________
**Tiempo real que me tomó:** ______ min

---

## Bloque A — Cierra la Fase 0 🔁

**A1.** Haz el commit de los typos y pega `git log --oneline`:

```
10ff933 (HEAD -> main, origin/main) corrijo typos de presentacion
cf7b886 Dia 5
3d4529a Antes de Dia 5
186b596 Modificacion de Linea 4
0890a02 dia-03: hola.js y presentacion.js
```

**A2.** Reescribe `propina.js` **con variables** y pega el código:

```js
const cuenta = 80;
const propina = 0.20;
const total = cuenta + (cuenta * propina);


console.log("Cuenta: " + cuenta)
console.log("Propina: " + (propina * 100) + "%")
console.log("Total: " + total)
```

**A3.** Ahora cambia la cuenta a `120` y pega solo la línea que editaste:

```
const cuenta = 120;
```

¿Cuántas líneas tuviste que editar esta vez? (la respuesta debería ser 1)

________una sola ______________

---

## Bloque B — Ejercicios 🔥

**B1.** Crea `const nombre` con tu nombre y usa `console.log(nombre)`:

```js
const nombre = "Helyeser Reinaldo Lorca Garcia";
console.log("Nombre: " + nombre)
```

**B2.** `const precio = 120` y `const descuento = 20`. Calcula el precio final y muéstralo:

```js
const precio = 120;
const descuento = 20;
const precioFinal = precio - precio * (descuento / 100);

console.log("Precio: " + precio)
console.log("Descuento: " + descuento + "%")
console.log("Precio Final: " + precioFinal)
```

**B3.** `let contador = 0`, súmale 1, y muéstralo. Escribe las DOS líneas:

```js
const contador = 0;
console.log("Contador: " + (contador + 1))
```

**B4.** Sin ejecutar: ¿qué pasa con esto?

```js
const ciudad = "Valencia"
ciudad = "Caracas"
```

Mi predicción: ________Error______________

¿Por qué? ________Porque estas intentando modificar una variable const y dicha variable se modifican ______________

**B5.** De estos dos, ¿cuál es mejor nombre y por qué?

```js
const a = 30
const edad = 30
```

_______Const Edad = es mas facil de leeer y entender en el codigo_______________

---

## Bloque C — El jefe 👹

Crea `practicas/dia-06/perfil.js`. Es tu perfil, pero **todo** debe salir de variables.

**Reglas:**
1. Variables: `nombre`, `edad` (usa `2026 - 1992`), `profesion`, `ciudad`, `sueldo`, `gastos`.
2. Imprime **5 líneas** usando **solo** las variables. Ningún número ni texto "pelado" dentro del `console.log`.
3. Al final, muestra cuánto te queda: `sueldo - gastos`.
4. Debe correr sin errores.

**Tu código:**

```js
const nombre = "Helyeser Reinaldo Lorca Garcia";
let edad = (2026-1992);
const profesion = "Analista";
const ciudad = "Caracas";
const sueldo = 440;
const gastos = 200;
const ahorro = sueldo - gastos;

console.log("Nombre: " + nombre);
console.log("Edad: " + edad);
console.log("Profesion: " + profesion);
console.log("Ciudad: " + ciudad);
console.log("Sueldo: " + sueldo);
console.log("Gastos: " + gastos);
console.log("Ahorro: " + ahorro);

```

**La salida real:**

```
Nombre: Helyeser Reinaldo Lorca Garcia
Edad: 34
Profesion: Analista
Ciudad: Caracas
Sueldo: 440
Gastos: 200
Ahorro: 240
```

**La prueba final:** cambia tu `ciudad` a otra. Confirma aquí que solo tocaste **una línea**:

__________Si solo cambie la constante Ciudad____________

---

## Bloque D — Bitácora 🔁

**D1.** ¿Qué se sintió cambiar un solo número y que todo se actualizara solo?

__________Realizado, todo mas rapdio____________

**D2.** ¿`let` y `const`: cuál usarías para tu edad, y por qué?

_______Let porque cambia cada año_______________

**D3.** Minutos reales: ___30___ min

---

## Cómo entregar

Dime **"listo, día 6"**. Voy a clonar tu repo y ejecutar `perfil.js`.

Bienvenido oficialmente a la Fase 1. 🚀
