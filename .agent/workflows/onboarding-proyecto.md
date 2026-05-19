# Workflow — Onboarding de proyecto nuevo

Activar cuando se quiere dar de alta un proyecto que ARIZAR aún no gestiona.

## Pasos

1. **Registrar el proyecto** en `cola_tareas/` con: nombre, objetivo, owner,
   estado inicial.
2. **AGT-REQ-01 (Analista)** produce el SRS inicial → `entregables/srs/`.
3. **AGT-ARC-02 (Arquitecto)** define arquitectura y stack → `entregables/sad/`
   y ADRs en `adrs/`.
4. **AGT-PM-03 (Project Manager)** arma el plan y la cola de tareas →
   `entregables/planes/` y `cola_tareas/`.
5. **AGT-ORC-18 (Orquestador)** valida el flujo y habilita la capa de
   Desarrollo.

## Salida esperada

Proyecto registrado, SRS + SAD + plan creados, cola de tareas inicial cargada y
traza en `logs/`.
