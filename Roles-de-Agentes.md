# Roles de Agentes

> Fuente: [`.ai/roles/`](https://github.com/mikeroguez/continuum/tree/main/.ai/roles), [`.github/PULL_REQUEST_TEMPLATE/roles.md`](https://github.com/mikeroguez/continuum/blob/main/.github/PULL_REQUEST_TEMPLATE/roles.md), ADR-009 en [[Registro de Decisiones]]

Los roles son archivos Markdown cortos en `.ai/roles/<pack>/<slug>.md` — una sesión los adopta como lente para una tarea puntual, no procesos que corren de forma concurrente ni negocian entre sí (ver ADR-003 en [[Registro de Decisiones]]: sin orquestación real entre agentes).

## Packs

- **`comun`** (activo por defecto): orquestador, gestión de proyecto, design thinking, legal, QA, accesibilidad, ISO/calidad, privacidad de datos, seguridad.
- **Packs de dominio opt-in**, declarados en `.ai/config.json` (`roles.packs`): `software`, `investigacion`, `contenido-educativo`.

## Catálogo (pack `comun` + `software`)

| Rol | Mandato |
| --- | --- |
| `orquestador` | Decide qué se trabaja a continuación y con qué rol, a partir del estado real del proyecto — no ejecuta el trabajo de los demás roles. |
| `gestion-proyecto` | Mantiene backlog, sprints y cadencia de entrega — el "cuándo" y "en qué volumen", no el "cómo técnico". |
| `design-thinking` | Facilita el proceso de empatizar → definir → idear → prototipar → testear. |
| `legal` | Revisa licencias, contratos, propiedad intelectual y términos de uso. |
| `qa` | Verifica que el entregable concreto esté bien, según el dominio. |
| `accesibilidad` | Revisa que el resultado sirva a personas con discapacidad o necesidades diversas (WCAG, UDL). |
| `iso-calidad` | Audita si el *proceso* que produjo un entregable deja evidencia suficiente para un sistema de gestión de calidad. |
| `privacidad-datos` | Revisa qué datos personales se recolectan, con qué consentimiento, cuánto se conservan y quién puede acceder. |
| `seguridad` | Revisa autenticación, manejo de secretos, validación de entradas y dependencias vulnerables. |
| `backend` | Diseña e implementa lógica de servidor, modelo de datos y contratos de API. |
| `frontend` | Implementa interfaz, estado de cliente y consumo de la API. |
| `ux-ui` | Diseña flujos, interacción e interfaz visual. |
| `ux-research` | Genera evidencia sobre necesidades y comportamiento real de usuarios. |
| `producto-jtbd` | Enmarca qué "trabajo" está tratando de resolver el usuario y por qué importa. |
| `devops-infraestructura` | Despliegue, CI/CD, contenedores e infraestructura como código. |

## Proyección por proveedor

`tools/continuum roles sync --provider <proveedor>` genera archivos derivados a partir del rol canónico — nunca se editan a mano:

| Proveedor | Ubicación generada |
| --- | --- |
| Claude Code | `.claude/agents/<slug>.md` |
| GitHub Copilot | `.github/agents/<slug>.agent.md` |
| Gemini CLI / Antigravity | `.gemini/skills/<slug>/SKILL.md` |
| Codex | `.agents/skills/<slug>/SKILL.md` |

## Cómo se usa

`--role` se agrega a `task start` y `handoff` para registrar qué experto trabajó qué tarea, igual que `--provider` registra el proveedor de IA. No hay estado paralelo ni cola de mensajes entre roles: la coordinación sigue siendo por archivos compartidos (`HANDOFF.md`, `continuum task list`).

## Ver también

- [[Colaboración con Agentes IA]]
- [[Claude Code]]
- [[Gemini]]
- [[Copilot Instructions]]
