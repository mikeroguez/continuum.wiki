# Plantillas de Tareas

> Fuente: [`.ai/templates/`](https://github.com/mikeroguez/continuum/tree/main/.ai/templates)

Cuando una tarea es `medium` o `large`, Continuum crea una carpeta `.ai/tasks/<slug>/` a partir de estas plantillas.

## `TASK.md`

Define alcance con: objetivo, incluido/excluido del alcance, **write-set** (archivos que se espera tocar — no editar fuera de esta lista sin actualizarla primero, evita refactors oportunistas), fuentes de verdad a leer antes de empezar, y un techo de lectura inicial orientativo según tamaño:

| Tamaño | Techo de lectura inicial |
| --- | --- |
| `small` | 1-3 archivos concretos, sin explorar carpetas completas |
| `medium` | 1 módulo/dominio, usar `rg`/`grep` para localizar antes de leer |
| `large` | fragmentar con `continuum packetize`; considerar dividir en subtareas |

## `EXECUTION_PLAN.md`

Plan de ejecución paso a paso para tareas `medium`/`large`.

## `NOTES.md`

Notas de trabajo libres durante la ejecución de la tarea.

## `VALIDATION.md`

Registro de qué se validó (tests, comandos ejecutados) antes de cerrar la tarea.

## `ADR.md`

Plantilla de Architecture Decision Record abreviado (contexto, decisión, consecuencias) para decisiones puntuales dentro de una tarea. Ver [[Registro de Decisiones]] para el registro de nivel de proyecto.

## `HANDOFF.md`

Plantilla de handoff específico de una tarea (`'.ai/tasks/<slug>/handoff.md`), complementaria al handoff general en `.ai/HANDOFF.md` (ver [[Handoff y Estado]]).

## Ciclo de vida

```bash
tools/continuum task start <slug> --size medium
tools/continuum task claim <slug> <owner>
tools/continuum task current
tools/continuum task resume <slug>
tools/continuum task close <slug>
```

`--worktree` aísla la tarea en un `git worktree` propio para trabajo concurrente (ADR-011, ver [[Registro de Decisiones]]).

## Ver también

- [[Handoff y Estado]]
- [[Cómo Usar Continuum]]
- [[Registro de Decisiones]]
