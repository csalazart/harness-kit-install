# Referencia — `codegraph`: qué es, qué expone y cómo lo adopta el kit

**Fuentes:** README upstream <https://github.com/colbymchenry/codegraph> (consultado 2026-10-15) y la
integración de `gentle-ai` (`internal/components/communitytool/`, `internal/cli/codegraph.go`).
**Naturaleza:** documento de referencia, no un plan. Sirve de base a la elección de motor de
`prompts/01_init.md` Fase B.6.b. Lo no verificado va marcado como tal.

> ⚠️ El proyecto evoluciona rápido (gentle-ai fija un contrato de versión mínima del CLI). Comprueba
> `codegraph --version` y el README upstream antes de apoyarte en un detalle concreto.

## 1. Qué es

Grafo de conocimiento **local** del código (símbolos, aristas de llamada, dependencias) en SQLite
(`.codegraph/codegraph.db`, búsqueda FTS5). Corre en la máquina del usuario. Pensado para que el agente
obtenga el código relevante en pocas llamadas y con pocos tokens.

## 2. Instalación y ciclo de vida

| Acción | Comando | Nota |
| --- | --- | --- |
| Instalar (recomendado en el kit) | `pnpm add -g @colbymchenry/codegraph` / `npm i -g @colbymchenry/codegraph` | Paquete npm |
| Instalar sin Node | `curl … install.sh \| sh` / `irm … install.ps1 \| iex` (README upstream) | Ejecutan código remoto: el kit NO los lanza, solo el usuario |
| Inicializar un proyecto | `codegraph init .` | Crea `.codegraph/` y construye el grafo; raíz Git |
| Sincronizar | `codegraph sync -q .` | Necesario antes de consultar por CLI tras editar |
| Estado | `codegraph status` | |
| Servidor MCP | `codegraph serve --mcp` | Lo lanzan los agentes |
| Cablear agentes | `codegraph install --target <agente> --yes` | Escribe configuración **global**: el kit NO lo ejecuta |

## 3. Superficie MCP

- Por defecto: **una** herramienta, `codegraph_explore` (fuente relevante + rutas de llamada + radio de impacto).
- Opcionales, no anunciadas salvo `CODEGRAPH_MCP_TOOLS`: `codegraph_node`, `codegraph_search`,
  `codegraph_callers`, `codegraph_callees`, `codegraph_impact`, `codegraph_files`, `codegraph_status`.
- CLI de solo lectura equivalente: `status`, `query`, `explore`, `node`, `files`, `callers`, `callees`,
  `impact`, `affected` (sintaxis exacta: `codegraph <comando> --help`).

## 4. Sincronización

Watcher nativo del SO con debounce (2000 ms por defecto, `CODEGRAPH_WATCH_DEBOUNCE_MS`). Al reconectar el
servidor reconcilia el índice con el árbol de trabajo. La **CLI no auto-sincroniza**: lee el índice tal cual.

## 5. Cobertura y límites

- El README lista **34 lenguajes** (TypeScript, Python, Go, Rust, Java, C#, Swift, Kotlin, Terraform…); en otro
  punto habla de «20+». **No verificado** si cubre Solidity o Vue SFC en este kit: comprobarlo con un símbolo
  real en la puerta de calidad de §3.5.2-B.
- Cada worktree necesita su propio índice. En WSL sobre unidades de Windows puede crearse `.codegraph-wsl/`.
- `.codegraph/.gitignore` se des-ignora a sí mismo (gentle-ai lo excluye en `.git/info/exclude`; el kit pide
  añadirlo al `.gitignore` del proyecto).

## 6. Comparativa con `codebase-memory-mcp` (para la elección de motor)

| Criterio | `codebase-memory-mcp` | `codegraph` |
| --- | --- | --- |
| Coste de contexto | hasta 15 herramientas (7 con `--tool-profile=scout`) | 1 por defecto |
| Trazado exacto, código muerto, Cypher, `check_index_coverage` | sí | no con las herramientas por defecto |
| Contexto en una sola llamada | no (varias herramientas) | sí (`codegraph_explore`) |
| Instalación | copiar binario a mano | npm/pnpm global |
| Requisitos | ninguno de runtime | Node (npm) o instalador standalone; raíz Git |
| Validado en las simulaciones del kit | sí | **no todavía** |

## 7. Qué hace el kit y qué NO

- Hace: declarar el servidor en el `.mcp.json` del proyecto, inicializar el índice una vez, enrutar las preguntas
  de código por `AGENTS.md`, sincronizar con `index-code.*`, verificar con `init.js`/`init.sh`.
- No hace: `codegraph install`, `uninit`, `uninstall`, `upgrade`; ni inicializar en `$HOME` o carpetas temporales;
  ni ejecutar los instaladores `curl | sh` / `irm | iex`.
