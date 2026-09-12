# Memoria Continuum

> Fuente: [`.github/instructions/continuum-memory.instructions.md`](https://github.com/mikeroguez/continuum/blob/main/.github/instructions/continuum-memory.instructions.md), [`.ai/state/estado-dev.md`](https://github.com/mikeroguez/continuum/blob/main/.ai/state/estado-dev.md)

Instrucción por ruta aplicada a `.ai/**/*.md`:

> Trata `AI_COLLABORATION.md` como el protocolo canónico. Mantén `.ai/state/estado-dev.md` como un índice y coloca la información detallada en el archivo de tema o tarea correspondiente. No guardes secretos, credenciales, datos personales, rutas locales absolutas, ni transcripciones crudas de chat en memoria versionada. Actualiza `.ai/HANDOFF.md` cuando el trabajo se interrumpa o se complete.

## Patrón: índice + archivos de tema

`.ai/state/estado-dev.md` es un índice corto (patrón `MEMORY.md` + temas). El detalle vive en `.ai/state/topics/*.md`, que solo se abren si la tarea los necesita:

- **Resumen y stack** → `.ai/state/topics/resumen.md`
- **Arquitectura y dominio** → `.ai/state/topics/arquitectura.md`
- **Decisiones tomadas** → `.ai/state/topics/decisiones.md`
- **Pendientes por prioridad** → `.ai/state/topics/pendientes.md`
- **Comandos de referencia** → `.ai/state/topics/comandos.md`

Cuando un tema acumula entradas fechadas viejas, `tools/continuum compact --topic <nombre>` las archiva dentro del propio archivo de tema y deja un puntero a `.ai/state/archive/<tema>-YYYY-MM.md`.

## Por qué este patrón

Este diseño replica el mismo patrón que usa la memoria automática nativa de Claude Code (índice + archivos por tema, cargados bajo demanda), y está respaldado por evidencia externa revisada en [[Investigación 2026]]: contenido inferible o genérico en archivos de contexto reduce la tasa de éxito de la tarea y aumenta el costo de inferencia. Ver ADR-004 en [[Registro de Decisiones]] para el detalle de la corrección aplicada.

## Ver también

- [[Handoff y Estado]]
- [[Investigación 2026]]
- [[Registro de Decisiones]]
