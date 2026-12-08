# Día 4 — Git y GitHub (el tiempo de tu código)

**Formato:** 📘 Clase
**Tiempo:** 45-60 min
**Objetivo:** guardar tu código con historial y subirlo a internet, para que nunca se pierda y empiece tu portafolio.
**Entregable:** `ejercicios/fase-0/dia-04.md`

---

## 0. Repaso (3 min) — el bug del 0

Tu `presentacion.js` imprime esto en la línea 4:

```
0
```

Y querías imprimir tu edad: **34**.

`2026-1992-34` se lee de izquierda a derecha: `2026 - 1992 = 34`, y luego `34 - 34 = 0`. Restaste tu edad dos veces. Corrígelo **antes** de empezar con Git (te lo pido en la hoja).

> Lección: el programa corrió "sin errores" y aun así estaba mal. **Correr no basta: hay que leer lo que imprime.**

Y el test de C2 en una sola línea, si no lo hiciste: `cd ..\..\ejercicios\fase-0`.

---

## 1. El problema que resuelve Git

Imagina que mañana editas tu `presentacion.js`, lo rompes, y no sabes cómo volver a la versión de hoy. ¿Qué haces? ¿Copias y pegas el archivo y lo llamas `presentacion_final_v2_ya_esta_ves_si.bak`? Todos lo hemos hecho. Es un desastre.

**Git es una máquina del tiempo para tus archivos.** Cada vez que le dices "guarda esto", hace una **foto completa** del proyecto. Puedes volver a cualquier foto, comparar dos fotos, y ver exactamente qué cambió, cuándo y por qué.

En videojuegos lo llaman *save point*. Antes de pelear con el jefe, guardas partida. Si mueres, vuelves al save. Git es eso.

---

## 2. Git ≠ GitHub

La confusión número uno. Son dos cosas distintas:

| | Qué es | Dónde vive |
|---|---|---|
| **Git** | La máquina del tiempo (el programa) | En **tu** computadora |
| **GitHub** | El sitio web donde guardas las fotos en internet | En la nube |

Git funciona sin internet. GitHub es el respaldo público y tu portafolio. Una empresa te va a contratar mirando tu GitHub, no tu disco duro.

---

## 3. El ciclo de 3 pasos

Git no guarda todo automáticamente. Tú le dices *qué* guardar. Imagina que preparas una maleta para un viaje:

1. **Working directory** — tu escritorio, donde editas. Todo desordenado.
2. **Staging area** — la maleta. Vas metiendo lo que quieres llevar.
3. **Commit** — cierras la maleta y le pones una etiqueta: "ropa de playa, semana 1".

En comandos:

```
git add .          →  "mete TODO en la maleta"
git commit -m "..."→  "cierra la maleta con esta etiqueta"
```

Eso es el 80% de Git. Todo lo demás es detalle.

---

## 4. Los 6 comandos que importan hoy

| Comando | Qué hace |
|---|---|
| `git init` | Crea la máquina del tiempo en esta carpeta (una sola vez) |
| `git status` | "¿Qué ha cambiado?" — pregúntalo a cada rato |
| `git add .` | Mete todo en la maleta |
| `git commit -m "mensaje"` | Guarda la foto con etiqueta |
| `git log --oneline` | Lista todas las fotos |
| `git push` | Sube las fotos a GitHub |

---

## 5. Primer commit (15 min)

Abre la terminal en la raíz del proyecto (`C:\Users\lhely\OneDrive\Documentos\Programar`).

**Paso 1 — tu nombre (una sola vez en la vida):**

```
git config --global user.name "Helyeser Reinaldo Lorca Garcia"
git config --global user.email "tucorreo@gmail.com"
```

Ese nombre va a salir en **todo** lo que subas. Es tu firma.

**Paso 2 — crear la máquina del tiempo:**

```
git init
```

**Paso 3 — mirar qué hay:**

```
git status
```

Va a salir una lista de archivos en rojo (sin guardar todavía). Es Git diciéndote: "veo todo esto, pero no lo he guardado".

**Paso 4 — meter a la maleta:**

```
git add .
```

**Paso 5 — cerrar con etiqueta:**

```
git commit -m "dia-03: hola.js y presentacion.js"
```

¡Primer save point! Escribe `git log --oneline` y verás tu primer commit con un código raro al lado (un hash, su huella digital).

---

## 6. Subirlo a GitHub (10 min)

**Paso 1:** crea una cuenta en `github.com` (si no la tienes).

**Paso 2:** botón verde **New repository** → nombre: `aprendiendo-a-programar` → **Create**. Deja todo lo demás como está.

**Paso 3:** conecta tu máquina del tiempo con GitHub:

```
git remote add origin https://github.com/TUUSUARIO/aprendiendo-a-programar.git
```

(con tu usuario real, no "TUUSUARIO").

**Paso 4:** sube las fotos:

```
git push -u origin main
```

> Si te aparece una ventana del navegador pidiendo que inicies sesión en GitHub, hazlo y autoriza. Es normal la primera vez.

Al terminar, recarga la página del repo en GitHub y verás tus archivos: `PENSUM.md`, `clases/`, `practicas/`… **Tu código ya vive en internet.**

---

## 7. Los mensajes de commit son para el futuro tú

Escribe lo que *hiciste*, no lo que *sentiste*:

| Mal | Bien |
|---|---|
| `cambios` | `agrego presentacion.js` |
| `final` | `arreglo la linea que imprimia 0` |
| `asdf` | `dia-04: primer commit del proyecto` |

En seis meses vas a mirar tu historial y no vas a recordar qué era "cambios". El futuro tú te va a odiar si escribes `asdf`.

---

## 8. Lo que sigue

Mañana, Día 5: **reto integrador**. Nada nuevo, solo usar todo lo que sabes (terminal + archivos + `console.log` + Git) para construir una calculadora de propinas. Ahí vas a ver si de verdad entendiste o si solo venías copiando.

---

## 📌 Resumen en 5 líneas

- Git = máquina del tiempo local. GitHub = respaldo en internet.
- El ciclo: editar → `git add .` → `git commit -m "..."`.
- `git status` es tu mejor amigo: pregunta antes de guardar.
- `git push` sube todo a GitHub. Ahí vive tu portafolio.
- Un commit con mensaje claro vale por diez con "cambios".
