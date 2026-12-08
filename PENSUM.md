# Pensum: de cero a programador profesional

**Alumno:** Helyeser — backend-oriented, con Google Sheets en el trabajo, bots de Discord como hobby
**Coach:** DSH
**Inicio:** 2026-11-29
**Dedicación:** 1 hora/día de lunes a viernes (piso). Sábado y domingo: opcionales y bienvenidos.
**Sprint inicial:** 21 días de contacto diario
**Duración estimada:** ~500 h de trabajo real → 18-24 meses a 5 h/semana, 14-18 meses si le metes el finde

---

## 0. Lo que cambió respecto al plan original

| Antes | Ahora | Por qué |
|---|---|---|
| Clases de 2 h | Clases de 45-60 min | Tu unidad real es 1 hora. El plan se adapta a ti, no al revés. |
| 3 clases/semana | 5 días/semana | La constancia diaria construye el hábito; 3 días sueltos no. |
| Calendario fijo | Sprint de 21 días con formatos rotando | Has intentado y desistido varias veces. El enemigo no es la dificultad, es el aburrimiento del día 9. |
| Sin proyecto personal | Hilo Discord desde la Fase 1 | Aprender construyendo lo que ya quieres construir. |
| IA disponible | Protocolo anti-IA para ejercicios | Tú lo pediste, y es la decisión correcta. |

---

## 1. La promesa (y la verdad)

### Hitos, no un solo final

Nadie aguanta 2 años mirando una meta lejana. Así que el camino tiene 5 hitos. Cada uno es un punto donde ya puedes hacer algo que hoy no puedes.

| Hito | Cuándo (a 5 h/sem) | Qué significa |
|---|---|---|
| **1. Escribes código solo** | mes 1 | Resuelves problemas pequeños sin copiar. |
| **2. Automatizas tu trabajo** | mes 3-4 | Apps Script real + primeras APIs. Tu jefe lo nota. |
| **3. Construyes una app completa** | mes 8-10 | Front + back + base de datos + deploy. |
| **4. Junior contratable** | mes 14-16 | 6+ proyectos, portafolio, puedes pasar una entrevista técnica. |
| **5. Pro** | 2-3 años | Con trabajo real, equipo real, código ajeno. |

### La verdad incómoda
- 1 hora al día **sí** cambia una vida, pero solo si es casi todos los días durante mucho tiempo. No hay atajo, y quien te venda uno te está vendiendo humo.
- Los primeros 21 días no son para aprender mucho: son para demostrarte que **sí puedes sostenerlo**.
- "Pro" no se aprende en un pensum. Se aprende trabajando con gente mejor que tú. Este pensum te lleva hasta la puerta y te enseña a abrirla.

---

## 2. Mapa de la ruta

```
FASE 0  El taller            (1-2 sem)  terminal, VS Code, Git
   ↓
FASE 1  JavaScript           (10-12 sem)  el idioma. La base de TODO.
   ↓
FASE 2  La web               (7-8 sem)   HTML, CSS, DOM, APIs
   ↓
FASE 3  Apps Script          (4 sem)     ⭐ automatizas tu trabajo
   ↓
FASE 4  Backend con Node     (10-12 sem) ⭐ APIs, SQL, auth + tu bot de Discord
   ↓
FASE 5  TypeScript + React   (8-9 sem)   frontend moderno
   ↓
FASE 6  Python backend       (6-7 sem)   FastAPI, SQLAlchemy
   ↓
FASE 7  Nivel pro            (6 sem)     algoritmos, Docker, CI/CD, cloud
```

**Por qué este orden**

| Decisión | Motivo |
|---|---|
| JS primero | Corre en navegador, en servidor y en Apps Script. Un solo idioma para tres mundos. |
| Web antes que backend | No puedes diseñar una API si no entiendes qué hace el cliente con ella. |
| Apps Script en la fase 3 | Ya sabes JS → victoria rápida y aplicable mañana en tu trabajo. |
| Node antes que Python | Refuerza lo aprendido. Python se vuelve "lo mismo con otra sintaxis". |
| Discord bot en la fase 4 | Es Node + eventos + APIs: el proyecto perfecto para backend. |
| Pro al final | Los patrones solo tienen sentido después de sufrir un proyecto real. |

