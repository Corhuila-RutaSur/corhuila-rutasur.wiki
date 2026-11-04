# Arquitectura V2 — C4 de despliegue y contenedores AWS

Esta es la vista C4 de contenedores con despliegue objetivo en AWS. No describe una secuencia de negocio: muestra entrada, red, balanceo, cómputo, datos, mensajería y operación. La ejecución actual sigue siendo local; AWS define el diseño empresarial de la V2.

![Vista de despliegue AWS de RutaSur V2](images/despliegue-aws-v2.svg)

[Abrir diagrama editable en Draw.io](images/despliegue-aws-v2.drawio)

El SVG usa los iconos oficiales de AWS. Los flujos, las secuencias y los eventos tienen diagramas separados.

## Recorrido estructural

1. Route 53 resuelve el dominio y CloudFront sirve Angular desde S3.
2. Las solicitudes `/api` viajan de CloudFront a API Gateway.
3. API Gateway usa VPC Link para llegar al Application Load Balancer en la VPC.
4. El ALB enruta a la tarea ECS Fargate del microservicio dueño.
5. Cada servicio usa Aurora PostgreSQL privado: writer para comandos ACID y readers/proyecciones CQRS para lecturas escalables.
6. SNS, SQS por consumidor y DLQ transportan eventos. S3 conserva imágenes; Secrets Manager, IAM y CloudWatch dan soporte operativo.

## Lectura arquitectónica

| Elemento | Responsabilidad |
| --- | --- |
| Angular web | Cliente para turistas, administradores y operadores. Solo consume el borde HTTPS. |
| Route 53 + CloudFront + S3 | Resolución de dominio y distribución del frontend Angular estático. |
| API Gateway + VPC Link + ALB | Frontera HTTP, acceso privado y balanceo hacia tareas saludables. |
| ECS Fargate | Ejecuta y escala los microservicios de forma independiente. |
| Aurora PostgreSQL | Base privada por servicio, con endpoint writer para comandos ACID y readers para consultas que toleran réplica. |
| SNS + SQS + DLQ | Tópico por familia de eventos, cola por consumidor y aislamiento de fallas agotadas. |
| S3 | Almacenamiento de imágenes; Catálogo conserva los metadatos y controla la ruta. |
| Secrets Manager, IAM y CloudWatch | Secretos, permisos mínimos, logs correlacionados, métricas y alarmas. |

## Aplicación de patrones

### Microservicios

Los límites corresponden a capacidades del negocio: Identidad, Catálogo, Reservas, Pagos, Operación, Notificaciones y Consultas. Esto permite escalar el catálogo público de forma independiente de los comandos críticos.

### Arquitectura hexagonal

Dentro de cada servicio, los controladores REST, consumidores SQS, repositorios JPA y clientes externos son adaptadores. Los casos de uso y entidades del dominio dependen de puertos, no de frameworks.

### CQRS

`Consultas CQRS` mantiene proyecciones optimizadas para catálogo, paneles y "mis reservas". Las vistas se leen desde sus readers o desde proyecciones propias; la consistencia eventual es aceptable para visualización. La disponibilidad de cupos se revalida siempre en Reservas mediante su writer y transacción ACID.

### Eventos

Catálogo, Reservas, Pagos y Operación publican hechos de negocio por SNS. Notificaciones y Consultas reciben una SQS propia y reaccionan de forma asíncrona; cada cola tiene DLQ. Cada productor utiliza outbox y cada consumidor inbox para tolerar reintentos sin duplicar efectos. El pago no se inicia por `ReservaCreada`: el cliente lo solicita explícitamente después de reservar.

## Equivalencia local

En el entorno educativo se mantienen PostgreSQL local y Floci en Docker. Floci emula SNS/SQS/DLQ para desarrollar y probar la mensajería; no sustituye los servicios AWS de producción. Cada microservicio conserva su propio Flyway y ejecuta sus migraciones sobre su base local.

Las decisiones y consecuencias se detallan en [ADR-002](ADR-002-Migracion-a-Microservicios), [ADR-003](ADR-003-Pago-Explicito-Posterior-a-Reserva) y [ADR-004](ADR-004-Plataforma-AWS-Objetivo).
