# Changelog

> Fuente: [`CHANGELOG.md`](https://github.com/mikeroguez/continuum/blob/main/CHANGELOG.md) — consulta el archivo original para el historial completo y actualizado; esta página resume los hitos recientes.

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/), versionado según [SemVer](https://semver.org/lang/es/) (ver [[Guía de Contribución]] § Versionado).

## [Unreleased]

### Added
- `continuum task start <slug> --worktree` crea la tarea y aísla el directorio de trabajo en un `git worktree` propio (ver ADR-011 en [[Registro de Decisiones]]).
- `continuum doctor` advierte cuando detecta varias tareas activas sin evidencia de aislamiento por worktree.

### Changed
- [[Colaboración con Agentes IA]] y las guías de uso documentan `--worktree` y advierten contra `git stash` con otros worktrees activos.
- `.claude/settings.json` agrega un hook `SessionStart` que corre `continuum context` al arrancar/resumir sesión, simétrico al `SessionEnd`/`PreCompact` existente.

## [1.4.1] - 2026-09-10

### Added
- Proyección nativa de roles a skills de Gemini CLI/Antigravity (`.gemini/skills/<slug>/SKILL.md`).
- Auto-reparación y validación de sincronización de skills para Gemini en `continuum doctor`.
- Directivas de persistencia proactiva y descubrimiento de skills en [[Gemini]].

## [1.4.0] - 2026-09-10

### Added
- Integración verificable con GitHub Copilot mediante [[Copilot Instructions]], instrucciones por ruta y agentes personalizados generados desde `.ai/roles/` (ver [[Roles de Agentes]]).
- Criterios y fixture seguro para revisión asistida de cambios (ver [[Revisión con Copilot]]).

### Changed
- La documentación separa el protocolo común agnóstico del modelo de los adaptadores específicos de cada cliente.

## [1.3.2] - 2026-09-10

### Changed
- Rediseño estético y estandarización visual en toda la documentación.

## Ver también

- [[Guía de Contribución]]
- [[Registro de Decisiones]]
