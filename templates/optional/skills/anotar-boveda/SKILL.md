---
name: anotar-boveda
description: Anota en la bóveda compartida el resumen de la sesión activa si todavía no está. Solo lo inicia el usuario con /anotar-boveda.
disable-model-invocation: true
allowed-tools: Read, Bash(node scripts/harness-boveda.cjs*)
---
# Skill: anotar-boveda
> Plantilla opcional del harness-kit. Respaldo manual del hook de la bóveda; requiere `scripts/harness-boveda.cjs` y la variable `HARNESS_VAULT`.

## Pasos (en orden)
Si no eres Claude Code, añade `--agente=<tu carpeta>` (p. ej. `agy`, `codex`, `opencode`) al final de `--list` y de `--append`.

1. Ejecuta `node scripts/harness-boveda.cjs --list`. Si responde que no hay bóveda configurada o que no es accesible, díselo al usuario y termina: no crees una copia local.
2. Compara lo listado con lo que se ha hecho en esta sesión. **Si ya está anotado** (aunque con otras palabras o por otro agente), responde «Ya estaba anotado», muestra esas líneas y **no escribas nada**.
3. Si faltan hitos, redacta solo los que faltan, de 1 a 8 líneas, una por hito:
   - `- [open] ID: qué queda abierto`
   - `- [closed] ID: qué se terminó. Next: siguiente paso`
   - Sin tarea asociada: `- [decision] …`, `- [plan] …`, `- [finding] …` o `- [idea] …`
4. Escríbelas pasándolas por stdin:

```bash
node scripts/harness-boveda.cjs --append <<'EOF'
- [closed] ID: resultado. Next: siguiente paso
EOF
```

5. Muestra al usuario las líneas escritas y las omitidas.

## Límites
- Anota solo lo realmente hecho o verificado; lo no comprobado se marca como tal.
- Nunca secretos, tokens, datos de clientes ni valores de `.env`.
- No edites ni borres entradas anteriores.