### El hilo de Discord 🎮

Tu hobby convertido en currículo. Aparece tres veces:

| Cuándo | Qué construyes | Qué aprendes |
|---|---|---|
| Fin de Fase 1 | **El cerebro del bot**: simulador de comandos en consola (`!ping`, `!roll 20`, `!quote`) | Funciones, arrays, objetos, loops |
| Fase 4 | **El bot real**: conexión a Discord con `discord.js`, slash commands, deploy | Node, APIs, eventos, async, deploy |
| Fase 7 | **El bot serio**: base de datos, niveles, cooldowns, logs | SQL, arquitectura, observabilidad |

---

## 3. La hora de estudio

La misma estructura todos los días. La repetición es el método: tu cerebro deja de gastar energía en "¿qué hago ahora?" y la usa para aprender.

| Min | Bloque | Qué pasa |
|---|---|---|
| 0-5 | **Repaso** | 2 preguntas de ayer + 1 error de la bitácora. |
| 5-10 | **Objetivo** | Leo la meta del día y el entregable. Una sola cosa. |
| 10-30 | **Tema nuevo** | Explicación como si tuvieras 10 años + demo donde **tú predices** la salida. |
| 30-50 | **Práctica** | Ejercicios. Aquí es donde de verdad aprendes. |
| 50-60 | **Cierre** | Bitácora (¿qué me costó?), commit, y marcar el día. |

**La tarea no se acumula.** Si no terminaste los ejercicios, quedan como calentamiento de mañana. Nunca arrastras deuda: arrastras contexto.

### Los 6 formatos (rotan, para que no te aburras)

| Formato | Qué es | Por qué existe |
|---|---|---|
| 📘 **Clase** | Tema nuevo + práctica | El pan de cada día |
| 🎯 **Reto** | Solo problemas, cero teoría | Consolidar sin aburrirte |
| 🐛 **Caza de bugs** | Te doy código roto y lo arreglas | Depurar enseña más que escribir |
| 🗣️ **Feynman** | Explicas lo aprendido sin mirar nada | Si no lo explicas, no lo sabes |
| 🏗️ **Proyecto** | Construir algo completo | La única prueba real |
| 🔁 **Repaso** | Ejercicios de días anteriores al azar | Memoria de largo plazo |

---

## 4. El sprint de 21 días

**La regla:** 21 días seguidos con al menos 1 hora de contacto real con código, de lunes a viernes.
- Sábado y domingo son **opcionales**: si entras, cuenta y adelantas. Si no, no pasa nada y no rompe la racha.
- **Día de contacto mínimo:** si un día estás destruido, 20 minutos de un ejercicio cuentan como día (pero no para el sello de la semana).
- **Regla de los 2 minutos:** si no tienes ganas, abre el editor y escribe una línea. El 90% de las veces sigues. El problema casi nunca es el tiempo, es empezar.

