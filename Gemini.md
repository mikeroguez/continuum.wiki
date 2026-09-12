# Gemini

> Fuente: [`GEMINI.md`](https://github.com/mikeroguez/continuum/blob/main/GEMINI.md)

Sigue [[Guía de Agentes|Guía-de-Agentes]] y [[Colaboración con Agentes IA|Colaboración-con-Agentes-IA]]. No hay reglas propias divergentes para Gemini aquí.

Antes de cualquier tarea de alcance medio o mayor, lee en este orden:
`.ai/HANDOFF.md` → `.ai/state/estado-dev.md` → `.ai/tasks/<slug>/task.md` (si aplica).

## Directivas operativas para Gemini / Antigravity

- **Persistencia proactiva:** aunque la ventana de contexto de Gemini sea amplia (1M+ tokens), escribe avances y decisiones en disco (`.ai/HANDOFF.md` o `.ai/tasks/<slug>/handoff.md`) al completar cada sub-hito o cada 15-20 intercambios, para evitar pérdida de progreso en la conversación.
- **Skills y roles:** los roles del catálogo `.ai/roles/` están proyectados como skills nativas en `.gemini/skills/<slug>/SKILL.md`.
- **Cierre de sesión:** al terminar la sesión o si vas a reiniciar la conversación, corre `tools/continuum handoff --auto --provider gemini` antes de cortar.

## Ver también

- [[Claude Code]]
- [[Copilot Instructions]]
- [[Roles de Agentes]]
