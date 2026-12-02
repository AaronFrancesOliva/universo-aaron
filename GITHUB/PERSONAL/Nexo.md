---
tipo: proyecto
sistema: PERSONAL
ruta: 'C:\Users\PC\Documents\GitHubLocal\nexo'
remoto: ''
stack: [Electron, React, TypeScript, Zustand, sql.js, Three.js, Vitest, Playwright]
estado: activo
commits: 9
primer_commit: 2026-11-29
ultimo_commit: 2026-12-01
color: "#F39A3D"
tags: [github, proyecto, revisar]
conexiones:
  - {a: "jarvis-hud", tema: "three.js y el mismo vault; Nexo lee la UNED del vault"}
asignaturas:
  - {a: IIS, tema: "arquitectura por capas, pruebas unitarias y de extremo a extremo"}
  - {a: SBD, tema: "SQLite con migraciones y transacciones"}
---

# Nexo

**Gestor de vida** de escritorio sobre una **ciudad 3D**: cada módulo es un edificio. Pedido por Aaron el 2026-11-29; versión 1.0 terminada el 2026-12-01.

| Módulo | Qué hace |
|---|---|
| Inicio | Resumen del día: dinero del mes, cobros próximos, repasos y entregas de la UNED, hábitos |
| Finanzas | Movimientos, gastos fijos (mensuales o cada 4 semanas, botón «Cobrado»), reparto de la nómina, presupuestos, ahorro con objetivos, informes, importar extractos. **El mes va del día de la nómina (28) a la víspera del siguiente** |
| UNED | Carrera, Asignatura (calculadora de TRAYECTO), Repasos (escribe en las notas del vault con copia en `ARCHIVO/nexo-repasos/`), Calendario y Mi plan |
| Hábitos | Hoy (rachas) y gestionar |
| Ajustes | Copias de seguridad, día de la nómina, carpetas |

- **Sistema:** [[GITHUB|GITHUB AARON]] › PERSONAL
- **Carpeta local:** [nexo](file:///C:/Users/PC/Documents/GitHubLocal/nexo) · sin remoto (solo en el PC)
- **Instalador:** `dist\Nexo Setup 1.0.0.exe` (`npm run instalador`)
- **Datos:** `%APPDATA%\nexo\nexo.db` · **copias:** `Documentos\Nexo\Copias` (diaria automática, las 30 últimas)
- **Lee del vault:** `UNED/TRAYECTO/trayecto.db` (solo lectura), notas de tema con `proximo_repaso` y `UNED/PLANIFICACION/Calendario.md`

## Conexiones
- ⇄ [[jarvis-hud]]: three.js y el mismo vault
- ⇄ [[UNED/TRAYECTO/TRAYECTO|TRAYECTO]]: Nexo usa su base de datos y copia fielmente su cálculo de notas