| Día | Formato | Tema | Entregable |
|---|---|---|---|
| 1 | 📘 | Qué es programar + tu primera línea de código | Predicciones + algoritmo del café |
| 2 | 📘 | La terminal: dar órdenes sin ratón | 12 comandos ejecutados |
| 3 | 📘 | VS Code y tu primer archivo `.js` | `hola.js` funcionando |
| 4 | 📘 | Git y GitHub: tu historial | Repo publicado |
| 5 | 🏗️ | Reto integrador de la semana | Calculadora de propinas |
| 6 | 📘 | Variables: cajas con nombre | 6 ejercicios |
| 7 | 🔁 | Repaso ligero + planificar semana 2 | Bitácora al día |
| 8 | 📘 | Tipos de datos y `typeof` | 6 ejercicios |
| 9 | 📘 | Operadores y `==` vs `===` | 6 ejercicios |
| 10 | 🎯 | Reto de strings | 5 problemas |
| 11 | 📘 | Condicionales: el `if` | 6 ejercicios |
| 12 | 🐛 | Caza de bugs: condicionales rotos | 5 bugs corregidos |
| 13 | 🎲 | Sorpresa: mezcla de todo lo anterior | 4 ejercicios al azar |
| 14 | 🗣️ | Explicar variables, tipos y condicionales | Audio de 3 min |
| 15 | 📘 | Bucles: `for` y `while` | 6 ejercicios |
| 16 | 🎯 | Reto de patrones con bucles | 5 patrones |
| 17 | 📘 | Funciones I: entrada → máquina → salida | 6 ejercicios |
| 18 | 📘 | Funciones II: arrow, scope, return | 6 ejercicios |
| 19 | 🏗️ | Proyecto: calculadora de consola | Versión 1 |
| 20 | 🏗️ | Proyecto: terminarla + README | Versión final |
| 21 | 🧪 | Examen de 21 días + retrospectiva | 5 ejercicios, 60 min |

Al terminar el día 21, la Fase 0 está completa y llevas 12 clases de JavaScript.

---

## 5. Cómo reviso tus ejercicios

| Criterio | Pregunta | 0 | 3 |
|---|---|---|---|
| **Funciona** | ¿Resuelve el problema, incluidos los casos raros? | Se cae con datos vacíos o negativos | Pasa todo, incluidos los bordes |
| **Se entiende** | ¿Otro lo lee sin preguntarte nada? | Nombres `a`, `b`, `x1` | Nombres que se leen como frases |
| **No se rompe** | ¿Valida lo que entra y maneja el error? | `TypeError` en producción | Mensaje claro y el programa sigue |
| **Estilo** | ¿Sigue las reglas del lenguaje? | Mezcla `let`/`var`, 200 líneas por función | Consistente, funciones pequeñas |

**Aprobado = 9/12 o más, con 3/3 en "Funciona".**

### Protocolo de feedback
1. **Regla de las 3:** máximo 3 correcciones por entrega. Más no se retiene.
2. **Sándwich honesto:** 2 cosas bien (concretas) → correcciones → siguiente paso.
3. **Explícamelo:** antes de aprobar, me cuentas en 3 frases qué hace tu código.
4. **Semáforo:** 🟢 aprobado / 🟡 aprobado con observaciones / 🔴 repetir con pistas.

### Pistas graduadas (nunca la solución de una)
1. **Pregunta guía:** "¿Qué pasa si el array viene vacío?"
2. **Pseudocódigo:** los pasos en español, sin sintaxis.
3. **Solución explicada:** solo tras 2 intentos tuyos documentados. Al día siguiente la reescribes de memoria.

---

## 6. Protocolo anti-IA (el que tú pediste)

Esto es lo que separa "usar IA" de "aprender". La IA es un tutor, no una calculadora.

| Situación | ✅ Permitido | ❌ Prohibido |
|---|---|---|
| Durante un ejercicio | Nada. IA cerrada, incluido yo. | Pegar el enunciado y copiar la respuesta |
| Después de intentarlo 20 min | Pedirme una **pista** (nivel 1 o 2) | Pedirme la solución |
| Cuando ya lo resolviste | Comparar con mi solución y discutir diferencias | — |
| Para entender un error | Pegar el error y preguntar "¿por qué pasa esto?" | Pegar el error y pedir el código arreglado |
| Para repasar | Que te haga preguntas | Que te haga el resumen |

**Cómo detecto la copia:** te pido que cambies una línea y explique qué pasa. Si el código no es tuyo, se cae solo. Y si lo detecto, lo reescribes de cero. No es castigo: es que el atajo de hoy es el muro de mañana.

**Tu propia regla:** *si no puedo explicar cada línea, no la escribí yo.*

---

## 7. Las 12 reglas del juego

