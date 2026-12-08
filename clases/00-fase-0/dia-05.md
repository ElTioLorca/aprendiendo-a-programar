# Día 5 — Reto: calculadora de propinas (cierre de Fase 0)

**Formato:** 🏗️ Proyecto
**Tiempo:** 45-60 min
**Objetivo:** usar todo lo de la Fase 0 en un solo proyecto, de cero, sin clases nuevas.
**Entregable:** `practicas/dia-05/propina.js` + commit + push.

---

## 0. Antes de empezar

Sube el commit que te quedó pendiente ayer:

```
git push
```

Confirma que GitHub ya tiene el commit "Modificacion de Linea 4" (recarga la página del repo y míralo).

---

## 1. El reto

Construye un programa que imprima el **desglose de una cuenta de restaurante**. Solo con lo que ya sabes: `console.log`, aritmética y `node`.

**Reglas:**

1. Cuenta: **50**. Propina: **10%**.
2. Debe imprimir exactamente 3 líneas, en este orden:

```
Cuenta: 50
Propina: 5
Total a pagar: 55
```

3. El archivo se llama `propina.js` y vive en `practicas/dia-05/`.
4. Debe correr con `node propina.js` sin errores.

Usa la moneda que quieras (bolívares, dólares). Lo que importa es que **las cuentas cuadren**.

---

## 2. La regla de oro: primero el plan

No escribas una sola línea de código todavía.

En tu hoja de respuestas, escribe primero **los pasos** de lo que tiene que hacer el programa, en español. Recuerda el Día 1: el computador no adivina, y tú ya sabes descomponer una tarea en pasos.

Ejemplo de cómo se ve un buen plan:

> 1. Calcular cuánto es el 10% de 50.
> 2. Calcular el total sumando la propina.
> 3. Imprimir las tres líneas.

---

## 3. Pistas (solo si te trabas)

- 10% de 50 se calcula así: `50 * 0.10` → da `5`.
- El total: `50 + 5` → da `55`.
- Para imprimir: `console.log("Cuenta: " + 50)` o `console.log("Cuenta:", 50)`.

No te doy más. El resto lo escribes tú.

---

## 4. El dolor (esto es a propósito)

Ahora cambia el problema: la cuenta es **80** y la propina es **15%**.

Tendrás que editar números en varios lugares del archivo. **Eso es incómodo, y es exactamente lo que quiero que sientas.**

En tu hoja, responde: *"para cambiar la cuenta de 50 a 80 tuve que editar ___ números en ___ lugares."*

> Mañana (Día 6) vas a conocer la solución a ese dolor: las **variables**. Una caja con nombre donde guardas el `50` una sola vez y lo usas donde quieras. Por eso hoy te obligo a sentir el problema: el que no sufre el problema, no valora la solución.

---

## 5. Entrega

```
git add .
git commit -m "dia-05: calculadora de propinas"
git push
```

Pega la URL del repo en tu hoja.

---

## 6. Si apruebas: Fase 0 completa 🎉

Hace una semana no sabías qué era un programa. Hoy:

- Te mueves por la terminal sin ratón.
- Creas archivos y los ejecutas con Node.
- Lees mensajes de error y sabes qué te dicen.
- Tu código vive en GitHub con historial.

Eso es el taller completo. La Fase 1 —JavaScript de verdad— empieza con variables, y **ya la tienes calentada**.

---

## 📌 Resumen

- Plan en papel → código → ejecutar → commit → push.
- La propina es `cuenta * porcentaje / 100`.
- Sentir el dolor de repetir números es el preámbulo de las variables.
