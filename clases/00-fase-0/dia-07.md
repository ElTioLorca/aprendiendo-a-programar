# Día 7 — Repaso y planificación (semana 1 → semana 2)

**Formato:** 🔁 Repaso
**Tiempo:** 45 min
**Objetivo:** cerrar los tres cabos sueltos del Día 6, repasar todo, y planificar la semana 2.
**Entregable:** `ejercicios/fase-0/dia-07.md`

> Día 7 es el más ligero del sprint a propósito. Nada nuevo: solo atar cabos. El cerebro necesita días así para guardar lo aprendido.

---

## 0. Los tres cabos sueltos (15 min)

### Cabo 1 — B3 bien hecho (reasignación)

El Día 6 escribiste esto:

```js
const contador = 0
console.log("Contador: " + (contador + 1))
```

Funciona para mostrar "1", pero **no hace lo que pedía el ejercicio**: no *reasignó* nada. La pieza que falta es esta:

```js
let contador = 0
contador = contador + 1
console.log(contador)
```

Leamos la línea del medio: **"la caja `contador` ahora vale lo que valía antes, más uno."** Eso es reasignar, y es para lo único que existe `let`. `const` no puede hacer esto — por eso B3 pedía `let`.

Escríbelo tú en la hoja. Hasta que no escribas `x = x + 1` con tus dedos, la reasignación no es tuya.

### Cabo 2 — `propina.js` limpio

Tu `propina.js` tiene B1, B2 y B3 metidos adentro. **Un archivo = un programa.** `propina.js` debe contener *solo* la calculadora de propinas. Los ejercicios sueltos se prueban en la consola del navegador, o en un archivo aparte (`pruebas.js`) que no importa si queda sucio.

Borra todo lo que no sea propina y déjalo así (solo propina):

```js
const cuenta = 120
const propina = 0.20
const total = cuenta + (cuenta * propina)

console.log("Cuenta: " + cuenta)
console.log("Propina: " + (propina * 100) + "%")
console.log("Total: " + total)
```

### Cabo 3 — commit de `perfil.js`

`perfil.js` existe pero **no está commiteado**, y vive en `practicas/dia-6` (sin el 0). Commitéalo:

```
git add .
git commit -m "dia-06: perfil con variables"
git push
```

Y de ahora en adelante, carpetas con dos dígitos: `dia-07`, `dia-08`, `dia-09`…

---

## 1. El mini-test de la semana 1 (10 min)

Responde **sin mirar apuntes**. Si dudas en una, márcala: es exactamente lo que hay que repasar.

1. ¿Qué imprime `console.log("2" + 3)`?
2. ¿Cuánto da `10 % 4`?
3. ¿Para qué sirve `..` en la terminal?
4. ¿Cuál es la diferencia entre `git add` y `git commit`?
5. ¿`const` o `let` para un contador que sube de uno en uno? ¿Por qué?

---

## 2. Planifica la semana 2 (10 min)

Responde en tu hoja:

1. **Qué días** vas a programar esta semana (sé honesto, no el "yo ideal").
2. **A qué hora** del día (misma hora = hábito).
3. **Plan B:** si un día no puedes, ¿qué haces? (20 min de "modo express"? ¿lo mueves al finde?)

La semana 1 te demostró algo: **sí puedes sostenerlo** (5 días seguidos). La semana 2 es demostrar que puedes hacerlo *a propósito*, no a rachas de motivación.

---

## 3. Lo que viene en la semana 2

| Día | Formato | Tema |
|---|---|---|
| 8 | 📘 | Tipos de datos y `typeof` |
| 9 | 📘 | Operadores y `===` |
| 10 | 🎯 | Reto de strings |
| 11 | 📘 | Condicionales (`if`) |
| 12 | 🐛 | Caza de bugs |
| 13 | 🎲 | Día sorpresa |
| 14 | 🗣️ | Feynman (explicar sin mirar) |

Los condicionales (Día 11) son donde tu código empieza a **decidir**. Es el salto más grande desde las variables. Prepárate.

---

## 📌 Resumen

- `x = x + 1` es reasignar; es para lo que existe `let`.
- Un archivo = un programa. La consola es para probar.
- Terminar el día = commitear.
- El repaso sin mirar es lo que convierte "lo vi" en "lo sé".
