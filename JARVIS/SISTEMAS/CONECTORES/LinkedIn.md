---
tipo: sistema-jarvis
sistema: CONECTORES
estado: inactivo
motivo: "LinkedIn Hiring Pro es solo para publicar UNA oferta de empleo como empresa (comprobado el 2026-12-07); no lee ni edita el perfil ni busca ofertas"
disparador: "a petición de Aaron"
alimenta: ["AARON"]
conexiones: []
color: "#3ee8ff"
tags: [jarvis, sistema]
---

# LinkedIn

Conector de LinkedIn para **mejorar el perfil de Aaron y buscar ofertas** (objetivo: Java + Angular, ver [[Perfil]]).

- **Sistema:** [[SISTEMAS|JARVIS · SISTEMAS]] › CONECTORES
- **Se activa:** a petición de Aaron
- **Estado anotado:** inactivo (conectado, pero no sirve para el objetivo)
- **Alimenta:** AARON

## Conexión
- Aparece como **«claude.ai LinkedIn Hiring Pro»** (`https://mcp.linkedin.com/mcp-hiring-pro`) en `claude mcp list`, con estado *Connected* (2026-12-07).
- **Comprobado el 2026-12-07**: el conector solo da una herramienta, `preview_job_posting` (prepara una oferta de empleo para revisarla). La publicación la hace la propia app de LinkedIn con `submit_job_posting` cuando el usuario pulsa *Agree and post*. Sirve para que una **empresa publique una oferta gratis**, nada más.
- **No sirve** para leer ni editar el perfil de Aaron, ni para buscar ofertas como candidato, ni para mensajes.
- **Alternativa** para el perfil y la búsqueda de empleo: [[Claude in Chrome]] con la sesión de Aaron abierta en LinkedIn (leer el perfil, proponer textos, buscar ofertas Java + Angular).
- Se puede desconectar en claude.ai → Ajustes → Conectores si no se va a usar.
- Acuerdo por defecto: **solo leer y proponer**. No publicar, enviar mensajes, postularse ni cambiar el perfil sin que Aaron lo apruebe.
