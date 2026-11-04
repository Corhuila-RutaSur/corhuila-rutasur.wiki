# Secuencia V2 — reserva pendiente, pago explícito y notificación

La secuencia representa el camino exitoso: reserva pendiente, acción explícita de pago, pago aprobado, confirmación y notificación.

![Secuencia de creación de reserva V2](images/secuencia-creacion-reserva-v2.png)

El frontend recibe confirmación de la reserva pendiente. La operación de pago se solicita después por el cliente. Los eventos posteriores usan `correlacionId` para permitir trazabilidad entre Gateway, Reservas, Pagos, Consultas y Notificaciones.
