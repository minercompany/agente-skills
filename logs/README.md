# 📂 Logs — Audit Trail de Acciones

> Aquí se registra cada acción ejecutada por los agentes, por día.

## Naming Convention
```
2026-03-21.md      ← Log del 21 de marzo de 2026
2026-03-22.md      ← Log del 22 de marzo de 2026
```

## Formato de cada entrada
```markdown
### [HH:MM] AGT-XX-XX — [Acción]
- **Proyecto:** PRJ-XXX
- **Mensaje origen:** MSG-XXXXXXXX-NNN
- **Acción:** [Qué se hizo]
- **Resultado:** Éxito | Fallo | Parcial
- **Archivos modificados:** [lista]
- **Siguiente paso:** [qué debe pasar después]
```

## Responsable
- **Registra:** Cada agente al finalizar su tarea
- **Revisa:** AGT-ORC-18 (Orquestador)
