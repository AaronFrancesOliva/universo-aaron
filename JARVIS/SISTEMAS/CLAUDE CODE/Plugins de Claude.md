---
tipo: sistema-jarvis
sistema: CLAUDE CODE
estado: ok
motivo: "12 plugins de claude.ai instalados el 2026-12-09; sus conectores de terceros están sin autenticar"
disparador: "a petición"
alimenta: [UNED, GITHUB, AARON]
conexiones:
  - {a: "Claude Code", tema: "amplían las capacidades del agente"}
  - {a: "SKILLS PLANET", tema: "cada plugin trae skills"}
color: "#ff9a6b"
tags: [jarvis, sistema]
---

# Plugins de Claude

Plugins instalados desde claude.ai que se sincronizan solos con Claude Code (`~/.claude/plugins/synced`). Inventario del 2026-12-14; la guía de uso está en [[Herramientas de Claude]].

| Plugin | Versión | Uso principal |
|---|---|---|
| humanizer | 3.1.0 | Quitar el tono de IA a los textos |
| frontend-design | 1.1.1 | Diseño de interfaces |
| feature-dev | 1.0.1 | Desarrollar funciones con agentes (explorar, diseñar, revisar) |
| skill-creator | — | Crear y medir skills |
| design | 1.2.0 | Crítica, accesibilidad, textos de interfaz |
| engineering | 1.2.0 | Revisión de código, depuración, arquitectura, pruebas |
| data | 1.1.0 | SQL, análisis, gráficos |
| productivity | 1.3.1 | Tareas y memoria (no se usa: manda el sistema del vault) |
| product-management | 1.2.0 | Especificaciones y hojas de ruta |
| marketing | 1.2.0 | Contenido y SEO |
| legal | 1.3.0 | Revisión de contratos |
| sales | 2.1.0 | Ventas con CRM (casi no aplica) |

> [!warning] Conectores sin autenticar
> Los plugins traen conectores de terceros (Slack, Notion, Linear, Salesforce, Amplitude, Ahrefs…) que están **sin autenticar**. Asana falla (no admite registro dinámico de clientes) y Definite no responde. No hace falta conectarlos salvo que Aaron los vaya a usar.
