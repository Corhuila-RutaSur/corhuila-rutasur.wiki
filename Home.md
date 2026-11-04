# RutaSur

RutaSur es una plataforma turística para descubrir experiencias, configurar servicios, reservar cupos, pagar y operar salidas. Esta Wiki es la vista de consulta del proyecto; la fuente versionada de cada documento está en la carpeta `docs/` del repositorio principal.

## Estado de arquitectura

| Versión | Estado | Enfoque |
| --- | --- | --- |
| V1 | Histórica, protegida por el tag `v1` | Monolito Spring Boot por capas y base PostgreSQL única. |
| V2 | Implementación local en curso | Microservicios por dominio, hexagonal interna, CQRS selectivo y eventos. |

## V2 en una mirada

RutaSur V2 separa los dominios de Identidad, Catálogo, Reservas, Pagos, Operación, Notificaciones y Consultas. Cada servicio posee sus datos y migraciones; no comparte tablas ni transacciones con otro servicio. El catálogo puede escalar para lectura sin multiplicar la capacidad de reservas o pagos.

![Vista de despliegue AWS de RutaSur V2](images/despliegue-aws-v2.png)

### Principios de diseño

- **Microservicios:** separan capacidades con ritmos de escala, disponibilidad y consistencia distintos.
- **Arquitectura hexagonal:** cada servicio protege su dominio mediante casos de uso y puertos; HTTP, JPA, PostgreSQL y mensajería son adaptadores.
- **CQRS selectivo:** las consultas intensivas se atienden desde Catálogo o proyecciones de lectura; los comandos críticos siguen siendo consistentes en su servicio dueño.
- **Eventos:** SNS/SQS, emulado localmente mediante Floci, propaga hechos confirmados usando outbox, inbox e idempotencia.
- **Cupos:** el bloqueo y la confirmación viven únicamente en Reservas, con transacción local ACID. Ninguna proyección autoriza una reserva.

## Ruta de lectura recomendada

1. [ADR-002 — Migración a microservicios](ADR-002-Migracion-a-Microservicios)
2. [Arquitectura V2 y C4](Arquitectura-V2-Microservicios)
3. [Modelo de datos V2](Modelo-de-Datos-V2)
4. [Flujo de creación de reserva](Flujo-Creacion-Reserva-V2)
5. [Secuencia de reserva, pago y notificación](Secuencia-Creacion-Reserva-V2)
6. [Clases y hexagonal de Reservas](Clases-Reserva-V2)
7. [Contratos de eventos V2](Eventos-V2)
8. [Especificaciones V2](Especificaciones-V2)
9. [Ejecución local V2](Ejecucion-Local-V2)

La V1 se conserva como evidencia de la primera entrega: [Arquitectura V1](Arquitectura-V1), [modelo de datos V1](Modelo-de-Datos-V1) y [especificaciones V1](Especificaciones-V1).
