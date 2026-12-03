# Quickstart — Harness en 5 pasos

## Para un proyecto nuevo

### Paso 1 — Requisitos y clona el kit fuera de tu proyecto
Asegúrate de tener **Node.js** instalado (`node -v` para verificar).

```bash
git clone <url-del-kit> ~/herramientas/harness-kit   # en cualquier sitio FUERA de tu proyecto; no lo copies dentro
```
Tu agente debe poder leer esa carpeta (p. ej. con la opción de directorios adicionales).

### Paso 2 — Abre Claude Code en tu proyecto
```bash
cd /tu/nuevo/proyecto
claude
```

### Paso 3 — Pega el prompt de inicialización
Pide al agente que lea `<ruta-al-kit>/prompts/01_init.md` y lo siga (o pega su contenido).

### Paso 4 — Responde las preguntas
La IA te preguntará sobre tu proyecto (nombre, tipo, stack, módulos, estado).
Las preguntas están documentadas en `<ruta-al-kit>/questionnaire/project_discovery.md` como referencia.
Si ya tienes documentación (`README.md`, `package.json`, etc.), díselo — la analizará directamente.

### Paso 5 — El harness queda listo
Al terminar tendrás en la raíz de tu proyecto:
```
CLAUDE.md                          ← contexto conciso para Claude Code (importa @AGENTS.md)
AGENTS.md                          ← núcleo mínimo universal + tabla de disparadores
docs/
└── AGENTS_REFERENCE.md            ← referencia extendida bajo demanda (roles, flujo, mapa del repo)
init.cjs                           ← salud del entorno y presupuesto de contexto (node init.cjs [--budget])
scripts/
├── harness-start.cjs              ← crea un workspace de tarea
├── harness-finish.cjs             ← archiva y cierra un workspace
├── harness-link-skills.cjs        ← copia .harness/skills/ al agente activo y actualiza .gitignore
├── harness-link-rules.cjs         ← copia las normas por ruta (.harness/path-rules/) a .claude/rules/ y genera INDEX.md
├── harness-merge-instructions.cjs ← fusiona AGENTS.md/CLAUDE.md/… con marcas
└── harness-lib.cjs                ← lógica común de start, finish, coherencia y presupuesto de contexto
.harness/
├── STATE.md                       ← backlog + decisiones (fuente de verdad)
├── PROFILE.md                     ← perfil del proyecto: DOC/MIXTO/CODE, decide si se instala un motor de código
├── skills/                        ← fuente canónica en Git de los skills del arnés
├── rules/
│   ├── orchestrator.md            ← reglas del agente orquestador
│   ├── git-reviewer.md            ← agente revisor de commits
│   └── {modulo}.md                ← uno por área del proyecto (backend, frontend, etc.)
├── workspaces/                    ← oficinas de trabajo temporales por tarea
├── kit-templates/                 ← plantillas mínimas que necesita `harness-merge-instructions --sync`
├── backups/                       ← copias de seguridad previas (local, ignorada por git)
└── logs/
    └── SUMMARY.md                 ← historial cronológico inverso (auto-generado)
.mcp.json                          ← servidor codebase-memory-mcp, solo si el perfil lo requiere
```

> **Motor de código y conocimiento:** un motor de código es **opcional** en cualquier perfil y se
> te pregunta una sola vez (por defecto: no). Sin él, el código se lee con Grep/Glob/Read. Las
> herramientas opcionales (`codegraph`, `codebase-memory`, `qmd`) tienen una guía cada una en
> `docs/busqueda/` de este kit (empieza por `INDEX.md`). El conocimiento (docs, `.harness/`, `plan/`)
> se consulta con `.harness/context/index.md`, el cerebro OKF si está instalado, y Grep/Read.

---

## Para lanzar una tarea con un sub-agente

```
1. Abre el chat (CLAUDE.md ya cargado)
2. Di: "Quiero trabajar en [tarea]"
3. La IA (Orquestador) ejecuta: node scripts/harness-start.cjs --task nombre_tarea
   → Crea .harness/workspaces/nombre_tarea/orden.md + session.md automáticamente
4. La IA (Orquestador) completa los criterios de aceptación en el orden.md ya creado
5. Abre una sesión nueva para el especialista y di:
   "Lee .harness/rules/{area}.md y ejecuta la tarea en .harness/workspaces/nombre_tarea/orden.md"
6. Al terminar el agente especialista, el orquestador cierra:
   node scripts/harness-finish.cjs --task nombre_tarea
   → Archiva la sesión, actualiza STATE.md y añade entrada a logs/SUMMARY.md
   ⚠️  Después del archivo, elimina físicamente .harness/workspaces/{tarea}/
      Asegúrate de que todo esté commiteado antes de ejecutar este paso.
```

---

## Para añadir un agente nuevo

```
1. Abre el chat con el contexto del proyecto (CLAUDE.md ya cargado)
2. Pega prompts/02_new_agent.md
3. Indica: nombre del agente, área, dependencias
4. La IA crea el fichero en .harness/rules/
```

---

## Tiempo estimado de setup

| Proyecto | Tiempo de setup |
|----------|----------------|
| Sin documentación previa | 45–90 minutos |
| Con docs existentes | 20–40 minutos |
| Solo añadir agente nuevo | 10–15 minutos |
