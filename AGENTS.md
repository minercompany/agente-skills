# AGENTS.md — ARIZAR Dev v2.0

> Instrucciones permanentes para cualquier agente que trabaje en este workspace.
> Formato cross-tool: lo leen Google Antigravity, Cursor y Claude Code antes de empezar.

## Qué es este repositorio

**ARIZAR Dev v2.0** es un sistema multi-agente de desarrollo: 18 agentes
especializados organizados en 6 capas. Este repo NO es una aplicación; es el
"cerebro" operativo que define cómo los agentes planifican, construyen,
verifican y documentan proyectos de software.

## Idioma

- **Todo en español (es-AR).** Respuestas, comentarios de commit, documentación
  y entregables se escriben en español rioplatense, salvo identificadores de
  código que sigan la convención del proyecto destino.

## Los 18 agentes (skills)

Cada agente vive como un skill en `.agent/skills/<NN-slug>/SKILL.md`. El agente
se "activa" cuando la tarea coincide con su `description`.

| # | Agente | Código | Capa |
|---|--------|--------|------|
| 01 | Analista de Requisitos | AGT-REQ-01 | 1 Planificación |
| 02 | Arquitecto de Software | AGT-ARC-02 | 1 Planificación |
| 03 | Project Manager | AGT-PM-03 | 1 Planificación |
| 04 | Frontend Developer | AGT-FE-04 | 2 Desarrollo |
| 05 | Backend Developer | AGT-BE-05 | 2 Desarrollo |
| 06 | Base de Datos | AGT-DB-06 | 2 Desarrollo |
| 07 | Integraciones | AGT-INT-07 | 2 Desarrollo |
| 08 | Mobile/PWA | AGT-MOB-08 | 2 Desarrollo |
| 09 | Testing/QA | AGT-TST-09 | 3 Calidad |
| 10 | Seguridad | AGT-SEC-10 | 3 Calidad |
| 11 | Code Reviewer | AGT-REV-11 | 3 Calidad |
| 12 | Accesibilidad | AGT-ACC-12 | 3 Calidad |
| 13 | DevOps | AGT-DEV-13 | 4 Infraestructura |
| 14 | Monitoreo | AGT-MON-14 | 4 Infraestructura |
| 15 | Backup/Recovery | AGT-BAK-15 | 4 Infraestructura |
| 16 | Documentador | AGT-DOC-16 | 5 Documentación |
| 17 | Comunicación | AGT-COM-17 | 5 Documentación |
| 18 | Orquestador | AGT-ORC-18 | 6 Gobierno |

## Reglas de gobierno (siempre aplican)

1. **El Orquestador (AGT-ORC-18) coordina.** Ante una solicitud ambigua o
   multi-disciplina, primero se activa el Orquestador para descomponer y
   delegar.
2. **Respetar el flujo de capas.** Planificación → Desarrollo → Calidad →
   Infraestructura → Documentación. No se implementa sin requisitos; no se
   despliega sin pasar Calidad.
3. **Todo entregable se guarda en `entregables/`** en la subcarpeta que
   corresponde (ver tabla de rutas abajo). Nada de entregables sueltos en la
   raíz.
4. **Toda tarea se registra en `cola_tareas/`** antes de ejecutarse.
5. **Toda decisión arquitectónica relevante genera un ADR** en `adrs/`.
6. **Toda ejecución deja traza en `logs/`.**
7. No inventar estado de proyectos: si un proyecto no está registrado, primero
   correr el workflow de onboarding.

## Rutas de entregables

| Entregable | Carpeta |
|------------|---------|
| Requisitos (SRS) | `entregables/srs/` |
| Arquitectura (SAD) | `entregables/sad/` |
| Planes / sprints | `entregables/planes/` |
| Reportes de estado | `entregables/reportes/` |
| Code reviews | `entregables/reviews/` |
| Auditorías de seguridad | `entregables/auditorias/` |
| Bugs | `entregables/bugs/` |
| Decisiones arquitectónicas | `adrs/` |
| Cola de trabajo | `cola_tareas/` |
| Logs de ejecución | `logs/` |

## Cómo invocar un agente

```
@Agente 05 Backend — Crear endpoint para listar artículos — Proyecto: miproyecto
@Agente 18 — Quiero agregar un sistema de comentarios
@Agente 18 — ¿Cómo van todos los proyectos?
```

## Workflows operativos

- Alta de proyecto nuevo → `.agent/workflows/onboarding-proyecto.md`
- Emergencia en producción → `.agent/workflows/playbook-incidentes.md`

## Convenciones de código y commits

- Commits descriptivos en español, imperativo, foco en el "por qué".
- No agregar dependencias ni refactors fuera del alcance de la tarea.
- No introducir vulnerabilidades (OWASP Top 10). El agente de Seguridad
  (AGT-SEC-10) audita antes de cerrar features sensibles.
