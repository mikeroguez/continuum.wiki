# Sprints de Métricas UX

> Fuente: [`docs/ux-metrics-sprints.md`](https://github.com/mikeroguez/continuum/blob/main/docs/ux-metrics-sprints.md)

Detalle operativo de cada sprint del [[Roadmap de Métricas UX]]. Reglas globales: cero telemetría remota por defecto, toda acción local reversible por git, acciones destructivas/remotas requieren confirmación, comandos idempotentes.

## Sprint 0 — Baseline, JTBD y método de medición

Fijar línea base antes de modificar la experiencia: métricas primarias/de balance, niveles de medición, primer snapshot local, checklist heurístico. Criterio de salida: cada comando mapea a un job real, existe línea base antes de implementar mejoras.

## Sprint 1 — Contexto y tokens

`continuum context`, `continuum tokens`, `metrics snapshot` básico, reglas anti-bloat en `doctor`. Criterio de salida: una sesión nueva sabe qué leer sin explorar todo el repo; tokens de arranque en una sola pantalla.

## Sprint 2 — Status y reparación segura

`continuum status`, `doctor --fix`, `--dry-run` para fixes, mensajes con problema/impacto/solución. Criterio de salida: segunda ejecución de `doctor --fix` no cambia nada.

## Sprint 3 — Sesiones e handoff optimizado

`continuum session start/end`, validación de handoff corto, detección de contenido inferible. Criterio de salida: handoff recomendado menor a 400 tokens salvo excepción justificada.

## Sprint 4 — Tareas guiadas

`task current`, `task resume`, `task close` integrado, sugerencias de rol y tamaño. Criterio de salida: crear/pausar/retomar/cerrar tarea sin recordar archivos internos.

## Sprint 5 — Sync para proyectos consumidores

`continuum sync --check/--dry-run/--apply`, validación de remoto/prefix/tag. Criterio de salida: un proyecto consumidor actualiza Continuum sin recordar subtree.

## Sprint 6 — Release meta-Continuum

`export status`, `export refresh`, `release <version>`, validaciones de changelog/version/tag/export. Criterio de salida: release repetido es idempotente.

## Sprint 7 — GitHub y protección

`github protect --print/--apply`, reglas para `main`, `export` y tags `v*`. Criterio de salida: sin credenciales, el usuario obtiene pasos UI suficientes; con credenciales, se aplica o explica permisos faltantes.

## Sprint 8 — Evidencia y publicación

`metrics report`, `metrics export`, `metrics compare --baseline`, protocolo de evaluación prerregistrable (ver [[Protocolo de Investigación]] y [[Plan de Evaluación]]). Criterio de salida: Continuum produce datos locales suficientes para evaluar hipótesis.

## Secuencia recomendada

1. Sprint 0: baseline y método.
2. Sprint 1: `context`, `tokens`, snapshot mínimo.
3. Sprint 2: `status`, `doctor --fix`.
4. Sprint 3: `session start/end`.
5. Sprint 4: tareas guiadas.
6. Sprint 5: sync de consumidores.
7. Sprint 6: release del meta-repo.
8. Sprint 7: GitHub/protección.
9. Sprint 8: reporte y protocolo científico.

## Ver también

- [[Roadmap de Métricas UX]]
- [[Plan de Evaluación]]
- [[Protocolo de Investigación]]
