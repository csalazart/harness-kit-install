# qmd — búsqueda local en documentos (opcional)

> Guía de instalación y uso. Es una **sugerencia**: el harness funciona sin ella (con `grep`). Índice: [INDEX.md](INDEX.md).
> ⚠️ **Comandos no verificados.** Se tomaron de páginas de terceros sobre `qmd` (que dicen derivar de [tobi/qmd](https://github.com/tobi/qmd)); las fuentes discrepan en el nombre del paquete npm y en algún comando. **Antes de usarlos, contrástalos con el README del proyecto** y ejecuta `qmd --help`. Existe además un port en Rust (`qntx-labs/qmd`) con otra instalación (`cargo install qmd-cli`).

## Qué es
Motor de búsqueda local para notas y documentos en markdown. Funciona en tu máquina, sin servicio externo, y combina búsqueda por palabras clave (BM25), búsqueda semántica con vectores y una búsqueda híbrida con reordenación.

## Cuándo usarla
- **Documentos:** sí (documentación, `docs/`, notas, planes). Útil cuando `grep` se queda corto por volumen o por sinónimos.
- **Código:** no es su propósito; para código usa [codegraph](codegraph.md) o [codebase-memory](codebase-memory.md).

## Instalar
Opción habitual (según las fuentes, a verificar):
```bash
npm install -g @tobilu/qmd      # alternativa citada: bun install -g https://github.com/tobi/qmd
qmd status
```

## Configurar
Registra una carpeta como colección y genera los vectores:
```bash
qmd collection add ./docs --name docs --mask "**/*.md"
qmd embed
```
`qmd embed` es necesario para las búsquedas semántica e híbrida y hay que repetirlo cuando se añaden documentos nuevos. Opcional: describir la colección con `qmd context add`.

Para usarlo desde el agente por MCP: `qmd mcp` (stdio) o `qmd mcp --http --daemon`, y una entrada `qmd` con `command: "qmd"` en `mcpServers` de `.mcp.json`. Para Claude Code, una fuente cita también el plugin (`claude plugin marketplace add tobi/qmd` y `claude plugin install qmd@qmd`).

## Indexar y actualizar
Tras añadir o cambiar documentos, repite `qmd embed`. El índice es local por máquina; no se versiona.

## Usar
| Modo | Comando |
|---|---|
| Palabras clave (BM25) | `qmd search "texto"` |
| Semántica (vectores) | `qmd vsearch "texto"` |
| Híbrida con reordenación | `qmd query "texto"` |

## Desinstalar
Quita la entrada de `.mcp.json`, borra las colecciones/índice que haya creado (`qmd --help` indica el comando) y desinstala el paquete (`npm uninstall -g @tobilu/qmd`).

## Limitaciones
- Los modelos para vectores se descargan y consumen disco y CPU/GPU locales.
- Los resultados semánticos pueden quedar desactualizados si no se repite `qmd embed`.
- Estado de los comandos: ver el aviso de arriba.
