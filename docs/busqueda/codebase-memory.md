# codebase-memory — memoria de código y de documentos (opcional)

> Guía de instalación y uso. Es una **sugerencia**: el harness funciona sin ella (con `grep`). Índice: [INDEX.md](INDEX.md).
> Detalle verificado: [`info-references/codebase-memory-mcp-referencia.md`](../../info-references/codebase-memory-mcp-referencia.md) (léelo antes de instalar: recoge versiones con regresiones).

## Qué es
Binario estático (`codebase-memory-mcp`) que construye un grafo del código (AST y resolución semántica) y lo expone por MCP con hasta 15 herramientas. Sirve para código y también para consultar documentación indexada.

## Cuándo usarla
- **Código:** sí, sobre todo para trazar llamadas, código muerto y el impacto de un cambio. Coste de contexto mayor que `codegraph` (más herramientas), mitigable con `--tool-profile`.
- **Documentos:** sí, como sugerencia (junto a [qmd](qmd.md)).

## Instalar
Descarga el binario de la release oficial del proyecto. **Usa la 0.10.1 o posterior; no la 0.10.0** (regresión: las herramientas de consulta devuelven `{}` en Claude Code).
- El binario es autocontenido: **el agente no debe ejecutar `codebase-memory-mcp install`**. Ese subcomando escribe configuración global (`~/.claude.json`, skills, hooks) y en versiones antiguas ignora flags como `--skip-config`. Si aun así lo quieres, usa primero `codebase-memory-mcp install --dry-run -n` y decide tú.
- En Windows el instalador oficial ha fallado en algunas versiones; la referencia del kit explica cómo copiar el binario a mano.

## Configurar
1. Añade a `.mcp.json` del proyecto (rutas con `/`):
   ```json
   { "mcpServers": { "codebase-memory": { "command": "codebase-memory-mcp", "args": [] } } }
   ```
   Para limitar el coste de contexto añade `--tool-profile=scout` (MIXTO) o `--tool-profile=analysis` (sin herramientas que mutan) en `args`.
2. Anota `Motor de código: codebase-memory` en `.harness/PROFILE.md`.
3. Ejecuta `node scripts/harness-merge-instructions.cjs --sync`.

## Indexar y actualizar
- Índice local por máquina en `~/.cache/codebase-memory-mcp/` (no se versiona).
- Indexa las **carpetas de fuentes**, no la raíz con `node_modules`/`.nuxt`; si se coló, `delete_project` y reindexa.
- Un watcher mantiene el índice; `detect_changes()` marca lo cambiado. Para forzar: `./scripts/index-code.sh` (o `.ps1`) si el proyecto lo instaló.

## Usar
| Pregunta | Herramienta |
|---|---|
| ¿Quién llama a X? | `trace_path(function_name="X", direction="inbound")` |
| ¿Qué llama X? | `trace_path(direction="outbound")` (ante duda, `"both"`) |
| Localizar por nombre | `search_graph(name_pattern="...")` |
| Código muerto | `search_graph(max_degree=0, exclude_entry_points=true)` |
| Impacto de mis cambios | `detect_changes()` |
| Ver el código exacto | `get_code_snippet(qualified_name="...")` |
| Estructura | `get_architecture()` |
| Búsqueda textual | `search_code()` |
Flujo de exploración: `list_projects` → `get_graph_schema` → `search_graph` → `get_code_snippet`. Antes de afirmar algo material, llama una vez a `check_index_coverage`: una cobertura limpia significa «no hay hueco registrado», no «está probado que no falta nada».

## Desinstalar
Quita la entrada de `.mcp.json`, borra el proyecto del índice (`delete_project`) y el binario. `uninstall` del propio binario es todo-o-nada y se lleva el binario; revisa antes la referencia del kit. Pon `Motor de código: none` y ejecuta `--sync`.

## Limitaciones y problemas habituales
1. `search_graph(relationship="HTTP_CALLS")` filtra nodos por grado, no aristas: usa `query_graph` (Cypher; techo de 100k filas, añade `LIMIT`).
2. `trace_path` necesita el nombre **exacto**: descúbrelo con `search_graph`.
3. `search_graph` pagina de 50 en 50: comprueba `has_more` y usa `offset`.
4. Un `.mcp.json` con backslashes de Windows sin escapar es JSON inválido y el servidor no arranca: valida con `node -e "JSON.parse(require('fs').readFileSync('.mcp.json','utf8'))"`.
5. Solidity y Vue SFC no están confirmados entre los lenguajes soportados; compruébalo para tu lenguaje principal.
