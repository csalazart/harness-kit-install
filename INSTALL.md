# Guía de Instalación — Harness Engineering Kit
> Para instalar el sistema en un proyecto nuevo o existente.
> Tiempo estimado: 5 minutos de tu parte + 20-45 minutos de la IA configurando todo.

---

## Lo que necesitas antes de empezar

- [ ] **Node.js** instalado en tu máquina → [nodejs.org](https://nodejs.org) (descarga la versión LTS)
- [ ] **`codebase-memory-mcp`** — solo si tu proyecto resulta perfil CODE, o MIXTO y decides activarlo (lo decide el agente durante la instalación, ver PASO 4)
- [ ] **Claude Code** (u otro agente IA) abierto en tu proyecto
- [ ] El kit (esta misma carpeta que estás leyendo) clonado o descargado **fuera de tu proyecto**, y tu agente con permiso para leerla

Verifica Node.js abriendo una terminal y ejecutando:
```
node -v
```
Debe mostrar algo como `v20.x.x`. Si da error, instálalo primero.

---

## PASO 1 — Clona o descarga el kit fuera de tu proyecto

Clona o descarga el kit en una carpeta cualquiera **fuera** de tu proyecto (por ejemplo
`~/herramientas/harness-kit`). **No lo copies dentro del proyecto**: el agente lee de esa carpeta y
escribe solo en tu proyecto. Todo lo que el harness necesita después de instalar queda dentro de
`.harness/` y `scripts/`.

```
~/herramientas/harness-kit-install/   ← el kit (clon local)
mi-proyecto/
├── src/              ← tu código (si ya existe)
├── package.json      ← tus archivos (si ya existen)
└── ...
```

Tu agente tiene que poder **leer** la carpeta del kit (por ejemplo con la opción de directorios
adicionales de su herramienta). Si no puede, se detendrá y te lo dirá.

> **Si tu proyecto está vacío**, no pasa nada — la IA construirá la estructura desde cero.

---

## PASO 2 — Abre tu agente IA en la carpeta del proyecto

Abre el chat de tu agente IA (Claude Code, Gemini, etc.) apuntando a la raíz de tu proyecto.

- **Claude Code:** abre la terminal en la carpeta del proyecto y escribe `claude`
- **Gemini / otro:** ábrelo normalmente y asegúrate de que esté viendo la carpeta del proyecto

---

## PASO 3 — Envía este mensaje al agente IA

Copia y pega **exactamente** este mensaje en el chat:

```
Lee el fichero <ruta-al-kit>/prompts/01_init.md y sigue todas las instrucciones que contiene.
Empieza por la Fase A (descubrimiento) antes de hacer nada más.
```

Eso es todo lo que tienes que escribir. El agente hará el resto.

---

## PASO 4 — Responde las preguntas del agente

El agente te hará preguntas sobre tu proyecto. Son preguntas simples:

- ¿Cómo se llama tu proyecto?
- ¿Para qué sirve?
- ¿Qué tecnologías usa? (si no lo sabes exactamente, describe lo que puedes)
- ¿En qué estado está? (¿es nuevo? ¿ya tiene código?)

> Si ya tienes un `README.md`, `package.json` u otra documentación,
> díselo al agente — los leerá directamente y necesitará preguntarte menos cosas.

---

## PASO 5 — Espera a que el agente termine

El agente construirá toda la infraestructura automáticamente. Al terminar verás:

```
✅ [HARNESS OK]
```

Y tu proyecto tendrá esta estructura nueva:

```
mi-proyecto/
│
├── CLAUDE.md              ← instrucciones concisas del proyecto para Claude Code (@AGENTS.md)
├── AGENTS.md              ← núcleo mínimo universal (funciona con cualquier IA)
├── init.cjs               ← verificador de salud y presupuesto de contexto (node init.cjs [--budget])
│
├── scripts/
│   ├── harness-start.cjs  ← crea una zona de trabajo por tarea
│   ├── harness-finish.cjs ← archiva y cierra la zona de trabajo
│   ├── harness-link-skills.cjs ← copia los skills al agente IA activo y los registra en .gitignore
│   ├── harness-guard-env.cjs   ← barrera: bloquea leer/editar .env con credenciales (permite .env.example)
│   ├── harness-link-hooks.cjs  ← registra esa barrera como hook/plugin en cada agente detectado
│   ├── harness-merge-instructions.cjs ← fusiona AGENTS.md/CLAUDE.md/… con marcas (y retira bloques obsoletos intactos), sin pisar tu contenido
│   ├── harness-lib.cjs    ← lógica común de start, finish, coherencia y presupuesto (no la renombres)
│   └── harness-agents.json ← matriz de agentes IA soportados
│
├── .harness/
│   ├── STATE.md           ← tu lista de tareas y decisiones (fuente de verdad)
│   ├── PROFILE.md         ← perfil del proyecto (DOC/MIXTO/CODE) y qué motor de código se instaló
│   ├── context/           ← contexto del proyecto para la IA
│   ├── skills/            ← fuente canónica en Git de las habilidades del arnés
│   ├── rules/             ← reglas por área del proyecto
│   ├── workspaces/        ← zonas de trabajo temporales por tarea
│   ├── kit-templates/     ← plantillas mínimas que necesita `harness-merge-instructions --sync`
│   ├── backups/           ← copias de seguridad previas (local, ignorada por git)
│   └── logs/              ← historial de tareas completadas
│
├── docs/
│   └── AGENTS_REFERENCE.md ← referencia extendida y mapa del repositorio bajo demanda
│
├── .mcp.json              ← servidor del motor de código — solo si elegiste uno (es opcional)
│
└── .claude/skills/        ← copia local de skills para tu agente activo (p. ej. Claude o Gemini; ignorada en Git)
```

El kit sigue en su carpeta fuera del proyecto: no hace falta conservarlo para que el harness
funcione, pero lo necesitas para actualizar el esqueleto más adelante.

---

## PASO 6 — Verifica que todo funciona

Ejecuta en la terminal:

```
node init.cjs
```

Debes ver `[HARNESS OK]` al final (y puedes usar `node init.cjs --budget` si quieres inspeccionar el desglose del presupuesto de contexto cargado por sesión). Si ves errores, el propio agente te ayudará a resolverlos.

---

## ¿Y ahora qué?

A partir de aquí, **cada vez que abras el chat** con el agente:

1. Al abrir una sesión nueva, se ejecuta `node init.cjs` una sola vez para verificar que el entorno está sano
2. El agente lee el núcleo ligero `CLAUDE.md` / `AGENTS.md` y `.harness/context/activeContext.md`
3. Consulta `.harness/STATE.md` o `docs/AGENTS_REFERENCE.md` según lo que requiera la tarea
4. Está listo para trabajar

Cuando quieras hacer algo, simplemente dile al agente qué necesitas.
Para tareas no triviales, el agente creará automáticamente una zona de trabajo aislada,
ejecutará el trabajo allí y lo archivará al terminar.

---

## Preguntas frecuentes

**¿Y si mi proyecto ya tiene el harness instalado (o ficheros del kit)?**
El mismo mensaje del Paso 3 sirve. Si ya hay algo de lo que el kit instala o edita, el agente
hace antes una **copia de seguridad** en `.harness/backups/<fecha>/` (con un manifiesto de rutas)
y, si el proyecto es un repo git, trabaja en la rama `harness/actualizar-esqueleto`. Si el
esqueleto es de una versión anterior detecta qué falta (scripts, módulo, comprobación de
coherencia de `init.cjs`, marcas de workspaces), te propone un plan de actualización y no toca
nada hasta que lo apruebes; si no hay nada que ajustar, te lo dice y se detiene. No cambia el
contenido de tu proyecto. Si tienes una copia vieja de `harness-kit-install/` dentro del proyecto
(método antiguo), ya no hace falta: el agente te lo dice pero no la elimina.

**¿Tengo que entender todo lo que crea la IA?**
No. El sistema está diseñado para que la IA lo gestione sola. Tú solo necesitas
leer `.harness/STATE.md` de vez en cuando para ver el estado de tu proyecto.

**¿Qué pasa si ya tengo un proyecto con código?**
Perfecto — la IA analizará lo que ya tienes y adaptará el sistema a tu código existente.
No borra ni modifica tu código.

**¿Funciona con agentes distintos a Claude Code?**
Sí. `AGENTS.md` es el protocolo universal. Funciona con Gemini, GPT, Cursor, Copilot,
y cualquier otro agente. Los skills de `.harness/skills/` se copian automáticamente a la carpeta correcta
de cada agente detectado durante la instalación (y se ignoran en Git para evitar duplicados).

**¿Puedo reinstalar si algo salió mal?**
Sí. Vuelve al Paso 3 y dile al agente:
`"El harness no quedó bien instalado, por favor revisa y completa la instalación leyendo <ruta-al-kit>/prompts/01_init.md"`

**¿Es obligatorio un motor de código (`codebase-memory`, `codegraph`)?**
No. Es opcional en cualquier perfil: el agente te pregunta una sola vez y, por defecto, no se
instala nada y el código se busca con `grep`/`Glob`/`Read`. Un motor mejora el rendimiento en
proyectos grandes. Las guías para instalar, configurar y usar cada herramienta (`codegraph`,
`codebase-memory` y `qmd`, esta última para documentos) y un índice que dice cuál conviene
para qué están en `docs/busqueda/INDEX.md` del kit. La decisión queda en `.harness/PROFILE.md`.

**¿Puedo usar `codegraph` en lugar de `codebase-memory-mcp`?**
Sí: el motor del grafo de código es seleccionable. Durante la instalación el agente te
pregunta si prefieres `codebase-memory`, `codegraph` o `auto` (decide él con criterios
explícitos y te lo explica). Solo se instala uno; queda en `.harness/PROFILE.md`.

**¿Por qué mi proyecto no tiene `codebase-memory-mcp` instalado?**
Porque tu perfil es DOC (poco código, o un proyecto de infraestructura/configuración
sin lógica de aplicación que un LSP pueda resolver), o porque tu perfil es MIXTO y
decidiste no activarlo por el coste de contexto que añade en cada ventana. Ambos
casos son correctos, no un fallo de instalación — revisa `.harness/PROFILE.md`
para ver el motivo registrado.

---

> Kit versión 1.10.1 · Para más detalles técnicos ver `QUICKSTART.md`
