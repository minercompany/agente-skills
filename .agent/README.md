# .agent/ — Workspace de Google Antigravity

Estructura que Antigravity carga automáticamente para este repo.

```
.agent/
├── skills/        # Los 18 agentes (cada uno con su SKILL.md)
├── workflows/     # Procesos operativos (onboarding, incidentes)
├── rules/         # Reglas de gobierno (siempre aplican)
└── .shared/       # Recursos compartidos entre skills
```

- Instrucciones permanentes y mapa general: `../AGENTS.md`
- Config de identidad para Antigravity: `../GEMINI.md`

## Formato de skills

Cada skill es un directorio con `SKILL.md` que tiene frontmatter YAML
(`name` = nombre de la carpeta, `description` ≤ 200 chars que dispara la
activación) seguido del cuerpo en Markdown. Estándar abierto Agent Skills
(compatible con Antigravity, Cursor y Claude Code).
