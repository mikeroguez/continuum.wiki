# Investigación 2026

> Fuente: [`docs/investigacion-2026.md`](https://github.com/mikeroguez/continuum/blob/main/docs/investigacion-2026.md)

Contraste del diseño descrito en [[Arquitectura]] con literatura académica, telemetría de proveedores y práctica de industria vigente en septiembre de 2026.

## Veredicto

El principio central del diseño no está obsoleto: coincide con el consenso de industria de 2026 — memoria como archivos de texto versionados en git, cargados bajo demanda, en vez de bases vectoriales u orquestadores de agentes. La revisión sí identificó errores concretos, corregidos vía [[Registro de Decisiones]] ADR-004.

## 1. Markdown versionado frente a bases vectoriales/RAG

La industria confirma el giro hacia archivos markdown como estándar de contexto de agente. Claude Code implementa nativamente el mismo patrón (índice + archivos por tema, ver [[Memoria Continuum]]).

## 2. Memoria automática de Claude Code — complementa, no sustituye

Es memoria local, por usuario y máquina, exclusiva de un proveedor — no se transporta por git ni es visible a otros proveedores o personas del equipo. Continuum resuelve un problema distinto: memoria compartida transportada por el repositorio.

## 3. `AGENTS.md` como estándar de industria

Gobernanza transferida a la Agentic AI Foundation (Linux Foundation) en diciembre de 2025; leído nativamente por Codex, Cursor, Copilot, Gemini CLI, Aider, Windsurf, Zed, Jules y más, con adopción en 60.000+ repositorios.

## 4. El contenido importa más que la existencia del archivo

Hallazgo central que obligó a corregir el diseño: archivos de contexto **generados por IA** con contenido inferible (repiten el README o la config de tests) reducen tasa de éxito y aumentan costo de inferencia. El tamaño del archivo no es la variable determinante — lo que importa es si el contenido es información que el agente no podría inferir leyendo el repositorio. Corrección aplicada: regla explícita contra contenido inferible en `AI_COLLABORATION.md`.

## 5. Trabajo concurrente de varios agentes

La práctica de industria documentada es aislar cada tarea/agente en su propio `git worktree`, no locks de aplicación. Incorporado en ADR-011 (ver [[Registro de Decisiones]]).

## 6. GitHub Spec Kit — evaluado y rechazado

Ver ADR-008 en [[Registro de Decisiones]] para el razonamiento completo.

## 7. Frameworks de orquestación multi-agente — no aplican

LangGraph, CrewAI y AutoGen resuelven construir una aplicación con agentes coordinados en tiempo de ejecución — problema distinto al de una persona alternando manualmente entre clientes de IA sobre un mismo repositorio.

## 8. Caching de prompts

Colocar todo lo estable al inicio (system prompt, definiciones de herramientas) y lo variable al final. Modificar el protocolo o el índice de memoria a mitad de sesión invalida el caching de ese bloque para el resto de la sesión.

## 9. `packetize`: el fundamento técnico propone algo distinto

*Recursive Language Models* propone que el modelo explore el contexto en tiempo real vía REPL, no fragmentación estática precomputada. `packetize` queda como último recurso, no parte del flujo por defecto.

## Fuentes principales

- [Evaluating AGENTS.md (arXiv:2602.11988)](https://arxiv.org/html/2602.11988v1)
- [On the Impact of AGENTS.md Files (arXiv:2601.20404)](https://arxiv.org/abs/2601.20404)
- [Instruction Adherence in Coding Agent Configuration Files (arXiv:2605.10039)](https://arxiv.org/abs/2605.10039)
- [Recursive Language Models (arXiv:2512.24601)](https://arxiv.org/abs/2512.24601)
- Ver el documento fuente completo para la lista extendida de referencias.

## Ver también

- [[Registro de Decisiones]]
- [[Arquitectura]]
- [[Memoria Continuum]]
- [[Protocolo de Investigación]]
