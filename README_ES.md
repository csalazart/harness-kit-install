# Harness Engineering Kit

**Dale un método a tu agente de código: una tarea cada vez, un relevo por escrito y un comando que demuestra que funciona.**

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
![Node.js](https://img.shields.io/badge/node.js-required-339933)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

[English](README.md) · **Español**

[Inicio rápido](#inicio-rápido) · [En acción](#míralo-en-acción) · [Guía](QUICKSTART_ES.md) · [Historial](CHANGELOG_ES.md) · [Licencia](#licencia)

> Versión: 1.10.1 | Actualizado: 2026-12-11 | [Historial de cambios](CHANGELOG_ES.md)

---

## Por qué

Los agentes de código pierden el contexto entre sesiones, se desvían de la tarea y dan el trabajo
por hecho sin comprobarlo. Este kit instala en tu proyecto un arnés que mantiene al agente en una
sola tarea, deja registro de lo ocurrido y exige verificar antes de avanzar.

---

## Míralo en acción

La comprobación del harness falla antes de empezar una tarea, así que el agente se detiene sin
tocar código, explica la causa y propone el arreglo.

![Informe de fallo del harness: tabla de comprobaciones y comandos de arreglo](samples/capture-full_ES.png)

[Sobre este ejemplo](samples/README_ES.md)

---

## Inicio rápido

1. Clona el kit **fuera** de tu proyecto:

   ```
   git clone https://github.com/csalazart/harness-kit-install.git
   ```

2. Abre tu agente dentro de tu proyecto y pídele:

   ```
   Lee <ruta-al-kit>/prompts/01_init.md y síguelo
   ```

3. Comprueba el resultado:

   ```
   node init.cjs
   ```

Más detalle en la [guía de inicio rápido](QUICKSTART_ES.md).

---

## ¿Qué es este kit?

Este kit convierte a una IA de "generador de texto" en un **ingeniero responsable y autónomo** que puede trabajar en un proyecto de forma persistente, verificable y sin descarrilarse.

Usa una **arquitectura Lean basada en Workspaces**: cada tarea recibe un workspace aislado con su briefing (`orden.md`) y área de trabajo (`session.md`). Los sub-agentes trabajan con contexto individual y acceso completo al código. Los resultados se archivan automáticamente.

### Motor de código y capa de conocimiento

El **código fuente** lo sirve un **motor de código** (AST + resolución semántica de
llamadas, se reindexa gratis), o ninguno, según un **perfil** de proyecto calculado por
el tamaño del código: **DOC** (0–20 ficheros), **MIXTO** (21–100) o **CODE** (>100). En todos
los perfiles el motor es **opcional**: `grep`/`Glob`/`Read` son la base y el harness funciona igual
sin él; un proyecto grande simplemente se beneficia más de uno.

La **capa de conocimiento** (`.harness/`, `docs/`, `plan/`) no tiene índice: se consulta
con `.harness/context/index.md`, el cerebro OKF si está instalado (ver harness-okf más
abajo) y Grep/Read. Las herramientas de búsqueda opcionales (`codegraph`, `codebase-memory`,
`qmd`) tienen una guía cada una y un índice en este kit: [`docs/busqueda/INDEX.md`](docs/busqueda/INDEX.md).

El **motor de código** es seleccionable: `codebase-memory-mcp`, `codegraph` (alternativa) o
`auto`, donde la IA elige el que mejor encaje con el proyecto. Solo corre uno a la vez; la elección
queda registrada en `.harness/PROFILE.md`.

### Proyecto hermano: harness-okf

[harness-okf](https://github.com/csalazart/harness-okf) es una herramienta hermana e
independiente que añade una **base de conocimiento de dominio** persistente
(`.harness/llm-wiki/`) — conceptos, fuentes verificadas, playbooks. No requiere este
kit, pero se instala bajo el mismo contenedor `.harness/` y nunca toca `context/`,
`rules/` ni `STATE.md`. Si está instalado, su base de conocimiento pasa a formar parte
de la capa de conocimiento y se consulta directamente (ver el modelo arriba).

---

## Requisitos

- **Node.js** instalado globalmente (`node -v` para verificar)
- Funciona en **Mac, Linux y Windows** — Node.js es la única dependencia

> Para proyectos Node.js: este kit recomienda **pnpm** sobre npm por seguridad y rendimiento. El prompt de inicialización detectará el uso de npm y te preguntará cómo proceder.

---

## Cómo usar este kit

### Opción A — Proyecto nuevo desde cero
1. Clona el kit **fuera** de tu proyecto (no lo copies dentro) y deja que tu agente lea esa carpeta
2. Abre un chat con Claude Code
3. Pídele que lea `<ruta-al-kit>/prompts/01_init.md` y lo siga
4. La IA te hará preguntas si falta contexto (via `questionnaire/project_discovery.md`)
5. Al terminar tendrás el harness completo de tu proyecto

### Opción B — Proyecto existente sin harness
1. Clona el kit fuera del repositorio
2. Pide al agente que siga `<ruta-al-kit>/prompts/01_init.md` — la IA analizará lo que ya existe y completará lo que falta. Si detecta un esqueleto anterior del harness, hace antes una copia de seguridad (`.harness/backups/`) y ajusta la estructura en modo actualización (o dice que no hay nada que ajustar)

### Opción C — Añadir un agente nuevo a un proyecto ya harnessado
1. Usa `prompts/02_new_agent.md` con el contexto de tu proyecto
2. La IA generará el fichero del agente usando `templates/agents/AGENT_SPECIALIST.template.md`

### Opcional: bóveda compartida para anotar hitos

Si trabajas con varios agentes, puede serte útil una carpeta Markdown que todos compartan para anotar hitos. Es solo una recomendación: el kit no la necesita ni la configura, y no requiere Obsidian ni ninguna otra herramienta.

Se activa proyecto a proyecto, añadiendo a mano esta sección en `AGENTS.md`, **fuera** de los bloques `<!-- harness-kit:ID -->`:

```markdown
## Bóveda compartida

Al abrir o cerrar un hito, anótalo en `<ruta-de-tu-boveda>/Agents/<agente>/AAAA-MM-DD.md`,
bajo la cabecera `## <proyecto>`:

- [open] ID: descripción
- [closed] ID: resultado. Next: siguiente paso

Nunca anotes secretos. Si la carpeta no responde, avisa y sigue; no crees una copia local.
```

En un repositorio público no versiones la ruta real: deja el marcador y define la ruta en la configuración personal de tu agente, fuera del repo.

Una instrucción en `AGENTS.md` puede olvidarse en sesiones largas. Si quieres que la anotación no dependa de ello, el kit trae una pieza opcional (se ofrece al instalar): un hook para Claude Code, Codex, Antigravity (`agy`) y OpenCode que anota al abrir o cerrar una tarea con `harness-start`/`harness-finish` (se registra con `node scripts/harness-boveda.cjs --instalar`), y la skill `/anotar-boveda` como respaldo para hacerlo a mano sin duplicar. Ambos usan la variable de entorno `HARNESS_VAULT`; sin ella no hacen nada.

---

## Los 5 principios del Harness

1. **Tarea Única** — Un agente, un workspace, un conjunto de criterios de aceptación. No avanzar hasta que pasen. Las tareas se agrupan en propuestas; en paralelo, máximo 3 workspaces.
2. **Handshake** — Al iniciar sesión nueva: ejecutar `node init.cjs` una sola vez, leer el contexto mínimo (`activeContext.md`) y consultar `STATE.md` / `docs/AGENTS_REFERENCE.md` bajo demanda.
3. **Hand-off** — Al terminar: completar `session.md` + ejecutar `harness-finish.cjs` + commit. Siempre.
4. **Orquestador primero** — El orquestador coordina y crea workspaces. Los especialistas ejecutan.
5. **Verificación antes de avance** — Si no hay comando que confirme que funciona, no cuenta como hecho.

---

## Compatibilidad

Diseñado para funcionar con:
- **Claude Code** (CLI de Anthropic) — uso principal
- **Google Antigravity (`agy`)**, **Gemini CLI (legacy)**, **OpenCode**, **Cursor**, **Codex**, **Qwen Code**, **Kilo Code**, **Kimi Code** —
  los skills canónicos de `.harness/skills/` se copian en la carpeta nativa de cada agente detectado (quedando ignorados allí en Git) y los ficheros de instrucciones se
  fusionan con marcas `<!-- harness-kit:ID -->` (matriz de agentes: `templates/harness-agents.json`)
- **Cualquier LLM** con acceso a ficheros — usando los prompts manualmente

---

## Contenido del kit

<details>
<summary>Ver el árbol de ficheros</summary>

```
harness-kit-install/
├── README.md                              ← Versión en inglés
├── README_ES.md                           ← Este fichero
├── LICENSE                                ← Apache License 2.0
├── NOTICE                                 ← Aviso de atribución
├── TRADEMARKS.md                          ← Uso del nombre del proyecto
├── CHANGELOG.md                           ← Historial de cambios (inglés)
├── CHANGELOG_ES.md                        ← Historial de cambios (español)
├── QUICKSTART.md                          ← Arranque rápido en 5 pasos (inglés)
├── QUICKSTART_ES.md                       ← Arranque rápido en 5 pasos (español)
├── INSTALL.md                             ← Guía de instalación paso a paso
│
├── prompts/                               ← Prompts listos para copiar y pegar
│   ├── 01_init.md                         ← Inicialización del harness (PRINCIPAL — Claude Code)
│   ├── 02_new_agent.md                    ← Crear un nuevo agente especializado
│   ├── 03_phase_handshake.md              ← Protocolo de inicio de fase
│   ├── 04_phase_handoff.md                ← Protocolo de cierre de fase
│   ├── 05_decision_resolver.md            ← Desbloquear decisiones críticas pendientes
│   ├── 06_migrate.md                      ← Migrar un proyecto desde la estructura Harness antigua
│   ├── 07_upgrade_v3_to_v4.md             ← Actualizar una instalación v3 (Lean) a v4
│   └── 08_upgrade_1x_to_18.md             ← Migrar un proyecto con el kit 1.5/1.6 a 1.9 (qué se aplica / propone / no se toca)
│
├── questionnaire/
│   └── project_discovery.md               ← Preguntas que la IA hace si falta contexto
│
├── templates/                             ← Plantillas para los ficheros de control
│   ├── CLAUDE.md.template                 ← Fichero conciso de proyecto para Claude Code (importa @AGENTS.md)
│   ├── AGENTS.md.template                 ← Núcleo mínimo universal + tabla de disparadores
│   ├── GEMINI.md.template                 ← Añadido específico para Gemini (importa @AGENTS.md)
│   ├── STATE.md.template                  ← Backlog + decisiones (fuente de verdad)
│   ├── orden.md.template                  ← Briefing del workspace de tarea
│   ├── SESSION.md.template                ← Área de trabajo del workspace de tarea
│   ├── PROFILE.md.template                ← Perfil del proyecto: DOC/MIXTO/CODE (v4)
│   ├── .mcp.json.template                 ← Declaración del servidor codebase-memory-mcp (v4)
│   ├── init.cjs.template                  ← Verificación de salud y presupuesto de contexto (node init.cjs [--budget])
│   ├── init.sh.template                   ← Alternativa Bash pura de init.cjs
│   ├── harness-start.cjs.template         ← Crea un workspace de tarea
│   ├── harness-finish.cjs.template        ← Archiva y cierra un workspace
│   ├── harness-lib.cjs.template           ← Lógica común de start, finish, coherencia y presupuesto de contexto (se instala como scripts/harness-lib.cjs; el proyecto instalado también recibe .harness/kit-templates/ y un .harness/backups/ ignorado por git)
│   ├── harness-link-skills.cjs.template   ← Copia .harness/skills/ en cada agente detectado (.claude, .gemini, .opencode, .cursor, .qwen, .codex, .kilocode, .kimi-code) y registra las copias en .gitignore
│   ├── harness-link-rules.cjs.template    ← Copia las normas por ruta de .harness/path-rules/ a los agentes que las soportan (.claude/rules/) y genera INDEX.md
│   ├── path-rules/                        ← Plantillas de normas por ruta (base de datos, acceso, integraciones externas, tests)
│   ├── harness-merge-instructions.cjs.template ← Fusiona las secciones del kit (y retira bloques obsoletos intactos) en AGENTS.md / CLAUDE.md / GEMINI.md / … con marcas <!-- harness-kit:ID -->, sin pisar lo del proyecto
│   ├── harness-agents.json                ← Matriz de agentes (rutas, detección, ficheros de instrucciones) que leen ambos scripts
│   ├── AGENT_POINTER.md.template          ← Fichero "lee AGENTS.md primero" para agentes con fichero propio (QWEN.md…)
│   ├── code-graph/                        ← Fragmentos por motor de código (codebase-memory | codegraph | none): enrutamiento de AGENTS.md, mantenimiento, entrada de .mcp.json
│   ├── index-code.ps1/sh.template         ← Reindexa el grafo de código (codebase-memory-mcp, v4)
│   ├── .claude/
│   │   └── settings.json.template         ← Configuración de Claude Code para el proyecto
│   ├── agents/
│   │   ├── AGENT_00_ORCHESTRATOR.template.md  ← Agente orquestador
│   │   └── AGENT_SPECIALIST.template.md       ← Agente especialista genérico
│   ├── context/                           ← Plantillas de .harness/context/ (index, activeContext, progress…)
│   ├── docs/
│   │   └── AGENTS_REFERENCE.md.template   ← Referencia extendida bajo demanda (roles, flujo, mapa del repo, búsqueda)
│   └── skills/
│       ├── doc-code-audit/                ← Skill de careo doc↔código (v4, solo si se instaló un motor de código)
│       ├── load-memory/SKILL.md
│       └── update-memory/SKILL.md
│
├── rules-library/                         ← Biblioteca de reglas por tecnología
│   ├── agent-git-reviewer.md              ← Commits semánticos y seguros
│   ├── contract-solidity.md
│   ├── contract-rust-anchor.md
│   ├── frontend-nextjs.md
│   ├── frontend-react.md
│   ├── frontend-vue.md
│   ├── frontend-nuxt.md
│   ├── backend-nodejs.md
│   ├── backend-python.md
│   ├── backend-php-laravel.md
│   ├── backend-php-oop.md
│   ├── backend-php-symfony.md
│   ├── testing-jest.md
│   ├── testing-hardhat.md
│   ├── deploy-docker.md
│   ├── deploy-blockchain.md
│   ├── security-web3.md
│   └── security-web2.md
```

</details>

---

## Etiquetas de versión

> **Etiquetas de versión:** las etiquetas cortas que se usan en todo el kit (`v2`, `v3`,
> `v4`, p. ej. en `prompts/07_upgrade_v3_to_v4.md`) son la misma numeración que la
> versión del kit: **v2 = 1.2, v3 = 1.3, v4 = 1.4**. Donde leas "v4", lee "1.4" — un
> "upgrade v3→v4" es un "upgrade 1.3→1.4". Detalle en el [Historial de cambios](CHANGELOG_ES.md).

---

## Licencia

[Apache License 2.0](LICENSE). Úsalo, cópialo, modifícalo y adáptalo, también con fines comerciales.

Si redistribuyes el kit o un trabajo derivado, incluye el fichero [LICENSE](LICENSE), conserva la
mención del fichero [NOTICE](NOTICE) e indica los ficheros que has modificado. La licencia no cubre el nombre del proyecto: ver
[TRADEMARKS.md](TRADEMARKS.md).

Las versiones hasta la 1.8.0 se publicaron con licencia MIT.
