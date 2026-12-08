# Día 3 — VS Code y tu primer archivo `.js`

**Formato:** 📘 Clase
**Tiempo:** 45-60 min (no 10, no 20: hoy escribes código de verdad)
**Objetivo:** crear un archivo, escribir código, ejecutarlo con Node y leer sus errores.
**Entregable:** `ejercicios/fase-0/dia-03.md`

---

## 0. Repaso (2 min) — el test de C2

Estás acá:

```
C:\Users\lhely\OneDrive\Documentos\Programar\clases\00-fase-0
```

Y quieres llegar acá:

```
C:\Users\lhely\OneDrive\Documentos\Programar\ejercicios\fase-0
```

**Sin ruta absoluta.** Todo en un comando. Ese es el test de ayer. Escríbelo en la hoja y ejecútalo antes de seguir.

---

## 1. ¿Por qué un archivo y no la consola?

La consola del navegador es un **borrador**. Escribes, ves el resultado, y cuando cierras la pestaña… se fue. Nada quedó.

Un **archivo** es un cuaderno. Se guarda, se corrige, se puede volver atrás, se puede compartir, y en el Día 4 va a terminar en GitHub.

> La consola es para probar ideas. El archivo es para construir cosas.

Todo lo que hagas de aquí en adelante —el bot de Discord, la API, el script de Sheets— va a vivir en archivos.

---

## 2. Instala VS Code (5 min)

1. Ve a `code.visualstudio.com`
2. Descarga la versión para Windows.
3. Instala con "Siguiente" en todo (deja las opciones por defecto).
4. Ábrelo.

Es gratis y es el editor que usa la mayoría del mundo. No es el único, pero es el estándar.

---

## 3. Abre la carpeta (no el archivo)

Esto es importante y casi todo el mundo lo hace mal la primera vez:

**Archivo → Abrir carpeta… → `C:\Users\lhely\OneDrive\Documentos\Programar`**

> ⚠️ Abre la **carpeta**, no un archivo suelto. Cuando abres la carpeta, VS Code te muestra todo el árbol a la izquierda. Ahí vive tu proyecto.

Y fíjate en algo: el panel izquierdo **es el mismo árbol que viste ayer en la terminal**. `Programar` → `clases` → `00-fase-0`. La terminal te lo mostró como texto, VS Code te lo muestra como íconos. Es la misma cosa. Eso era el Día 2: aprender a ver el árbol.

---

## 4. Tu primer archivo

1. En el panel izquierdo, busca la carpeta `practicas` (la creaste ayer).
2. Clic derecho → **Nueva carpeta** → `dia-03`
3. Clic derecho sobre `dia-03` → **Nuevo archivo** → `hola.js`

Ojo con la extensión: **`.js`**. No `.txt`, no `.js.txt`. Si Windows te agrega `.txt` escondido, el archivo no va a correr.

Escribe dentro:

```js
console.log("Hola desde un archivo")
console.log(2 + 2)
```

**Guarda con `Ctrl + S`.** Si no guardas, el archivo en disco sigue vacío y Node va a ejecutar la versión vieja. Este es el error más común de todos los principiantes, y no da ningún mensaje: simplemente "no pasa nada".

---

## 5. Ejecutarlo

Abre la terminal **dentro de VS Code**: `Ctrl + ñ` (o menú Ver → Terminal).

Te va a abrir una terminal ya parada en la carpeta del proyecto. Escribe:

```
node practicas\dia-03\hola.js
```

Y verás:

```
Hola desde un archivo
4
```

**Acabas de ejecutar un programa.** No en una consola de juguete: un archivo tuyo, guardado en tu disco, ejecutado por Node.

### Y ahora la conexión con ayer

Prueba esto, desde la raíz del proyecto:

```
node hola.js
```

Falla. ¿Por qué? **Porque `hola.js` no está en la raíz: está en `practicas\dia-03`.** Node busca el archivo relativo a donde estás parado. Exactamente la lección de rutas relativas del Día 2.

Dos formas de arreglarlo:
- `node practicas\dia-03\hola.js` (ruta relativa desde donde estás)
- `cd practicas\dia-03` y después `node hola.js`

Es la misma idea que `cd`: **el archivo se busca desde donde estás parado.**

---

## 6. Rompe el programa a propósito

Aprender a leer errores es más importante que aprender a escribir código. Vamos a provocar uno.

Borra la comilla de cierre de la primera línea:

```js
console.log("Hola desde un archivo)
```

Guarda y ejecuta. Vas a ver algo como:

```
practicas\dia-03\hola.js:1
console.log("Hola desde un archivo)
            ^

SyntaxError: Invalid or unexpected token
```

Lee eso con calma. Te está diciendo **tres cosas**:

1. **Dónde:** `practicas\dia-03\hola.js:1` → archivo y línea 1.
2. **Qué:** te muestra la línea exacta y señala con `^` el punto donde se rompió.
3. **Por qué:** `SyntaxError` = error de sintaxis, o sea, escribiste algo que JavaScript no puede ni leer.

Arregla la comilla, guarda, ejecuta. Vuelve a funcionar.

> 🔑 **Regla para toda la vida:** el error no es un castigo, es un mapa. Léelo completo, empieza por la línea del archivo, y mira el `^`.

---

## 7. Cuatro atajos que valen oro

| Atajo | Qué hace |
|---|---|
| `Ctrl + S` | Guardar. **El más importante.** Sin esto, nada de lo demás importa. |
| `Ctrl + ñ` | Abrir/cerrar la terminal integrada. |
| `Ctrl + P` | Buscar un archivo por nombre, al instante. |
| `Ctrl + Shift + P` | La paleta de comandos: "haz cualquier cosa" escribiendo su nombre. |

Con esos cuatro ya trabajas más rápido que el 90% de la gente que empieza.

---

## 8. Lo que sigue

Mañana, Día 4: **Git y GitHub**. Vas a guardar todo esto en internet, con historial, para que no se pierda nunca y para que empiece a formarse tu portafolio.

Hoy, tu tarea: hacer que `presentacion.js` corra. Es tu primera tarjeta de presentación.

---

## 📌 Resumen en 5 líneas

- La consola es borrador; el archivo es cuaderno.
- Abre la **carpeta**, no el archivo, para que VS Code entienda el proyecto.
- `Ctrl + S` antes de ejecutar. Siempre.
- `node ruta\archivo.js` — y la ruta se busca desde donde estás parado.
- El error te dice archivo, línea y motivo. Leerlo es la mitad del oficio.
