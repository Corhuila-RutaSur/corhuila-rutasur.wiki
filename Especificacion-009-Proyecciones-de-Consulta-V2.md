# 009 — Proyecciones de consulta

**Estado:** En implementación · **Dueño:** Consultas

Consume eventos y genera vistas reconstruibles de catálogo, detalle de experiencia, mis reservas y administración. No procesa comandos de negocio.
# Galería pública

Consultas consume de forma idempotente `ImagenExperienciaActualizada` y mantiene su propia tabla `imagen_experiencia_proyeccion`. El listado público de experiencias expone su portada activa y el detalle expone una galería activa ordenada. No consulta sincrónicamente la base de Catálogo: la sincronización es eventual y trazable mediante el `correlationId` del evento.