1. **No avanzo sin checkpoint.** Si dices "dale, sigamos", te freno.
2. **Todo va a GitHub.** Cada día es un commit. Tu portafolio se construye solo.
3. **No copias código que no puedas explicar.** Ni de IA, ni de YouTube, ni mío.
4. **20 minutos solo antes de pedir ayuda.** El dolor de intentarlo es el aprendizaje.
5. **Cada error va a la bitácora.** Se repasa cada clase. Error repetido = clase de repaso.
6. **Se escribe, no se lee.** Nada de "ya vi el video".
7. **Constancia > intensidad.** 5 días de 1 h valen más que 1 día de 6 h.
8. **Pausas reales.** 50 min de foco, 10 de descanso sin celular.
9. **Un proyecto, un README.** Se explica: qué hace, cómo se corre, qué aprendí.
10. **El finde es bonus, no deuda.** Si entras, cuenta. Si no, no rompe nada.
11. **Día malo no es día perdido.** 20 minutos cuentan. Volver al día siguiente es la habilidad.
12. **Pregunta "¿por qué?" hasta el fondo.** Si no sabes por qué existe algo, no lo entendiste.

---

## 8. Fase por fase

### FASE 0 — El taller (4 clases · ~6 h · días 1-5 del sprint)

**Objetivo:** dejar de ser usuario de computadora y empezar a darle órdenes.

| # | Clase | Qué aprendes |
|---|---|---|
| 0.1 | Qué es programar | CPU, RAM, disco. Qué hace un programa. Primera línea de código. |
| 0.2 | La terminal | Rutas, `cd`, `ls`, `mkdir`, ejecutar `node`. |
| 0.3 | VS Code | Carpetas, extensiones, atajos, terminal integrada. |
| 0.4 | Git y GitHub | Repo, commit, rama, push, README. |

**Entregable:** repo `aprendiendo-a-programar` con README y 10 commits decentes.
**Checkpoint 🟢:** me explicas qué es un commit sin usar la palabra "commit".

---

### FASE 1 — JavaScript (24 clases · ~55 h · ~10-12 semanas)

**Objetivo:** pensar en datos y pasos. La fase más importante: si la haces bien, todo lo demás se acelera.

| # | Clase | Qué aprendes |
|---|---|---|
| 1.1 | Dónde vive JS | Navegador, Node, consola. Qué es un runtime. |
| 1.2 | Variables | `let`/`const`. La caja con nombre. |
| 1.3 | Tipos | string, number, boolean, null, undefined, `typeof`. |
| 1.4 | Operadores | Aritmética, comparación, `==` vs `===`. |
| 1.5 | Strings I | Índices, `length`, `slice`, mayúsculas. |
| 1.6 | Strings II | Template literals, `includes`, `replace`, `split`/`join`. |
| 1.7 | Condicionales | `if`/`else`, lógicos, truthy/falsy. |
| 1.8 | Ternario y `switch` | Cuándo cada uno es la herramienta correcta. |
| 1.9 | Bucles I | `for`, `while`, contadores, acumuladores. |
| 1.10 | Bucles II | `for...of`, `for...in`, `break`/`continue`. |
| 1.11 | Funciones I | Declaración, parámetros, `return`. |
| 1.12 | Funciones II | Arrow, scope, hoisting, funciones como valores. |
| 1.13 | Arrays I | Crear, indexar, `push`/`pop`, recorrer. |
| 1.14 | Arrays II | `map`, `filter`, `find`, `some`, `every`. |
| 1.15 | Arrays III | `reduce`, `sort`, inmutabilidad. |
| 1.16 | Objetos I | Propiedades, métodos, anidados. |
| 1.17 | Objetos II | Desestructuración, spread/rest, `Object.*`. |
| 1.18 | JSON | `parse`/`stringify`, guardar datos. |
| 1.19 | Errores | `try`/`catch`, `throw`, breakpoints. |
| 1.20 | Módulos y npm | `import`/`export`, `package.json`, scripts. |
| 1.21 | Asincronía I | Call stack, event loop, callbacks. |
| 1.22 | Asincronía II | Promesas, `Promise.all`. |
| 1.23 | Asincronía III | `async`/`await`, `fetch`. |
| 1.24 | Clases | Clases, `this`, prototipos, getters/setters. |

