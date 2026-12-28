# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/), y este
proyecto usa un versionado inspirado en [Semantic Versioning](https://semver.org/lang/es/).

> **Sobre los números de versión:** este archivo se escribió de forma retroactiva a
> partir de `git log`, ya que el proyecto no llevaba changelog hasta ahora. El primer
> commit de este repo se etiquetó `3.0`, pero publicaba el mismo contenido que el repo
> privado de desarrollo (`harness-kit`) seguía llamando `2.0` en ese momento — un error
> histórico de etiquetado. Aquí se renumera como `1.3.0`. Las versiones `1.1.0` y `1.2.0`
> nunca tuvieron un release público en este repo (solo existieron en el repo privado,
> antes de la primera sincronización) y se listan a modo de contexto. La `4.0` (usada
> brevemente para el release del grafo dual) ya se había autocorregido a `1.4.0` antes de
> que existiera este archivo, así que no necesitó cambios. De aquí en adelante, actualiza
> este archivo en cada sincronización desde `harness-kit`, en vez de tocar solo la línea
> `Version:` del README.
>
> **Etiquetas cortas = versiones del kit.** Los nombres de fichero y la documentación
> también usan las etiquetas cortas **v1/v2/v3/v4** (p. ej.
> `prompts/07_upgrade_v3_to_v4.md`). Son anteriores a la numeración `1.x` pero son las
> mismas líneas de trabajo, así que se corresponden una a una:
>
> | Etiqueta | Versión del kit | Qué es |
> |---|---|---|
> | v1 | 1.0 | Release inicial (agentes, logs asíncronos, `git-reviewer`) — no existe la 1.1 |
> | v2 | 1.2 | Arquitectura Lean por workspaces |
> | v3 | 1.3 | graphify + memoria contextual |
> | v4 | 1.4 | Grafo dual de conocimiento |
>
> Por tanto un "upgrade v3→v4" es un "upgrade 1.3→1.4". Los ficheros conservan la
> etiqueta corta para no romper enlaces ni proyectos ya instalados.

## [1.11.0] - 2026-12-28

### Añadido
- `AGENTS.md.template` (bloque `roles`): los agentes deben responder según ASD-STE100 (frases cortas, voz activa, ideas concisas y definidas, tablas si ayudan).

## [1.10.1] - 2026-12-11

### Corregido
- La línea `Búsqueda` del handshake de `AGENTS.md` ya no renderiza backticks anidados (``MCP `codebase-memory` ``) con los motores `codebase-memory` y `codegraph`.

## [1.10.0] - 2026-12-10

### Añadido
- Pieza opcional para la bóveda compartida: `harness-boveda.cjs` con hooks para Claude Code, Codex, Antigravity y OpenCode (anotan al abrir o cerrar tareas; `--instalar` los registra) y la skill manual `/anotar-boveda`, que no duplica entradas. Sin `HARNESS_VAULT` no hace nada.

## [1.9.0] - 2026-12-10

### Añadido
- `prompts/08_upgrade_1x_to_18.md`: guía de migración para proyectos con el kit 1.5/1.6 (matriz de funciones por versión, tabla aplicar/proponer/no tocar, orden de pasos, verificación y sello `Kit-Version` preguntado al final). El modo actualización gana el paso **S6** (diff de la matriz de agentes + enlazado de Antigravity) y remite a la guía.
- `harness-merge-instructions` lista el texto que desaparece al usar `--adopt` (también con `--dry-run`), y `01_init.md` indica a qué fichero mover cada tipo de contenido propio antes de adoptar.
- README: recomendación opcional de una carpeta Markdown compartida entre agentes para anotar hitos. El kit no depende de ella.

### Cambiado
- La licencia pasa a ser Apache 2.0 con los ficheros `NOTICE` y `TRADEMARKS.md` (mención obligatoria al redistribuir). Las versiones hasta la 1.8.0 se publicaron con MIT.
- README rediseñado (inglés y español), con un ejemplo del harness en acción en `samples/`.

## [1.8.0] - 2026-12-03

### Añadido
- Agente Google Antigravity (`agy`) en `harness-agents.json`: skills en `.agents/skills/`, normas por ruta en `.agents/rules/` (`trigger: glob` + `globs`, convertidas desde `.harness/path-rules/` con `rulesFormat: antigravity-glob`) y barrera de `.env` en `.agents/hooks.json` (`agy-hooks-json`).
- Hook `SessionStart` de Antigravity (`node ../init.cjs --agy-hook`, una línea JSON `injectSteps` por stdout) y `--deny-cmd=npm,yarn` opcional en `harness-guard-env.cjs` / `harness-link-hooks.cjs` (paridad con `permissions.deny`). Nunca se escribe `.agents/settings.json` ni permisos: Antigravity los ignora por diseño.
- `init.cjs` acepta la entrada MCP del motor de código en `.agents/mcp_config.json` además de `.mcp.json`; `01_init` escribe ambos si detecta Antigravity.
- `harness-guard-env.cjs` responde a Antigravity (payload `toolCall`) con exit 0 y `{"decision":"deny"|"allow"}` por stdout; Claude Code/Qwen/OpenCode siguen con exit 2.

### Cambiado
- `gemini-cli` pasa a heredado y solo se detecta por `.gemini/` (ya no por `GEMINI.md`).
- `.agents/` deja de considerarse obsoleta: es la raíz nativa de Antigravity. `--migrar-agents` sigue copiando solo lo que falta.
- `--budget` clasifica como condicionales las rules con `trigger: glob|model_decision|manual`.

### Sin verificar
- La documentación de Antigravity no indica el directorio de trabajo de los hooks; `node ../scripts/harness-guard-env.cjs` asume `.agents/`.

## [1.7.0] - 2026-12-02

### Añadido
- Normas por ruta (`PLAN_V14_RULES_POR_CONTEXTO.md`): fuente canónica `.harness/path-rules/<tema>.md` (frontmatter `paths` obligatorio), `scripts/harness-link-rules.cjs` (copia a `.claude/rules/` para los agentes con la nueva capacidad `rules` de `harness-agents.json`, rechaza ficheros sin `paths`, avisa de globs sin coincidencias, genera `INDEX.md` y un bloque `# harness-kit:rules` en `.gitignore`, `--check`/`--dry-run`/`--list`), plantillas en `templates/path-rules/` y un §6b nuevo en `01_init.md` con la tabla de clasificación y la prueba de carga. `AGENTS.md` recibe una fila de disparador hacia `INDEX.md`.
- `init.cjs --budget` cuenta los ficheros de `.claude/rules/` sin `paths` (siempre cargados) y lista aparte los condicionales.
- El modo actualización diagnostica y propone (nunca reescribe prosa del proyecto): restricciones movibles, reglas sin adaptar, `git push` en el revisor, matcher y permisos.
- Guía: prueba de carga (§5.4b) y hooks y permisos (§12).
- Normas opcionales en la instalación (se preguntan, nunca por defecto; `01_init.md` §11b): `templates/optional/skills/desplegar/SKILL.md` (skill de despliegue que solo inicia el usuario, con `disable-model-invocation: true`, sin push) y `templates/optional/git-hooks/commit-msg` (rechaza coautoría o atribución de IA, permite coautores humanos; se activa con `core.hooksPath` tras confirmación).

### Cambiado
- `CLAUDE.md.template`: `{{PROJECT_SPECIFIC_RESTRICTIONS}}` → `{{UNIVERSAL_RESTRICTIONS}}` (máx. 5, solo universales) más un puntero a las normas por ruta; las notas de dominio apuntan a `.harness/context/`.
- **Permisos (cambio de comportamiento en proyectos nuevos):** `settings.json.template` ya no aprueba solo `git add *`, `git commit -m *`, `node init.js*` ni `node scripts/*` (ahora `node scripts/harness-*`); el matcher de la barrera de `.env` incluye `PowerShell`. `harness-link-hooks` actualiza el matcher que instaló una versión anterior del kit y respeta uno personalizado.
- Los ficheros de `rules-library/` ya no se copian tal cual: `01_init.md` §6 exige sustituir la cabecera «Copiar y adaptar» y contrastar con el stack real.

### Corregido
- La regla `agent-git-reviewer` ya no ordena `git push`; publicar lo decide el usuario.
- Bloque de mantenimiento de `codegraph`: `codegraph sync -q .` es el comando principal; `scripts/index-code.*` solo se citan si el proyecto los instaló.
- `doc-code-audit` (plantilla): `allowed-tools` incluye ahora las herramientas del motor de código (`Bash(codegraph *)`, `mcp__codegraph__codegraph_explore` y las de `codebase-memory-mcp`); antes, con `context: fork`, el subagente no podía invocarlas. Detectado al migrar atalaya-defi.

## [1.6.0] - 2026-12-01

### Cambiado (skills)
- Los skills de `templates/skills/` usan el formato `carpeta/SKILL.md` con frontmatter (`name`, `description`, `allowed-tools`; `doc-code-audit` añade `context: fork` y `argument-hint`), según `docs/guia-crear-config-claude-code.md`. `load-memory.md` y `update-memory.md` pasan a `load-memory/SKILL.md` y `update-memory/SKILL.md`.

Propuestas con tareas, y workspaces en paralelo como excepción permitida. La estructura de
ficheros sigue siendo compatible con los proyectos ya instalados, pero los scripts son más
estrictos (ver *Cambiado*): una tarea debe ser una línea `- [ ] ID: texto` y se busca por su ID,
sin coincidencia parcial.

### Añadido
- **Barrera de credenciales en todos los agentes:** `scripts/harness-guard-env.cjs` bloquea leer o editar `.env`, `.env.<cualquier entorno>` y `*.env` (permite `.env.example`) y revisa también los comandos de Bash; solo mira rutas y comandos, no el contenido que se escribe. `scripts/harness-link-hooks.cjs` la registra como hook `PreToolUse`/`BeforeTool` en Claude Code, Gemini CLI y Qwen Code, como plugin en OpenCode y avisa del paso manual en Codex y Kimi Code (campo `guard` de `harness-agents.json`). Es una barrera contra accidentes, no una frontera de seguridad. `settings.json.template` añade además un `permissions.deny` mínimo.
- **`harness-link-skills.cjs --migrar-agents`:** copia a `.harness/skills/` lo que falte de `.agents/skills/` (heredado), sin sobrescribir ni borrar; lista conflictos y symlinks.
- **Modo actualización, paso S2b:** actualiza el hook y los permisos de `.claude/settings.json` de `init.js` a `init.cjs` y registra la barrera de credenciales.
- **Propuestas:** una propuesta es el plan de siempre (`.harness/plans/plan-<slug>.md`) con una
  cabecera de estado (ID, borrador → aprobada → en curso → cerrada | descartada) y una checklist
  `## Tareas`. Plantilla nueva `templates/plans/plan.md.template`, instalada como
  `.harness/plans/_plantilla.md` (los planes viven dentro de `.harness/`, no en `docs/`). Sin tipos de fichero ni scripts nuevos: se mantiene la
  decisión del 2026-09-08 contra la ceremonia tipo OpenSpec.
- **`STATE.md` agrupado por propuesta:** secciones `### <ID> — <nombre> · <estado> · [plan](…)`,
  `▶` para la activa, sección `### Sueltas` y marcas `[ ]` `[~]` `[x]` `[-]`.
- **Workspaces en paralelo:** `harness-start.js --paralelo` (máximo 3). Sin la opción, el script
  se niega a abrir un segundo workspace. `orden.md` gana el campo «Ficheros / áreas que toca»
  (obligatorio en paralelo) y el script muestra las áreas declaradas por los demás workspaces.
- **«En curso» en `activeContext.md`:** una línea por workspace abierto; start añade la suya y
  finish quita solo la suya, para que varias ventanas no se pisen.
- `harness-finish.js` avisa cuando se termina la última tarea de una propuesta.
- **Comprobación de coherencia en `init.js`:** `node init.js` ahora falla cuando una tarea `[~]`
  no tiene carpeta de workspace (o una carpeta de workspace no tiene línea `[~]`) o cuando un ID
  de tarea se repite con marca o workspace, y avisa de IDs repetidos sin marca y de enlaces
  `[plan](…)` rotos. Vive en el módulo común `scripts/harness-lib.cjs`, cargado por un pequeño
  stub en `init.js`.
- **Modo actualización en `prompts/01_init.md`:** cuando el proyecto ya tiene un esqueleto del
  harness, la instalación decide el modo por los ficheros que existen, hace antes una copia de
  seguridad (`.harness/backups/<fecha>/` con manifiesto, ignorada por git, más la rama git
  `harness/actualizar-esqueleto`) y ajusta solo la estructura: ficheros del kit, el stub de
  `init.js` y las marcas de los workspaces (pasos S1–S5). Si no hay nada que ajustar, lo dice y
  se detiene.
- **El kit se usa desde un clon local fuera del proyecto** y ya no se copia dentro: los prompts
  lo llaman `{KIT}`. Lo que los scripts instalados necesitan después se instala dentro del
  harness: `scripts/harness-lib.cjs` y `.harness/kit-templates/` (las plantillas que lee
  `harness-merge-instructions --sync`, que también busca ahí como último candidato).
- `tests/estructura/run.js`: pruebas de estructura sobre repos sintéticos (no se instalan en proyectos).
- **Guías de herramientas de búsqueda** en `docs/busqueda/`: una guía por herramienta opcional
  (`codegraph`, `codebase-memory`, `qmd`: qué es, cuándo usarla, instalar, configurar, indexar,
  usar, desinstalar y limitaciones) más `INDEX.md`, que dice cuál conviene para código o para
  documentos. Los comandos de `qmd` están marcados como no verificados contra su README.
- **Medición de presupuesto de contexto (`node init.cjs --budget`):** `scripts/harness-lib.cjs`
  (`medirPresupuestoContexto`) mide cada punto de entrada de sesión (`AGENTS.md`, `CLAUDE.md`,
  `GEMINI.md` y los ficheros declarados en `scripts/harness-agents.json`), resolviendo imports
  `@ruta.md` a 1 nivel dentro del repositorio sin contar dos veces `AGENTS.md`. La ejecución
  ordinaria de `node init.cjs` emite `0` líneas hasta `2.500` tokens estimados y una única línea
  `ℹ️` si se supera el umbral (sin alterar `[HARNESS OK]`); `node init.cjs --budget` (y
  `harness-merge-instructions.cjs --sync`) muestra el desglose por secciones `##` de mayor a menor.
- **Poda segura de bloques obsoletos en `harness-merge-instructions.cjs --sync`:** los bloques
  `<!-- harness-kit:ID -->` retirados de las plantillas (`start-here`, `repo-map`, `workflow`,
  `handoff`, `startup`) se eliminan automáticamente si su huella coincide con
  `.harness/instructions.lock.json` (o con `--force`), y se conservan con aviso si fueron editados
  a mano.

### Cambiado
- Las tareas se buscan por ID exacto (`- [ ] ABC-T1:`) en vez de por coincidencia parcial.
- Una tarea pendiente es solo una línea: solo `harness-start.js` crea su carpeta.
- Una tarea BLOQUEADA vuelve a `[ ]` en vez de quedarse sin marcar.
- `plans-index.md` pasa a ser el índice de propuestas (abiertas, ideas, cerradas recientes).
- Las reglas de `AGENTS.md`, `AGENTS_REFERENCE.md`, `CLAUDE.md`, la plantilla del orquestador y
  las skills `load-memory` / `update-memory` describen el ciclo propuesta → tareas → workspace.
- `harness-start.js` y `harness-finish.js` ahora fallan donde antes seguían en silencio:
  `start` rechaza una tarea inexistente, hecha, descartada o repetida; `finish` rechaza un
  Reporte Final sin rellenar (`Status` debe ser `COMPLETADO` o `BLOQUEADO` y `Resumen` es
  obligatorio).
- Desaparece la coincidencia parcial: una tarea se encuentra solo por su ID (sin distinguir
  mayúsculas y tratando `.` y otros caracteres especiales como `_`), así que una línea sin
  `ID:` ya no se puede abrir por su descripción. La carpeta del workspace usa el ID de la línea.
- `COMPLETADO` sobre una línea `[-]` y `BLOQUEADO` sobre una `[x]`/`[-]` ya no cambian la marca.
- Ambos scripts cargan el módulo común `scripts/harness-lib.cjs` y se detienen con «reinstala
  el esqueleto» si falta.
- El ejemplo `ABC` de `STATE.md.template` va ahora dentro de un bloque de código (ya no cuenta
  como tarea ni como enlace a un plan) y los pasos del cierre manual de una propuesta viven en un
  solo sitio (`docs/AGENTS_REFERENCE.md`).
- El motor de código es **opcional** en cualquier perfil: la instalación pregunta una vez (por
  defecto: no) y `grep`/`Glob`/`Read` son la base. `none` es el motor por defecto cuando
  `PROFILE.md` no declara uno (`init.js`, `init.sh`, `code-graph/engines.json`) y su
  enrutamiento indica al agente usar `grep`. El `.mcp.json` y los scripts `index-code` del motor
  se instalan solo si eliges un motor.
- El reporte final del especialista debe incluir `Resumen` (`Status` es una sola palabra y
  `Commit` es opcional).
- `INSTALL.md`, `QUICKSTART*.md` y `README*.md` describen clonar el kit fuera del proyecto en vez
  de copiarlo dentro.
- **Núcleo mínimo siempre cargado y entrega justo a tiempo:** `AGENTS.md.template` conserva solo
  el modo de operación, el handshake mínimo (`.harness/context/activeContext.md` por defecto;
  `progress.md` y `plans-index.md` bajo demanda), el enrutamiento condensado del motor, las reglas
  no negociables y una tabla de disparadores hacia `docs/AGENTS_REFERENCE.md` (que incorpora `§7`
  con el mapa del repositorio y la búsqueda de conocimiento). `CLAUDE.md.template` elimina el
  bloque `startup`, el árbol `Estructura del proyecto`, las filas de skills y las restricciones
  duplicadas. Los pasos operativos se entregan justo a tiempo en `harness-start.js`, `orden.md`,
  `session.md` y `harness-finish.js` (`≤ 15` líneas de `stdout`).
- **`node init.cjs` se ejecuta únicamente al iniciar sesión nueva:** `templates/.claude/settings.json.template`
  sustituye los hooks `PostToolUse` (`Edit|Write`) y `Stop` por `SessionStart` (`matcher:
  "startup"`), y los protocolos de cierre/hand-off (`harness-finish.cjs`,
  `prompts/04_phase_handoff.md`, `docs/AGENTS_REFERENCE.md` `§4` y las plantillas de agentes) dejan
  de repetir `node init.cjs` antes del commit, reservando la verificación previa al commit a los
  tests/build reales del proyecto.
- **Scripts `.cjs` universales y distribución de skills por copia:** todas las plantillas Node.js se
  instalan ahora como `.cjs` (`init.cjs`, `scripts/harness-*.cjs`), eliminando los fallos ESM con
  `"type": "module"` y las bifurcaciones condicionales del instalador manteniendo compatibilidad
  con esqueletos `.js` previos. `.harness/skills/` pasa a ser la única fuente canónica en Git;
  `harness-link-skills.cjs` copia los skills en la carpeta de cada agente detectado
  (`.claude/skills/`, `.gemini/skills/`, etc.) sin symlinks ni junctions NTFS y gestiona el bloque
  `# harness-kit:skills` en `.gitignore` para ignorar solo las copias del arnés sin ocultar skills
  propios del proyecto.

### Eliminado
- `templates/docs/KNOWLEDGE_GRAPHS.md.template` ya no se instala en los proyectos; su contenido
  pasó a las guías de `docs/busqueda/`. Si existe un `docs/KNOWLEDGE_GRAPHS.md`, el modo
  actualización lo informa y nunca lo borra sin confirmación.
- `.agents/` (`agents-standard` en `templates/harness-agents.json`) deja de crearse en las instalaciones del kit.

### Corregido
- `harness-finish.js` ya no marca una tarea como hecha ni guarda texto de plantilla como
  resumen cuando el Reporte Final queda sin rellenar; valida todo antes de escribir ficheros.
- Los IDs de tarea con puntos (`upgrade-1.4.2`) se encuentran: `start` marca `[~]` y `finish`
  marca `[x]`.
- `start` ya no abre un workspace sin su línea correspondiente en `STATE.md`.
- Un `STATE.md` agrupado por fases (una sección `###` sin enlace a un plan) ya no se trata
  como una propuesta en `start` ni en `finish`.
- Los dos scripts conservan los finales de línea CRLF de `STATE.md` y `activeContext.md`.
- `harness-finish.js` ya no arrastra viñetas de las secciones posteriores a «Resumen de última
  sesión» dentro de esa sección.
- El enlace al plan en `orden.md` es relativo a la carpeta del workspace.
- El `session.md` generado por `harness-start.cjs` (y `templates/SESSION.md.template`) ya no ordena
  al Especialista ejecutar `harness-finish.cjs`; incluye la secuencia completa del Especialista en
  sesión aislada (`node init.cjs`, `orden.md`, `Reporte Final`, commit y aviso al Orquestador).
- `init.cjs` e `init.sh` usan `package.json#name` o el nombre de la carpeta si `{{PROJECT_NAME}}`
  quedó sin renderizar, validan `.mcp.json` siempre que `Motor de código` no sea `none` (incluido
  `MIXTO`), y `AGENTS_REFERENCE.md.template` retira la cabecera `{{DATE}}` sin sustituir.

## [1.5.0] - 2026-11-13

Retirada de la capa de grafo de conocimiento: el conocimiento se consulta sin índice.
Los proyectos ya instalados no se tocan automáticamente: los artefactos del grafo de
conocimiento anterior (su carpeta de salida, fichero de exclusiones, scripts de consulta y
reconstrucción y skill) siguen como están y se pueden retirar a mano si se desea.

### Cambiado
- El conocimiento (`.harness/`, `docs/`, `plan/`) se consulta con `.harness/context/index.md`,
  el cerebro OKF (opcional, con el proyecto hermano `harness-okf`) y Grep/Read.
- Los perfiles DOC / MIXTO / CODE se definen solo por el motor de código: DOC (0–20
  ficheros) no tiene motor y el código se lee directamente; MIXTO (21–100) lo deja como
  opcional; CODE (>100) lo hace obligatorio.
- Ya no se requiere Python.
- Sello `Kit-Version` actualizado a `1.5.0`; banners de versión actualizados en `README.md`,
  `README_ES.md` e `INSTALL.md`.

### Eliminado
- La capa de grafo de conocimiento del kit: su skill, los scripts de consulta y
  reconstrucción, las plantillas y la librería de exclusiones por stack, su guía de
  instalación y uso, la comprobación en `init.js`/`init.sh` y la reconstrucción automática
  en `harness-finish.js`.

## [1.4.2] - 2026-10-15

Enlace de skills multi-agente y fusión de instrucciones con marcas.

### Añadido
- `templates/harness-agents.json`: matriz de agentes (rutas de detección, carpeta nativa de
  skills, fichero de instrucciones) para Claude Code, Gemini CLI, OpenCode, Cursor, Codex,
  Qwen Code, Kilo Code, Kimi Code y el estándar abierto `.agents`.
- `templates/harness-merge-instructions.js.template`: fusiona las secciones del kit en
  `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` y los ficheros de otros agentes con marcas
  `<!-- harness-kit:ID -->` … `<!-- harness-kit:ID end -->`. Nunca pisa contenido del
  proyecto: añade los bloques que faltan, actualiza los no editados, respeta las ediciones a
  mano, guarda copia en `.harness/backups/` y adopta secciones sin marcas con `--adopt`.
- `templates/AGENT_POINTER.md.template` para agentes con fichero de instrucciones propio.
- **CodeGraph como motor alternativo del grafo de código** (`@colbymchenry/codegraph`, MCP
  `codegraph serve --mcp`, herramienta `codegraph_explore`, índice en `.codegraph/`). El usuario
  elige `codebase-memory`, `codegraph` o `auto` (decide la IA con criterios explícitos, ver
  `01_init.md` Fase B.6.b); solo corre un motor a la vez. Nuevo `templates/code-graph/`
  (fragmentos de enrutamiento/mantenimiento por motor, entradas de `.mcp.json`, `engines.json`).
- Directiva `{{include:...}}` en `harness-merge-instructions` y variable `CODE_ENGINE`, para que los
  bloques de `AGENTS.md` que dependen del motor se rendericen por motor.

### Cambiado
- `harness-link-skills.js` enlaza ahora `.harness/skills/` en todos los agentes detectados
  en el proyecto (antes solo Claude Code, Gemini y `.agents`); opciones nuevas `--list`,
  `--agents`, `--all`, `--dry-run`, `--copy`, `--source`, `--root`; nunca pisa una carpeta
  existente.
- `AGENTS.md.template`, `CLAUDE.md.template` y `GEMINI.md.template` envuelven cada sección
  gestionada por el kit en marcas `harness-kit`.
- `init.js` lee la matriz de agentes para informar de qué agentes tienen skills disponibles.
- `prompts/01_init.md` (secciones 1, 3, 5, 9 y 10) y `prompts/07_upgrade_v3_to_v4.md` usan los
  scripts nuevos en lugar de copiar a mano los ficheros de instrucciones.
- Sello `Kit-Version` actualizado a `1.4.2`; banners de versión actualizados en `README.md`,
  `README_ES.md` e `INSTALL.md`.
- `.harness/PROFILE.md` registra `Motor de código`, cómo se eligió y por qué; `init.js`/`init.sh`,
  `index-code.*`, la skill `doc-code-audit`, `docs/KNOWLEDGE_GRAPHS.md` y el prompt 07 conocen el
  motor. Los proyectos sin ese campo siguen funcionando como `codebase-memory`.

## [1.4.1] - 2026-10-15

Release de parche de documentación y sello de versión. Sin cambios estructurales en el
kit: los proyectos instalados con 1.4.0 siguen funcionando y no necesitan upgrade.

### Cambiado
- Documentado que las etiquetas cortas `v1`–`v4` son las versiones del kit (v2 = 1.2,
  v3 = 1.3, v4 = 1.4); el README, este changelog y el prompt 07 lo indican.
- Sello `Kit-Version` actualizado a `1.4.1` en `templates/PROFILE.md.template`,
  `prompts/01_init.md` y `prompts/07_upgrade_v3_to_v4.md`.
- `prompts/01_init.md`: la comprobación de "necesita upgrade dirigido" compara ahora
  explícitamente contra `1.4.0` (el primer release con grafo dual), de modo que un parche
  `1.4.x` nunca dispare un upgrade.
- Banner de versión actualizado a 1.4.1 en `README.md`, `README_ES.md` e `INSTALL.md`.

## [1.4.0] - 2026-09-08

Referido internamente como generación de arquitectura **v4 (grafo de conocimiento dual)**.

### Added
- **Grafo de conocimiento dual:** dos grafos con dominios separados — `codebase-memory-mcp`
  (código fuente: AST + resolución semántica de llamadas) y `graphify` (capa de
  conocimiento: `.harness/`, `docs/`, `plan/`).
- Perfilado automático de proyecto (DOC / MIXTO / CODE) según el tamaño del código —
  `templates/PROFILE.md.template`.
- `graphifyignore-library/`: fragmentos de `.graphifyignore` por stack (nodejs, nextjs,
  nuxt, vue-react, python, php, rust, solidity-hardhat, docker, cloudflare, comunes de
  build/linting), en sustitución del `.graphifyignore.template` monolítico.
- `templates/.mcp.json.template` (declara el servidor `codebase-memory-mcp`).
- `templates/docs/KNOWLEDGE_GRAPHS.md.template` (guía de routing/coste/troubleshooting
  del modelo dual).
- Skill `doc-code-audit` (cruce docs↔código, solo perfiles CODE/MIXTO con MCP).
- Scripts `index-code.ps1` / `index-code.sh` para reindexar el grafo de código.
- `prompts/07_upgrade_v3_to_v4.md`: ruta de actualización para instalaciones v3 (Lean)
  existentes, sin reinstalar desde cero.
- Proyecto hermano `harness-okf` documentado en README/README_ES (base de conocimiento
  de dominio persistente en `.harness/llm-wiki/`).

### Fixed
- Correcciones de la instalación inicial validadas en el repo privado antes de esta
  sincronización (ver cambios en `01_init.md` y `07_upgrade_v3_to_v4.md`).

## [1.3.0] - 2026-07-11

Primer release público de este repositorio.

*(Etiquetado originalmente `3.0` aquí — el mismo punto de sincronización que el README
del repo privado `harness-kit` seguía llamando `2.0` en ese momento. Ver la nota de
arriba.)*

### Added
- **graphify** integrado como grafo de conocimiento del proyecto (`.harness/`, `docs/`,
  `plan/`), con scripts de query/update y skill dedicada.
- Proyecto hermano `harness-okf` (base de conocimiento de dominio en
  `.harness/llm-wiki/`), indexado por graphify.
- Script de enlace de skills al agente de IA activo.
- `rules-library/` actualizada para ser consciente de graphify.

## [1.2.0] - 2026-05-22 (anterior a este repositorio)

Desarrollado en el repo privado `harness-kit` antes de la primera sincronización pública
de este repo; se lista aquí por continuidad.

### Added
- **Arquitectura Lean basada en workspaces:** cada tarea obtiene un workspace aislado
  con su briefing (`orden.md`) y área de trabajo (`session.md`); resultados archivados
  automáticamente.
- Prompts de protocolo: handshake de fase, handoff de fase, resolución de decisiones
  pendientes, migración desde la estructura antigua.
- Soporte multi-IA: addendum específico para Gemini (`GEMINI.md.template`).
- `rules-library/` ampliada: frontend, backend, testing, deploy, seguridad web2/web3.

## [1.0.0] - 2026-05-11 (anterior a este repositorio)

Desarrollado en el repo privado `harness-kit` antes de que este repo existiera.

### Added
- Versión inicial del kit: arquitectura de agentes del harness, logs asíncronos, agente
  `git-reviewer` para commits semánticos y seguros.
