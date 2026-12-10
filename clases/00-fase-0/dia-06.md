# Día 6 — Variables (la caja con nombre)

**Formato:** 📘 Clase
**Tiempo:** 45-60 min
**Objetivo:** guardar un valor en una caja con nombre y usarlo sin repetirlo.
**Entregable:** `ejercicios/fase-0/dia-06.md`

> 🎉 **Hoy arranca la Fase 1 — JavaScript.** Todo lo demás (web, backend, Apps Script, tu bot de Discord) se construye sobre lo que empiezas hoy.

---

## 0. Repaso (2 min) — cierra la Fase 0

Los typos de `presentacion.js` están corregidos pero **sin commitear**. Ciérralo:

```
git add .
git commit -m "corrijo typos de presentacion"
git push
```

---

## 1. El dolor que sentiste ayer

Ayer, en tu hoja, escribiste esto:

> *"es molesto, creo que debería modificar 1 y se modifique en todo"*

Eso que pediste —exactamente eso— se llama **variable**. Ayer te obligué a sentir el problema. Hoy te doy la solución. El que sufre el problema, la valora; el que no, la olvida.

---

## 2. Qué es una variable

**Una caja con nombre pegado.**

```js
const cuenta = 80
```

Leámoslo pieza por pieza:

| Pieza | Qué significa |
|---|---|
| `const` | "voy a crear una caja sellada" |
| `cuenta` | la etiqueta que le pego a la caja |
| `=` | "mete adentro esto" (no es "igual a": es **asignar**) |
| `80` | el valor que va adentro |

Y aquí está el truco que lo cambia todo: **cuando escribes `cuenta` después, no estás escribiendo la palabra — estás abriendo la caja para ver qué hay.**

---

## 3. Tu calculadora, antes y después

**Ayer** (para cambiar la cuenta tocabas 3 lugares):

```js
console.log("Cuenta: 80")
console.log("Propina: 15%")
console.log("Total: " + (80 + (80 * 0.15)))
```

**Hoy** (para cambiar la cuenta tocas **1** lugar):

```js
const cuenta = 80
const porcentaje = 15
const propina = cuenta * porcentaje / 100
const total = cuenta + propina

console.log("Cuenta: " + cuenta)
console.log("Propina: " + porcentaje + "%")
console.log("Total: " + total)
```

Cambiar la cuenta de 80 a 120 ahora es editar **una sola línea**: `const cuenta = 120`. Las otras tres líneas se enteran solas, porque todas abren la misma caja.

Eso es exactamente lo que pediste ayer. Bienvenido a las variables.

---

## 4. `let` vs `const`

Dos tipos de caja:

| | Qué es | Cuándo usarla |
|---|---|---|
| `const` | Caja sellada: el valor **no** se reasigna | Por defecto, siempre |
| `let` | Caja abierta: puedes cambiar el valor | Solo cuando necesitas cambiarlo |

```js
let contador = 0
contador = contador + 1    // ahora la caja tiene 1
```

> **Regla de oro del principiante:** usa `const` por defecto. Si te das cuenta de que necesitas cambiar el valor, lo cambias a `let`. No al revés.

### El error que vas a ver (y te va a hacer gritar)

```js
const nombre = "Luis"
nombre = "Pedro"
```

```
TypeError: Assignment to constant variable
```

Traducción: *"intentaste cambiar el valor de una caja sellada"*. Y la solución no es borrar el error ni ponerle `let` a lo loco: es **preguntarte si `nombre` debe poder cambiar**. Si sí → `let`. Si no → no la cambies.

---

## 5. Los nombres importan (mucho)

| Mal | Bien | Por qué |
|---|---|---|
| `const x = 50` | `const edad = 50` | `x` no dice nada; `edad` se lee solo |
| `const preciodelcuarto` | `const precioDelCuarto` | separar palabras con mayúscula (camelCase) |
| `const dato1`, `const dato2` | `const nombre`, `const edad` | si les pones número, es que no tienen nombre |

Regla simple: **un nombre debe leerse como una frase.** Cuando dentro de 6 meses leas `const total = cuenta + propina`, no necesitas comentarios: se entiende solo.

---

## 6. Los 3 errores que vas a ver

| Mensaje | Qué pasó | Arreglo |
|---|---|---|
| `ReferenceError: cuenta is not defined` | Usaste una caja que no existe (typo, o la usaste antes de crearla) | Revisa cómo se llama la caja |
| `TypeError: Assignment to constant variable` | Cambiaste un `const` | Usa `let` o no la cambies |
| `SyntaxError: Identifier 'x' has already been declared` | Creaste dos cajas con el mismo nombre | Renombra una |

---

## 7. Lo que sigue

Mañana, Día 7: repaso + planificación de la semana. Nada nuevo. Luego viene tipos de datos (`typeof`), y de ahí, a operadores y condicionales.

Hoy, tu tarea: hacer que las variables trabajen para ti.

---

## 📌 Resumen en 5 líneas

- Variable = caja con nombre.
- `const` no cambia, `let` sí. Usa `const` por defecto.
- `=` es asignar ("mete adentro"), no "igual a".
- Cambiar un valor en un solo lugar y que se propague: ese es el poder.
- Un buen nombre se lee como una frase.
