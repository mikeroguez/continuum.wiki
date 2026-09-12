# Cómo Usar Continuum

> Fuente: [`template/docs/como-usar-continuum.md`](https://github.com/mikeroguez/continuum/blob/main/template/docs/como-usar-continuum.md) · [English version](https://github.com/mikeroguez/continuum/blob/main/template/docs/using-continuum.md)

Continuum conserva contexto útil entre sesiones, personas y asistentes de IA. No sustituye Git, las pruebas ni las decisiones humanas. El repositorio es la memoria compartida; la conversación es el canal de ejecución.

## Primer uso

```bash
tools/continuum install-hooks
tools/continuum doctor
```

`doctor` revisa protocolo, entrypoints, memoria y tareas. Resuelve problemas críticos antes de depender del sistema para cambios importantes.

## Flujo diario

### Retomar el trabajo

```bash
tools/continuum session start
tools/continuum status
```

Si retomas una tarea registrada:

```bash
tools/continuum context --task mi-tarea --why
```

No leas toda `.ai/` por defecto — el índice y `context` indican qué información es pertinente.

### Elegir el nivel de estructura

| Alcance | Qué hacer |
| --- | --- |
| Cambio pequeño y claro | Trabaja directo y deja un handoff. |
| Un módulo o varios archivos | Crea una tarea `medium`. |
| Varios dominios, riesgo o ambigüedad | Crea una tarea `large` y usa su plan. |

```bash
tools/continuum task start mi-tarea --size medium
tools/continuum task claim mi-tarea ana
```

El `claim` da visibilidad; no bloquea archivos ni sustituye la coordinación humana.

### Trabajar, validar y cerrar

```bash
tools/continuum handoff --message "qué se hizo y qué sigue"
tools/continuum task close mi-tarea
```

## Comandos frecuentes

| Comando | Uso |
| --- | --- |
| `status` | Estado y siguiente acción sugerida. |
| `doctor` | Estructura, frescura y contexto. |
| `context --why` | Qué leer y por qué. |
| `tokens` | Costo estimado del contexto. |
| `task current` | Retomar trabajo abierto. |
| `metrics report` | Señales locales, no evidencia científica. |

## Adopción gradual

1. Empieza con `HANDOFF.md` e `estado-dev.md`.
2. Añade tareas cuando el alcance o la colaboración lo ameriten.
3. Activa roles solo si una tarea necesita una perspectiva especializada.
4. Mide solo ante una pregunta concreta; las métricas no evalúan personas ni prueban eficacia por sí solas.

## Casos de uso en equipo

| Situación | Uso recomendado |
| --- | --- |
| Una persona inicia una función y un agente la implementa | Crea una tarea si el alcance es `medium`/`large`, declara el objetivo y pide al agente leer el contexto pertinente antes de editar. |
| Otro agente o desarrollador retoma trabajo parcial | Consulta `session start`, el handoff y la tarea; confirma qué entiende antes de continuar. |
| Dos cambios avanzan a la vez | Separa ramas o worktrees y tareas por `slug`; un `claim` informa ownership. |
| Un agente revisa una contribución | Pídele revisar diff, pruebas y riesgos; no le des por aprobada una publicación o merge. |
| Se termina una sesión o tarea | Registra decisiones, validación y siguiente paso en el handoff. |

## Plantillas de prompts

**Iniciar una tarea de desarrollo**

```text
Trabaja en <objetivo>. Antes de editar, lee el protocolo, el handoff y el
contexto pertinente del repositorio. Confirma si el alcance requiere una tarea
formal. Mantente dentro de <límites>. Ejecuta las validaciones relevantes y
deja un handoff claro. No hagas commit, merge ni publicación sin mi aprobación.
```

**Retomar después de una interrupción o con otro asistente**

```text
Retoma la tarea <slug>. Lee primero el handoff, task.md y el contexto que
indiquen. Resume el estado, las decisiones y lo pendiente antes de modificar
archivos. Conserva el alcance; si falta una decisión o autorización, detente y
pregunta. Al terminar, actualiza el handoff con pruebas y siguiente paso.
```

**Trabajo paralelo en un equipo**

```text
Eres responsable de <slug> dentro de <objetivo mayor>. Revisa ownership,
límites y cambios existentes antes de editar. Trabaja solo en <áreas o
archivos>; no sobrescribas el trabajo de otras tareas. Usa una rama o worktree
aislado si corresponde. Reporta dependencias, validación y riesgos en el
handoff.
```

**Revisión o pruebas por un agente**

```text
Revisa <cambio o tarea> sin modificarlo salvo que lo autorice después. Lee el
protocolo y el handoff relevantes; inspecciona el diff y ejecuta las pruebas
proporcionales. Devuelve hallazgos concretos, riesgos y pruebas faltantes. No
apruebes ni publiques cambios por mí.
```

## Seguridad y equipo

Usa `continuum task start <slug> --worktree` (o `git worktree` directamente) para trabajo simultáneo. **Nunca** uses `git stash` con otros worktrees activos: la lista de stash es compartida entre worktrees del mismo repositorio. No escribas secretos, datos personales, rutas locales, prompts sensibles ni información de terceros en handoffs, tareas o métricas versionadas.

## Ver también

- [[Guía de Agentes]]
- [[Handoff y Estado]]
- [[Plantillas de Tareas]]
