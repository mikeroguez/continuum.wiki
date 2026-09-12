# Git Hooks

> Fuente: [`.githooks/README.md`](https://github.com/mikeroguez/continuum/blob/main/.githooks/README.md)

La carpeta `.githooks/` viene vacía a propósito en la plantilla. Se puebla al correr:

```bash
tools/continuum install-hooks
```

Esto escribe `.githooks/pre-commit` y apunta `core.hooksPath` a esta carpeta.

## Si el proyecto ya usa otro `hooksPath`

Si el proyecto ya usa otro mecanismo de hooks (por ejemplo, Husky), **fusiona los hooks a mano** en vez de sobreescribir — no reemplaces `core.hooksPath` sin conservar los hooks existentes.

## Hooks de cliente relacionados

Para Claude Code, `.claude/settings.json` configura hooks adicionales:

- **`SessionStart`**: corre `continuum context` al arrancar o resumir una sesión.
- **`SessionEnd`** / **`PreCompact`**: escribe `.ai/HANDOFF.md` automáticamente al terminar la sesión o antes de compactar contexto.

## Ver también

- [[Cómo Usar Continuum]]
- [[Handoff y Estado]]
- [[Claude Code]]