**Proyectos:** calculadora → agenda de contactos CLI → gestor de gastos (JSON) → **cerebro del bot de Discord**.
**Checkpoint 🟢:** examen práctico de 2 h + code review del gestor de gastos. Aprobado con 80%.

> ⚠️ Aquí abandona la mayoría. No por difícil, sino por aburrido. Por eso cada día termina con algo que **funciona y se ve**.

---

### FASE 2 — La web (16 clases · ~40 h · ~7-8 semanas)

**Objetivo:** entender qué pasa entre escribir una URL y ver la página.

| # | Clase | Qué aprendes |
|---|---|---|
| 2.1 | Cómo funciona la web | Cliente/servidor, DNS, HTTP. |
| 2.2 | HTML I | Estructura, etiquetas semánticas. |
| 2.3 | HTML II | Enlaces, imágenes, listas, tablas. |
| 2.4 | HTML III | Formularios, inputs, validación nativa. |
| 2.5 | Accesibilidad | `alt`, `label`, contraste, teclado. |
| 2.6 | CSS I | Selectores, especificidad, box model. |
| 2.7 | CSS II | Colores, tipografía, unidades, variables. |
| 2.8 | CSS III | Flexbox. |
| 2.9 | CSS IV | Grid. |
| 2.10 | CSS V | Responsive, mobile first. |
| 2.11 | DOM I | Seleccionar y modificar elementos. |
| 2.12 | DOM II | Crear, borrar, clases y estilos. |
| 2.13 | Eventos | `addEventListener`, burbujeo, delegación. |
| 2.14 | Formularios con JS | `preventDefault`, validar, mostrar errores. |
| 2.15 | APIs desde el navegador | `fetch`, loading/error/empty, CORS. |
| 2.16 | Persistencia | `localStorage` + integrador. |

**Proyectos:** página personal responsive → dashboard con API pública.
**Checkpoint 🟢:** funciona en móvil y escritorio, y me explicas qué es CORS.

---

### FASE 3 — Apps Script (8 clases · ~20 h · ~4 semanas)

**Objetivo:** automatizar tu trabajo real. El módulo con mejor retorno de tiempo invertido.

| # | Clase | Qué aprendes |
|---|---|---|
| 3.1 | El entorno | Editor, primer script, `Logger.log`, permisos. |
| 3.2 | Leer y escribir Sheets | `SpreadsheetApp`, rangos, `getDataRange`. |
| 3.3 | Manipular hojas | Crear, copiar, ordenar, fórmulas desde código. |
| 3.4 | Triggers | `onEdit`, `onOpen`, por tiempo. |
| 3.5 | Correos y reportes | `MailApp`, PDF, consolidar hojas. |
| 3.6 | Web Apps | `doGet`/`doPost`, HTML Service, formularios internos. |
| 3.7 | APIs externas y Drive | `UrlFetchApp`, archivos, integraciones. |
| 3.8 | Proyecto de trabajo | Automatización real de tu día a día. |

**Entregable:** una automatización que uses de verdad y ahorre tiempo medible.
**Checkpoint 🟢:** la corres delante de mí y explicas qué dispara qué.

---

### FASE 4 — Backend con Node.js (20 clases · ~55 h · ~10-12 semanas)

**Objetivo:** tu zona. Construir el motor, no la carrocería.

