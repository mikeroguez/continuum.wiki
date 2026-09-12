# Roadmap de Métricas UX

> Fuente: [`docs/ux-metrics-roadmap.md`](https://github.com/mikeroguez/continuum/blob/main/docs/ux-metrics-roadmap.md)

## Premisa

Continuum no debe depender de que el desarrollador recuerde un ritual. Su UX debe convertir trabajos frecuentes en comandos idempotentes que detectan el estado actual, reparan lo seguro y explican lo que requiere decisión humana. El foco diferencial es reducir costo de contexto.

## Contraste con evidencia

| Evidencia | Implicación | Ajuste al plan |
|---|---|---|
| Heurísticas de Nielsen (visibilidad, prevención de errores, reconocimiento sobre recuerdo) | `status`, `context`, `doctor --fix` atacan problemas correctos | Todo comando nuevo muestra estado, impacto y siguiente acción |
| SPACE (productividad multidimensional) | Tokens solos no prueban mejora | Medir tokens + continuidad + fricción + calidad + coordinación |
| DevEx (feedback loops, carga cognitiva) | Reducir carga cognitiva sin interrumpir flujo | Preferir medición pasiva desde git/archivos/hooks |
| DORA (métricas como guardrails, no metas) | Umbrales rígidos generan Goodhart | Usar umbrales como guardrails, capturar excepciones justificadas |
| [[Investigación 2026]] (contenido inferible aumenta costo) | `context` no debe premiar archivos cortos sino info no inferible | Clasificación: obligatorio / recomendado / bajo demanda / evitar |

## Brechas y mitigación de baja fricción

1. **Ceremonia excesiva** → medir solo lo que ya existe en git/archivos; eventos desde comandos ya ejecutados; input humano opcional.
2. **Tokens bajos ≠ mejor resultado** → medir tokens junto con validación y rework.
3. **Falta línea base** → mover `metrics snapshot` al Sprint 0.
4. **Medición afecta comportamiento** → declarar que las métricas mejoran el sistema, no evalúan personas.
5. **`doctor --fix` erosiona control** → `--dry-run` por defecto para fixes de memoria/config.
6. **Mezclar investigación con uso diario** → tres niveles: automático, opcional, investigación.
7. **Automatizar cuando hacía falta preguntar** → política de preguntas mínimas (ver abajo).

## Política de preguntas de la IA

**Preguntar siempre**: acción modifica datos remotos/publica releases/fuerza ramas; ambigüedad de alcance; afecta privacidad/telemetría; conflicto entre instrucciones versionadas; falta info no inferible.

**No preguntar por defecto**: el repo da respuesta clara; acción local reversible por git e idempotente; decisión de bajo riesgo con convención existente.

## Comandos propuestos

`continuum status`, `continuum context`, `continuum tokens`, `continuum doctor --fix`, `continuum session start/end`, `continuum sync`, `continuum release <version>`, `continuum metrics`.

## Niveles de medición

| Nivel | Ejemplos | Fricción | Uso |
|---|---|---|---|
| Automático | tokens estimados, edad de handoff, tareas abiertas | cero preguntas | uso diario |
| Opcional | "¿fue fácil retomar la sesión? sí/no" | una pregunta al cierre, omitible | mejora continua |
| Investigación | entrevista, diario de trabajo, encuesta DevEx | requiere consentimiento explícito | publicación científica |

## Métricas norte

- Tokens de arranque: menor a 3k.
- `estado-dev.md`: menor o igual a 80 líneas.
- Handoff normal: menor a 400 tokens.
- Tema individual: menor o igual a 300 líneas.
- Tiempo hasta siguiente acción clara: menor a 60 segundos.

## Ver también

- [[Sprints de Métricas UX]]
- [[Investigación 2026]]
- [[Protocolo de Investigación]]
