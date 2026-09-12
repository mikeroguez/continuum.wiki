# Plantilla del Proyecto

> Fuente: [`template/`](https://github.com/mikeroguez/continuum/tree/main/template), [`template/docs/README.md`](https://github.com/mikeroguez/continuum/blob/main/template/docs/README.md)

`template/` es el contenido **distribuible** de Continuum: lo que un proyecto consumidor incorpora vía `git subtree`. Es la fuente de la que se generan las proyecciones por proveedor y las guías instaladas en cada repositorio consumidor.

## Estructura

| Archivo/carpeta en `template/` | Equivalente en la raíz de este repo |
| --- | --- |
| `template/AGENTS.md` | [[Guía de Agentes]] |
| `template/AI_COLLABORATION.md` | [[Colaboración con Agentes IA]] |
| `template/CLAUDE.md` | [[Claude Code]] |
| `template/GEMINI.md` | [[Gemini]] |
| `template/.github/copilot-instructions.md` | [[Copilot Instructions]] |
| `template/.ai/HANDOFF.md` | [[Handoff y Estado]] |
| `template/.github/PULL_REQUEST_TEMPLATE.md` | [[Plantillas de Issues y PRs]] |
| `template/.githooks/README.md` | [[Git Hooks]] |
| `template/docs/como-usar-continuum.md` | [[Cómo Usar Continuum]] |
| `template/docs/guia-para-agentes.md` | Guía para agentes (conducta del asistente) |
| `template/docs/copilot-code-review.md` | [[Revisión con Copilot]] |

## Guías instaladas en repositorios consumidores

Según `template/docs/README.md`:

- **Cómo usar Continuum** — manual de uso diario, casos de uso para equipos y plantillas de prompts.
- **Guía para agentes** — directivas y conducta para asistentes que trabajan en el repositorio.
- **Revisión con asistentes** — criterios y flujo para revisar cambios sin sustituir la aprobación humana.

Versiones en inglés disponibles: `using-continuum.md`, `guide-for-agents.md`.

> Las reglas operativas obligatorias siguen en `AI_COLLABORATION.md` (raíz del proyecto consumidor); estas guías detallan cómo aplicarlas sin saturar el contexto de arranque.

## Regla de paridad

Cualquier cambio distribuible en la raíz del repositorio (protocolo, CLI) debe reflejarse también en `template/`, y viceversa — ver [[Convenciones de Documentación]] y [[Convenciones Python]]. La divergencia entre ambos es un hallazgo de alta prioridad en [[Revisión con Copilot]].

## Ver también

- [[Guía de Agentes]]
- [[Cómo Usar Continuum]]
- [[Registro de Decisiones]] (ADR-001, distribución vía `git subtree`)