| # | Clase | Qué aprendes |
|---|---|---|
| 4.1 | Node a fondo | Runtime, event loop, `fs`, `path`, `process`. |
| 4.2 | HTTP a mano | Servidor sin framework. |
| 4.3 | Express | Rutas, params, query, body. |
| 4.4 | Middlewares | Orden, errores, CORS. |
| 4.5 | Diseño REST | Recursos, verbos, status codes, versionado. |
| 4.6 | Validación | Zod, sanitización. |
| 4.7 | SQL I | Modelo relacional, CRUD. |
| 4.8 | SQL II | `JOIN`, `GROUP BY`, índices. |
| 4.9 | DB en Node | Postgres/SQLite, pool, migraciones. |
| 4.10 | ORM | Prisma o Drizzle. |
| 4.11 | Auth I | Hash, registro, login. |
| 4.12 | Auth II | Sesiones vs JWT, cookies, roles. |
| 4.13 | Seguridad | OWASP: inyección, XSS, CSRF, rate limit. |
| 4.14 | Arquitectura | Rutas → servicios → repositorios. |
| 4.15 | Testing | Vitest, supertest, TDD. |
| 4.16 | Config y logs | Variables de entorno, logging. |
| 4.17 | Documentación | OpenAPI/Swagger. |
| 4.18 | Extras | Archivos, emails, jobs. |
| 4.19 | Deploy | Docker, Render/Railway, GitHub Actions. |
| 4.20 | Proyecto | API completa con tests y deploy. |

**Proyectos:** API de inventario/turnos + **bot de Discord real**.
**Checkpoint 🟢:** explicas el flujo completo de un request.

---

### FASE 5 — TypeScript + React (18 clases · ~45 h · ~8-9 semanas)

**Objetivo:** frontend moderno que consume **tu** API.

| # | Clase | Qué aprendes |
|---|---|---|
| 5.1 | TS I | Por qué existe, tipos, inferencia. |
| 5.2 | TS II | Interfaces, unions, genéricos. |
| 5.3 | TS real | `tsconfig`, `strict`, migrar JS. |
| 5.4 | React I | Componentes, JSX. |
| 5.5 | React II | Props y `useState`. |
| 5.6 | React III | Listas, `key`, condicionales. |
| 5.7 | React IV | Eventos y formularios controlados. |
| 5.8 | React V | `useEffect`, datos del servidor. |
| 5.9 | React VI | Loading/error/empty, custom hooks. |
| 5.10 | Estado global | Context o Zustand. |
| 5.11 | Rutas | React Router o App Router. |
| 5.12 | Estilos | Tailwind. |
| 5.13 | UI y a11y | Componentes reutilizables. |
| 5.14 | Conectar la API | Auth, tokens, sesión. |
| 5.15 | Next.js | Server components, fetching. |
| 5.16 | Deploy | Vercel, variables. |
| 5.17 | Full-stack I | CRUD con login. |
| 5.18 | Full-stack II | App con valor real. |

**Checkpoint 🟢:** deploy funcionando + arquitectura explicada en 5 min.

---

### FASE 6 — Python backend (16 clases · ~35 h · ~6-7 semanas)

**Objetivo:** el segundo backend. Mismos conceptos, otro ecosistema.

| # | Clase | Qué aprendes |
|---|---|---|
| 6.1 | Python base | Sintaxis, tipos, diferencias con JS. |
| 6.2 | Colecciones | Listas, dicts, comprensiones. |
| 6.3 | Funciones y módulos | `venv`, `pip`. |
| 6.4 | POO | Clases, dataclasses. |
| 6.5 | Errores y archivos | Excepciones, JSON, CSV. |
| 6.6 | Entorno pro | `uv`/`poetry`. |
| 6.7 | FastAPI I | Primera API, Pydantic. |
| 6.8 | FastAPI II | Validación, dependencias, docs. |
| 6.9 | Base de datos | SQLAlchemy + Alembic. |
| 6.10 | Auth | JWT en FastAPI. |
| 6.11 | Testing | `pytest`. |
| 6.12 | Integración web | CORS, contratos, front. |
| 6.13 | Automatización | `requests`, BeautifulSoup, cron. |
| 6.14 | Datos | Pandas básico. |
| 6.15 | Deploy | Docker + Render/Fly. |
| 6.16 | Proyecto | API Python integrada a web o Sheets. |

**Checkpoint 🟢:** la misma funcionalidad que en Node, ahora en Python, y explicas qué cambió.

---

### FASE 7 — Nivel pro (14 clases · ~30 h · ~6 semanas)

**Objetivo:** código que funciona → código que aguanta.

