# Prompt 01 — Inicialización del Harness
> Copia y pega este prompt completo al inicio de una sesión con Claude Code.
> La IA analizará el proyecto y construirá toda la infraestructura de control.

---

```
ASUNTO: Inicializar Harness Engineering para este proyecto

Actúa como un Harness Engineer Senior. Tu misión es analizar este proyecto
y construir la infraestructura de control que permita ejecución autónoma y persistente.

`{KIT}` es la carpeta del kit en esta máquina: el directorio padre de `prompts/` (el que
contiene `prompts/01_init.md`, `templates/`, `rules-library/` e `info-references/`). Está
**fuera del proyecto** y no se copia a él: lee de `{KIT}` y escribe solo en el proyecto. Si no
puedes leer `{KIT}`, detente y pide al usuario que la ponga al alcance del agente (por ejemplo
con la opción de directorios adicionales de su herramienta).

## FASE A — Descubrimiento (haz esto PRIMERO)

Antes de crear nada, necesito que entiendas el proyecto completamente.
Sigue este orden:

0. **Exploración automatizada (ejecuta esto SIEMPRE, no lo condiciones a "si existe algo").**
   En el **~90-98% de los casos no habrá ningún harness previo** — este paso tiene que
   funcionar bien en terreno virgen, no solo detectar instalaciones ya hechas.

   a) **Detección de estado previo** — decide el modo **por presencia de ficheros**,
      no por la versión: comprueba `.harness/`, `.harness/PROFILE.md`, `init.js` / `init.cjs`
      y los rasgos del modo actualización (sección «MODO ACTUALIZACIÓN», al final de este
      prompt). `Kit-Version` es solo informativo: el modo actualización no lo toca.
      Reporta cuál de estos casos aplica antes de continuar:
      - **Sin `.harness/PROFILE.md` y sin `.harness/`** → caso dominante, instalación
        normal desde cero (si hay ficheros del kit previos, haz antes la copia de seguridad de
        la sección «Copia de seguridad previa»).
      - `.harness/` existe sin `PROFILE.md` → instalación del kit v3 (1.3). **No
        continúes con este prompt.** Dilo explícitamente y ofrece ejecutar
        `{KIT}/prompts/07_upgrade_v3_to_v4.md` en su lugar — ese prompt extrae y
        respalda el `STATE.md`/`context/`/`rules/`/`llm-wiki/` existentes
        antes de tocar nada. No asumas que puedes sobrescribir la instalación v3.
      - **Con `PROFILE.md` y sin `init.js` ni `init.cjs`** → instalación normal que
        respeta lo existente: copia de seguridad previa y, en cada sección que cree un
        fichero que ya existe, analízalo y complétalo en vez de sobrescribirlo.
      - **Con `PROFILE.md` e `init.js`/`init.cjs` y `Kit-Version` menor que 1.4.0** → detente
        y dilo: es un caso que no se espera (el sello nace en 1.4.0); pregunta al usuario.
      - **Con `PROFILE.md` e `init.*`, sin ningún rasgo S1–S3 activo** → informa
        «nada que ajustar» y **detente**.
      - **Con `PROFILE.md` e `init.*` y algún rasgo S1–S3 activo** → **modo actualización**:
        salta a la sección «MODO ACTUALIZACIÓN» y no ejecutes el resto de este prompt (el
        modo es autocontenido: pasos S1 a S6). Si `Kit-Version` es 1.5.x o 1.6.x, sigue además
        `{KIT}/prompts/08_upgrade_1x_to_18.md` (qué se aplica, qué solo se propone, qué no se toca).
      - Hay artefactos de un grafo de conocimiento de versiones anteriores del
        kit (carpeta de salida del grafo, su fichero de exclusiones, scripts de
        consulta/actualización) → ya no forman parte del kit. Repórtalos y
        pregunta al usuario si los conserva (puede usar esa herramienta por su
        cuenta) o los elimina; no los integres en la instalación.
      - **Ecosistema equivalente bajo otro nombre o nivel** — no te fíes solo de
        los nombres exactos de arriba. Busca también: `.agent/` (u otra carpeta
        de arnés de convención distinta) acompañada de su propio `init.js`/`init.cjs` o scripts de sesión, o un
        `.harness/` real que vive en un nivel de carpeta distinto al que estás
        analizando (monorepo donde el `.git/` de verdad está uno o más niveles
        por encima o por debajo). Si encuentras otro arnés activo o en otro nivel, trátalo igual que el caso
        "`.harness/` sin `PROFILE.md`": repórtalo explícitamente y pregunta cómo
        proceder — nunca asumas que es terreno virgen solo porque no se llama
        `.harness/` o no está en la raíz que te pidieron analizar. En cambio, un `CLAUDE.md`, `GEMINI.md`,
        `.claude/settings.json` o `.mcp.json` suelto **sin** carpeta ni scripts de otro arnés es un proyecto
        existente normal (*brownfield*): continúa y fusiónalos sin sobrescribirlos en la Fase C.

   b) **Conteo automático de código fuente** — cuenta los ficheros de código
      (extensiones: `.ts .tsx .js .jsx .mjs .cjs .vue .py .sol .rs .go .php
      .java .c .cpp .cs .rb`), **excluyendo** dependencias (`node_modules/`,
      `vendor/`, `.venv/`, `venv/`), artefactos de build (`dist/`, `build/`,
      `.next/`, `.nuxt/`, `out/`, `artifacts/`, `target/`) y generados
      (`typechain/`, `.nuxt/types`). Muestra el desglose por extensión. Este
      conteo alimenta directamente el perfilado de la Fase B punto 6 — no lo
      estimes a ojo.

      **Excluye también la fontanería del propio harness** si el proyecto ya
      tiene una instalación previa (caso "`.harness/` existe sin `PROFILE.md`"
      del punto 0.a): `scripts/harness-*`, `scripts/index-code.*`, `init.js`,
      `init.cjs`, `init.sh`, `.harness/scripts/`. Son plantillas del kit, no
      código del proyecto. Sin esta exclusión, cualquier proyecto con el kit ya
      instalado infla su propio conteo con sus scripts de arranque/cierre y
      puede saltar de perfil sin que el código real del proyecto haya cambiado.

      **Desconfía de cualquier subcarpeta que por sí sola aporte una fracción
      grande del conteo total** (como referencia: más de un tercio). Puede ser
      código vendorizado o de referencia — plantillas de terceros, tutoriales,
      bootcamps, ejemplos copiados — que no es el código del proyecto aunque
      viva fuera de `node_modules/`. Señales para confirmarlo (no hace falta
      que se cumplan todas):
      - Tiene su propio `package.json` con un `name` que no coincide con el
        proyecto, o su propio README que se describe como plantilla/tutorial/
        ejemplo/bootcamp.
      - Nada en el resto del repositorio la importa o referencia (sin
        `import`/`require` hacia ella, sin aparecer en `tsconfig.json` paths).

      Si detectas esta situación, **no la excluyas en silencio ni la cuentes
      sin más**: muestra ambos conteos (bruto y sin esa carpeta) y pregunta al
      usuario si es código propio o material de referencia — importa, porque
      puede cambiar el perfil resultante.

   c) **Medición de documentación existente** — cuenta los `.md` fuera de las
      carpetas excluidas, y si hay `docs/`, wikis o carpetas de planes ya
      pobladas. No decide el perfil: sirve para saber qué conocimiento tiene
      ya el proyecto y qué conviene reflejar en `.harness/context/` (o, si el
      usuario lo instala, en el cerebro OKF).

   d) **Caso infraestructura** — si el conteo de código de aplicación es bajo
      pero predomina contenido de infraestructura/configuración
      (`docker-compose.yml`, manifiestos Terraform/Ansible, scripts de sistema
      en volumen, `Dockerfile` repetidos), repórtalo como tal en vez de forzarlo
      a una de las 3 categorías por el conteo bruto — ahí "el código" son
      manifiestos de configuración, no lógica que un LSP resuelva.

1. Busca y lee estos ficheros si existen (en orden de prioridad):
   - CLAUDE.md o README.md → contexto general del proyecto
   - Cualquier fichero en docs/ → documentación existente
   - package.json / pnpm-lock.yaml / package-lock.json → stack y gestor de paquetes
   - Estructura de carpetas con `ls` o `tree`

2. **Revisión de Gestor de Paquetes Node/JS (MUY IMPORTANTE si el proyecto usa JS/TS o Node):**
   - Si el proyecto **no** usa JavaScript/TypeScript ni Node.js (p. ej. Rust, Python, Go o PHP puros sin `package.json`), **no** ejecutes `pnpm init`; usa el gestor nativo del stack en `init.cjs` / `init.sh`. Node solo ejecutará los scripts `.cjs` del arnés (sin dependencias externas).
   - Si es un proyecto JS/TS nuevo desde cero sin `package.json`, verifica primero `pnpm --version` y ejecuta `pnpm init` por defecto.
   - Si detectas `package-lock.json` o uso de `npm`, haz una pausa para advertir al usuario: "He detectado el uso de npm. Por razones de seguridad, rapidez y eficiencia de almacenamiento, este harness recomienda fuertemente migrar a pnpm."
   - Pregunta al usuario qué desea hacer:
     a) Migrar a pnpm ahora mismo antes de continuar (verifica `pnpm --version`, ejecuta `pnpm import` para conservar versiones exactas, elimina `package-lock.json`, ejecuta `pnpm install` y comprueba los tests existentes antes de seguir).
     b) Continuar con la inicialización usando `npm` temporalmente en `init.cjs` y crear una tarea prioritaria en `STATE.md` para que un agente realice la migración después.
     c) Mantener `npm` (en cuyo caso, se adaptará el bloque de stack de `init.cjs` y `techContext.md` para usar `npm`).
   - Espera su decisión antes de generar los ficheros.

3. Si NO encuentras suficiente información para responder estas preguntas,
   PREGÚNTAMELAS antes de continuar (una a una, no todas juntas):

   a) ¿Cuál es el nombre y propósito del proyecto?
   b) ¿Qué tipo de proyecto es? (web app, smart contract, API, mobile, CLI, otro)
   c) ¿Qué stack tecnológico usa? (lenguajes, frameworks, bases de datos)
   d) ¿Tiene fases o áreas de trabajo diferenciadas? (frontend, backend, contratos, etc.)
   e) ¿Hay agentes o roles especializados ya definidos?
   f) ¿Cuál es el estado actual? (idea, en desarrollo, en producción)
   g) ¿Qué es lo más urgente o bloqueante ahora mismo?

4. NO ASUMAS nada que no puedas leer en los ficheros. Pregunta si no sabes.

## FASE B — Análisis (después del descubrimiento)

Una vez que tengas suficiente contexto, produce:

1. Un resumen del proyecto en 3-5 líneas
2. Las áreas de trabajo identificadas (ej: frontend, backend, testing, deploy)
3. El grafo de dependencias entre áreas (qué desbloquea qué)
4. Las decisiones críticas pendientes que bloquean el avance
5. Las brechas que tiene el proyecto para poder usar Harness

6. **Perfilado del proyecto (determina el motor de código):**

   Usa el conteo automático de la Fase A punto 0.b (ficheros de código,
   excluyendo dependencias, build y generados).

   | Ficheros de código | Perfil | Motor de código |
   | --- | --- | --- |
   | 0 – 20 (o predomina infraestructura/configuración, ver 0.d) | **DOC**   | no se recomienda: el código se lee directamente con Grep/Read |
   | 21 – 100  | **MIXTO** | opcional |
   | > 100     | **CODE**  | recomendado, pero opcional |

   En todos los perfiles el motor de código es **opcional** y la base es Grep/Glob/Read: el
   harness funciona igual sin él. El conocimiento (documentación, `.harness/`, `docs/`, `plan/`)
   se consulta con `.harness/context/index.md`, el cerebro OKF si está instalado (harness-okf,
   opcional) y Grep/Read; para documentos hay sugerencias opcionales en
   `{KIT}/docs/busqueda/INDEX.md` (`codebase-memory`, `qmd`).

   Muestra el conteo, el perfil propuesto y el desglose por extensión.
   **Espera confirmación del usuario** — puede corregir el perfil si conoce
   el proyecto mejor que el conteo (p. ej. un repo con poco código pero
   crítico, o uno con mucho código autogenerado).

   Si el conteo es bajo pero el proyecto es predominantemente infraestructura
   o configuración (Fase A punto 0.d), propón perfil **DOC**: no hay símbolos
   de aplicación que un LSP resuelva, así que el MCP no aporta nada — pero
   sigue siendo una propuesta sujeta a confirmación, no una regla automática.

   Si el perfil es MIXTO, explica el compromiso: el MCP añade un coste fijo
   de contexto en CADA ventana a cambio de resolución semántica precisa.
   Recomienda instalarlo solo si el proyecto tiene más de 50 ficheros o usa
   TypeScript/Python con imports por alias.

   **6.b Motor de código (OPCIONAL, cualquier perfil):**

   Pregunta **una sola vez**: «¿Quieres un motor de búsqueda de código? Es opcional y mejora el
   rendimiento en proyectos grandes; sin él se busca con Grep/Glob/Read. Las guías de
   instalación, configuración y uso están en `{KIT}/docs/busqueda/INDEX.md`». **Respuesta por
   defecto: no** (motor `none`). Si es que no, anota `Motor de código: none` y omite el resto de
   6.b y la sección 3.5.2. No instales nada sin confirmación. Si es que sí:

   El código lo indexa **un solo** motor, **nunca los dos a la vez**
   (duplicarían herramientas y coste de contexto). Recomendados para código: `codegraph` y
   `codebase-memory`; para documentos, `codebase-memory` y `qmd` (sugerencias, ver el índice):

   | Motor | Qué es | Superficie MCP | Cómo se instala |
   | --- | --- | --- | --- |
   | `codebase-memory` | binario estático; AST + resolución semántica; `trace_path`, `detect_changes`, Cypher, `check_index_coverage` | hasta 15 herramientas (7 con `--tool-profile=scout`) | copiando el binario a mano (§3.5.2) |
   | `codegraph` | CLI npm `@colbymchenry/codegraph`; índice SQLite en `.codegraph/`; devuelve fuente + rutas de llamada + radio de impacto | 1 herramienta por defecto (`codegraph_explore`) | `pnpm`/`npm` global (§3.5.2-B) |

   Pregunta al usuario cuál quiere: **`codebase-memory`**, **`codegraph`** o **`auto`**
   (por defecto `auto`: decides tú).

   Con **`auto`**, decide aplicando estos criterios EN ORDEN y registra el motivo:

   1. **Señal existente:** `.mcp.json` ya declara un motor, o hay índice (`.codegraph/` o un
      proyecto en codebase-memory) → conserva ese; no cambies de motor sin que lo pidan.
   2. **Cobertura de lenguaje:** el lenguaje principal debe estar soportado. codegraph publica
      34 lenguajes; en codebase-memory Solidity y Vue SFC no están confirmados
      (`{KIT}/info-references/`). Si solo uno cubre el lenguaje principal → ese.
   3. **Coste de contexto:** perfil MIXTO o contexto ajustado → codegraph (1 herramienta) o
      codebase-memory con `--tool-profile=scout`.
   4. **Profundidad estructural:** si el proyecto exige trazado exacto de llamadas, código
      muerto, `detect_changes`, Cypher o `check_index_coverage` → codebase-memory.
   5. **Entorno:** sin posibilidad de paquetes npm globales pero con binarios → codebase-memory;
      sin poder usar binarios descargados y con Node/pnpm → codegraph (que además exige raíz
      Git para inicializar).
   6. **Empate** → `codebase-memory` (el motor validado en las simulaciones del kit).

   Muestra el motor propuesto (o el elegido por el usuario) con su motivo junto al perfil, y
   espera confirmación igual que con el perfil. La puerta de calidad de §3.5.2 puede revertir la
   decisión si el lenguaje principal no se parsea con ese motor.

Muéstrame este análisis y espera mi confirmación antes de continuar.

## FASE C — Construcción (solo después de mi OK)

**Antes de crear o modificar nada:** si el proyecto ya tiene algo de lo que este prompt instala o
edita, haz la «Copia de seguridad previa» (sección al final de este prompt). Con terreno virgen no
hay copia.

Crea los siguientes ficheros de control adaptados a ESTE proyecto específico:

### 1. CLAUDE.md (si no existe o necesita actualización)
No lo copies a mano: `CLAUDE.md` (y `GEMINI.md` y demás ficheros de instrucciones por agente) se
generan en la Sección 5 con `scripts/harness-merge-instructions.cjs`, a partir de
`{KIT}/templates/CLAUDE.md.template`, sin pisar lo que el proyecto ya tenga.
Aquí solo reúne los datos no derivables del proyecto (descripción breve en 1-2 líneas, stack conciso,
restricciones propias del proyecto y notas de dominio, **clasificadas con la heurística de la Sección 6b**: solo lo universal (máx. 5 viñetas, aplicable a cualquier tarea) va al hueco `{{UNIVERSAL_RESTRICTIONS}}` de `CLAUDE.md`; lo que solo importa al tocar ciertas rutas se reserva para `.harness/path-rules/` (Sección 6b); sin árbol de directorios ni duplicar los scripts
de `package.json`/`Makefile`, que viven en `.harness/context/techContext.md`) y, una vez creado en la Sección 5, rellena
con ellos los huecos `{{...}}` que quedan FUERA de las marcas `<!-- harness-kit:ID -->`.

### 2. .harness/STATE.md
Inicia el `STATE.md` copiando la plantilla `{KIT}/templates/STATE.md.template` y sustituyendo `{{PROJECT_NAME}}` y `{{DATE}}`.
Rellena la sección "Backlog de Tareas" con las tareas identificadas en tu análisis de la Fase B,
agrupadas por propuesta (`### <ID> — <nombre> · <estado> · [plan](…)`, IDs con prefijo `<ID>-T1`)
y las tareas pequeñas en `### Sueltas`. El ejemplo `ABC` de la plantilla está en un bloque de código (no cuenta como tarea): puedes conservarlo o borrarlo.

