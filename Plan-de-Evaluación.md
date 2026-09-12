# Plan de Evaluación

> Fuente: [`docs/evaluation-plan.md`](https://github.com/mikeroguez/continuum/blob/main/docs/evaluation-plan.md)

Convierte el [[Protocolo de Investigación]] en una secuencia ejecutable. Es un plan **previo a datos**: ningún paso autoriza recolectar, compartir o interpretar resultados sin completar los controles de privacidad y prerregistro.

## Fase 0 — Preparación y aprobación

- Confirmar que cada repositorio y tarea puede utilizarse para investigación.
- Obtener consentimiento explícito de cualquier persona o equipo externo.
- Obtener revisión ética o institucional cuando aplique.
- Escribir el manifiesto de tareas y congelarlo en un commit.
- Prerregistrar hipótesis, presupuesto, tamaño de muestra, exclusiones y análisis antes de la fase confirmatoria.

Un manifiesto debe contener, como mínimo: `trial_id, repository_id, starting_commit, task_id, task_stratum, predecessor_model, successor_model, condition, repetition, interruption_rule, time_budget, token_budget, acceptance_command, environment_hash, randomization_seed`. `repository_id` y `task_id` deben ser pseudónimos si el repositorio no es público.

## Fase 1 — Piloto de instrumentación

No prueba eficacia. Responde: ¿la restauración de un árbol parcial produce el mismo estado en cada ensayo?, ¿el comando de aceptación distingue una solución de un fallo?, ¿la plataforma registra tokens y eventos con precisión?, ¿el punto de interrupción deja trabajo parcial útil pero no una solución completa?, ¿el exportado puede anonimizarse sin perder variables analíticas?

## Fase 2 — Construir el harness

Scripts versionados que, sin intervención manual: preparan un worktree limpio, lanzan al agente precursor, lo interrumpen y congelan el árbol, crean el handoff de Continuum para la condición C, restauran copias idénticas para A/B/C, ejecutan al sucesor, corren el comando de aceptación, y guardan un registro de ensayo anonimizable. Debe fallar de forma segura: sin comandos de producción, sin credenciales, sin envío de datos.

## Fase 3 — Esquema de datos mínimo

| Grupo | Campos permitidos |
| --- | --- |
| Identidad experimental | `trial_id`, condición, repetición, semilla, identificadores pseudónimos |
| Configuración | versión de Continuum, agente/modelo, fecha, presupuesto, hash de entorno |
| Ejecución | inicio/fin, tokens disponibles, eventos de herramienta, interrupciones, razón de término |
| Resultado | estado de pruebas de aceptación, duración, conteo de intervenciones y aclaraciones |
| Integridad | hash del árbol inicial, del estado congelado y del script de evaluación |

No guardar prompts completos, respuestas completas, código, diffs, rutas locales, cuentas, remotos, claves ni handoffs sin revisión específica.

## Fase 4 — Ejecución confirmatoria

Ejecutar el orden de ensayos desde la semilla prerregistrada; manifiesto inmutable; worktree independiente por condición; registrar fallas de infraestructura sin repetir selectivamente ensayos desfavorables.

## Fase 5 — Análisis y publicación

Tablas/figuras solo por scripts versionados; informar todos los ensayos, exclusiones y desviaciones; reportar corrección y costo juntos; distinguir exploratorio de confirmatorio; publicar solo lo que pasó revisión de licencia, privacidad y consentimiento.

## Criterios para iniciar la fase confirmatoria

No se inicia hasta cumplir todos:

- Prerregistro fechado e inmutable.
- Harness reproducible y probado en un piloto.
- Comandos de aceptación válidos para cada tarea.
- Modelo de consentimiento y anonimización revisado.
- Plan de análisis y criterios de exclusión fijados.
- Revisión humana de los materiales que podrían hacerse públicos.

## Ver también

- [[Protocolo de Investigación]]
- [[Investigación 2026]]
