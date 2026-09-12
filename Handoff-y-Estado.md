# Handoff y Estado

> Fuente: [`.ai/HANDOFF.md`](https://github.com/mikeroguez/continuum/blob/main/.ai/HANDOFF.md), [`.ai/state/estado-dev.md`](https://github.com/mikeroguez/continuum/blob/main/.ai/state/estado-dev.md), [`.ai/templates/HANDOFF.md`](https://github.com/mikeroguez/continuum/blob/main/.ai/templates/HANDOFF.md)

## `.ai/HANDOFF.md`

Documento auto-generado que registra continuidad al terminar una sesión o interrumpir el trabajo. Un hook (`SessionEnd`/`PreCompact` en Claude Code, o `tools/continuum handoff --auto --provider <x>` en otros clientes) escribe un borrador con:

- **Fecha, proveedor, rol y branch** de la sesión.
- **Último commit** conocido.
- **Cambios sin commitear** (`git status` resumido).
- **Resumen de diff vs HEAD.**
- **Objetivo de la sesión.**
- **Siguiente paso recomendado.**

El borrador automático complementa manualmente el "por qué" y el "siguiente paso" antes de continuar en otra sesión — no basta con dejarlo tal cual lo genera el hook.

## `.ai/state/estado-dev.md`

Índice corto de memoria del proyecto (patrón `MEMORY.md` + temas, ver [[Memoria Continuum]]). Remite a `.ai/state/topics/*.md` para detalle por tema: resumen y stack, arquitectura y dominio, decisiones tomadas, pendientes por prioridad, y comandos de referencia.

## Orden de lectura recomendado antes de una tarea

1. `.ai/HANDOFF.md`
2. `.ai/state/estado-dev.md`
3. `.ai/tasks/<slug>/task.md` (si aplica)

## Ver también

- [[Memoria Continuum]]
- [[Plantillas de Tareas]]
- [[Cómo Usar Continuum]]
