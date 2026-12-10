# 08 — Migrar un proyecto con el kit 1.5 o 1.6 a 1.9

> Para proyectos que **ya tienen** el harness instalado con `Kit-Version` 1.5.x o 1.6.x (sello en `.harness/PROFILE.md`).
> No es una instalación nueva ni la migración v3→v4 (`07_upgrade_v3_to_v4.md`): es el **modo actualización de
> esqueleto** de `01_init.md` (sección «MODO ACTUALIZACIÓN DE ESQUELETO», pasos S1 a S6) con un diagnóstico guiado por
> versión. Este documento no duplica esos pasos: decide **qué se aplica, qué solo se propone y qué no se toca nunca**.

Pega esto en el agente, con `{KIT}` apuntando a tu clon de `harness-kit-install` (v1.10.0 o posterior) y el proyecto como directorio de trabajo:

```
Lee {KIT}/prompts/08_upgrade_1x_to_18.md y sigue sus reglas para migrar este proyecto al kit 1.9.
No escribas nada hasta que yo apruebe el plan.
```

## Reglas que no se negocian

1. **Solo estructura.** Se actualizan scripts, plantillas del kit, marcas y registros de hooks. **Nunca** se reescribe
   prosa del proyecto: `AGENTS.md`/`CLAUDE.md` con secciones propias, `.harness/context/*`, planes, `STATE.md` (salvo las
   marcas que toca S3), reglas por área, decisiones, código.
2. **Todo lo que requiera criterio se lista y se pregunta**, con la ruta y el motivo. Una norma que «parece» de una
   ruta, un permiso ajeno, un hook personalizado, un `init` modificado a mano: se propone, no se aplica.
3. **Sin aprobación no se escribe**, y antes de escribir: árbol limpio, rama `harness/actualizar-esqueleto`, copia en
   `.harness/backups/<fecha>/`. Sin `push`, sin `git add -A` fuera de los ficheros del paso, sin atribución de IA en commits.
4. **No se tocan los permisos** salvo aprobación explícita: la lista nueva (sin `git add`/`git commit`, `node scripts/harness-*`)
   solo **endurece** y un proyecto puede depender de la antigua. Se propone la lista y el usuario decide.
5. **`Kit-Version` solo se sube al final** y con confirmación, cuando `node init.cjs` termina en `[HARNESS OK]` (el modo
   actualización por sí solo no lo toca). Si algo se dejó sin migrar, el sello **no** se cambia y el informe lo dice.
6. **Antigravity solo si está presente** (`.agents/` o `GEMINI.md`) o el usuario lo pide. Nunca se crea `.agents/settings.json`
   ni permisos de proyecto para `agy`: los ignora.

## Paso 0 — Identificar el punto de partida

Lee `Kit-Version` de `.harness/PROFILE.md` y comprueba los rasgos reales (los ficheros mandan, el sello es informativo):

| Rasgo | 1.5 | 1.6 | 1.7 | 1.8 |
|---|:-:|:-:|:-:|:-:|
| `scripts/harness-lib.cjs` y stub `harness-kit:coherencia` en `init.*` | — | ✔ | ✔ | ✔ |
| `scripts/harness-start/finish.cjs` con `--paralelo`, `_plantilla.md` con `## Tareas` | — | ✔ | ✔ | ✔ |
| `scripts/harness-agents.json`, `harness-link-skills.cjs`, `.harness/kit-templates/` | — | ✔ | ✔ | ✔ |
| `scripts/harness-guard-env.cjs` + `harness-link-hooks.cjs` | — | ✔ | ✔ (matcher con `PowerShell`) | ✔ |
| Skills en `carpeta/SKILL.md` con frontmatter | — | ✔ | ✔ | ✔ |
| `scripts/harness-link-rules.cjs`, `.harness/path-rules/` | — | — | ✔ | ✔ |
| `permissions.allow` sin `git add`/`git commit` | — | — | ✔ | ✔ |
| Agente `antigravity` en `harness-agents.json`, `init.cjs --agy-hook` | — | — | — | ✔ |

Un proyecto 1.5 necesita todo lo de 1.6, 1.7 y 1.8; uno 1.6, lo de 1.7 y 1.8. La 1.9 no añade rasgos: llega con los scripts de S1. Si `Kit-Version` es menor que 1.4.0 o falta
`PROFILE.md`, **detente**: no es este caso (`07_upgrade_v3_to_v4.md` o instalación nueva).

## Paso 1 — Diagnóstico (solo lectura) e informe

Ejecuta el diagnóstico de `01_init.md` («Diagnóstico: rasgos que activan pasos») y añade esta tabla al informe, una fila por elemento:

