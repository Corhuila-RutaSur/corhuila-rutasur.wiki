# Decisiones de arquitectura

Las decisiones arquitectónicas se registran como ADR (Architecture Decision Record) en `docs/adr/` dentro del repositorio principal.

| ADR | Decisión | Estado |
| --- | --- | --- |
| ADR-001 | Usar arquitectura por capas en la V1. | Aceptada |
| [ADR-002](ADR-002-Migracion-a-Microservicios) | Migrar a microservicios con hexagonal interna, CQRS selectivo y eventos. | Aceptada |
| [ADR-003](ADR-003-Pago-Explicito-Posterior-a-Reserva) | El pago es una acción explícita posterior a crear la reserva. | Aceptada |
| [ADR-004](ADR-004-Plataforma-AWS-Objetivo) | AWS objetivo con Fargate, Aurora, SNS/SQS/DLQ, S3, Secrets Manager y CloudWatch. | Aceptada |

## ADR-001: arquitectura por capas

La V1 emplea `controller → service → repository → PostgreSQL`. La arquitectura hexagonal queda como alternativa de evolución, no como requisito inicial.

La decisión busca mantener el proyecto comprensible y acorde con el alcance de la primera entrega, sin perder la posibilidad de evolucionar si el dominio lo justifica.
