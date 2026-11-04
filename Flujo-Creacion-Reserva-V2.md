# Flujo V2 — reserva pendiente y pago explícito

Crear reserva y pagarla son acciones distintas. Reservas crea una reserva pendiente al comprometer cupos; el cliente decide posteriormente si inicia el pago simulado.

![Flujo de creación y confirmación de reserva](images/flujo-creacion-reserva-v2.png)

## Reglas críticas

1. El turista consulta disponibilidad, pero esa lectura no autoriza una reserva.
2. Reservas valida localmente salida, servicios y cupos; crea una reserva pendiente y compromete los cupos.
3. El cliente ejecuta explícitamente la acción de pagar. Solo entonces Pagos procesa el pago y publica su resultado.
4. La notificación se genera a partir de hechos confirmados, sin bloquear la reserva.

Este diseño conserva el flujo V1, elimina la sobreventa sin transacción distribuida y evita iniciar pagos sin intención explícita.
