---
name: load-memory
description: Carga el contexto del proyecto (.harness/context/) al iniciar una sesión con el mínimo de tokens. Úsalo al empezar a trabajar o cuando falte contexto del proyecto.
allowed-tools: Read, Glob, Grep
---
# Skill: load-memory
> Skill AI-agnóstico — compatible con Claude, Gemini, Qwen, Kimi y cualquier agente LLM
> Versión: 2.0 (Optimizado para contexto)

## Propósito
Cargar el contexto del proyecto al iniciar una sesión de trabajo, reconstruyendo el estado en el menor número de tokens posible.

---

## NIVEL 1 — FAST LOAD (Ejecutar siempre al inicio de sesión)

Leer por defecto únicamente este fichero:
1. `.harness/context/activeContext.md` — ¿dónde estamos? ¿qué tareas están «En curso»? ¿qué bloqueantes hay?

Lectura puntual adicional (solo si la consulta o tarea lo requiere):
2. `.harness/context/progress.md` — ¿en qué estado están los módulos?
3. `.harness/context/plans-index.md` — ¿qué propuestas hay abiertas y cuál está activa?

Tras leer `activeContext.md` (y los opcionales que apliquen), muestra este resumen estructurado:

```
Contexto cargado: [proyecto] | Rama: [rama] | Próximo: [próximo paso] | Bloqueantes: [ninguno/lista]
```

---

## NIVEL 1.5 — MAPA DEL PROYECTO (Bajo Demanda)

Si necesitas orientarte sobre la organización de los ficheros, dependencias, o buscar clases/funciones dentro del código:
- **Búsqueda Quirúrgica y Precisa:** código → motor de código del proyecto o `Glob`/`Grep`/`Read` (ver `AGENTS.md` §1); conocimiento → `.harness/context/index.md`, el cerebro OKF si existe (`.harness/llm-wiki/index.md`) y `docs/AGENTS_REFERENCE.md` §7. Evita escanear directorios enteros.

---

## NIVEL 2 — FULL LOAD (Bajo Demanda de Arquitectura/Negocio)

Activar solo si el usuario pregunta sobre arquitectura profunda, decisiones técnicas o diseño de producto.

Leer en orden:
4. `.harness/context/projectbrief.md`
5. `.harness/context/productContext.md`
6. `.harness/context/systemPatterns.md`
7. `.harness/context/techContext.md`

Mostrar resumen adicional con: visión del proyecto, stack, última decisión arquitectónica.

---

## Reglas del skill
- No inventar información que no esté en los ficheros.
- Si un fichero no existe, indicarlo en silencio y continuar con los demás.
- No pasar a FULL LOAD sin que el usuario lo solicite explícitamente.
- Si activeContext.md indica "workspace activo: X", avisar al usuario de que hay una tarea en curso.
