# ADR-002 — Migración a microservicios, hexagonal, CQRS y eventos

**Estado:** Aceptada  
**Fecha:** 2026-10-29  
**Reemplaza:** No reemplaza V1; define la evolución desde el tag `v1`.

## Contexto

V1 concentra catálogo, reservas, pagos, operación y notificaciones en un solo despliegue y una sola base. Es adecuado como MVP, pero no permite escalar la consulta pública de experiencias sin escalar también reservas o pagos. Tampoco separa suficientemente las decisiones críticas de cupos de las integraciones asíncronas.

## Decisión

RutaSur V2 se organizará en microservicios de **Identidad, Catálogo, Reservas, Pagos, Operación, Notificaciones y Consultas**. Cada uno es dueño de su base de datos, migraciones Flyway y modelo de escritura.

Cada microservicio usa arquitectura hexagonal: adaptadores de entrada, casos de uso, dominio, puertos y adaptadores de salida. CQRS se usa selectivamente para consultas que requieren composición o escala. SNS/SQS, emulado localmente con Floci, distribuye eventos mediante outbox e inbox.

![Vista de despliegue AWS](images/despliegue-aws-v2.png)

## Razones principales

| Decisión | Razón |
| --- | --- |
| Microservicios por dominio | Permiten escalar Catálogo y Consultas sin escalar Reservas, Pagos u Operación. |
| Base por servicio | Evita acoplamiento por tablas, SQL y transacciones distribuidas. |
| Hexagonal interna | Aísla reglas de negocio de HTTP, JPA, PostgreSQL y mensajería; mejora pruebas y reemplazo de infraestructura. |
| CQRS selectivo | Optimiza lectura sin usar datos eventualmente consistentes para reservar cupos. |
| Eventos con outbox/inbox | Desacopla consumidores y tolera entregas repetidas o fallos temporales. |

## Invariantes

- Reservas es el único dueño de cupos, bloqueos temporales y confirmación de reservas.
- El bloqueo usa una transacción local ACID y bloqueo pesimista; no existe sobreventa por una proyección CQRS.
- No hay llaves foráneas, consultas SQL ni transacciones entre bases de servicios distintos.
- El Gateway enruta y protege el borde; no contiene reglas de negocio ni accede a bases.
- Los eventos se versionan e incluyen `correlacionId` para trazabilidad distribuida.
- Cada cambio local se confirma con ACID; una Saga coreografiada por eventos coordina solo procesos que cruzan servicios.

## Saga y ACID

La reserva y pago es una Saga: Reservas bloquea cupos, Pagos decide el cobro y un `PagoAprobado` confirma la reserva. Si el pago se rechaza o el bloqueo vence, Reservas libera sus cupos como compensación. Cada paso conserva una transacción ACID local; no existe una transacción distribuida entre bases.

## Costos aceptados

Se aceptan mayor complejidad operativa, consistencia eventual en pantallas de consulta, datos duplicados como snapshots o proyecciones, y la necesidad de observabilidad e idempotencia. Son costos deliberados para obtener independencia de despliegue y escalamiento por dominio.

La versión fuente completa de este ADR está en `docs/adr/002-migracion-a-microservicios-v2.md` del repositorio principal.
