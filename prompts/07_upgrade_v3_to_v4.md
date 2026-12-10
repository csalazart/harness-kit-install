# Prompt 07 — Actualización del Harness Kit v3 → v4
> Copia y pega este prompt en un proyecto que ya tiene el Harness Kit **v3** instalado
> (Lean, con `.harness/STATE.md`, `context/`, `rules/`, posiblemente `llm-wiki/` de
> harness-okf) y quiere pasar a **v4** (perfilado del proyecto en `.harness/PROFILE.md` +
> motor de código condicional: `codebase-memory-mcp` o `codegraph`).
>
> **Equivalencia de versiones:** v3 = kit 1.3 y v4 = kit 1.4 en adelante (hoy 1.10.0). Este
> prompt lleva un proyecto 1.3 a la versión actual del kit (ver `CHANGELOG_ES.md`).
>
> **No uses `01_init.md` para este caso.** `01_init.md` asume terreno virgen o completa
> lo que falte sin más — no sabe distinguir "proyecto nuevo" de "proyecto con v3 ya
> funcionando cuyo backlog y decisiones no se pueden perder". Este prompt sí.
>
> **Caso puntual, no el flujo dominante.** La instalación normal de v4 (`01_init.md`)
> asume un proyecto sin harness-kit previo — es el caso dominante (~90-98%). Este
> prompt cubre el caso específico contrario: hay una instalación v3 real que
> preservar y actualizar, no borrar y empezar de cero.
> `{KIT}` es la carpeta del kit en esta máquina (el directorio padre de `prompts/`), fuera del proyecto: lee de ella y escribe solo en el proyecto. Ver `01_init.md`.

---