Crea `.harness/plans/` y `.harness/logs/plans/` (aquí van los planes cerrados) y copia `{KIT}/templates/plans/plan.md.template` a
`.harness/plans/_plantilla.md` (plantilla de propuesta: cabecera con ID y estado + `## Tareas`).
Si la Fase B identificó un trabajo grande, créalo ya como su primera propuesta.

### 3. Scripts de Mantenimiento y Automatización (.cjs universales)
Crea la carpeta `scripts/` en la raíz. Todos los scripts Node.js del arnés usan extensión **`.cjs`** siempre (funcionan de forma idéntica tanto en proyectos CommonJS como en `"type": "module"` ESM, sin bifurcaciones):
Copia `{KIT}/templates/harness-start.cjs.template` a `scripts/harness-start.cjs` y sustituye `{{PROJECT_NAME}}` por el nombre real del proyecto.
Copia `{KIT}/templates/harness-finish.cjs.template` a `scripts/harness-finish.cjs` y sustituye `{{PROJECT_NAME}}` por el nombre real del proyecto.
Copia `{KIT}/templates/harness-lib.cjs.template` a `scripts/harness-lib.cjs` (módulo común de `harness-start.cjs`, `harness-finish.cjs` e `init.cjs`).
Copia `{KIT}/templates/harness-link-skills.cjs.template` a `scripts/harness-link-skills.cjs` (copiador de skills hacia el agente activo).
Copia `{KIT}/templates/harness-link-rules.cjs.template` a `scripts/harness-link-rules.cjs` y sustituye `{{PROJECT_NAME}}` (copiador de normas por ruta `.harness/path-rules/` → carpeta `rules` de los agentes que la soportan; ver Sección 6b).
Copia `{KIT}/templates/harness-merge-instructions.cjs.template` a `scripts/harness-merge-instructions.cjs`.
Copia `{KIT}/templates/harness-agents.json` a `scripts/harness-agents.json` (matriz de agentes que leen los dos scripts anteriores — déjalo junto a ellos).
Crea `.harness/kit-templates/` con **solo** estas plantillas **sin renderizar** (conserva intactos todos sus placeholders `{{PROJECT_NAME}}`, `{{CODE_GRAPH_ROUTING}}`, etc., porque `harness-merge-instructions.cjs --sync` las usa como fuente después de instalar y el kit externo no se queda en el proyecto): `AGENTS.md.template`, `AGENT_POINTER.md.template`, `CLAUDE.md.template`, `GEMINI.md.template` y `code-graph/engines.json`, más, para cada motor de `{KIT}/templates/code-graph/` (`codebase-memory`, `codegraph`, `none`), su `routing.md` y su `maintenance.md` (no sus `mcp.json`). Copia las rutas relativas tal cual desde `{KIT}/templates/`.

