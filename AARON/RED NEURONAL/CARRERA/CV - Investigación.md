---
tags: [red-neuronal, carrera, cv]
creado: 2026-12-07
---

# CV · investigación (ATS, skills y herramientas)

Investigación del 2026-12-07 para el CV de Aaron. Las fuentes son sobre todo blogs de empresas que venden CVs: tomar las cifras con cautela.

## Cómo filtran los ATS (2026)
- Los más comunes: Workday, SAP SuccessFactors, Oracle, iCIMS, Greenhouse, Workable. En España también aparecen portales con formulario propio (InfoJobs, LinkedIn Easy Apply). No encontré datos fiables sobre cómo filtran Teamtailor, Personio o Factorial.
- El filtro no es solo de palabras clave: los ATS nuevos usan modelos de lenguaje que comparan el CV entero con la oferta y lo puntúan (Workday ordena candidatos por niveles). Las **preguntas eliminatorias** del formulario pesan mucho.
- **Lectura del CV (parsing)**: el riesgo real es que el sistema lea mal un CV bonito. Las dos columnas, tablas, iconos y texto dentro de imágenes son la causa más citada. En pruebas con Workday, la mayoría de plantillas de Canva se leyeron mal; las «simples» de una columna mucho mejor.
- Ningún ATS grande detecta texto escrito con IA, pero sí se compara con LinkedIn: **el CV y el perfil deben coincidir** (fechas, puestos).
- Recruiting con IA es «alto riesgo» en la Ley de IA de la UE (no verificado en detalle).

## Reglas para el CV de Aaron
1. **Dos versiones**: una **ATS** (una columna, texto real, sin tablas ni iconos, PDF de texto o DOCX) para portales; y una **visual** (Canva) para enviar en mano o por correo.
2. Una página (perfil junior con 1 año de experiencia).
3. Stack en Aptitudes **y** dentro de las viñetas de experiencia. Mismo vocabulario que las ofertas (Java, Spring Boot, Angular, API REST, SQL, Docker).
4. Mismos datos que [[LinkedIn - Perfil propuesto]].
5. En España la foto es habitual pero no obligatoria; en la versión ATS no aporta.
6. Nada inventado: sin cifras que Aaron no haya confirmado.

## Skills y herramientas (comprobado en GitHub el 2026-12-07)
| Herramienta | Qué hace | ★ | Comentario |
|---|---|---|---|
| [RenderCV](https://github.com/rendercv/rendercv) | CV en PDF desde un YAML, temas ATS de una columna | 18k | Motor más sólido para la versión ATS |
| [Paramchoudhary/ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills) | 20 skills (ATS optimizer, ofertas, entrevistas, carta) | 3,5k | Usar piezas sueltas; `resume-quantifier` estima cifras (no) |
| [varunr89/resume-tailoring-skill](https://github.com/varunr89/resume-tailoring-skill) | Adapta el CV a cada oferta; MD, DOCX, PDF | 930 | Buen método de adaptación |
| [dabydat/resume-builder-skill](https://github.com/dabydat/resume-builder-skill) | Normas de Harvard y r/EngineeringResumes | 142 | Buen criterio para CV técnico |
| [amanattar/resume-tailoring-skill](https://github.com/amanattar/resume-tailoring-skill) | Adapta con datos reales y puntúa encaje | 137 | Énfasis en no inventar |
| [yanliudesign/resume-builder-skill](https://github.com/yanliudesign/resume-builder-skill) | 11 plantillas HTML, importa de LinkedIn | 55 | Versión visual alternativa a Canva |
| [NoahMustafa/claude-ats-cv-skill](https://github.com/NoahMustafa/claude-ats-cv-skill) | CV LaTeX de una columna | 28 | Pequeño |
| Reactive Resume (MCP oficial) | Editor de CV open source con MCP | — | Opción si se quiere editor web |
| Canva (conector ya instalado) | Diseño visual | — | Solo para la versión visual |

Todas en inglés y orientadas a EE. UU. Ninguna es de Anthropic.

Ver también: [[LinkedIn - Buenas prácticas]].

## Estado (2026-12-07, en pausa por decisión de Aaron)
- ✅ Versión ATS hecha con la skill `cv-programador`: PDF en `Documents/CV/rendercv_output/` (fuera del vault, que es público).
- ⏸️ Pendiente: correo y teléfono del CV, nivel de inglés, una línea por cada etapa de prácticas.
- ⏸️ Versión visual en Canva: falló por cuota de generación agotada; reintentar cuando Aaron lo pida.
