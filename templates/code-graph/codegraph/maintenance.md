*   Tras modificar **código**: nada manual con el MCP en marcha (el watcher
    re-indexa tras ~2 s). Para forzar la sincronización —o antes de consultar por
    CLI—: `codegraph sync -q .` (o `scripts/index-code.*`, si el proyecto los instaló).