| Elemento | Acción | Quién decide |
|---|---|---|
| Scripts del kit (`harness-*.cjs`, `harness-agents.json` solo si falta) | **Aplicar** (S1) | automática tras aprobar el plan |
| `.harness/kit-templates/`, `_plantilla.md`, `plans-index.md` | **Aplicar** o listar si difieren (S1) | automática / usuario |
| Stub de coherencia en `init.*` (1.5) | **Aplicar** (S2); si `init` está personalizado, parar y preguntar | usuario si no encaja |
| `init.cjs` sin soporte `--agy-hook` ni `.agents/mcp_config.json` (1.6/1.7) | **Proponer** (no se reescribe `init`): mostrar el diff con `{KIT}/templates/init.cjs.template` y ofrecer fusionar solo esos bloques | usuario |
| Hook y permisos de `.claude/settings.json` (S2b) | **Aplicar** el hook; **proponer** los permisos | usuario (permisos) |
| Workspaces y marcas (S3) | **Aplicar** solo lo que dice S3; el resto, listar | usuario |
| Secciones del kit sin marcas en `AGENTS.md`/`CLAUDE.md` | **Proponer** `--sync --adopt --dry-run`, reubicar el texto propio que liste (tabla de `01_init.md` §5) y después `--adopt` | usuario |
| Skills con formato antiguo (`.md` suelto en vez de `carpeta/SKILL.md`) | **Proponer** convertir (crear `carpeta/SKILL.md` con frontmatter `name` y `description`, sin perder el contenido) | usuario |
| Skills heredados en `.agents/skills/` | **Proponer** `--migrar-agents --dry-run`; si el proyecto usa Antigravity, esa carpeta es nativa y no se borra | usuario |
| Restricciones o notas de dominio en `AGENTS.md`/`CLAUDE.md` que dependan de rutas (1.7) | **Proponer** `.harness/path-rules/` con `paths` verificados con `Glob` | usuario, norma a norma |
| `{{PROJECT_SPECIFIC_RESTRICTIONS}}` o más de 5 restricciones «universales» en `CLAUDE.md` (1.7) | **Informar**; no reescribir | usuario |
| `.harness/rules/` con cabecera «Copiar a … y adaptar»; `git-reviewer.md` con `git push` (1.7) | **Proponer** adaptar / quitar `push` | usuario |
| Rules de `.claude/rules/` sin `paths` | **Informar** con `node init.cjs --budget` | usuario |
| `scripts/harness-agents.json` de 1.5/1.6 (sin `rules` ni `antigravity`) | **Proponer** sustituirla o fusionar las entradas que faltan; sin ella `harness-link-rules` y `harness-link-hooks` no actúan | usuario |
| Agente Antigravity detectado (1.8) | **Aplicar** S6 (copias de skills, rules con `trigger: glob`, hooks) | tras aprobar el plan |
| Bloqueo de `npm`/`yarn` (`--deny-cmd`) | **Preguntar** solo si el proyecto ya exige otro gestor | usuario |
| Normas opcionales de `01_init.md` §11b (hook `commit-msg`, skill `desplegar`, anotación en bóveda) | **Ofrecer**, nunca por defecto | usuario |

El informe termina con el **plan propuesto** (qué pasos y qué commits). Espera la aprobación.

## Paso 2 — Ejecución

Sigue la «Secuencia» del modo actualización de `01_init.md` (precondiciones, rama, copia de seguridad, un commit por paso)
con S1 a S6. Orden recomendado para 1.5 → 1.8: S1 → S2 → S2b → S3 → S4 → S6 → S5. Para 1.6 → 1.8, normalmente S1 → S2b → S4 → S6 → S5 (el stub ya existe).

Después de S1, ejecuta `node scripts/harness-link-rules.cjs --list` y `node init.cjs --budget`: son solo lectura y alimentan las propuestas de normas por ruta.

## Paso 3 — Verificación y cierre

1. `node init.cjs` termina en `[HARNESS OK]` (los fallos ajenos al esqueleto se anotan aparte).
2. Ciclo de prueba de S5 en copia temporal. 3. Si hay Antigravity: `node scripts/harness-link-rules.cjs --check` y `node scripts/harness-link-hooks.cjs --agents=antigravity --dry-run` sin cambios pendientes.
4. Recuento de `[ ]`/`[~]` de `STATE.md` igual antes y después (salvo lo explicado de S3).
5. Informe en `.harness/logs/actualizacion/ACTUALIZACION.md`: qué se aplicó, qué quedó **propuesto o pendiente** y qué se rechazó.
6. **Sello:** pregunta si subir `Kit-Version` a 1.10.0 y solo entonces edítalo. No hagas `push` ni abras PR: lo decide el usuario.

## Qué no cubre este documento

Cambiar de agente principal, migrar contenido de `docs/`, reescribir la capa de contexto o el backlog, desinstalar el motor de código
o decidir qué normas deben ser por ruta: son decisiones del proyecto, no del esqueleto.