*   **Scripts de Soporte del motor de código** (`codebase-memory` o `codegraph`; solo si el usuario eligió un motor):
    Copia `{KIT}/templates/index-code.ps1.template` a `scripts/index-code.ps1` (sustituye `{{PROJECT_NAME}}`)
    Copia `{KIT}/templates/index-code.sh.template` a `scripts/index-code.sh` (sustituye `{{PROJECT_NAME}}`)

### 3.5. Instalación del motor de código (según perfil)

Este harness separa dos dominios. El CÓDIGO lo indexa, **solo si el usuario lo quiso** en la
Fase B.6.b, el motor elegido (`codebase-memory-mcp` o `codegraph`); sin motor el código se
lee directamente con Grep/Read. El CONOCIMIENTO (documentación + memoria
del harness) no se indexa: se consulta con `.harness/context/index.md`, el cerebro OKF si está
instalado (harness-okf) y Grep/Read. El perfil decidido en la Fase B determina qué se instala;
el paso 3.5.0 es obligatorio en todos los perfiles (con `Motor de código: none` si no hay motor).

> La numeración salta de 3.5.0 a 3.5.2 a propósito: otros documentos del kit citan
> §3.5.2 y §3.5.2-B.

#### 3.5.0 — Registrar el perfil

Crea `.harness/PROFILE.md` copiando
`{KIT}/templates/PROFILE.md.template` y rellena: **Kit-Version (1.10.0, fijo
para esta versión del kit)**, perfil (DOC/MIXTO/CODE), conteo de ficheros de
código, fecha, **motor de código** (`codebase-memory` | `codegraph` | `none`) con su selección
(`usuario`/`auto`) y motivo, y si el MCP se instala o no y por qué.

> Este fichero NO es opcional. `init.cjs`/`init.sh` lo leen para saber qué
> verificar. Sin él no se puede distinguir "el MCP no está porque el motor es
> `none`" de "el MCP no está porque la instalación falló".

#### 3.5.2 — Motor de código (solo si el usuario eligió uno en 6.b)

> Los pasos a–g de esta sección son para el motor **`codebase-memory`**. Si el motor elegido es
> **`codegraph`**, salta a **3.5.2-B** (más abajo). Si es `none`, omite todo 3.5.2.

a) Comprueba si el binario ya está disponible:
   ```bash
   codebase-memory-mcp --version
   ```

b) Si no lo está, **no ejecutes el instalador oficial. Instala el binario a mano.**

   > ⛔ **`--skip-config` no es fiable.** El instalador oficial delega en el
   > binario descargado (`install -y --force --dir=… --skip-config`), pero
   > releases publicados pueden ignorar esos flags en silencio y configurar
   > 8-9 agentes globalmente (Claude Code, Gemini CLI, VS Code, Cursor, etc.)
   > pese a habérselo pedido explícitamente. Detalle verificado en
   > `{KIT}/info-references/codebase-memory-mcp-referencia.md`.

   **Instalación manual (dos comandos, cero escrituras de configuración):**

   ```bash
   mkdir -p "$LOCALAPPDATA/Programs/codebase-memory-mcp"
   cp <ruta-al-exe> "$LOCALAPPDATA/Programs/codebase-memory-mcp/"
   ```

   Y añadir esa carpeta al PATH de usuario. En POSIX, equivalente en `~/.local/bin`.

   > ⛔⛔ **NUNCA invoques `codebase-memory-mcp install`.** En versiones donde
   > el subcomando no valida flags desconocidos, cualquier errata en un flag
   > (incluido `--help`) puede ejecutar una instalación completa. El binario es
   > autocontenido: `install` solo aporta la autoconfiguración de agentes que
   > precisamente no queremos. Copiar el `.exe` y declararlo en el `.mcp.json`
   > del proyecto es todo lo necesario.
   >
   > Si en algún momento hay que comprobar el estado de configuración de
   > agentes, el único comando seguro es `codebase-memory-mcp install --dry-run -n`.
   > Para revertir una instalación accidental, ver el procedimiento de limpieza
   > por fichero en `{KIT}/info-references/codebase-memory-mcp-referencia.md`.

c) Crea o **fusiona** `.mcp.json` en la raíz desde
   `{KIT}/templates/.mcp.json.template`. Si ya existe, **añade la
   entrada conservando los servidores existentes** — nunca sobrescribas el
   fichero.

   **Antigravity:** si está detectado (`.agents/` o `GEMINI.md`), escribe también la **misma entrada** en `.agents/mcp_config.json` (`{ "mcpServers": { … } }`, campos `command`/`args`/`env`), fusionando igual y validando el JSON. `init.cjs` acepta cualquiera de los dos ficheros.

   > ⚠️ Si usas ruta absoluta en Windows, **forward slashes obligatorios**.
   > Con backslashes el JSON es inválido (`\D`, `\c` no son escapes válidos)
   > y el servidor no arranca. Valida siempre:
   > `node -e "JSON.parse(require('fs').readFileSync('.mcp.json','utf8'))"`

