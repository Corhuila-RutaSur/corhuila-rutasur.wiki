# Trazabilidad de migración V1 → V2

La migración no reinventa el producto: traslada reglas ya aprobadas hacia sus nuevos dueños. V1 es la evidencia de origen; V2, el destino operativo.

| V1 | Destino V2 | Dueño | Tratamiento |
|---|---|---|---|
| Glosario | 001 Lenguaje y límites | Todos | Conserva vocabulario y agrega límites de contexto. |
| Experiencias | 003 Catálogo | Catálogo | Conserva CRUD, imágenes y servicios. |
| Salidas | 004 Disponibilidad | Reservas | Traslada cupos y planeación al dueño de reservas. |
| Reservas | 005 Reservas, cupos y Saga | Reservas | Mantiene participantes, detalles, cancelación y bloqueo ACID. |
| Pagos | 006 Pagos y Saga | Pagos | Desacopla el pago mediante eventos. |
| Operación | 007 Operación | Operación | Mantiene ejecución, guía, conductor, vehículo y asistencia. |
| Calificaciones | 008 Calificaciones | Reservas / Consultas | Mantiene una calificación por reserva. |
| Roles, autenticación, sesiones y usuarios | 002 Identidad | Identidad | Mantiene BCrypt, JWT, refresh de un uso, roles y revocación. |
| Reglas y estados | 005 / 010 | Según agregado | Conserva invariantes bajo el dueño correcto. |
| Gobierno documental | 011 Gobierno | Todos | Exige sincronía entre repositorio y Wiki. |

## Regla de paquete vigente

Una reserva puede incluir varios participantes, pero todos reciben el mismo conjunto de servicios de una única salida. Combinaciones diferentes requieren reservas separadas.

Toda migración documenta origen V1, servicio dueño, datos propios, eventos, consistencia ACID/Saga y pruebas de preservación.
