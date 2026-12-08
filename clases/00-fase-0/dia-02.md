# Día 2 — La terminal (darle órdenes a Windows sin ratón)

**Formato:** 📘 Clase
**Tiempo:** 60 min
**Objetivo:** moverte por el sistema de archivos y ejecutar programas escribiendo, no haciendo clic.
**Entregable:** `ejercicios/fase-0/dia-02.md`

---

## 0. Repaso (5 min)

Tres cosas que quedaron del Día 1. Van en la hoja de hoy:

1. **C1:** reescribe los pasos **3, 5, 8 y 10** sin la palabra "y". Un paso = una acción.
2. **A2:** no basta con "uno es texto y el otro número". Explica **qué le pasa al `3`** antes de unirse al `"2"`.
3. **A4:** explica con tus palabras la diferencia entre `/` y `%` (te lo expliqué en el chat).

---

## 1. ¿Por qué una terminal en 2026?

Porque el ratón es para explorar y la terminal es para **trabajar**.

El explorador de archivos es un menú con fotos: bonito, cómodo, y te obliga a mirar. La terminal es el mostrador donde pides exactamente lo que quieres sin dar vueltas. Lo que con el ratón son cuatro clics (abrir, buscar, arrastrar, confirmar), aquí es una línea.

Pero la razón de verdad es otra, y es la que importa para ti:

> **Todos los servidores del mundo son una terminal.**

Cuando en la Fase 4 despliegues tu API en Render o Railway, no va a haber un Windows con íconos y fondo de pantalla. Va a haber una pantalla negra y un cursor parpadeando. El que no sabe terminal no puede desplegar, no puede leer logs, no puede arreglar nada a las 11 de la noche.

Y hay un tercer motivo: la terminal **no miente**. Si algo falla, te dice por qué, en una línea. El ratón te esconde los errores; la terminal te los enseña.

---

## 2. El sistema de archivos es un árbol

Todo en tu computadora cuelga de un tronco: `C:\`.

```
C:\
├── Users
│   └── lhely
│       └── OneDrive
│           └── Documentos
│               └── Programar
│                   ├── PENSUM.md
│                   ├── clases
│                   └── ejercicios
├── Windows
└── Program Files
```

### Ruta absoluta vs. ruta relativa

| Tipo | Ejemplo | Analogía |
|---|---|---|
| **Absoluta** | `C:\Users\lhely\OneDrive\Documentos\Programar` | "Avenida Bolívar, torre 3, piso 2, oficina 4". La dirección completa, funciona desde cualquier parte. |
| **Relativa** | `ejercicios\fase-0` | "la casa de al lado". Solo funciona si ya estás parado en el lugar correcto. |

Y dos atajos que vas a usar todo el tiempo:

- `.` → **aquí** (la carpeta donde estoy).
- `..` → **la de arriba** (la carpeta que me contiene).

`..\..\clases` significa: "sube uno, sube otro, y entra a clases".

> ⚠️ En Windows las rutas usan `\` (backslash). En internet y en la mayoría de documentación vas a ver `/` (slash). No es que uno esté mal: es que Windows es el raro. En la terminal de Windows funcionan los dos.

---

## 3. Los 6 comandos que importan hoy

| Comando | Qué hace | En español |
|---|---|---|
| `pwd` | Muestra dónde estás | "¿cuál es mi dirección?" |
| `dir` o `ls` | Lista lo que hay | "¿qué hay en esta habitación?" |
| `cd carpeta` | Entra a una carpeta | "camina hacia adentro" |
| `cd ..` | Sube a la carpeta padre | "devuélvete" |
| `mkdir nombre` | Crea una carpeta | "haz una habitación nueva" |
| `clear` | Limpia la pantalla | "borra la pizarra" (no borra archivos) |

Son seis. No necesitas cien. Con estos seis haces el 90% del trabajo diario de un programador.

---

## 4. Los dos superpoderes

Si de esta clase solo te llevas dos cosas, que sean estas:

### 🪄 Tab — autocompletar

Escribe `cd Doc` y presiona **Tab**. Se completa solo: `Documentos`.

- Te ahorra errores de tipeo (la causa #1 de "no such file or directory").
- Te deja ver qué hay dentro de una carpeta: escribe `cd ` y presiona Tab dos veces.

**Nunca escribas una ruta larga a mano. Usa Tab.**

### 🕰️ Flecha arriba — historial

Presiona ↑ y te devuelve el comando anterior. ↓ baja. Puedes repetir un comando sin escribirlo.

La diferencia entre alguien lento y alguien rápido en la terminal no es talento: es que uno escribe y el otro recuerda.

---

## 5. Manos a la obra (15 min)

Sigue esto tal cual. Si algo falla, no sigas a ciegas: lee el error.

1. Abre la terminal: `Win + X` → **Terminal** (o **Windows PowerShell**).
2. Ve a tu carpeta del curso:
   ```
   cd C:\Users\lhely\OneDrive\Documentos\Programar
   ```
3. Mira dónde estás y qué hay:
   ```
   pwd
   dir
   ```
   Deberías ver `PENSUM.md`, `PROGRESO.md`, `clases`, `ejercicios`, `CONTEXTO.md`.
4. Crea una carpeta de práctica:
   ```
   mkdir practicas
   ```
5. Entra, y crea otra adentro:
   ```
   cd practicas
   mkdir dia-02
   cd dia-02
   pwd
   ```
6. Ahora devuélvete, uno a uno:
   ```
   cd ..
   pwd
   cd ..
   pwd
   ```
   Fíjate cómo cambia `pwd` cada vez. **Ahí está todo el concepto de rutas.**
7. Por último, comprueba que Node existe:
   ```
   node --version
   ```
   Debe responder algo como `v24.18.0`.

> 💡 **Truco:** si escribes `cd` sin nada y presionas Enter, te muestra dónde estás. Útil cuando te pierdes.

---

## 6. Los errores que vas a ver (y qué significan)

| Mensaje | Qué pasó | Cómo se arregla |
|---|---|---|
| `cd: no such file or directory` | Esa carpeta no existe o está mal escrita | Usa Tab. Revisa mayúsculas. |
| `No se puede encontrar la ruta` | Ruta con espacios sin comillas | Ponle comillas: `cd "C:\Mi carpeta"` |
| `mkdir: ya existe` | La carpeta ya estaba ahí | No es grave, sigue. |
| Escribes `cd` y no pasa nada visible | No, sí pasó: cambiaste de carpeta | `pwd` para confirmar |

Ninguno de estos errores rompe nada. La terminal es mucho más segura que el ratón: no puedes borrar una foto por accidente escribiendo `cd`.

---

## 7. Lo que sigue

Mañana, Día 3: **VS Code + tu primer archivo `.js` ejecutado con Node**. Vas a escribir código en un archivo de verdad, no en la consola del navegador.

Hoy solo tienes que sobrevivir a la terminal. Es fea. Se le agarra cariño.

---

## 📌 Resumen en 5 líneas

- Todo archivo cuelga de `C:\`. Cada carpeta es una rama del árbol.
- Ruta absoluta = dirección completa. Ruta relativa = desde donde estás.
- `.` es aquí, `..` es arriba.
- Seis comandos: `pwd`, `dir`, `cd`, `cd ..`, `mkdir`, `clear`.
- Tab autocompleta, flecha arriba repite. Esos dos te hacen rápido.