d) **Verificación diferida al cierre (Fase D, paso 4):** **NO pidas reiniciar el agente ahora** para no cortar la Fase C a medias. Una vez completados los pasos hasta la Fase D (con el esqueleto ya verificado y commiteado), pedirás reiniciar el agente para comprobar `/mcp` (`codebase-memory`), medir el delta de `/context` en `.harness/PROFILE.md`, ejecutar la **PUERTA DE CALIDAD** de indexación (ficheros indexados del orden del conteo de Fase A/B; si > 10× entran dependencias → `delete_project` y reindexar fuentes) y verificar un símbolo real con `search_graph("<símbolo real conocido del proyecto>")` (si Solidity, Vue SFC o Deno remoto no se parsean, anótalo en `.harness/PROFILE.md` y cubre ese lenguaje con Grep/Read).

#### 3.5.2-B — CodeGraph (solo si el motor elegido es `codegraph`)

a) Comprueba si ya está disponible:
   ```bash
   codegraph --version
   ```

b) Si no lo está, instálalo con el gestor del proyecto (pnpm por defecto en este kit):
   ```bash
   pnpm add -g @colbymchenry/codegraph     # o: npm i -g @colbymchenry/codegraph
   ```

   > ⚠️ El README upstream también ofrece instaladores `curl … | sh` / `irm … | iex`
   > (binario autocontenido, sin Node). **No los ejecutes tú**: descargan y ejecutan código
   > remoto. Si el usuario los prefiere, que los lance él.
   >
   > ⛔ **NUNCA ejecutes `codegraph install`.** Autoconfigura agentes a nivel global (mismo
   > motivo por el que se prohíbe `codebase-memory-mcp install`). Declarar el servidor en el
   > `.mcp.json` del proyecto es todo lo necesario. Si el usuario quiere cablearlo en otros
   > agentes, que ejecute él `codegraph install --target <agente> --yes` y revise qué cambia.

c) Crea o **fusiona** `.mcp.json` en la raíz desde
   `{KIT}/templates/code-graph/codegraph/mcp.json` (`command: codegraph`,
   `args: ["serve", "--mcp"]`). Conserva los servidores existentes; nunca sobrescribas el fichero.
   Valídalo como en 3.5.2 c).

   **Antigravity:** si está detectado (`.agents/` o `GEMINI.md`), escribe también la **misma entrada** en `.agents/mcp_config.json` (`{ "mcpServers": { … } }`, campos `command`/`args`/`env`), fusionando igual y validando el JSON. `init.cjs` acepta cualquiera de los dos ficheros.

d) **Inicializa el índice UNA vez**, desde la raíz Git del proyecto (nunca en `$HOME` ni en
   carpetas temporales):
   ```bash
   codegraph init .
   ```
   Añade `.codegraph/` al `.gitignore` del proyecto: el índice es local por máquina y por
   worktree, y `.codegraph/.gitignore` se des-ignora a sí mismo, así que aparecería como no
   rastreado. Si el proyecto no es un repo Git, `git init` primero, con el consentimiento del usuario.

e) **Verificación diferida al cierre (Fase D, paso 4):** **NO pidas reiniciar el agente ahora** para no interrumpir la Fase C. Puedes validar ya desde terminal `codegraph status` (ficheros indexados del orden del conteo de la Fase A/B; si > 10× entran dependencias, revisa la exclusión). Tras completar el commit de la Fase D, pedirás reiniciar el agente para comprobar `/mcp` (`codegraph` / `codegraph_explore`), anotar el delta de `/context` en `.harness/PROFILE.md` y ejecutar una consulta real con `codegraph_explore` sobre un símbolo conocido (si el lenguaje principal no se parsea, anótalo en `.harness/PROFILE.md` y valora cambiar a `codebase-memory` o cubrirlo con Grep/Read).

> **Cambiar de motor más adelante:** sigue la guía del motor en `{KIT}/docs/busqueda/`
> (`INDEX.md` explica los tres pasos: instalarlo, anotar `Motor de código` en `.harness/PROFILE.md`
> y recomponer las instrucciones con `harness-merge-instructions.cjs --sync`).

> Nota: `codebase-memory-mcp` es un binario estático sin runtime; `codegraph` se instala con
> npm/pnpm. Son independientes entre sí.

### 4. Entorno de Agentes (.harness/ y carpeta raíz del agente activo)
Crea las siguientes carpetas para la arquitectura Task-Driven:
- `.harness/workspaces/` (Aquí se crearán las oficinas de trabajo temporal)
- `.harness/logs/` (Aquí se guardarán las sesiones históricas)
- `.harness/rules/` (Reglas por módulo del proyecto)
- `.harness/path-rules/` (solo si la Sección 6b genera alguna norma por ruta; no la crees vacía)
- `.harness/context/` (Memoria de sesión y contexto técnico del proyecto)
- `.harness/skills/` (Fuente canónica en Git de todos los skills del arnés)

Crea **también ahora** (antes de la Sección 5) la carpeta raíz del agente IA que está ejecutando esta instalación si aún no existe, según el campo `detect` de `scripts/harness-agents.json` (p. ej. `.claude/`, `.agents/` (Google Antigravity), `.gemini/` (Gemini CLI heredado), `.opencode/`, `.cursor/`, `.qwen/`, `.codex/`, `.kilocode/` o `.kimi-code/`). Así tanto la fusión de instrucciones (Sección 5) como la copia de skills (Sección 10) detectarán automáticamente tu agente de forma simétrica. `.agents/` es la raíz de proyecto de Google Antigravity (`agy`): créala solo si **eres** Antigravity. Si no sabes con certeza qué agente eres, no crees carpeta de agente y pásale `--agents=<tu-id>` si el usuario te lo indica.

### 5. Documentación y Reglas Técnicas
Genera `AGENTS.md` y los ficheros de instrucciones de cada agente detectado con el script de fusión
(NO copies las plantillas a mano):

```bash
node scripts/harness-merge-instructions.cjs --dry-run --sync --var PROJECT_NAME="<nombre>"   # ver qué haría
node scripts/harness-merge-instructions.cjs --sync --var PROJECT_NAME="<nombre>"
```

Las partes de `AGENTS.md` que dependen del grafo de código (enrutamiento de las preguntas de
código y su mantenimiento) se componen según el campo `Motor de código` de
`.harness/PROFILE.md` (fuérzalo con `--var CODE_ENGINE=codegraph`).

Crea `AGENTS.md` y, para cada agente detectado en el proyecto (o indicado con `--agents=`),
su propio fichero (`CLAUDE.md`, `GEMINI.md`, `QWEN.md`…; la lista y los ids están en
`scripts/harness-agents.json`). Cada sección que gestiona el kit va entre marcas
`<!-- harness-kit:ID -->` … `<!-- harness-kit:ID end -->`:

- El fichero **no existe** → se crea desde la plantilla. Una vez creado `CLAUDE.md` (o `GEMINI.md`), rellena los huecos `{{...}}` que quedan **fuera** de las marcas `<!-- harness-kit:ID -->` con los datos recopilados en la Sección 1.
- El fichero **ya existe** → solo se añaden o actualizan los bloques con marcas. Todo lo demás
  es del proyecto y no se toca (p. ej. `## Cerebro OKF` de harness-okf). Antes de modificarlo se
  guarda copia en `.harness/backups/`.
- Ya trae las secciones del kit **sin marcas** (instalación anterior) → el script avisa y no
  las duplica. `--adopt` sustituye cada sección reconocida (con sus subapartados) por la de la
  plantilla y deja copia en `.harness/backups/`; lo que está fuera de esas secciones no se toca.
  Antes de adoptar:
  1. Ejecuta `--sync --adopt --dry-run`: lista, línea a línea, el texto que desaparecería.
  2. Enséñale la lista al usuario y propón un destino para lo que sea propio del proyecto (el texto
     antiguo del kit se descarta):

     | Contenido propio | Destino |
     |---|---|
     | Qué es el proyecto, producto, dominio | `.harness/context/projectbrief.md` o `productContext.md` |
     | Arquitectura, convenciones, fuentes de verdad | `.harness/context/systemPatterns.md` |
     | Stack, comandos, estructura de carpetas | `.harness/context/techContext.md` |
     | Normas (seguridad, prohibiciones, procedimientos) | según la tabla de §6b; las universales, en `AGENTS.md`/`CLAUDE.md` **fuera de las marcas** |
     | Detalle de consulta puntual | `docs/` |

  3. Con su aprobación, mueve el texto (fusiona, no sobrescribas) y ejecuta `--sync --adopt`.
- Un bloque **editado a mano** se respeta y se avisa; `--force` solo si el usuario lo pide.
- Las marcas descuadradas o duplicadas detienen la fusión de ese fichero sin escribir nada:
  corrígelas a mano y repite.
Crea la carpeta `docs/` en la raíz (si no existe) y copia:
- `{KIT}/templates/docs/AGENTS_REFERENCE.md.template` a `docs/AGENTS_REFERENCE.md` (sustituye `{{PROJECT_NAME}}` si aparece)

