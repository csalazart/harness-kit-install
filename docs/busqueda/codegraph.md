# codegraph — motor de código (opcional)

> Guía de instalación y uso. Es una **sugerencia**: el harness funciona sin ella (con `grep`). Índice: [INDEX.md](INDEX.md).
> Detalle verificado del comportamiento de la herramienta: [`info-references/codegraph-referencia.md`](../../info-references/codegraph-referencia.md).

## Qué es
CLI de npm (`@colbymchenry/codegraph`) que indexa el código en una base SQLite local y lo expone por MCP. Por defecto anuncia **una sola herramienta**, `codegraph_explore`, lo que le da un coste de contexto bajo.

## Cuándo usarla
- **Código:** sí. Es la opción recomendada cuando quieres poco coste de contexto: una llamada devuelve fuente, rutas y radio de impacto.
- **Documentos:** no (indexa código).
- Proyectos pequeños (perfil DOC, pocos ficheros de código): no aporta nada; se lee el código directamente.

## Instalar
```bash
pnpm add -g @colbymchenry/codegraph     # o: npm i -g @colbymchenry/codegraph
codegraph --version
```
El README upstream ofrece también instaladores `curl … | sh` / `irm … | iex`: ejecutan código remoto; el kit **no** los lanza, solo el usuario si decide usarlos.
No ejecutes `codegraph install`, `uninstall`, `upgrade` ni `uninit` desde el agente: escriben configuración global.

## Configurar
1. Añade el servidor a `.mcp.json` del proyecto (rutas con `/`, JSON válido):
   ```json
   { "mcpServers": { "codegraph": { "command": "codegraph", "args": ["serve", "--mcp"] } } }
   ```
2. Anota `Motor de código: codegraph` en `.harness/PROFILE.md`.
3. Ejecuta `node scripts/harness-merge-instructions.cjs --sync` para que las instrucciones del agente describan el motor elegido.
4. Añade `.codegraph/` al `.gitignore` del proyecto (su `.gitignore` interno se des-ignora a sí mismo).

## Indexar y actualizar
- Una vez, en la raíz Git del proyecto (nunca en `$HOME` ni en carpetas temporales): `codegraph init .`
- Después el watcher mantiene el índice (debounce ~2 s). Para consultar por CLI tras editar: `codegraph sync -q .`
- `codegraph index` solo para recuperar un índice corrupto.
- Cada worktree necesita su propio `.codegraph/`; no lo copies ni lo enlaces.

## Usar
- Por MCP: `codegraph_explore`. Las demás herramientas (`codegraph_node`, `codegraph_search`, `codegraph_callers`, `codegraph_callees`, `codegraph_impact`, `codegraph_files`, `codegraph_status`) existen pero no se anuncian salvo que se active `CODEGRAPH_MCP_TOOLS`.
- Por CLI (solo lectura): `codegraph status`, `query`, `explore`, `node`, `files`, `callers`, `callees`, `impact`, `affected`; ver `codegraph <comando> --help`.

## Desinstalar
Quita la entrada `codegraph` de `.mcp.json`, borra `.codegraph/` y desinstala el paquete (`pnpm remove -g @colbymchenry/codegraph`). Pon `Motor de código: none` en `.harness/PROFILE.md` y ejecuta `--sync`.

## Limitaciones y problemas habituales
| Síntoma | Causa | Solución |
|---|---|---|
| `codegraph_explore` no aparece en `/mcp` | Falta la entrada en `.mcp.json` o el binario | Añadir la entrada; comprobar `codegraph --version` |
| Responde con código viejo | Índice sin sincronizar (CLI) o watcher parado | `codegraph sync -q .` |
| `.codegraph/` aparece como no rastreado | Su `.gitignore` interno se des-ignora | Añadir `.codegraph/` al `.gitignore` del proyecto |
| En WSL sobre unidades de Windows | El índice puede crearse como `.codegraph-wsl/` | Tenerlo en cuenta al ignorarlo |
Un índice ausente es el disparador para inicializar (`codegraph init .`), no un motivo para saltarse la herramienta.
