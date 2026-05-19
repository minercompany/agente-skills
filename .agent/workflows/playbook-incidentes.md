# Playbook — Incidente en producción

Activar ante una emergencia en producción. Prioridad: contener primero,
analizar después.

## Pasos

1. **AGT-ORC-18 (Orquestador)** declara el incidente y registra en `logs/`
   con timestamp y severidad.
2. **AGT-MON-14 (Monitoreo)** aporta métricas, alertas y alcance del impacto.
3. **AGT-DEV-13 (DevOps)** aplica contención: rollback, feature flag o
   mitigación.
4. **AGT-BAK-15 (Backup/Recovery)** interviene si hay pérdida o corrupción de
   datos (restore controlado).
5. **AGT-SEC-10 (Seguridad)** interviene si el incidente tiene origen o
   impacto de seguridad.
6. Estabilizado el sistema, **AGT-COM-17 (Comunicación)** emite el reporte a
   stakeholders → `entregables/reportes/`.
7. **Post-mortem**: AGT-ARC-02 + AGT-ORC-18 documentan causa raíz y acciones,
   generando ADR si hay cambio arquitectónico.

## Regla de oro

Contención antes que diagnóstico profundo. Toda acción queda trazada en
`logs/`.