> ⚠️ **Si ya existe un docs/AGENTS_REFERENCE.md en el proyecto: FUSIONA, nunca sobrescribas.**
> Conserva al final del fichero generado cualquier sección ajena al harness-kit (por ejemplo
> "## Cerebro OKF" de harness-okf, u otras de terceros). Este fichero aún no usa marcas.
> El kit ya no instala `docs/KNOWLEDGE_GRAPHS.md`: las guías de búsqueda viven en el kit
> (`{KIT}/docs/busqueda/`). Si el proyecto lo tiene de una instalación anterior, déjalo y dilo.

### 6. Ficheros de rol de agentes (.harness/rules/)
Para cada área identificada, crea el fichero de reglas en `.harness/rules/` (sustituyendo los placeholders de cada plantilla):
- `.harness/rules/orchestrator.md` — siempre (usa `{KIT}/templates/agents/AGENT_00_ORCHESTRATOR.template.md`)
- `.harness/rules/{modulo}.md` — uno por área (usa `{KIT}/templates/agents/AGENT_SPECIALIST.template.md`)
- `.harness/rules/git-reviewer.md` — siempre (copia `{KIT}/rules-library/agent-git-reviewer.md`)
Copia también las reglas técnicas relevantes del stack desde `{KIT}/rules-library/` a `.harness/rules/`, **nunca tal cual**:
- Sustituye la cabecera «Copiar a … y adaptar al proyecto» por una línea con el origen (`Adaptado de rules-library/<fichero> el <fecha>`).
- Contrasta con el stack real (manifiesto, versiones, comandos y rutas existentes) y elimina o corrige lo que no aplique; no dejes ejemplos de otro stack ni versiones sin verificar.
- Si una norma solo importa al tocar ciertas rutas, no la dejes aquí: es candidata a regla por ruta.
- `git-reviewer.md` se copia con su regla de **no hacer `git push`**; no la elimines.

### 6b. Normas por contexto (`.harness/path-rules/`)
`.harness/rules/` define **roles y áreas** (se leen al actuar como orquestador/especialista). Las **normas por ruta** son otra cosa: reglas que solo importan al tocar ciertos ficheros y que Claude Code carga solo al leerlos o editarlos. Su fuente canónica es `.harness/path-rules/<tema>.md`; `scripts/harness-link-rules.cjs` las copia a `.claude/rules/` y genera `.harness/path-rules/INDEX.md` (el puntero que lee cualquier otro agente desde `AGENTS.md`).

1. **Clasifica cada norma** que dio el usuario (cuestionario, niveles 2 y 5) con esta tabla:

   | Pregunta sobre la norma | Destino |
   |---|---|
   | ¿Obliga a cualquier agente en cualquier tarea? | `AGENTS.md`/`CLAUDE.md` (máx. 5 viñetas) |
   | ¿Solo importa al tocar ciertas rutas y el agente toca uno de esos ficheros **antes** de necesitarla? | `.harness/path-rules/<tema>.md` con `paths` |
   | ¿Es un procedimiento de varios pasos que se inicia a propósito? | Skill (con `disable-model-invocation: true` si tiene efectos externos) |
   | ¿Su incumplimiento pasa inadvertido o es irreversible? | Además, hook o permiso en `.claude/settings.json` |
   | ¿Es detalle de consulta puntual? | `docs/AGENTS_REFERENCE.md` con disparador en `AGENTS.md` |
   | ¿Viene de un plugin o de la configuración global del usuario? | Solo menciónala; no la copies |
   | ¿Es preferencia personal de trabajo? | Memoria o configuración de usuario, no el repo |
   | ¿Es particular de este proyecto y no se deduce del código? | Se queda aquí, en el sitio que diga esta tabla |

   **Prueba de carga:** una norma que se dispara al **ejecutar** algo (publicar, liberar versión) no es una rule por ruta, porque nadie lee a tiempo un fichero coincidente; una norma que debe estar presente antes de que exista la carpeta tampoco.
2. **Genera solo rules con `paths` verificados:** parte de `{KIT}/templates/path-rules/*.template.md` (`base-datos`, `acceso-permisos`, `integraciones-externas`, `tests`), sustituye todos los `{{...}}` con datos **contrastados con el código real** (comando de migraciones, nombres, rutas) y elimina las viñetas que no apliquen. Cada `paths` debe tener al menos una coincidencia real (`Glob`); sin coincidencias, no se genera. Evita globs amplios (`src/**`) cuando solo importan unos conectores. 3–6 viñetas imperativas, cada una con su origen.
3. **No generes** reglas genéricas de stack sin adaptar, ni una rule sin `paths` (se cargaría siempre y no ahorra contexto), ni nada que dependa de normas globales del usuario.
4. Ejecuta `node scripts/harness-link-rules.cjs --dry-run` y después sin `--dry-run`. El script rechaza ficheros sin `paths`, avisa de globs sin coincidencias, copia solo a los agentes con capacidad `rules` en `scripts/harness-agents.json` y registra las copias en `.gitignore` (`# harness-kit:rules`).
5. Si no hay ninguna norma por ruta, omite este paso: no crees carpetas vacías.

> La carga de una rule con `paths` está documentada para `Read`, `Write` y `Edit` sobre un fichero coincidente; **no** está documentada para `Glob`/`Grep`/MCP ni para crear un fichero nuevo. Por eso `AGENTS.md` incluye el disparador «lee `.harness/path-rules/INDEX.md`» para cualquier agente.

### 7. init.cjs
Adapta `{KIT}/templates/init.cjs.template` al stack detectado (sustituyendo `{{PROJECT_NAME}}` y configurando el Bloque 4 del stack con comandos reales del proyecto) y crea `init.cjs` en la raíz. Usa siempre la extensión **`.cjs`** (compatible sin cambios tanto con CommonJS como con `"type": "module"` ESM).

No ejecutes `node init.cjs` todavía: requiere `.harness/context/projectbrief.md` y los skills copiados al agente activo (Secciones 9 y 10); la verificación completa se ejecuta en la Sección 12 al cerrar la Fase C.

> **Nota sobre verificación del entorno:** Se recomienda `init.cjs` (Node.js, cross-platform).
> Existe también `{KIT}/templates/init.sh.template` como alternativa para entornos
> Bash puros (Linux/Mac sin Node). Usa el que corresponda al entorno del proyecto.

### 8. Scaffold de carpetas
Si el proyecto empieza desde cero, crea la estructura de carpetas vacías acordada (con `.gitkeep`); en repositorios existentes con código ya estructurado, respeta su árbol actual sin añadir carpetas vacías innecesarias.

### 9. Capa de contexto (.harness/context/), índice y skills canónicos (.harness/skills/)

A partir de las plantillas de `{KIT}/templates/context/` (sustituyendo siempre `{{PROJECT_NAME}}` y `{{DATE}}`) y de los datos descubiertos en las Fases A y B (si falta contexto de negocio o entorno, apóyate en las preguntas de Nivel 6 de `{KIT}/questionnaire/project_discovery.md`), genera los ficheros en `.harness/context/` y `.harness/skills/` **antes** de distribuir los skills al agente activo:

**Ficheros ESTABLES** (generados una vez, raramente cambian):

- `.harness/context/projectbrief.md` — problema que resuelve el proyecto, usuarios objetivo, qué queda explícitamente fuera de alcance y restricciones no negociables
- `.harness/context/productContext.md` — problema de usuario, experiencia esperada y flujos clave
- `.harness/context/systemPatterns.md` — stack técnico y arquitectura detectados, documentando `D001` (elección de stack)
- `.harness/context/techContext.md` — stack, gestor de paquetes, comandos reales del proyecto y variables de entorno requeridas (nombres y propósito, nunca secretos)

**Ficheros VOLÁTILES** (actualizados con cada tarea):

- `.harness/context/activeContext.md` — fecha actual, estado "proyecto inicializado", próximo paso desde `STATE.md`
- `.harness/context/progress.md` — una fila por área o módulo identificado en la Fase B.2, con su estado real actual (`⬜` sin empezar, `🔄` en progreso o `✅` completado)
- `.harness/context/plans-index.md` — vacío al inicio (tablas con "ninguno aún"), salvo la propuesta inicial si se creó

**Índice de la memoria:**

- `.harness/context/index.md` — crear desde `{KIT}/templates/context/index.md.template` (sustituyendo `{{PROJECT_NAME}}`): es el **mapa de la memoria** (qué fichero leer, cuándo — FAST vs FULL LOAD — y quién lo actualiza).

**Skills canónicos del arnés (en `.harness/skills/`, versionados en Git):**

- `.harness/skills/load-memory/SKILL.md` — copiar desde `{KIT}/templates/skills/load-memory/SKILL.md`
- `.harness/skills/update-memory/SKILL.md` — copiar desde `{KIT}/templates/skills/update-memory/SKILL.md`
- Si el usuario eligió un motor de código (`codebase-memory` o `codegraph`), copia también `{KIT}/templates/skills/doc-code-audit/SKILL.md` a `.harness/skills/doc-code-audit/SKILL.md`

