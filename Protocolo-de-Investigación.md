# Protocolo de Investigación

> Fuente: [`docs/research-protocol.md`](https://github.com/mikeroguez/continuum/blob/main/docs/research-protocol.md)

**Estado:** diseño previo a la recolección de datos. No reporta resultados ni afirma que Continuum mejore el desempeño de agentes. El plan operativo reproducible está en [[Plan de Evaluación]].

## Pregunta de investigación

Cuando una tarea de software queda interrumpida y la retoma una sesión nueva, ¿un handoff estructurado y memoria de proyecto bajo demanda reducen el costo de retomar el trabajo sin empeorar su corrección?

## Diseño y condiciones

| Código | Condición | El agente sucesor puede consultar |
| --- | --- | --- |
| A | Control | Estado parcial del repositorio, código y pruebas habituales. |
| B | Guía mínima | A + instrucciones breves con comandos, límites y rutas no inferibles. |
| C | Continuum | B + índice de memoria y handoff estructurado pertinente a la tarea. |

Comparación primaria: **C vs A**. **B vs A** estima el efecto de la guía mínima; **C vs B** estima el valor adicional del handoff/memoria.

## Hipótesis

- **H1 — eficiencia de relevo**: en C, el costo del sucesor hasta completar o agotar presupuesto será menor que en A.
- **H2 — corrección**: C no tendrá una tasa de resolución materialmente menor que A.
- **H3 — mecanismo**: si C supera a A, B permite distinguir cuánto corresponde a instrucciones mínimas y cuánto a handoff/memoria.

Resultados primarios: resolución (pasa/no pasa la aceptación) y costo de relevo (tokens, eventos de herramienta, tiempo de pared).

## Tareas y estados de relevo

Cada tarea elegible debe: provenir de un repo con derecho de uso; tener versión fija de Git y pruebas de aceptación ejecutables sin datos privados; completarse dentro de presupuesto; estar clasificada antes del estudio. Se excluyen tareas con secretos, producción, datos personales o decisiones irreversibles.

## Control de variables

El manifiesto registra: tarea, commit, condición, modelo/versión, fecha, SO, presupuesto, punto de interrupción, hash de entorno. Se fija: misma tarea/árbol/pruebas por condición, mismas herramientas y límite de tiempo, mismo modelo por bloque de comparación.

## Análisis previsto

Semilla, tamaño de muestra, presupuesto y código de análisis publicados antes de recolectar. Proporciones por condición y modelo logístico para resolución; mediana e IC para tokens/tiempo. Ensayos agotados cuentan como no resueltos.

## Privacidad, consentimiento y revisión ética

Continuum no envía telemetría remota. Datos brutos locales, excluidos de Git. Toda exportación se revisa antes de salir del entorno. Participación de personas/equipos externos/repos privados requiere consentimiento explícito y aprobación institucional aplicable.

## Evidencia que motiva el diseño

- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents](https://arxiv.org/abs/2602.11988)
- [On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents](https://arxiv.org/abs/2601.20404)
- [Handoff Debt: The Rediscovery Cost When Coding Agents Take Over Interrupted Tasks](https://arxiv.org/abs/2606.02875)
- [Guía de prerregistro de OSF](https://help.osf.io/article/330-welcome-to-registrations)

## Ver también

- [[Plan de Evaluación]]
- [[Investigación 2026]]
