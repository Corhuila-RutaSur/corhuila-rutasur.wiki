# Eventos V2

## Infraestructura local

RutaSur usa Floci para emular SNS/SQS. La topología se inicializa desde `infra/docker/floci/inicializar-recursos.ps1`: cada hecho se publica en un tópico y cada consumidor tiene una cola propia. No se comparten colas entre Pagos, Operación, Notificaciones, Consultas o Reservas.

Tópicos iniciales: `catalogo.experiencia`, `reservas.cupo`, `reservas.reserva`, `pagos.pago` y `operacion.salida`.

## Regla de pago

La creación de una reserva no crea ni inicia un pago. Conservamos el flujo V1: la reserva queda pendiente y el cliente usa posteriormente la acción explícita de pagar. Solo ese comando llega a Pagos; cuando el pago termina, Pagos publica el resultado para que Reservas actualice su estado.

Los eventos comunican hechos de negocio entre microservicios. En local, SNS distribuye a una cola SQS por consumidor mediante Floci. LocalStack no hace parte de la infraestructura configurada.

| Evento | Productor | Consumidores principales |
| --- | --- | --- |
| `ExperienciaPublicada` | Catálogo | Reservas, Consultas |
| `ServicioActualizado` | Catálogo | Reservas, Consultas |
| `ReservaCreada` | Reservas | Notificaciones, Consultas |
| `PagoAprobado` | Pagos | Reservas, Notificaciones, Consultas |
| `PagoRechazado` | Pagos | Reservas, Notificaciones, Consultas |
| `ReembolsoConfirmado` | Pagos | Consultas, Notificaciones |
| `ReservaConfirmada` | Reservas | Notificaciones, Operación, Consultas |
| `ReservaCancelada` | Reservas | Pagos, Notificaciones, Consultas |
| `ExperienciaFinalizada` | Operación | Reservas, Consultas |

Cada evento contiene `id`, `tipo`, `version`, `ocurridoEn`, `origen`, `correlacionId` y `datos`. Los productores escriben outbox en la misma transacción del cambio local. Los consumidores usan inbox y procesamiento idempotente.

## Flujo implementado de pago aprobado

1. El cliente ejecuta explícitamente `POST /api/v2/pagos`; crear la reserva no genera un pago.
2. Pagos guarda el cobro simulado y `PagoAprobado` en su Outbox dentro de una misma transacción.
3. Un publicador entrega el envelope a SNS `pagos.pago`; Floci lo replica en `reservas-pago`.
4. Reservas consume esa cola, evita duplicados con Inbox, verifica el total y realiza `PENDIENTE -> CONFIRMADA`.
5. Reservas guarda `ReservaConfirmada` en su Outbox y lo publica para Operación, Consultas y Notificaciones.

La entrega es al menos una vez. Outbox e Inbox hacen idempotente el resultado cuando SQS reintenta un mensaje.

## Flujo implementado de pago rechazado o expirado

El endpoint de pago simulado acepta `APROBADO`, `RECHAZADO` y `EXPIRADO`; si no se informa resultado, aprueba por defecto. Para rechazo o expiración, Pagos conserva su resultado local y publica `PagoRechazado` o `PagoExpirado` por `pagos.pago`.

Reservas recibe su copia desde `reservas-pago`, registra el evento en Inbox, valida el monto y solo compensa una reserva `PENDIENTE`: la deja `CANCELADA`, devuelve los cupos sin exceder la capacidad de la salida y guarda `ReservaCancelada` en Outbox. Este último hecho se distribuye por `reservas.reserva` sin que Pagos acceda a la base de datos de Reservas.

## Flujo implementado de cancelación y reembolso

1. El dueño solicita `DELETE /api/v2/reservas/{reservaId}`; Reservas valida titularidad y estado, libera cupos ACID y publica `ReservaCancelada`.
2. Floci entrega una copia a `pagos-reserva`; Pagos no recibe el evento de creación de reserva.
3. Pagos aplica Inbox. Si hay un pago `APROBADO` y no existe reembolso para él, registra la devolución `CONFIRMADO` y deja `ReembolsoConfirmado` en su Outbox.
4. Si la reserva nunca fue pagada, Pagos solo deja la evidencia Inbox: no crea un pago ni un reembolso.

No se publican contraseñas, tokens, datos de tarjetas ni datos personales innecesarios.

## Notificaciones internas implementadas

Notificaciones consume `ReservaCreada`, `ReservaConfirmada` y `ReservaCancelada` desde `notificaciones-reserva`. Persiste un aviso interno para el usuario recibido en cada evento, protege el consumo con Inbox y expone consulta y marcado de lectura. No depende de correo, SMS ni WhatsApp.

El resultado `PagoRechazado` no llega directamente a Notificaciones: Reservas primero completa la compensación y publica `ReservaCancelada`, que contiene el usuario destinatario y representa el resultado definitivo.

## Sincronización de Catálogo implementada

Cuando se crea, actualiza o inactiva una experiencia, servicio o actividad, Catálogo registra un evento en Outbox y lo publica en `catalogo.experiencia`. Reservas consume una copia en `reservas-catalogo` para conservar referencias locales programables; Consultas consume otra en `consultas-catalogo` para reconstruir sus proyecciones públicas. Ninguno consulta la base de datos de Catálogo y ambos aplican Inbox para idempotencia.
