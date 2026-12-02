---
name: desplegar
description: Publica o despliega el proyecto con verificación previa y confirmación explícita. Solo lo inicia el usuario con /desplegar.
disable-model-invocation: true
allowed-tools: Read, Bash(git status*), Bash(git log*), Bash(git diff*)
---
# Skill: desplegar
> Plantilla opcional del harness-kit. Instálala solo si el proyecto despliega o publica, y sustituye todos los `{{...}}` con comandos reales del proyecto (manifiesto, `package.json`, scripts existentes). Elimina los pasos que no apliquen.

## Propósito
Publicar el proyecto de forma repetible y segura. Tiene efectos externos: **solo se ejecuta cuando el usuario lo pide con `/desplegar`** (`disable-model-invocation: true`); nunca por iniciativa del agente.

## Pasos (en orden; si un paso falla, detente e informa)
1. **Árbol limpio:** `git status --short` debe estar vacío. Si hay cambios sin commitear, detente y pregunta.
2. **Verificación:** ejecuta `{{COMANDO_VERIFICACION}}` (build, tests, lint). Debe terminar sin errores.
3. **Novedades:** si existe `{{FICHERO_NOVEDADES}}` (p. ej. `CHANGELOG.md`), comprueba que describe lo que se publica; si falta, propón el texto y espera aprobación.
4. **Ensayo:** ejecuta `{{COMANDO_ENSAYO}}` (simulación sin efectos, p. ej. `--dry-run`) y muestra el resultado. Si el proyecto no tiene ensayo, di que se omite.
5. **Confirmación:** resume qué se va a publicar, a dónde y con qué versión, y **pide confirmación explícita** del usuario. Sin confirmación, no continúes.
6. **Publicar:** ejecuta `{{COMANDO_PUBLICAR}}`.
7. **Informe:** muestra el resultado y la versión/etiqueta publicada.

## Límites
- **No hagas `git push`**, no crees etiquetas ni releases salvo que `{{COMANDO_PUBLICAR}}` lo haga y el usuario lo haya confirmado en el paso 5.
- No leas ni copies ficheros `.env` ni credenciales.
- Particularidades del proyecto (entornos, orden de servicios, rollback): {{PARTICULARIDADES}}
