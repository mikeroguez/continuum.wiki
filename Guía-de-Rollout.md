# Guía de Rollout

> Fuente: [`docs/rollout-guide.md`](https://github.com/mikeroguez/continuum/blob/main/docs/rollout-guide.md)

Procedimiento para incorporar Continuum en un proyecto que ya está en desarrollo. Distingue tres puntos de partida distintos, observados en la auditoría descrita en [[Arquitectura]] §1.

## Antes de empezar

```bash
tools/continuum doctor
```

Confirmar `git status` limpio y trabajar sobre una rama dedicada — la instalación toca varios archivos de la raíz.

## Caso 1 — Protocolo previo maduro

El proyecto ya tiene `AI_COLLABORATION.md`, entrypoints, archivo de estado, `.ai/tasks/` con historial real y ADRs. Es una migración, no una instalación desde cero.

1. Comparar el `AI_COLLABORATION.md` existente contra `template/AI_COLLABORATION.md`: conservar el contenido específico del proyecto.
2. Mover el estado existente a `.ai/state/estado-dev.md` y ejecutar `continuum memory-split-legacy` para dividirlo en índice + temas.
3. Revisar tareas históricas en `.ai/tasks/`: cerrar con `continuum task close --force` las ya resueltas.
4. Eliminar directorios de configuración por proveedor vacíos y sin control de versiones.
5. Ejecutar `tools/continuum install-hooks` y verificar que no entre en conflicto con scripts existentes.

## Caso 2 — Protocolo declarado pero memoria desactualizada

1. Actualizar el archivo de estado a mano antes de migrar, para no migrar un snapshot ya desactualizado.
2. Eliminar cualquier duplicado obsoleto detectado durante la migración, en el mismo commit.
3. Decidir el destino de cualquier herramienta de gestión de tareas previa sin uso reciente.

## Caso 3 — Sin mecanismo previo

Instalación limpia, sin migración.

1. Instalar la plantilla completa según [[Introducción]] (README).
2. Redactar `.ai/state/estado-dev.md` desde cero.
3. Si existe más de una copia de un archivo de referencia, resolver la divergencia y documentarla como el primer ADR del proyecto (ver plantilla en [[Plantillas de Tareas]]).

## Después de instalar (los tres casos)

```bash
tools/continuum doctor
```

Resultado esperado: cero problemas críticos. Las advertencias son normales en una adopción inicial; se registran como pendientes de limpieza en el primer ciclo de trabajo.

## Ver también

- [[Arquitectura]]
- [[Cómo Usar Continuum]]
- [[Plantillas de Tareas]]
