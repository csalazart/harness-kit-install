*   **Preguntas de CÓDIGO → MCP `codebase-memory`:** usa `search_graph(name_pattern=".*X.*")` para descubrir nombres exactos, `trace_path(function_name="X", direction="inbound|outbound|both")` para llamadas, `search_code()` antes que `Grep`, `get_code_snippet`, `detect_changes` y `get_architecture`.
    1. `trace_path` exige nombre exacto (`search_graph` primero); ante llamadas entre servicios usa `direction="both"`.
    2. Los resultados paginan de 50 en 50: revisa `has_more` y `offset` antes de concluir que algo no existe.
    3. Antes de afirmar ausencia o código muerto, llama a `check_index_coverage` en las rutas afectadas y verifica con `Read` si la cobertura es parcial o desconocida.
    4. Si `.harness/PROFILE.md` declara perfil `DOC`, no hay MCP: usa `Glob`/`Grep`/`Read`.
