---
name: doc-code-audit
description: Carea la documentación del proyecto contra el código real usando el motor de código (codebase-memory o codegraph) e informa de afirmaciones fantasma o desplazadas. Solo perfiles CODE/MIXTO con motor instalado.
context: fork
allowed-tools: Read, Grep, Glob, Write, Bash(codegraph *), mcp__codegraph__codegraph_explore, mcp__codebase-memory-mcp__search_graph, mcp__codebase-memory-mcp__get_code_snippet
argument-hint: "[ruta] [--orphans]"
---
# Skill: doc-code-audit

> Carea la documentación del proyecto contra el código real (grafo de código:
> `codebase-memory-mcp` o `codegraph`, según el campo `Motor de código` de
> `.harness/PROFILE.md`). Requiere un motor de código instalado (ver las guías en la carpeta externa del kit: `docs/busqueda/`).

## Disponibilidad por perfil

Lee `.harness/PROFILE.md` primero.

- **CODE y MIXTO-con-MCP:** aplica completa.
- **DOC (o MIXTO sin MCP instalado):** **no aplica** — no hay motor de código contra el que carear.
  Dilo explícitamente al usuario y detente; no intentes un careo parcial ni falles en silencio.

## Alcance

- Sin argumentos → `.harness/rules/` + `docs/`
- Con un argumento (ruta) → esa ruta (`$ARGUMENTS`)

## Algoritmo

1. **Determinar alcance** (ver arriba).

2. **Extraer afirmaciones verificables de la documentación del alcance:** localizar
   con Grep los identificadores de código citados (nombres entre backticks, rutas,
   nombres de módulos/funciones) y leer su contexto. Recoger, por cada afirmación: el identificador mencionado y su `fichero:línea` en la documentación.

3. **Verificar cada identificador contra el grafo de código:**
   - Motor `codebase-memory`: `search_graph(<identificador>)` — localizarlo;
     `get_code_snippet(<identificador>)` — solo si hay duda sobre la firma exacta.
   - Motor `codegraph`: `codegraph_explore(<identificador>)` (o CLI `codegraph query` /
     `codegraph node`) — localizarlo y ver su código; antes de consultar por CLI tras editar,
     `codegraph sync -q .`.

4. **Clasificar cada afirmación:**
   - ✅ **CONFIRMADA** — existe, donde dice la doc, con la firma descrita.
   - ⚠️ **DESPLAZADA** — existe pero en otra ubicación o con otra firma.
   - ❌ **FANTASMA** — la doc lo menciona, el código no lo tiene.
   - 🔍 **HUÉRFANO** — el código lo tiene, ninguna doc lo menciona (solo con `--orphans`).

5. **Informe**, ordenado por severidad (FANTASMA > DESPLAZADA > HUÉRFANO):
   ```
   | Afirmación | doc:línea | Veredicto | Ubicación real |
   ```

## Salida (el skill corre en un subagente aislado)

Devuelve **solo** el informe final: máximo ~40 filas, FANTASMA y DESPLAZADA primero; si hay más, resume el resto en un recuento. No pegues salidas crudas del grafo de código.

## Requisitos de rigor (heredados de la disciplina de veracidad del kit)

- **Nunca** marcar CONFIRMADA sin un resultado real de la consulta al grafo de código (`search_graph` / `codegraph_explore`).
- Citar siempre `fichero:línea` de la doc **y** la ubicación real del código.
- El informe va primero. Las correcciones a la documentación, solo bajo aprobación explícita del usuario — esta skill nunca edita documentación por su cuenta.

## Tabla de vocabulario — requisito crítico

En proyectos donde la documentación está en un idioma y el código en otro (habitual:
doc en español de producto, identificadores en inglés), el careo **falla en silencio**
por desajuste léxico entre lo que dice la doc y cómo se llama el símbolo real.

Antes del paso 2, genera (o actualiza si ya existe) una tabla de traducción por proyecto
en `.harness/context/` con los pares término-de-doc ↔ identificador-de-código que vayas
encontrando. Expande la búsqueda del paso 2 contra ese vocabulario — no asumas que una traducción literal basta.

## Niveles de evidencia

Aplica el mismo principio con cualquier motor (ver las guías en la carpeta externa del kit: `docs/busqueda/`):
**cobertura limpia ≠ prueba de completitud.** Un `check_index_coverage` limpio (codebase-memory)
en las rutas auditadas significa que no hay hueco registrado, no que el careo es exhaustivo;
con codegraph, un índice sin sincronizar (`codegraph status`) tampoco prueba ausencia.
Si el índice reporta cobertura parcial o desconocida en el alcance auditado, decláralo
en el informe como limitación, no lo omitas.
