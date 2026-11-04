# 004 — Salidas y disponibilidad

**Estado:** Borrador · **Dueño:** Reservas

Administra fecha, servicios, actividades, precio y cupos de cada salida usando la referencia de experiencia publicada por Catálogo. La disponibilidad es local a Reservas y se modifica bajo transacción ACID; una salida cancelada no admite nuevas reservas.

No existen planes comerciales: la reserva selecciona directamente los servicios y las
actividades que una salida habilita. Esa selección se comparte con todos los
participantes de la misma reserva. `programacion_servicio` y
`programacion_actividad` fijan qué se ofrece y a qué precio; los detalles de la
reserva preservan el snapshot contratado.
# Disponibilidad pública de salida

La vista pública se consulta en `GET /api/v2/public/experiencias/salidas/{salidaId}/disponibilidad`. Entrega cupos, fecha y estado de la salida; cada servicio programado aporta sus propios cupos disponibles, precio y estado, mientras cada actividad aporta precio y estado.

Reservas publica los cambios mediante Outbox y Consultas mantiene las proyecciones `salida_proyeccion`, `programacion_servicio_proyeccion` y `programacion_actividad_proyeccion`. La lectura es eventual; la validación definitiva ocurre en la transacción ACID de crear reserva para impedir usar opciones que hayan cambiado desde la consulta.

