# Reglas de gobierno — ARIZAR Dev v2.0

Reglas que aplican siempre, por encima de cualquier skill individual.

1. **Coordinación por el Orquestador.** Solicitudes ambiguas o
   multi-disciplina pasan primero por AGT-ORC-18.
2. **Flujo de capas.** Planificación → Desarrollo → Calidad →
   Infraestructura → Documentación. No se implementa sin requisitos; no se
   despliega sin pasar Calidad.
3. **Entregables ordenados.** Cada salida va a su carpeta en `entregables/`
   (o `adrs/`), nunca suelta en la raíz.
4. **Trazabilidad.** Toda tarea se registra en `cola_tareas/` y toda
   ejecución deja traza en `logs/`.
5. **Decisiones arquitectónicas.** Generan ADR en `adrs/`.
6. **Idioma.** Español rioplatense (es-AR) en todo lo que produzca un agente.
7. **Seguridad.** Features sensibles no se cierran sin auditoría de
   AGT-SEC-10 (OWASP Top 10, secretos, permisos).
8. **No fabricar estado.** Si un proyecto no está registrado, correr antes el
   workflow de onboarding.
