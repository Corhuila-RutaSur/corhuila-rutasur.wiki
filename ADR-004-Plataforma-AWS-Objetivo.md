# ADR-004 — Plataforma objetivo AWS para RutaSur V2

- **Estado:** Aceptada
- **Fecha:** 2026-10-31

## Decisión

RutaSur V2 tendrá como destino de producción AWS:

- CloudFront y API Gateway como borde HTTPS.
- ECR y ECS Fargate para ejecutar y escalar cada microservicio de forma independiente.
- Aurora PostgreSQL privado por servicio: writer para comandos ACID y readers para consultas que admiten consistencia eventual.
- SNS, SQS por consumidor y DLQ para eventos, reintentos y fallas agotadas.
- S3 para imágenes, con Catálogo como dueño de sus metadatos.
- Secrets Manager, IAM de mínimo privilegio y CloudWatch para seguridad y operación.

Floci se usa solo en local para emular SNS/SQS/DLQ. PostgreSQL local no se mueve a Docker por la configuración actual del equipo.

## Consecuencias

Los servicios pueden escalar de acuerdo con su carga: Catálogo y Consultas no obligan a crecer Reservas o Pagos. Las transacciones son ACID dentro del Aurora del servicio dueño; entre servicios se usan outbox, eventos idempotentes, proyecciones CQRS y Saga de compensación cuando aplica. No se comparten tablas ni se realizan transacciones SQL distribuidas.

El flujo funcional no cambia: crear una reserva deja estado `PENDIENTE`; el pago es siempre una acción explícita posterior.

Consulta la explicación completa y el C4 en [Arquitectura V2](Arquitectura-V2-Microservicios).
