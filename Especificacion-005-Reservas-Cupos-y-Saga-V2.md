# 005 — Reservas, cupos y Saga

**Estado:** Borrador · **Dueño:** Reservas

Reserva acepta uno o más participantes con el mismo conjunto de servicios de una única salida. Bloquea y descuenta cupos localmente en una transacción ACID. Ante concurrencia por el último cupo, solo una transacción confirma.

Publica `ReservaCreada`; Pagos responde con confirmación o rechazo. El rechazo/expiración se compensa cancelando la reserva y liberando cupos de forma idempotente.

La cancelación voluntaria llega por `DELETE /api/v2/reservas/{reservaId}`. Debe incluir el usuario propietario en `X-Usuario-Id`; solo permite estados `PENDIENTE` o `CONFIRMADA`, libera los cupos dentro de su transacción ACID y publica `ReservaCancelada`.
# Mis reservas

El historial se consulta mediante `GET /api/v2/reservas/usuarios/{usuarioId}`. Reservas responde desde su base de datos con código, estado, total, participantes y la salida asociada. En desarrollo local recibe el UUID por ruta; al completar seguridad distribuida el usuario será derivado del JWT en el borde.