> Cada skill es un **directorio con `SKILL.md`** (con frontmatter). Un `.md` suelto en `.harness/skills/` no lo reconoce Claude Code. Si el proyecto tiene `load-memory.md` / `update-memory.md` planos de una versión anterior, muévelos a `load-memory/SKILL.md` / `update-memory/SKILL.md` antes de ejecutar el copiador y borra los `.md` planos que hubieran quedado copiados en la carpeta del agente.

Si algún dato de negocio o entorno no pudo determinarse ni fue respondido por el usuario, usa el placeholder `[pendiente de definir]` (nunca inventes datos ni dejes `{{...}}` sin sustituir en `.harness/context/`).

> 💡 Si el usuario quiere además una **knowledge base de dominio** (conceptos,
> fuentes verificadas, playbooks), instala **harness-okf** — proyecto hermano e
> independiente que convive en `.harness/llm-wiki/` (ver su `prompts/01_init.md`).

### 10. Copia de Skills al agente IA activo

`.harness/skills/` es la **única fuente de verdad** en Git para los skills del arnés. Ahora que `.harness/skills/` contiene todos los skills instalados en la Sección 9 y la carpeta raíz de tu agente ya existe desde la Sección 4, ejecuta el copiador de skills:

```bash
node scripts/harness-link-skills.cjs
```

El script detecta los agentes presentes en el proyecto según `scripts/harness-agents.json`, **copia** (nunca crea symlinks ni junctions NTFS, y sin tratar `.agents/skills/` como obsoleta: es la carpeta nativa de Antigravity) cada skill de `.harness/skills/` dentro de la carpeta nativa de cada agente detectado, y actualiza automáticamente el bloque `# harness-kit:skills` … `# harness-kit:skills end` en `.gitignore` para ignorar únicamente las copias gestionadas por el arnés sin ocultar skills propios que el proyecto ya tuviera en su agente:

| Agente | Skills copiados en (ignorados en Git) |
|--------|---------------------------------------|
| Claude Code | `.claude/skills/` |
| Google Antigravity (`agy`) | `.agents/skills/` (rules en `.agents/rules/` con `trigger: glob`, hooks en `.agents/hooks.json`) |
| Gemini CLI (heredado) | `.gemini/skills/` |
| OpenCode | `.opencode/skills/` |
| Cursor | `.cursor/skills/` |
| Qwen Code | `.qwen/skills/` |
| Codex | `.codex/skills/` |
| Kilo Code | `.kilocode/skills/` |
| Kimi Code | `.kimi-code/skills/` |

Opciones útiles: `--list` (qué se detecta), `--agents=cursor,qwen-code` (forzar), `--all`
(todos), `--dry-run` (no escribe).

Si generaste normas por ruta en la Sección 6b, ejecuta también `node scripts/harness-link-rules.cjs`.

> Si en el futuro el usuario añade un nuevo agente IA al proyecto o edita un skill en `.harness/skills/`, basta con crear la carpeta raíz del agente (si es nuevo) y volver a ejecutar `harness-link-skills.cjs` y `harness-merge-instructions.cjs --sync`.

### 11. Configuración de hooks e integración con IA (opcional pero recomendado)

**Si el proyecto usa Claude Code:**
- Si `.claude/settings.json` **no existe**, copia `{KIT}/templates/.claude/settings.json.template` a `.claude/settings.json`.
- Si `.claude/settings.json` **ya existe**, **fusiónalo como JSON** (nunca lo sobrescribas): conserva todas las claves previas, añade la entrada `SessionStart` (`matcher: "startup"`, comando `"node init.cjs"`) en `hooks.SessionStart` si no está ya, y une `permissions.allow` y `permissions.deny` sin duplicados. El `deny` de la plantilla es solo una red mínima (`.env`, `.env.local`, `.env.*.local`, `.env.production`, `.env.prod`); la cobertura general la da el hook `harness-guard-env` (cualquier `.env.<entorno>` y `*.env`, sin bloquear `.env.example`).
- Este hook (`SessionStart` con `matcher: "startup"`) ejecuta `node init.cjs` automáticamente **una sola vez al abrir una sesión nueva** (ni en cada edición ni antes del commit).
- Sin el hook, `AGENTS.md` ya instruye a la IA que ejecute `node init.cjs` una sola vez al arrancar sesión (Paso 1 del Handshake).

**Barrera de credenciales en todos los agentes:** tras copiar los skills, ejecuta `node scripts/harness-link-hooks.cjs --dry-run` y, con la aprobación del usuario, sin `--dry-run`. Registra `scripts/harness-guard-env.cjs` como hook `PreToolUse`/`BeforeTool` en Claude Code, Gemini CLI y Qwen Code (fusionando su `settings.json`), como plugin en OpenCode (`.opencode/plugins/harness-guard-env.js`) y, para Codex y Kimi Code, imprime el paso manual (su configuración es de usuario o exige confiar en el proyecto). Es una barrera contra accidentes, no una frontera de seguridad.

**Si el proyecto usa Gemini como IA principal o secundaria:**
- `GEMINI.md` ya lo creó o fusionó la Sección 5. Si Gemini se añade después:
  `node scripts/harness-merge-instructions.cjs --sync --agents=antigravity`
- El protocolo universal sigue siendo `AGENTS.md` — `GEMINI.md` solo añade contexto Gemini-específico.

**Cualquier otra IA:**
- OpenCode, Cursor, Codex, Kilo Code y Kimi Code leen `AGENTS.md` de forma nativa: no requieren
  fichero adicional.
- Qwen Code (`QWEN.md`) y cualquier agente de la matriz con fichero propio: la Sección 5 le deja un
  puntero a `AGENTS.md` entre marcas `harness-kit`.
- Un agente que no esté en `scripts/harness-agents.json`: añade una entrada allí; el handshake
  sigue estando en `AGENTS.md` y es modelo-agnóstico.

### 11b. Normas opcionales (preguntar; no se instalan por defecto)
Pregunta al usuario cuáles quiere. **Solo instalas lo que acepte**; si rechaza una, no insistas ni la sustituyas por otra.

1. **Sin coautoría ni atribución de IA en commits/PR.** Texto en `AGENTS.md`/`CLAUDE.md` (una viñeta universal) y, si el repo usa git, refuerzo con el hook versionado: copia `{KIT}/templates/optional/git-hooks/commit-msg` a `.githooks/commit-msg`, márcalo ejecutable (`git update-index --chmod=+x .githooks/commit-msg`) y **pide confirmación antes de** ejecutar `git config core.hooksPath .githooks` (cambia la configuración de git del repo y desactiva otros hooks de `.git/hooks`). El hook permite coautores humanos (`Co-authored-by: Nombre <correo>`) y rechaza los de IA.
2. **Gestor de paquetes obligatorio** (p. ej. `pnpm`): solo si el usuario lo elige. Anótalo como restricción universal y, si quiere bloqueo, añade a `permissions.deny` de `.claude/settings.json` las órdenes del gestor descartado (p. ej. `Bash(npm *)`). En Antigravity no existe `permissions` de proyecto (`.agents/settings.json` no se usa): se aplica con `node scripts/harness-link-hooks.cjs --agents=antigravity --deny-cmd=npm,yarn` (hook `PreToolUse` sobre `run_command`). Si rechaza el cambio, continúa con el gestor que ya use el proyecto.
3. **Skill de despliegue** (`/desplegar`): solo si el proyecto despliega o publica. Parte de `{KIT}/templates/optional/skills/desplegar/SKILL.md`, cópiala a `.harness/skills/desplegar/SKILL.md` sustituyendo **todos** los `{{...}}` con comandos reales del proyecto (nada específico de otro repo) y ejecuta `node scripts/harness-link-skills.cjs`. Conserva `disable-model-invocation: true`: solo la inicia el usuario.
4. **Anotación en bóveda compartida** (carpeta Markdown común entre agentes): solo si el usuario ya usa una. Copia `{KIT}/templates/optional/boveda/harness-boveda.cjs.template` a `scripts/harness-boveda.cjs` y `{KIT}/templates/optional/skills/anotar-boveda/SKILL.md` a `.harness/skills/anotar-boveda/SKILL.md`, ejecuta `node scripts/harness-link-skills.cjs` y registra el hook en los agentes detectados (Claude Code, Codex, Antigravity y OpenCode):

   ```bash
   node scripts/harness-boveda.cjs --instalar --dry-run   # enséñaselo al usuario
   node scripts/harness-boveda.cjs --instalar             # o --agents=claude,codex,agy,opencode
   ```

   La ruta **no** se escribe en el repo: dile al usuario que defina `HARNESS_VAULT` como variable de entorno de usuario en su sistema (la heredan los cuatro agentes) y que reinicie el agente. Sin esa variable, nada hace efecto. En Codex, además, el proyecto debe ser de confianza y el hook se revisa y acepta con `/hooks`.

