---
tags: [red-neuronal, herramientas]
actualizado: 2026-12-15
---

# Herramientas de Claude (plugins, conectores y skills)

Inventario de lo que tengo instalado y **cuándo usar cada cosa**. Hecho el 2026-12-14 a petición de Aaron («tenlos en cuenta para futuras peticiones»). Lo comprobé en `~/.claude/plugins/synced`, `~/.claude/skills` y en los conectores de la sesión. Las fichas de salud están en [[SISTEMAS|JARVIS · SISTEMAS]] ([[Plugins de Claude]] y la carpeta CONECTORES).

## Plugins (instalados desde claude.ai el 2026-12-09, se sincronizan solos)
| Plugin | Versión | Para qué me sirve con Aaron |
|---|---|---|
| **humanizer** | 3.1.0 | Quitar el tono de IA a textos: CV, LinkedIn, correos, memorias de PEC. Va con [[Human Writing]] |
| **frontend-design** | 1.1.1 | Interfaces con personalidad: HUD de JARVIS, Nexo, TRAYECTO, portafolio |
| **feature-dev** | 1.0.1 | Funciones grandes en sus proyectos (jarvis-hud, Nexo): agentes que exploran, diseñan y revisan el código |
| **skill-creator** | — | Crear y mejorar skills propias (SKILLS PLANET, fases 8-9) |
| **design** | 1.2.0 | Crítica de diseño, accesibilidad, textos de interfaz, sistema de diseño |
| **engineering** | 1.2.0 | Revisión de código, depuración, ADR, plan de pruebas, deuda técnica, documentación |
| **data** | 1.1.0 | SQL, análisis y gráficos (finanzas de Nexo, notas de TRAYECTO) |
| **productivity** | 1.3.1 | Tareas y memoria de trabajo. **No usar su TASKS.md**: el sistema de tareas es el del vault ([[Proyectos activos]], nota diaria) |
| **product-management** | 1.2.0 | Especificaciones y hojas de ruta (útil para planificar fases de Nexo o jarvis-hud) |
| **marketing** | 1.2.0 | Contenido y SEO (portafolio, LinkedIn) |
| **legal** | 1.3.0 | Revisión de contratos y NDA. Útil si le llega un contrato de trabajo; **no es asesoría legal** |
| **sales** | 2.1.0 | Pensado para comerciales con CRM; casi no aplica a Aaron |

Los conectores que traen estos plugins (Slack, Notion, Linear, Salesforce, HubSpot, Amplitude, etc.) están **sin autenticar**: no los uso salvo que Aaron los conecte. Asana y Definite fallan al conectar.

## Conectores de claude.ai
| Conector | Estado (2026-12-14) | Uso |
|---|---|---|
| Gmail | ok | Correo de la UNED (solo lectura en la rutina) |
| Google Calendar | ok | Agenda, tutorías, PEC, trabajo y vacaciones |
| Google Drive · Docs · Sheets | ok | Archivos de Aaron; Docs y Sheets para editar documentos y hojas de Google |
| Claude Docs | ok | Documentos vivos de claude.ai, para cuando Aaron pida «un documento» |
| Claude Artifacts | ok | Páginas publicadas (privadas al principio): paneles, informes, prototipos |
| Claude in Chrome | ok | Navegar con la sesión de Aaron. **Ágora UNED**: notas en `agora.uned.es/grade/report/overview/index.php` (el JavaScript en la página está bloqueado; leer con `get_page_text`) |
| Canva · Figma | ok | Diseños, presentaciones, diagramas |
| Supabase · Vercel | ok | Bases de datos y despliegues web, si algún proyecto los necesita |
| LinkedIn Hiring Pro | inactivo | Solo sirve para publicar ofertas como empresa (ver [[LinkedIn]]) |

## Skills
- **Mías** (en `~/.claude/skills/`): `revision-documental`, `cv-programador`, `recursive-research`, `doc-coauthoring`, `brainstorming`, `verification-before-completion`, `writing-skills`, `diseno-interfaz-pro`, `accesibilidad-wcag22`, `escena-3d-web`, `app-finanzas-personales`.
- **De diseño web, de terceros** (2026-12-15, en `~/.claude/skills/`, solo texto): `impeccable` (dirección de arte y crítica; sin motor ni hooks), `emil-design-eng` y 18 más de Emil Kowalski (animación y pulido), `web-design-guidelines` de Vercel (revisión final). Orden en una web: `brainstorming` → `impeccable` (new-work) → construir → `emil-design-eng`/`review-animations` → `web-design-guidelines` + `accesibilidad-wcag22`.
- **De Anthropic** (sincronizadas desde claude.ai): `docx`, `pdf`, `pptx`, `xlsx`, `docs`, `deep-research`, `google-workspace`, `chrome-browser`, `built-in-browser`, `computer-use`, `morning`, `import-memory`, `skill-creator`.

## Reglas de elección
- **Entregas de la UNED** (memoria de PEC, informe): `revision-documental` antes de entregar. `humanizer` solo si Aaron pide naturalidad, y nunca para cambiar el contenido técnico.
- **Documento de Word o PDF**: `docx` o `pdf`. «Un documento» sin formato: Claude Docs.
- **Código de sus proyectos**: `feature-dev` para funciones nuevas; `engineering:code-review`/`debug` para revisar o arreglar; `frontend-design` + `diseno-interfaz-pro` para interfaces.
- **Investigar**: `deep-research` o `recursive-research`.
- **Tareas y memoria**: siempre las del vault, no las de `productivity`.
