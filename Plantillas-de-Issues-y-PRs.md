# Plantillas de Issues y PRs

> Fuente: [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/mikeroguez/continuum/blob/main/.github/PULL_REQUEST_TEMPLATE.md), [`.github/PULL_REQUEST_TEMPLATE/`](https://github.com/mikeroguez/continuum/tree/main/.github/PULL_REQUEST_TEMPLATE)

GitHub permite tener varias plantillas de Pull Request; Continuum define una por tipo de cambio, seleccionable desde el query param `template=` al abrir el PR.

## Plantillas disponibles

| Archivo | Tipo de cambio |
| --- | --- |
| `PULL_REQUEST_TEMPLATE.md` | Plantilla por defecto / genérica |
| `PULL_REQUEST_TEMPLATE/feature.md` | Funcionalidad nueva |
| `PULL_REQUEST_TEMPLATE/fix.md` | Corrección de errores |
| `PULL_REQUEST_TEMPLATE/docs.md` | Cambios de documentación exclusivamente |
| `PULL_REQUEST_TEMPLATE/refactor.md` | Refactorización interna sin cambio de comportamiento |
| `PULL_REQUEST_TEMPLATE/chore.md` | Mantenimiento, dependencias, housekeeping |
| `PULL_REQUEST_TEMPLATE/roles.md` | Cambios a un rol/skill de `.ai/roles/` |

## Plantilla de roles (ejemplo)

La plantilla `roles.md` es específica del sistema de [[Roles de Agentes]] y exige declarar qué proveedores se regeneraron:

```markdown
## Rol o skill afectado
<!-- Nombre del rol en .ai/roles/ y su pack -->

## Proveedores regenerados
- [ ] claude (`.claude/agents`)
- [ ] codex (`.agents/skills`)
- [ ] gemini (`.gemini/skills`)
- [ ] copilot (`.github/agents`)

## Checklist
- [ ] Sigo la convención de ramas y commits de CONTRIBUTING.md
- [ ] Regeneré las proyecciones con `tools/continuum roles sync` en vez de editarlas directamente
- [ ] Verifiqué que no hay solapamiento de mandato con otro rol existente
- [ ] `python3 -m unittest` pasa localmente
```

Los archivos generados (`.claude/agents/`, `.github/agents/`, `.gemini/skills/`, `.agents/skills/`) **nunca se editan a mano** — se regeneran desde el rol canónico en `.ai/roles/`.

## Ver también

- [[Guía de Contribución]]
- [[Roles de Agentes]]