### 12. Verificación integral del Harness (`node init.cjs`)

Ahora que toda la estructura, instrucciones, capa de contexto y copias de skills existen, ejecuta `node init.cjs` y verifica que termina con **`[HARNESS OK]`** antes de pasar a la Fase D:

```
✅  Existe .harness/context/projectbrief.md
ℹ️   context/activeContext.md presente ✅
ℹ️   context/progress.md presente ✅
✅  [HARNESS OK]
```

## FASE D — Cierre

0. Comprueba `.gitignore` antes de hacer `git add`: debe contener el bloque `# harness-kit:skills` (generado por la Sección 10 para no commitear las copias de skills en `.claude/skills/`, `.gemini/skills/`, etc.) y, si `.harness/backups/` existe, debe ignorar `.harness/backups/` también. Verifica con `git status` que `.harness/skills/` **sí** entra en el commit mientras que las copias en la carpeta del agente quedan ignoradas.
   Si el kit está **dentro del proyecto** (método antiguo: carpeta `harness-kit-install/`), dilo («ya no hace falta
   ahí, puedes eliminarla») pero **no la elimines**; no la incluyas en el commit.
1. Haz un commit con todo lo creado
2. Muéstrame el árbol de ficheros generado (incluyendo `.harness/context/` y `.harness/skills/`)
3. Dime cuál es el primer agente que debo abrir y por qué
4. Si en la Sección 3.5.2 se configuró un motor de código (`codebase-memory` o `codegraph`), pide **ahora** al usuario reiniciar la sesión del agente para completar la verificación post-arranque diferida (`/mcp`, delta de `/context` en `.harness/PROFILE.md`, puerta de calidad de indexación y búsqueda de un símbolo real).

## COPIA DE SEGURIDAD PREVIA (instalación normal con ficheros previos y modo actualización)

Si el proyecto ya tiene alguno de los ficheros de las listas de abajo, antes de modificar nada:
1. Añade `.harness/backups/` al `.gitignore` del proyecto (antes de crear la copia; es local, puede contener
   credenciales de `.mcp.json` o `.claude/settings.json`, y no se commitea).
2. Copia **solo los que existan**, conservando rutas relativas, en `.harness/backups/<AAAAMMDD-HHMM>/`
   (si la carpeta existe, añade el sufijo `-2`, `-3`…) y escribe ahí un `MANIFIESTO.md` con la lista de rutas copiadas.
   Restaurar es copiar de vuelta desde esa carpeta.
- **Modo actualización:** `scripts/harness-start.*`, `scripts/harness-finish.*`, `scripts/harness-lib.cjs`,
  `scripts/harness-merge-instructions.*`, `scripts/harness-link-skills.*`, `scripts/harness-link-rules.*`, `scripts/harness-agents.json`, `init.js`,
  `init.cjs`, `.harness/plans/_plantilla.md`, `.harness/context/plans-index.md`, `.harness/kit-templates/`,
  `.harness/STATE.md`, `.gitignore`.
- **Instalación normal con ficheros previos:** lo anterior y además `.harness/PROFILE.md`, `.harness/rules/`,
  `.harness/skills/`, `.harness/plans/`, `.harness/instructions.lock.json`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`,
  `QWEN.md`, `.mcp.json`, `.claude/settings.json`, `init.sh` y, si existen, `scripts/index-code.*`,
  `docs/AGENTS_REFERENCE.md`, `docs/KNOWLEDGE_GRAPHS.md` y las carpetas de skills de agentes existentes
  (p. ej. `.claude/skills`, `.gemini/skills`, o `.agents/skills`, nativa de Antigravity).

Con terreno virgen o con «nada que ajustar» no hay copia.

## MODO ACTUALIZACIÓN DE ESQUELETO

Se llega aquí desde la Fase A, 0.a, con `PROFILE.md` e `init.*` y algún rasgo S1–S3 activo. Ajusta **solo la
estructura** (el «esqueleto»); nunca el contenido del proyecto (qué tareas hay, si un plan está realmente cerrado,
el código, las reglas por área, las decisiones). Si algo necesita criterio, **lístalo y no actúes**. La única
excepción son las marcas `[ ]`/`[~]` de `STATE.md` que toca S3: no borres ni reordenes líneas de `STATE.md` fuera de S3.
Si una situación no encaja con lo descrito, dilo y pregunta.

**Precondición:** conoces `{KIT}` (el directorio padre de `prompts/`) y puedes leerla; si no, detente.

### Secuencia
1. **Detección** (Fase A, 0.a). 2. **Diagnóstico** (solo lectura, no ejecuta nada del proyecto) e informe en el chat.
3. **Aprobación** del plan de actualización: no se escribe nada antes. 4. **Árbol limpio:** sin cambios sin commitear
en ficheros con seguimiento (se excluyen `.harness/backups/` y, si el kit está dentro del proyecto, `harness-kit-install/`).
5. **Rama** `harness/actualizar-esqueleto` (repo git; créala o reutilízala con `git checkout -B harness/actualizar-esqueleto`, y se para si hay cambios
que lo impidan). 6. **`.gitignore`:** añade `.harness/backups/` (con git, en un commit propio sobre la rama).
7. **Copia de seguridad** (sección anterior). 8. **S1 a S6, con S2b tras S2** (un commit por paso si hay git; no hagas `push`).
9. **Recuento de control e informe.** Sin git, los pasos 4, 5 y los commits se omiten y se anota en el informe.

### Diagnóstico: rasgos que activan pasos
| Rasgo | Se detecta | Paso |
|---|---|---|
| Ficheros del kit desactualizados | Falta o difiere de la plantilla (tras normalizar finales de línea y omitiendo las líneas que contienen `{{PROJECT_NAME}}` en la plantilla o su valor renderizado) alguno de `scripts/harness-start.cjs`, `harness-finish.cjs`, `harness-lib.cjs`, `harness-merge-instructions.cjs`, `harness-link-skills.cjs`, `harness-link-rules.cjs` (o siguen solo en extensión antigua `.js`); `.harness/kit-templates/` ausente o con otro contenido que la lista de la Fase C, paso 3; `.harness/plans/_plantilla.md` sin `## Tareas`; faltan `scripts/harness-agents.json` o `context/plans-index.md` | S1 |
| Hook o permisos de `.claude/settings.json` que ejecutan `init.js` (o sin `SessionStart` de `init.cjs`), o `AGENTS.md`/`CLAUDE.md` que mandan ejecutar `init.js`/`harness-*.js` | S1 o S2 aplicados (o scripts ya en `.cjs`) y `init.js` ya no existe, o el hook apunta a un fichero ausente | S2b |
| Antigravity detectado (`.agents/` o `GEMINI.md`) sin `.agents/hooks.json` con la entrada `harness-kit`, o con copias de skills/rules ausentes | S6 |
| `init` sin stub | `init.js` o `init.cjs` sin las marcas `harness-kit:coherencia` | S2 |
| Workspaces sin marca o marca sin carpeta | **Solo si S1 o S2 están activos:** carpeta en `workspaces/` con línea `[ ]`, sin línea, `[x]`/`[-]` o con ID distinto; línea `[~]` sin carpeta | S3 |

S4 no es un rasgo: se ejecuta siempre al final y solo informa. **Se informan sin actuar (normas por contexto, V14):** (a) restricciones o notas de dominio en `CLAUDE.md`/`AGENTS.md` que parezcan depender de unas rutas concretas (candidatas a `.harness/path-rules/`, Sección 6b), proponiendo para cada una destino y `paths` verificados con `Glob`; (b) ficheros de `.harness/rules/` que conserven la cabecera «Copiar a … y adaptar»; (c) `.harness/rules/git-reviewer.md` que ordene `git push`; (d) en `.claude/settings.json`, un `matcher` de la barrera sin `PowerShell`, o `git add`/`git commit`/`node scripts/*` en `permissions.allow` (propón la lista actual de la plantilla; `node scripts/harness-link-hooks.cjs` ya actualiza por sí solo el `matcher` que instaló el kit); (e) rules de `.claude/rules/` sin `paths` (se cargan siempre; compáralas con `node init.cjs --budget`). **Nunca reescribes prosa del proyecto**: solo lista y propone, y cada cambio lo aprueba el usuario. **También se informan sin actuar:** planes fuera de `.harness/plans/`, backlog sin el
formato del esqueleto o `feature_backlog.json`, restos del modelo anterior (`.harness/tasks/`, scripts antiguos,
`progress_log.txt`, `.agents/skills` heredado: si no usas Antigravity), `docs/KNOWLEDGE_GRAPHS.md` de una versión anterior (el kit ya no lo instala: propón quitarlo o conservarlo; nunca lo borres sin confirmación), líneas de `STATE.md` sin `ID:`, y `harness-agents.json`, `plans-index.md` y
`_plantilla.md` que difieran de la plantilla.

