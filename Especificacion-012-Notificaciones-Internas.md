# Especificación 012 — Notificaciones internas

RutaSur implementa inicialmente un buzón interno: no requiere proveedores de correo, SMS o WhatsApp.

## Eventos consumidos

- `ReservaCreada`: informa que la reserva está pendiente de pago.
- `ReservaConfirmada`: informa que la reserva fue confirmada.
- `ReservaCancelada`: informa la cancelación y liberación de cupos.

No consume directamente el resultado de Pagos. Pagos no conoce al propietario de la reserva y no debe consultar otra base de datos; Reservas publica el evento final con el usuario destinatario después de completar su compensación.

## Funcionamiento

1. SNS entrega una copia de `reservas.reserva` a `notificaciones-reserva`.
2. El microservicio consume el evento, genera un aviso interno y registra Inbox de forma atómica.
3. Si SQS reintenta el mensaje, Inbox evita avisos duplicados.
4. El usuario consulta y marca avisos como leídos desde la API.

## API

- `GET /api/v2/usuarios/{usuarioId}/notificaciones`
- `PATCH /api/v2/usuarios/{usuarioId}/notificaciones/{notificacionId}/leida`
