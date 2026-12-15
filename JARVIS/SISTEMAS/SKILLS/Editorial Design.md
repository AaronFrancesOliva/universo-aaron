---
tipo: sistema-jarvis
sistema: SKILLS
estado: ok
motivo: "artifact-design y artifact-diagramming instalados"
disparador: "a petición"
alimenta: [UNED, AARON]
conexiones:
  - {a: "Document Engineering", tema: "maqueta lo generado"}
  - {a: "Data Analytics", tema: "gráficos coherentes"}
color: "#ff6bd6"
tags: [jarvis, sistema, skills]
---

# Editorial Design

Maquetación, jerarquía visual, diagramas, portadas y presentaciones. #revisar

- **Sistema:** [[SISTEMAS|JARVIS · SISTEMAS]] › SKILLS · centro: [[SKILLS PLANET]]
- **Catálogo:** [[Catálogo maestro]] (fase 1, 2026-11-26)

| Skill | Estado | Fuente |
|---|---|---|
| `artifact-design` / `artifact-diagramming` | instaladas | Claude Code |
| `diseno-interfaz-pro` | creada (2026-11-29) | propia: resume `frontend-design` de anthropics/skills + Bringhurst + práctica de maquetación |
| `escena-3d-web` | creada (2026-11-29) | propia: manual y ejemplos de three.js |
| `accesibilidad-wcag22` | creada (2026-11-29) · también en [[Quality Assurance]] | propia: W3C WAI (WCAG 2.2), WebAIM |
| `app-finanzas-personales` | creada (2026-11-29) | propia: patrones de apps de gastos publicadas |
| `impeccable` (solo guías) | instalada (2026-12-15) | pbakaus/impeccable: dirección de arte, tipografía, composición y crítica |
| `emil-design-eng` y 18 más de Emil Kowalski | instaladas (2026-12-15) | emilkowalski/skills: animación y microdetalles |
| `web-design-guidelines` | instalada (2026-12-15) | vercel-labs/agent-skills: revisión final de interfaz |
| taste-skill | descartada (2026-12-15) | Leonxlnx: webs de empresa y hook al acabar cada respuesta |
| theme-factory | descartada (B) | anthropics/skills |
| canvas-design | descartada (C) | anthropics/skills |
| brand-guidelines | descartada (D) | anthropics/skills |

## Arquitectura
- **Capa:** 4 · Producción
- **Skill líder:** `artifact-design`
- **Entrega a:** Document Engineering
- Detalle y reglas de elección: [[Arquitectura (fase 4)]]

## Conexiones
- ⇄ [[Document Engineering]]: maqueta lo generado
- ⇄ [[Data Analytics]]: gráficos coherentes
