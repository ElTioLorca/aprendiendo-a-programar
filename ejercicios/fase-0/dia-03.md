# Hoja de respuestas — Día 3

**Nombre:** Luis
**Fecha:** __________
**Tiempo real que me tomó:** ______ min

> Complétala en este archivo. Cuando termines, dime **"listo, día 3"**.

---

## Bloque A — El test de C2 (2 min)

Estás en `...\Programar\clases\00-fase-0`. Llega a `...\Programar\ejercicios\fase-0` sin ruta absoluta, en **un solo comando**.

**El comando que ejecuté:**

```
PS C:\Users\lhely> cd C:\Users\lhely\OneDrive\Documentos\Programar\clases\00-fase-0
PS C:\Users\lhely\OneDrive\Documentos\Programar\clases\00-fase-0> cd ..\
PS C:\Users\lhely\OneDrive\Documentos\Programar\clases> cd ..\
PS C:\Users\lhely\OneDrive\Documentos\Programar> cd .\ejercicios\
PS C:\Users\lhely\OneDrive\Documentos\Programar\ejercicios> cd .\fase-0\
PS C:\Users\lhely\OneDrive\Documentos\Programar\ejercicios\fase-0>
```

**La salida de `pwd` después:**

```
PS C:\Users\lhely> cd C:\Users\lhely\OneDrive\Documentos\Programar\clases\00-fase-0
PS C:\Users\lhely\OneDrive\Documentos\Programar\clases\00-fase-0> cd C:\Users\lhely\OneDrive\Documentos\Programar\ejercicios\fase-0
PS C:\Users\lhely\OneDrive\Documentos\Programar\ejercicios\fase-0>
```

¿Salió o falló? ____Salio_

---

## Bloque B — Tu primer archivo 💪

**B1.** Pega el contenido final de `practicas\dia-03\hola.js`:

```js
console.log("Hola desde un archivo")
console.log(2 + 2)
```

**B2.** Pega la salida de `node practicas\dia-03\hola.js`:

```
Hola desde un archivo
4
```

**B3.** ¿Por qué falló cuando escribiste `node hola.js` desde la raíz del proyecto? Explícalo en una línea:

___Porque el archivo no encontro en la carpeta de programar se encontraba en una sub carpeta, al no colocarse la ruta correcta genero el error

**B4.** Pega el error completo que te dio al borrar la comilla a propósito:

```
C:\Users\lhely\OneDrive\Documentos\Programar\practicas\dia-03\hola.js:1
console.log("Hola desde un archivo
            ^^^^^^^^^^^^^^^^^^^^^^

    at wrapSafe (node:internal/modules/cjs/loader:1804:18)
    at Module._compile (node:internal/modules/cjs/loader:1845:20)
    at Module.load (node:internal/modules/cjs/loader:1594:32)
    at Module._load (node:internal/modules/cjs/loader:1396:12)
    at wrapModuleLoad (node:internal/modules/cjs/loader:255:19)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:154:5)
    at node:internal/main/run_main_module:33:47

Node.js v24.18.0
```

**B5.** De ese error, ¿qué te dijo la línea del archivo (por ejemplo `hola.js:1`)?

_______que el error estaba en ese archivo y en la linea 1

---

## Bloque C — El jefe 👹

Crea `practicas\dia-03\presentacion.js`. Es tu tarjeta de presentación en la terminal.

**Reglas:**
1. Exactamente **5 líneas** de `console.log`.
2. Línea 1: tu nombre completo.
3. Línea 2: a qué te dedicas.
4. Línea 3: qué estás aprendiendo.
5. Línea 4: **una cuenta con números** (por ejemplo `2026 - 1992`).
6. Línea 5: una frase de cierre.
7. **Al menos una línea debe mezclar texto y número** usando `+`.
8. Debe correr con `node presentacion.js` **sin errores**.

**Tu código:**

```js
console.log("Helyeser Reinaldo Lorca Garica")
console.log("me dedico a ser Analista de Conducotres en Ridery")
console.log("Aprendo a programar con Deepseek")
console.log(2026-1992-34)
console.log("Espero esta ves poder aprender mas y conseguir vivir de esto porque tengo mas de " + (2026-1992) + " años y no quiero seguir perdiendo el tiempo en cosas que no me gustan") 
```

**La salida real** (cópiala tal cual, no la inventes):

```
Helyeser Reinaldo Lorca Garica
me dedico a ser Analista de Conducotres en Ridery
Aprendo a programar con Deepseek
0
Espero esta ves poder aprender mas y conseguir vivir de esto porque tengo mas de 34 años y no quiero seguir perdiendo el tiempo en cosas que no me gustan
```

🎁 **Reto opcional (2 min):** que las líneas formen un cuadro con guiones arriba y abajo. Si te sale, pásame también esa versión.

console.log("----------------------------------------------------------------------------------------------------------------------------------------------------------------------------")
console.log("Helyeser Reinaldo Lorca Garica")
console.log("me dedico a ser Analista de Conducotres en Ridery")
console.log("Aprendo a programar con Deepseek")
console.log(2026-1992-34)
console.log("Espero esta ves poder aprender mas y conseguir vivir de esto porque tengo mas de " + (2026-1992) + " años y no quiero seguir perdiendo el tiempo en cosas que no me gustan")
console.log("---------------------------------------------------------------------------------------------------------------------------------------------------------------------------") 

---

## Bloque D — Bitácora 🔁

**D1.** ¿Qué se sintió escribir código en un archivo y ejecutarlo, comparado con la consola del navegador?

_______Se sintio super bien, me costo un poco pero logre conseguirlo y si con consola es super mas sencillo y a la vez mas rappido de entender_______________

**D2.** ¿Qué te costó más?

______Lo que queria escribir________________

**D3.** ¿Qué quedó que **no** entendiste?

_______por ahora nada todo bien_______________

**D4.** Minutos reales: __40____ min

---

## Cómo entregar

Dime **"listo, día 3"**.

Ojo: si en el Bloque B me pegas una salida que no coincide con tu código, lo voy a notar. Ejecuta de verdad — es la única forma de que el error te enseñe.