| # | Clase | Qué aprendes |
|---|---|---|
| 7.1 | Algoritmos I | Big-O, arrays, hash maps. |
| 7.2 | Algoritmos II | Recursión, búsqueda, ordenamiento. |
| 7.3 | Estructuras | Pilas, colas, árboles. |
| 7.4 | Arquitectura | Capas, hexagonal, cuándo NO abstraer. |
| 7.5 | Calidad | ESLint, Prettier, husky. |
| 7.6 | Testing avanzado | Cobertura, mocks, Playwright. |
| 7.7 | Docker | Imágenes, compose, multi-stage. |
| 7.8 | CI/CD | Pipelines, entornos, rollback. |
| 7.9 | Cloud | AWS/GCP, storage, serverless. |
| 7.10 | Colas | Redis, BullMQ, idempotencia. |
| 7.11 | Performance | Caché, profiling. |
| 7.12 | Seguridad | OWASP a fondo, secretos. |
| 7.13 | Observabilidad | Logs, métricas, Sentry. |
| 7.14 | Equipo | Git flow, code review, inglés técnico. |

**Checkpoint 🟢:** tomas un proyecto viejo, lo refactorizas con 5 cosas de esta fase y documentas el antes/después.

---

## 9. Los 12 proyectos del portafolio

| # | Fase | Proyecto | Qué demuestra |
|---|---|---|---|
| 1 | 0 | Repo personal con README | Que sabes usar Git |
| 2 | 1 | Calculadora de consola | Lógica y funciones |
| 3 | 1 | Agenda de contactos CLI | Arrays, objetos, persistencia |
| 4 | 1 | Gestor de gastos (JSON) | Todo lo anterior + async |
| 5 | 1 | Cerebro del bot de Discord | Lógica de comandos |
| 6 | 2 | Página personal responsive | HTML/CSS |
| 7 | 2 | Dashboard con API pública | DOM + fetch |
| 8 | 3 | Automatización de tu trabajo | Apps Script real |
| 9 | 4 | API con auth, tests y deploy | Backend serio |
| 10 | 4 | Bot de Discord funcional | Node + APIs + eventos |
| 11 | 5 | Full-stack (front + API) | Integración completa |
| 12 | 6 | API en Python | Segundo lenguaje |

---

## 10. Herramientas y costos

Todo gratis. Ya tienes Node 24, Python 3.12 y Git instalados.

| Uso | Herramienta |
|---|---|
| Editor | VS Code |
| Terminal | Windows Terminal |
| Versionado | Git + GitHub |
| DB local | SQLite / Postgres en Docker |
| DB nube | Neon o Supabase (free) |
| Deploy | Render / Railway / Fly / Vercel |
| Práctica extra | Exercism, Codewars, Advent of Code |

---

## 11. Cómo medimos el progreso

- **Días de racha** — el indicador más importante del primer mes.
- **Ejercicios aprobados 🟢** — el número real de avance.
- **Sellos de fase** — 8 en total.
- **Errores resueltos** — cada uno documentado vale más que 10 ejercicios fáciles.
- **Proyectos desplegados** — 12 al final.

Todo vive en `PROGRESO.md`.

---

## 12. Después del pensum

1. **Trabaja con gente mejor que tú.** Un año de code reviews reales vale más que tres de tutoriales.
2. **Lee código ajeno.** Open source que ya uses.
3. **Aprende a escribir RFCs y a discutir trade-offs.**
4. **Especialízate.** Backend tiene ramas: datos, infra, seguridad, plataforma.
5. **Inglés técnico.** No bilingüe: leer documentación sin traductor.
6. **Enseña.** Explicar es la forma más rápida de descubrir lo que no sabes.

---

## 13. Primer paso

El Día 1 está en `clases/00-fase-0/dia-01.md`. La hoja de respuestas, en `ejercicios/fase-0/dia-01.md`.

Cuando termines, me dices **"listo, día 1"** y lo reviso con la rúbrica.

Y una promesa: **no voy a dejarte pasar con lagunas**, aunque te frustre. Sobre todo cuando te frustre.
