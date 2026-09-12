# Registro de Decisiones

> Fuente: [`docs/decision-log.md`](https://github.com/mikeroguez/continuum/blob/main/docs/decision-log.md)

Bitácora de decisiones de arquitectura de Continuum (el sistema en sí, no el código de un proyecto que lo adopte). Formato ADR abreviado, orden cronológico.

## ADR-001 — Distribución vía `git subtree`

El repositorio es la fuente única; cada proyecto destino lo incorpora con `git subtree`. `git submodule` y copiar archivos a mano fueron descartados (la auditoría inicial mostró que copiar a mano diverge).

## ADR-002 — CLI propio (`continuum`) en lugar de solo convención documental

Se construye un CLI con verificación activa (`doctor`, `compact`, hooks) en lugar de solo documentos con reglas, mitigando el patrón de abandono de toolkits observado en proyectos auditados.

## ADR-003 — Sin orquestación real entre agentes de IA

No se construye enrutador de modelos, cola de tareas entre agentes ni bloqueos duros — ningún proyecto auditado mostró concurrencia real entre proveedores de IA.

## ADR-004 — Correcciones a partir de revisión de literatura e industria

Seis correcciones aplicadas a `template/` tras [[Investigación 2026]]: memoria como índice + archivos de tema; regla contra contenido inferible; hook `SessionEnd` en vez de `Stop`; `packetize` como último recurso; guía de caching de prompts más específica; recomendación de `git worktree` por tarea concurrente.

## ADR-005 — Nombre del proyecto: Continuum

Se adoptó **Continuum** en vez del nombre de trabajo interno `ai-arch`. Renombrado el ejecutable y el paquete Python (`ai_arch` → `_continuum`).

## ADR-006 — Licencia: MIT

El repositorio se publica bajo licencia MIT.

## ADR-007 — Estrategia de ramas y versionado

Rama única de desarrollo (`main`... actualizado posteriormente a `develop`/`main`, ver [[Guía de Contribución]]), ramas de trabajo cortas con prefijo por tipo, rama `export` generada por máquina. Versionado semántico con `CHANGELOG.md` en formato Keep a Changelog.

## ADR-008 — No se adopta GitHub Spec Kit

Rechazado (cerrado 2026-09-09): Spec Kit resuelve planeación de features, no continuidad entre sesiones/proveedores/personas — problema distinto al de Continuum. Introduciría una dependencia externa y más ceremonia de la necesaria.

## ADR-009 — Catálogo de roles como personas versionadas, no como agentes reales

Los roles son archivos Markdown en `.ai/roles/<pack>/<slug>.md`, organizados en packs (`comun` + opt-in `software`/`investigacion`/`contenido-educativo`). Ver [[Roles de Agentes]] para el catálogo completo.

## ADR-010 — Compatibilidad con GitHub Copilot por proyecciones verificables

Baseline: Copilot Coding Agent, Copilot Chat/Agent en VS Code, Copilot Chat en GitHub.com y Copilot Code Review. `AI_COLLABORATION.md` sigue siendo la única fuente canónica; `.github/` son proyecciones verificadas por `continuum doctor`. Ver [[Copilot Instructions]].

## ADR-011 — Aislamiento de agentes concurrentes vía `--worktree`, no locks

Ante la necesidad real de varios agentes (Claude Code, Codex CLI, Copilot) corriendo a la vez en la misma máquina, se adopta aislamiento físico vía `git worktree` (`continuum task start <slug> --worktree`), consistente con ADR-003 (sin locks de aplicación). Advertencia incorporada: nunca usar `git stash` con otros worktrees activos.

## Ver también

- [[Arquitectura]]
- [[Investigación 2026]]
- [[Roles de Agentes]]
- [[Guía de Contribución]]