### Pasos
- **S1 Ficheros del kit** (precondición: `{KIT}` legible). Desde `{KIT}/templates/` al proyecto:
  `harness-start.cjs.template` → `scripts/harness-start.cjs`; `harness-finish.cjs.template` → `scripts/harness-finish.cjs`;
  `harness-lib.cjs.template` → `scripts/harness-lib.cjs`; `harness-merge-instructions.cjs.template` →
  `scripts/harness-merge-instructions.cjs`; `harness-link-skills.cjs.template` → `scripts/harness-link-skills.cjs`; `harness-link-rules.cjs.template` → `scripts/harness-link-rules.cjs`; `harness-guard-env.cjs.template` → `scripts/harness-guard-env.cjs`; `harness-link-hooks.cjs.template` → `scripts/harness-link-hooks.cjs`;
  `plans/plan.md.template` → `.harness/plans/_plantilla.md`; la lista de la Fase C, paso 3 (**sin renderizar** placeholders) → `.harness/kit-templates/`.
  Renderiza `{{PROJECT_NAME}}` con el nombre del proyecto en `harness-start.cjs` y `harness-finish.cjs`. Se
  **sustituyen** si difieren (la copia previa los cubre); si existían los equivalentes antiguos `scripts/harness-*.js`, elimínalos tras instalar los `.cjs` (ya quedaron respaldados en `.harness/backups/`). **Solo se instalan si faltan** `harness-agents.json` →
  `scripts/harness-agents.json` y `context/plans-index.md.template` → `.harness/context/plans-index.md`; si existen y
  difieren, se listan. Si el proyecto tiene skills propios o heredados en `.agents/skills/` (versiones antiguas del kit o Antigravity), primero `node scripts/harness-link-skills.cjs --migrar-agents --dry-run` y, con la aprobación del usuario, sin `--dry-run`: copia a `.harness/skills/` lo que falte, **sin sobrescribir ni borrar** (los conflictos de contenido y los symlinks se listan para decidir a mano). Después, ejecuta `node scripts/harness-link-skills.cjs` para actualizar las copias del agente activo y el bloque `# harness-kit:skills` de `.gitignore`.
- **S2 Stub de coherencia** (precondición: S1 hecho). Inserta el stub (el bloque entre `// harness-kit:coherencia` y
  `// harness-kit:coherencia end` de `{KIT}/templates/init.cjs.template`) en `init.cjs` (o `init.js` si el proyecto aún conserva ese nombre en CommonJS; en ESM renómbralo a `init.cjs` con confirmación), justo después del
  cierre del `if (fs.existsSync(statePath))` del bloque 1. Si el `init` no define `check` ni `path`, o no tiene ese
  `if`, **no empalmes**: informa y para. Ajusta, con confirmación, `requiredFiles` (función `existeScript` para aceptar `.cjs` y `.js`); si
  esa zona está personalizada, lístala. El antiguo recuento de tareas se deja como está.
- **S2b Hook y permisos de Claude Code** (precondición: S2 hecho; solo si existe `.claude/settings.json` o el agente es Claude Code). Fusiona como JSON, nunca sobrescribas, con la copia previa ya hecha: (1) cualquier comando de hook que ejecute `init.js` pasa a `node init.cjs` conservando el resto del comando (matcher, redirecciones); (2) si no hay ningún hook que ejecute `init`, añade el `SessionStart` de `{KIT}/templates/.claude/settings.json.template`; (3) une `permissions.allow` (añade `Bash(node init.cjs*)`; no quites permisos ajenos) y `permissions.deny` de la plantilla sin duplicados, y ejecuta `node scripts/harness-link-hooks.cjs` para registrar la barrera `harness-guard-env` en los agentes detectados; (4) los hooks `PostToolUse`/`Stop` que ejecuten `init` y las referencias a `init.js`/`harness-*.js` en `AGENTS.md`/`CLAUDE.md` **se listan y se pregunta**, no se tocan (S4 informa de ellas). Valida el JSON resultante con `node -e "JSON.parse(require('fs').readFileSync('.claude/settings.json','utf8'))"`.
- **S6 Antigravity y matriz de agentes** (precondición: S1 hecho). Primero compara `scripts/harness-agents.json` con `{KIT}/templates/harness-agents.json`: una matriz de 1.5/1.6 no tiene la capacidad `rules` ni el agente `antigravity`, así que `harness-link-rules`/`harness-link-hooks` no harían nada. Muestra el diff y, **si el usuario aprueba**, sustitúyela (copia previa hecha; si la personalizó, fusiona solo las entradas que faltan). Después, solo si hay agente `antigravity` detectado o el usuario lo pide, ejecuta `node scripts/harness-link-skills.cjs`, `node scripts/harness-link-rules.cjs` y `node scripts/harness-link-hooks.cjs --agents=antigravity` (idempotentes; un hook personalizado se respeta). Si `PROFILE.md` declara motor de código y `.agents/mcp_config.json` no lo recoge, **propón** añadir la misma entrada que `.mcp.json` (fusionando, nunca sobrescribiendo). Si `init.cjs` no tiene `--agy-hook` (proyecto 1.5–1.7), **no lo reescribas**: muestra el diff con `{KIT}/templates/init.cjs.template` y propón fusionar solo ese bloque; hasta entonces el hook `SessionStart` de `agy` no se registra. **No** se crea `.agents/settings.json` ni permisos para `agy`.
- **S3 Workspaces y marcas** (precondición: S1 o S2 activos). Carpeta con línea `[ ]` → `[~]` **solo si el total
  de `[~]` resultante es 3 o menos** (si no, ninguna se convierte y todas se listan); línea `[~]` sin carpeta → `[ ]`.
  El resto (carpeta sin línea, carpeta con línea `[x]`/`[-]`, ID distinto entre línea y carpeta, IDs repetidos con
  marca o carpeta) **se lista** y espera decisión del usuario; `init` seguirá dando Error y el informe lo dice.
- **S4 Instrucciones, informativo** (precondición: S1 aplicado). Muestra la salida de
  `node scripts/harness-merge-instructions.cjs --sync --dry-run --templates {KIT}/templates` y el
  comando para aplicarlo con `--adopt`. Si hay secciones sin marcas, ejecuta además `--sync --adopt --dry-run --templates {KIT}/templates`, incluye en el informe el texto que desaparecería y su destino propuesto (tabla de la sección 5), y no adoptes sin haberlo reubicado. No modifica nada y no cuenta como rasgo para «nada que ajustar».
- **S5 Verificar** (precondición: S1 y S2 hechos). Antes de ejecutar `init`, avisa de que su bloque de stack puede
  lanzar comandos del propio proyecto y pide confirmación. Entonces `node init.cjs` (o `node init.js` si se conservó en CommonJS) debe terminar sin
  errores del esqueleto (los de S3 listados y los ajenos al esqueleto, como un `.mcp.json` ausente cuando `PROFILE.md` declara motor activo, se
  anotan aparte). Después, un ciclo de prueba **en una copia temporal de los ficheros del harness** (`.harness/` sin
  `backups/`, `scripts/`, `init.*`, `AGENTS.md` y `package.json` si existe, para respetar `"type": "module"`), sin código del proyecto: si `STATE.md` no tiene una línea `[ ]` con
  `ID:`, inserta una de prueba en la copia; abre tarea, segundo `start` sin `--paralelo` (debe negarse), cierra
  `COMPLETADO` y `BLOQUEADO`, cierra con el Reporte Final sin rellenar (debe fallar) y prueba una tarea inexistente.

### Recuento de control e informe
Antes y después, las líneas `- [ ]` y `- [~]` de `STATE.md` suman lo mismo: solo S3 mueve líneas entre ambas y el informe
lo explica. Muestra el diagnóstico y el plan en el chat; el último commit (en repos git) añade
`.harness/logs/actualizacion/ACTUALIZACION.md` con el recuento, la lista de cambios y lo que se listó para el usuario
(sin git, se escribe igualmente, sin commit). Este modo **no toca** `Kit-Version`.

## Reglas que debes seguir durante todo el proceso

- Si en algún momento no tienes suficiente información → PREGUNTA, no inventes
- Adapta TODO al proyecto real — no uses nombres genéricos como "MiProyecto"
- Si ya existe un fichero, analízalo y complétalo en vez de sobreescribirlo
- Los criterios de verificación deben ser COMANDOS REALES que se puedan ejecutar
- El backlog debe reflejar el estado ACTUAL del proyecto (marca DONE lo que ya esté hecho)

¿Entendido? Empieza con la Fase A.
```