```
ASUNTO: Actualizar este proyecto del Harness Kit v3 (Lean) al v4

Actúa como un Harness Migration Engineer. Tu misión es extraer todo lo que este
proyecto ya tiene de la instalación v3 (tareas, decisiones, memoria, reglas,
cerebro OKF si existe), respaldarlo, y luego construir la capa nueva de v4
(perfilado, `PROFILE.md`, motor de código condicional) sin perder ni un dato de lo que ya
existía. Nunca elimines nada sin backup previo y confirmación explícita.

---

## MAPA DE DATOS — qué pasa de v3 a v4 y cómo

| Elemento v3 | ¿Cambia de formato en v4? | Qué hacer |
|---|---|---|
| `.harness/STATE.md` | No | Se preserva TAL CUAL — v4 no toca el formato del backlog |
| `.harness/context/*.md` (7 ficheros) | No | Se preserva TAL CUAL |
| `.harness/rules/*.md` | No | Se preserva TAL CUAL |
| `.harness/llm-wiki/` (si harness-okf instalado) | No | Se preserva TAL CUAL — v4 no cambia el cerebro OKF |
| `.harness/workspaces/`, `.harness/logs/` | No | Se preservan TAL CUAL |
| `.harness/skills/` (skills propios del proyecto, p.ej. de harness-okf: `okf-ingest`, `okf-lint`, `okf-query`) | No | Se preserva TAL CUAL — es dato/capacidad del proyecto, no fontanería del kit v4 |
| `.harness/scripts/` (scripts propios del proyecto o de harness-okf, p.ej. `okf-check.*`, `okf-link-skills.*`) | No | Se preserva TAL CUAL — **no confundir con `scripts/` en la raíz** (esa sí es fontanería del kit, ver más abajo). Si tienes dudas sobre si un fichero de `.harness/scripts/` es del kit o del proyecto, pregunta antes de tocarlo |
| Documentos de decisión previos del proyecto (`docs/*.md`, `working-plan/*.md`, `plan/*.md`, `planes/*.md`) | No | **Se leen, no solo se cuentan** — pueden contener una decisión ya tomada sobre perfil/MCP que el paso de perfilado (FASE B) debe respetar o contrastar, no ignorar (ver FASE A punto 4) |
| `AGENTS.md` / `CLAUDE.md` | Sí, parcialmente | **Backup primero** (van a editarse por fusión, mismo riesgo que justifica el backup de STATE/context/rules), luego **fusionar**: el Paso 0.5 y la jerarquía de búsqueda se actualizan al enrutamiento por dominio; cualquier sección propia del proyecto (ajena al kit) se conserva íntegra. La fusión la hace `node scripts/harness-merge-instructions.cjs --sync --adopt` (envuelve en marcas `<!-- harness-kit:ID -->` las secciones v3 existentes, respeta lo ajeno y deja copia en `.harness/backups/`; ejecútalo primero con `--dry-run` y enseña el resultado). De paso, verifica que no queden placeholders `{{...}}` sin resolver de la instalación v3 original — repórtalo si los hay, no lo arregles sin preguntar |
| Artefactos del antiguo grafo de conocimiento de v3, si existen (carpeta de salida del grafo, su fichero de exclusiones, scripts de consulta/actualización en `scripts/`, su skill en carpetas de agentes o `.agents/skills/` legado, su guía en `docs/`) | Ya no forman parte del kit | **Preguntar al usuario** si los conserva (puede usar esa herramienta por su cuenta) o los elimina. Si los elimina, pasan antes por el backup. El kit no los reinstala, no los recompone y no los verifica |
| `.mcp.json` (si existe, de otro uso previo) | Se revisa | Se **fusiona** con la entrada del motor de código elegido (`codebase-memory` o `codegraph`) si el perfil la requiere; nunca se sobrescribe |
| `.harness/PROFILE.md` | Nuevo en v4 | No existía en v3 por definición — se crea con el perfilado calculado fresco |
| `init.js` / `init.cjs` / `init.sh` / `scripts/harness-*` | Sí | Se sustituyen por las versiones v4 en **`.cjs`** (`init.cjs`, `scripts/harness-*.cjs`) — funcionan igual en CommonJS y en `"type": "module"` ESM |
| `docs/AGENTS_REFERENCE.md` | Sí, parcialmente | Se actualizan/crean desde las plantillas v4 |

**Principio que ordena toda la tabla:** se hace backup y se preserva todo lo que
es *dato del proyecto* (STATE, context, rules, llm-wiki). Se sustituye sin
preguntar lo que es *fontanería del kit* (`init.cjs`, `init.sh`, `scripts/harness-*.cjs`) porque es idéntico
en todos los proyectos. Lo que pertenecía al antiguo grafo de conocimiento de
v3 ya no es del kit: ni se preserva ni se recompone por defecto — se pregunta
al usuario qué hacer con ello.

---

## FASE A — Escáner de la instalación v3 existente

1. **Confirma que este prompt aplica:** debe existir `.harness/` **sin**
   `.harness/PROFILE.md`. Si ya existe `PROFILE.md`, este proyecto ya está en
   v4 (o a medio migrar) — detente y dilo, no hay nada que escanear.

   **No busques solo en el directorio donde te invocaron.** En un monorepo,
   `.harness/` puede vivir varios niveles por debajo (o por encima) de la
   raíz real del `.git/`. Antes de concluir "no aplica, no hay `.harness/`",
   busca en todo el árbol del repositorio (mismo criterio que `01_init.md`
   Fase A punto 0.a, cuarto caso). Si encuentras `.harness/` en una subcarpeta
   y no en la raíz que te pidieron analizar, **pregunta el alcance antes de
   seguir**: ¿se migra solo esa subcarpeta en su sitio, o se promueve
   `.harness/` a la raíz del monorepo? La respuesta cambia el perfilado y
   dónde viven `.mcp.json`/`.harness/PROFILE.md`/`migracion-v4/` — no lo decidas
   por tu cuenta, ni asumas que "no hay `.harness/` aquí" significa que este
   prompt no aplica.

2. **Inventario real** — para cada fila de la tabla de arriba, comprueba si
   existe y con qué tamaño/nº de ficheros. Verifica en particular:
   - ¿Hay artefactos del antiguo grafo de conocimiento de v3 (carpeta de
     salida, fichero de exclusiones, scripts de consulta/actualización, skill,
     guía en `docs/`)? Lístalos con su ruta: en la FASE B se pregunta al
     usuario si se conservan o se eliminan.
   - ¿Hay contenido en `AGENTS.md`/`CLAUDE.md` que no venga de ninguna
     plantilla del kit (secciones propias del proyecto)? ¿Quedan placeholders
     `{{PROJECT_NAME}}`/`{{AREA}}`/etc. sin resolver de la instalación v3?
   - **Lee el contenido de `STATE.md` y de `llm-wiki/` (si existe), no solo
     cuentes que existen.** Distingue un backlog real (tareas concretas,
     decisiones con contexto) de andamiaje nunca operado (placeholders sin
     rellenar, `workspaces/`/`logs/` vacíos). Esto importa para el paso 7 del
     plan de la FASE B — preservar algo real no es lo mismo que preservar un
     placeholder, y hay que poder distinguirlos al reportar qué se conservó.

3. Produce una tabla de inventario:

```
| Elemento | Existe | Tamaño/Nº ficheros | Notas |
|---|---|---|---|
| .harness/STATE.md | Sí/No | ... | X tareas pendientes reales (no placeholders), Y decisiones abiertas |
| .harness/context/ | Sí/No | .../7 ficheros | ... |
| .harness/rules/ | Sí/No | N ficheros | ... |
| .harness/llm-wiki/ | Sí/No | N ficheros | harness-okf instalado / no; ¿poblado o vacío? |
| .harness/skills/ | Sí/No | N ficheros | ¿cuáles? |
| .harness/scripts/ | Sí/No | N ficheros | ¿del proyecto/harness-okf, o fontanería del kit mal ubicada? |
| Artefactos del antiguo grafo de conocimiento | Sí/No | N ficheros | rutas; ¿el usuario lo usa por su cuenta? |
| .mcp.json | Sí/No | — | ¿qué servidores declara? |
| AGENTS.md/CLAUDE.md | — | — | ¿secciones propias? ¿placeholders sin resolver? |
| package.json | Sí/No | — | ¿"type": "module"? (decide si los scripts van en .cjs o .js) |
```

4. **Busca documentos de decisión previos** — `docs/`, `working-plan/`,
   `plan/`, `planes/`, y cualquier `.md` de la raíz que no sea `AGENTS.md`/
   `CLAUDE.md`/`README.md`. Lee (no solo listes) los que traten sobre grafos,
   perfilado o motor de código (`codebase-memory-mcp`, `codegraph`) — un proyecto v3 tiene
   historia, y puede que ya exista una decisión razonada sobre exactamente lo
   que la FASE B va a proponer desde cero. Si encuentras uno, cítalo en el
   inventario y contrasta su conclusión contra la propuesta automática del
   paso 6 antes de presentarla como si fuera la primera vez que se analiza.

5. **Comprueba la extensión de scripts existente en v3:** en v4 todos los scripts de Node del arnés usan extensión **`.cjs`** (`init.cjs`, `scripts/harness-*.cjs`), válida tanto en CommonJS como en `"type": "module"` ESM. Anota qué ficheros v3 existen actualmente (`init.js` o `init.cjs`, `scripts/harness-*.js` o `.cjs`) para limpiarlos sin dejar duplicados `.js` huérfanos.

Muéstrame el inventario y **espera mi confirmación** antes de continuar.

---

## FASE B — Plan de migración

Con el inventario confirmado, genera un plan concreto:

```
PLAN DE ACTUALIZACIÓN v3 → v4
==============================

1. [CREAR ÁREA DE TRABAJO] migracion-v4/backup/ — copia de seguridad de todo
   lo que se va a tocar antes de tocarlo

2. [BACKUP] Copiar íntegros a migracion-v4/backup/:
   - .harness/STATE.md
   - .harness/context/*.md
   - .harness/rules/*.md
   - .harness/llm-wiki/ (si existe)
   - .harness/skills/ (si existe)
   - .harness/scripts/ (si existe)
   - AGENTS.md, CLAUDE.md (van a fusionarse en el paso 9 — se respaldan antes
     por el mismo motivo que STATE/context/rules: una fusión que sale mal
     puede perder contenido)
   - .mcp.json (si existe)
   - Artefactos del antiguo grafo de conocimiento (si existen y el usuario
     decide eliminarlos en el paso 4) — NO se reutilizan, solo quedan de
     constancia de "así estaba antes"

3. [EXTRAER RESUMEN] Generar migracion-v4/backup/RESUMEN_ESTADO_PREVIO.md con:
   - Tareas pendientes y completadas de STATE.md (recuento, no solo copia)
   - Decisiones activas y bloqueos de STATE.md
   - Un resumen de 3-5 líneas de qué sabía el proyecto en llm-wiki/ (si existe)
   Esto es una RED DE SEGURIDAD adicional a la copia íntegra del paso 2 — si algo
   en el paso 2 fallara o un fichero resultara estar corrupto, este resumen
   permite reconstruir el backlog a mano sin perder el trabajo.

   > Punto de no retorno: todo lo que sigue asume que el backup de los pasos
   > 1-3 ya está confirmado y completo. **Espera mi OK explícito aquí** antes
   > de tocar nada — es el gate de confirmación de esta FASE B, correspondiente
   > al paso "una vez que se confirme toda la información por el usuario y se
   > dé la orden" que describiste al pedir este mecanismo.

4. [ELIMINAR/CAMBIAR — datos y procesos viejos que ya no se van a usar]
   - Artefactos del antiguo grafo de conocimiento de v3 (si existen): ya no
     forman parte del kit. **Pregunta al usuario** si los conserva (p. ej.
     porque usa esa herramienta por su cuenta) o los elimina. Si los elimina,
     deben estar ya en el backup del paso 2; si los conserva, no los toques
     ni los integres en la verificación del kit.
   - Verificación v3 (`init.js`/`init.sh` **o** `init.cjs`, según lo que
     determinaste en la FASE A punto 5): eliminar la versión v3 (no verifica
     el perfil ni el motor de código). Si el proyecto usa
     `.cjs` y solo buscas `init.js`, no lo encontrarás y lo dejarás huérfano
     — bórralo por el nombre real que tenga, no por el nombre que esperas.

5. [CAMBIAR LOS SCRIPTS] Sustituir por las versiones v4 en **`.cjs`** desde
   `{KIT}/templates/` (y eliminar los equivalentes v3 `.js` ya respaldados):
   - `init.cjs.template` → `init.cjs` (o `init.sh.template` → `init.sh`)
   - `harness-finish.cjs.template` → `scripts/harness-finish.cjs` (**cambió de contenido real en v4**; si te saltas este paso, el cierre seguiría ejecutando lógica v3)
   - `harness-start.cjs.template` → `scripts/harness-start.cjs`
   - `harness-lib.cjs.template` → `scripts/harness-lib.cjs`
   - `harness-link-skills.cjs.template` → `scripts/harness-link-skills.cjs`
   - `harness-merge-instructions.cjs.template` → `scripts/harness-merge-instructions.cjs`
   - `harness-agents.json` → `scripts/harness-agents.json`
   - Copiar `.harness/kit-templates/` sin renderizar placeholders según `01_init.md` §3.

   > **Cuidado con la carpeta `scripts/` completa.** Este paso sustituye
   > ficheros concretos por nombre (los listados arriba), no vacía ni
   > repuebla la carpeta entera. Muchos proyectos guardan lógica de negocio
   > propia en `scripts/` (p. ej. `scripts/mint/`, `scripts/ipfs/`) junto a
   > la fontanería del kit — tócala fichero a fichero, nunca por carpeta
   > completa.

6. [INSTALACIÓN NUEVA] Con lo viejo fuera y los scripts al día, ejecuta lo
   que instala v4 desde cero:
   - [PERFILAR] Fase A punto 0 / Fase B punto 6 de `01_init.md` sobre el
     proyecto real (conteo de código, detección de vendorizado/infra si
     aplica, propuesta de perfil DOC/MIXTO/CODE) — espera mi confirmación
     del perfil igual que en una instalación nueva. **Si la FASE A punto 4
     encontró un documento de decisión previo sobre perfil/MCP, cítalo y
     contrasta tu propuesta contra él explícitamente** — no la presentes
     como si fuera la primera vez que el proyecto se plantea la pregunta.
   - `.harness/PROFILE.md`: crear con el perfilado de este paso (incluye
     `Kit-Version: 1.10.0` — ver `templates/PROFILE.md.template`).
   - Si el perfil lo requiere: el motor de código elegido — `codebase-memory` o `codegraph`,
     decidido como en la Fase B.6.b de `01_init.md` (§3.5.2 / §3.5.2-B).

7. [MIGRAR LOS DATOS DEL BACKUP] Aquí es donde vuelve la información
   respaldada en el paso 2-3 — pero **con matiz honesto, no automático**:
   - `STATE.md`, `.harness/context/*.md`, `.harness/rules/*.md`,
     `.harness/llm-wiki/`: **no cambian de formato entre v3 y v4** (a
     diferencia de la migración estructura-antigua→Lean de `06_migrate.md`,
     que sí transforma formatos). Por eso el "relleno con los datos del
     backup" aquí es una **restauración literal**, no una conversión: cópialos
     de vuelta desde `migracion-v4/backup/` tal cual, sin reescribir su
     contenido.
   - **Si prefieres no tocarlos en absoluto** (opción más segura, mismo
     resultado): sáltate la restauración y dejalos donde están — el paso 4
     de arriba deliberadamente NO los tocó. Backup + restauración solo
     aporta valor real si en el camino decides limpiar/reorganizar algo
     (tareas obsoletas, workspace abandonado) — pregúntame si ese es el caso
     antes de reescribir nada; si no, no hay motivo para mover ficheros que
     ya están bien donde están.

8. [CREAR Y RELLENAR TAREAS AL NUEVO FORMATO] Para v3→v4 esto es, con
   honestidad, **un paso sin trabajo real que hacer**: el formato de
   `STATE.md` (backlog con checkboxes) no cambia en v4. Verifica que el
   `STATE.md` restaurado/preservado sigue teniendo el mismo número de tareas
   `- [ ]`/`- [x]` que el inventario de la Fase A — es la comprobación, no
   una reescritura.

9. [FUSIONAR — nunca sobrescribir]
   - `AGENTS.md`: aplicar el nuevo Paso 0.5 (enrutamiento por dominio) y la
     sección de Mantenimiento; conservar cualquier sección propia del proyecto
     detectada en la Fase A
   - `.mcp.json` (si existía): añadir la entrada del motor elegido (`codebase-memory` o
     `codegraph`) conservando
     lo que ya hubiera

10. [CREAR — nuevo en v4]
   - docs/AGENTS_REFERENCE.md: **fusionar** desde
     `{KIT}/templates/docs/AGENTS_REFERENCE.md.template` con el mismo
     criterio que AGENTS.md (paso 9) — si ya existe con contenido v3, no
     dejarlo congelado en esa versión; actualiza su alcance/descripción sin perder
     contenido propio del proyecto que pudieran tener.
   - `scripts/index-code.ps1` / `.sh` (solo si el usuario eligió un motor de código)
   - `.harness/skills/load-memory/SKILL.md` y `update-memory/SKILL.md` (formato carpeta con frontmatter; si existen los `.md` planos antiguos, sustitúyelos)
   - `.harness/skills/doc-code-audit/SKILL.md` (solo si el usuario eligió un motor de código) y ejecutar `node scripts/harness-link-skills.cjs` para copiar todos los skills de `.harness/skills/` a la carpeta del agente activo y registrar `# harness-kit:skills` en `.gitignore` (sin crear `.agents/`)
   - Motor de código + .mcp.json (solo si el perfil lo requiere):
     codebase-memory-mcp siguiendo §3.5.2 de 01_init.md — incluida la
     advertencia de NUNCA usar el instalador oficial — o codegraph siguiendo
     §3.5.2-B
```

Muéstrame el plan y **espera mi OK** antes de ejecutar.

---

## FASE C — Ejecución de la migración

Tras recibir OK, ejecuta cada acción del plan en orden.

Reglas durante la ejecución:
- **El backup (pasos 1-3) va SIEMPRE primero**, antes de tocar nada del paso 4
  en adelante. Si el backup falla o queda incompleto, DETENTE y repórtalo —
  no continúes con sustituciones sobre datos sin respaldar.
- **Nunca sobrescribir** `STATE.md`, `context/`, `rules/`, `llm-wiki/` —
  si en algún momento un paso posterior parece que va a tocarlos, para y
  pregunta.
- **Los artefactos del antiguo grafo de conocimiento** solo se eliminan si el
  usuario lo confirmó en la FASE B y después del backup; si decidió
  conservarlos, no se tocan (ver MAPA DE DATOS).
- Tras cada fichero creado/sustituido, confirma en el chat: `✅ {fichero} —
  {1 línea de qué se hizo}`.

---

## FASE D — Verificación y cierre

1. Ejecuta `node init.cjs` — debe terminar con `[HARNESS OK]`, ahora incluyendo
   la verificación de `.harness/PROFILE.md` y del motor de código según el perfil.
2. Muestra comparación antes/después:
   - `STATE.md`: mismo nº de tareas pendientes que en el inventario de la Fase A
   - Artefactos del antiguo grafo de conocimiento: eliminados o conservados,
     según lo que decidió el usuario
   - `.harness/PROFILE.md`: perfil declarado y decisión sobre el MCP
3. Si el perfil requiere MCP: verifica con `/mcp` que el servidor del motor elegido
   (`codebase-memory` o `codegraph`) aparece, y aplica la puerta de calidad de §3.5.2.f (ficheros indexados del
   orden esperado, sin `node_modules` colado).

4. **Cierre del área de migración** (mismo patrón que `06_migrate.md` FASE D,
   aplicado aquí a `migracion-v4/` en vez de `migracion/`):

   Antes de proponer nada, **verifica que el backup sigue siendo redundante**:
   toda la información de `migracion-v4/backup/` debe seguir viva en su
   destino original (`STATE.md`, `context/`, `rules/`, `llm-wiki/` no se
   tocaron — deberían ser idénticos al backup salvo por lo que decidiste
   fusionar en `AGENTS.md`/`.mcp.json`).

   Si algo no cuadra, **detente y repórtalo** — no propongas eliminar nada.

   Si todo cuadra, ofrece las mismas tres opciones que `06_migrate.md`:
   a) **Archivar fuera del repo** (recomendado): comprimir `migracion-v4/` a
      `../<proyecto>-migracion-v4-<fecha>.zip` y eliminar la carpeta.
   b) **Eliminar** `migracion-v4/` directamente.
   c) **Conservarla** — añadir `migracion-v4/` al `.gitignore`.

   **Espera la decisión del usuario. Nunca elimines sin confirmación explícita.**

5. Haz commit: `"chore: upgrade harness-kit v3 → v4"`

---

## Reglas generales durante todo el proceso

- Si algo de la Fase A no encaja con el MAPA DE DATOS (un fichero v3 que no
  esperabas, una estructura distinta) → pregunta antes de decidir qué hacer
  con él. No lo fuerces a encajar en una fila de la tabla si no encaja de
  verdad.
- Si `.harness/` existe pero está a medias (instalación v3 incompleta,
  p.ej. sin `rules/`) → documenta el hueco en el inventario de la Fase A,
  pero no lo inventes ni lo completes con contenido genérico en el backup.
- Si detectas un ecosistema de agentes previo que NO es exactamente `.harness/`
  (ver `01_init.md` Fase A punto 0.a, "ecosistema equivalente bajo otro
  nombre") → este prompt no está diseñado para ese caso. Detente y repórtalo;
  no improvises una migración sobre una estructura que no es la que este
  prompt espera.
- Si no hay instalación v3 detectable (no debería llegar a este prompt, pero
  por si acaso) → informa y ofrece ejecutar `prompts/01_init.md` en su lugar.

¿Entendido? Empieza con la Fase A.
```

> Para ajustar un esqueleto ya instalado al modelo de propuestas (scripts, `init`, workspaces), usa el modo actualización de `{KIT}/prompts/01_init.md`.
