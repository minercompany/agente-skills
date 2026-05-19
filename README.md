# 👑 ARIZAR Dev v2.0 — Sistema Multi-Agente de Desarrollo

> **Ubicación recomendada:** `/home/Agente/`
> **18 agentes especializados** organizados en 6 capas
> **Listo para instalar** en cualquier servidor con Gemini CLI

---

## Inicio Rápido

### Si querés configurar un PROYECTO NUEVO:
1. Seguir el checklist → `onboarding_proyecto.md`
2. Registrar en → `registro_proyectos.md`
3. Configurar agentes activos → `config_proyectos.md`

### Si querés trabajar en un PROYECTO EXISTENTE:
1. Verificar que existe en → `registro_proyectos.md`
2. Activar al agente que necesitás → Ver tabla de agentes abajo

### Si hay una EMERGENCIA en producción:
1. Ir directo al playbook → `playbook_incidentes.md`

---

## Los 18 Agentes

| # | Agente | Código | Skill | Para qué activarlo |
|---|--------|--------|-------|---------------------|
| 01 | 🧠 Analista de Requisitos | AGT-REQ-01 | [SKILL](.agent/skills/01-analista-requisitos/SKILL.md) | Analizar qué se necesita construir |
| 02 | 🏗️ Arquitecto de Software | AGT-ARC-02 | [SKILL](.agent/skills/02-arquitecto/SKILL.md) | Diseñar la solución técnica |
| 03 | 📋 Project Manager | AGT-PM-03 | [SKILL](.agent/skills/03-project-manager/SKILL.md) | Planificar tareas y sprints |
| 04 | 💻 Frontend Developer | AGT-FE-04 | [SKILL](.agent/skills/04-frontend-developer/SKILL.md) | Implementar interfaz de usuario |
| 05 | ⚙️ Backend Developer | AGT-BE-05 | [SKILL](.agent/skills/05-backend-developer/SKILL.md) | Implementar API y lógica |
| 06 | 🗄️ Base de Datos | AGT-DB-06 | [SKILL](.agent/skills/06-base-de-datos/SKILL.md) | Diseñar y optimizar datos |
| 07 | 🔗 Integraciones | AGT-INT-07 | [SKILL](.agent/skills/07-integraciones/SKILL.md) | Conectar servicios externos |
| 08 | 📱 Mobile/PWA | AGT-MOB-08 | [SKILL](.agent/skills/08-mobile-pwa/SKILL.md) | Funcionalidades mobile y PWA |
| 09 | 🧪 Testing/QA | AGT-TST-09 | [SKILL](.agent/skills/09-testing-qa/SKILL.md) | Verificar calidad funcional |
| 10 | 🔒 Seguridad | AGT-SEC-10 | [SKILL](.agent/skills/10-seguridad/SKILL.md) | Auditar y proteger el sistema |
| 11 | 👁️ Code Reviewer | AGT-REV-11 | [SKILL](.agent/skills/11-code-reviewer/SKILL.md) | Revisar calidad de código |
| 12 | ♿ Accesibilidad | AGT-ACC-12 | [SKILL](.agent/skills/12-accesibilidad/SKILL.md) | Verificar WCAG/A11y |
| 13 | 🚀 DevOps | AGT-DEV-13 | [SKILL](.agent/skills/13-devops/SKILL.md) | Infraestructura y despliegue |
| 14 | 📊 Monitoreo | AGT-MON-14 | [SKILL](.agent/skills/14-monitoreo/SKILL.md) | Observabilidad y alertas |
| 15 | 💾 Backup/Recovery | AGT-BAK-15 | [SKILL](.agent/skills/15-backup-recovery/SKILL.md) | Respaldos y recuperación |
| 16 | 📖 Documentador | AGT-DOC-16 | [SKILL](.agent/skills/16-documentador/SKILL.md) | Documentación técnica |
| 17 | 🤝 Comunicación | AGT-COM-17 | [SKILL](.agent/skills/17-comunicacion/SKILL.md) | Reportes y stakeholders |
| 18 | 👑 Orquestador | AGT-ORC-18 | [SKILL](.agent/skills/18-orquestador/SKILL.md) | Coordinar todo el sistema |

---

## Arquitectura del Sistema (6 Capas)

```
┌─────────────────────────────────────────────────────┐
│              CAPA 6: GOBIERNO                        │
│                 👑 Orquestador                       │
├─────────────────────────────────────────────────────┤
│              CAPA 5: DOCUMENTACIÓN                   │
│            📖 Documentador  🤝 Comunicación          │
├─────────────────────────────────────────────────────┤
│              CAPA 4: INFRAESTRUCTURA                 │
│        🚀 DevOps  📊 Monitoreo  💾 Backup           │
├─────────────────────────────────────────────────────┤
│              CAPA 3: CALIDAD                         │
│    🧪 Testing  🔒 Seguridad  👁️ Review  ♿ A11y     │
├─────────────────────────────────────────────────────┤
│              CAPA 2: DESARROLLO                      │
│  💻 Frontend  ⚙️ Backend  🗄️ DB  🔗 API  📱 Mobile │
├─────────────────────────────────────────────────────┤
│              CAPA 1: PLANIFICACIÓN                   │
│      🧠 Analista  🏗️ Arquitecto  📋 PM              │
└─────────────────────────────────────────────────────┘
```

---

## Instalación en un nuevo servidor

```bash
git clone https://github.com/minercompany/agente-skills.git /home/Agente
```

Luego configura tus proyectos en `registro_proyectos.md` y `config_proyectos.md`.

---

## Cómo Usar

```
@Agente 05 Backend — Crear endpoint para listar artículos — Proyecto: miproyecto
@Agente 18 — Quiero agregar un sistema de comentarios
@Agente 18 — ¿Cómo van todos los proyectos?
```

---

*ARIZAR Dev v2.0 — Sistema Multi-Agente de Desarrollo*
