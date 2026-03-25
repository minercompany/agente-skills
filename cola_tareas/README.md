# 📂 Cola de Tareas por Agente

> Aquí se guardan las tareas pendientes asignadas a cada agente.

## Cómo funciona
Cuando el Orquestador asigna una tarea, crea un archivo con el código del agente:

```
AGT-FE-04.md      ← Tareas pendientes del Frontend Developer
AGT-BE-05.md      ← Tareas pendientes del Backend Developer
AGT-TST-09.md     ← Tareas pendientes de Testing/QA
```

## Formato de cada archivo
```markdown
## Tarea: [Descripción]
- Mensaje: MSG-XXXXXXXX-NNN
- Proyecto: PRJ-XXX
- Prioridad: Alta
- Plazo: YYYY-MM-DD
- Estado: Pendiente
```

## Responsable
- **Gestiona:** AGT-ORC-18 (Orquestador) + AGT-PM-03 (PM)
