*   **Preguntas de CÓDIGO → CodeGraph (MCP `codegraph`):** usa `codegraph_explore(query="…")` para flujo, contexto e impacto; si una herramienta MCP opcional no está expuesta, usa CLI de solo lectura (`codegraph callers|callees|impact|query|node|status`).
    1. Si falta `.codegraph/` en perfil `CODE`/`MIXTO`, créalo una vez en la raíz Git con `codegraph init .` (nunca en `$HOME` ni carpetas temporales).
    2. El MCP se auto-sincroniza; antes de consultar por CLI tras editar código, ejecuta `codegraph sync -q .`.
    3. Antes de afirmar ausencia o código muerto, contrasta con `codegraph callers`/`impact` y `Read` sobre el fichero real.
    4. **Prohibido:** nunca ejecutes `codegraph uninit`, `codegraph install`, `codegraph uninstall` ni `codegraph upgrade` (`codegraph index` solo si el índice está corrupto).
    5. Si `.harness/PROFILE.md` declara perfil `DOC`, no hay motor: usa `Glob`/`Grep`/`Read`.
