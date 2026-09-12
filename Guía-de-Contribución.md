# Guía de Contribución

> Fuente: [`CONTRIBUTING.md`](https://github.com/mikeroguez/continuum/blob/main/CONTRIBUTING.md) · [English version](https://github.com/mikeroguez/continuum/blob/main/CONTRIBUTING.en.md)

Establece el flujo de trabajo para colaborar en Continuum: convención de ramas, commits, Pull Requests y el proceso de lanzamientos (SemVer).

> Las reglas de trabajo en equipo y convenciones de commits ya están especificadas en [[Colaboración con Agentes IA|Colaboración-con-Agentes-IA]] (§§6-7). Este documento norma específicamente las contribuciones al meta-repositorio de Continuum.

## Antes de proponer un cambio

- **Cambios de arquitectura o protocolo**: abre un issue previo para discutir el enfoque antes de escribir código (afecta [[Arquitectura]], `template/AI_COLLABORATION.md` o el CLI).
- **Correcciones menores o documentación**: puedes abrir directamente un Pull Request.

## Convención de ramas

| Prefijo | Propósito | Ejemplo |
| :--- | :--- | :--- |
| `feat/` | Funcionalidad nueva | `feat/sync-branch-option` |
| `fix/` | Corrección de errores | `fix/memory-split-overwrite` |
| `docs/` | Cambios de documentación exclusivamente | `docs/add-team-use-cases` |
| `refactor/` | Refactorización interna sin cambio de comportamiento | `refactor/doctor-checks` |
| `chore/` | Mantenimiento, dependencias y housekeeping | `chore/bump-deps` |
| `test/` | Pruebas unitarias | `test/session-start` |

### Ramas principales

- **`develop`**: rama de integración y desarrollo activo.
- **`main`**: rama de producción y lanzamientos estables. Solo recibe merges desde `develop` cuando un release es autorizado.
- **`export`**: rama distribuida mantenida automáticamente vía `git subtree split --prefix=template -b export`. Nadie hace commits manuales sobre ella.

## Convención de commits

[Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/): tipo en inglés, descripción breve en español.

```text
feat: agrega subcomando de sincronización de plantilla
fix: corrige colisión de nombres en memory-split-legacy
docs: actualiza guía de adopción para equipos
```

Tipos permitidos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci`.

## Pruebas unitarias

```bash
python3 -m unittest
```

La suite (`tests/`) usa únicamente la biblioteca estándar de Python 3 y prueba el código distribuido en `template/tools/_continuum/`. Todo cambio en el motor CLI o protocolo que altere comportamiento debe incluir su prueba de regresión.

## Versionado SemVer

- **MAJOR** (`X.0.0`): cambios incompatibles en la estructura de `.ai/` o el CLI.
- **MINOR** (`1.X.0`): funcionalidad nueva retrocompatible.
- **PATCH** (`1.0.X`): correcciones de errores o mejoras de documentación.

Fuente de verdad: `__version__` en `template/tools/_continuum/__init__.py`, reflejada en [[Changelog]] y etiquetada en Git (`vX.Y.Z`).

## Proceso de lanzamiento (release)

1. Mergear los cambios de `develop` a `main`.
2. Actualizar `__version__` en `tools/_continuum/__init__.py` y `template/tools/_continuum/__init__.py`.
3. Actualizar [[Changelog]] bajo `## [X.Y.Z] - YYYY-MM-DD`.
4. Ejecutar:
   ```bash
   python3 tools/continuum export refresh --no-dry-run
   python3 tools/continuum release vX.Y.Z --no-dry-run
   ```
5. Publicar ramas y tags:
   ```bash
   git push origin main develop export --tags --force
   ```

## Ver también

- [[Plantillas de Issues y PRs]]
- [[Convenciones Python]]
- [[Convenciones de Documentación]]
- [[Changelog]]
