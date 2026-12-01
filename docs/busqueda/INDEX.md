# Búsqueda y memoria — índice de herramientas (opcionales)

> Todo lo de esta carpeta es **opcional**. El harness funciona sin ninguna de estas herramientas: la base es `grep` / `Glob` / `Read`.
> Son sugerencias: el agente no instala nada sin tu confirmación, y las guías las instalas tú si quieres.

## Qué usar para qué

| Herramienta | Para qué | Cuándo recomendarla | Guía (instalación, configuración y uso) |
|---|---|---|---|
| `grep` / `Glob` / `Read` | Código y documentos | **Base, siempre disponible.** Suficiente en proyectos pequeños | — (sin instalación) |
| `codegraph` | **Código** | Poco coste de contexto (1 herramienta MCP); índice local | [codegraph.md](codegraph.md) |
| `codebase-memory` | **Código** y documentos | Trazado exacto de llamadas, código muerto, impacto de cambios; más herramientas (más contexto) | [codebase-memory.md](codebase-memory.md) |
| `qmd` | **Documentos** | Buscar en `docs/`, notas y planes cuando `grep` no basta (palabras clave y semántica, en local) | [qmd.md](qmd.md) |

Recomendación resumida:
- **Código:** `codegraph` y/o `codebase-memory` (solo un motor de código a la vez en `.mcp.json`).
- **Documentos:** `codebase-memory` y/o `qmd`.
- Proyecto con poco código (perfil DOC) o dudas: no instales nada y usa `grep`.

## Cómo se activa un motor de código
1. Instálalo siguiendo su guía.
2. Anota `Motor de código: <codegraph|codebase-memory>` en `.harness/PROFILE.md` (`none` si no usas ninguno).
3. Ejecuta `node scripts/harness-merge-instructions.cjs --sync` para que las instrucciones del agente describan el motor elegido.
Sin motor, las instrucciones dicen que se busca con `grep` y no hay nada que mantener.

## Qué instala el kit
- Nada de esto por defecto: la instalación pregunta una vez si quieres un motor y la respuesta por defecto es **no**.
- Si dices que sí, solo se crean los ficheros del motor elegido (`.mcp.json`, `scripts/index-code.*`).
