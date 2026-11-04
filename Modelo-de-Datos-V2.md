# Modelo de datos V2

## Estado de migraciones iniciales

Cada microservicio tiene su base y su Flyway propio. Ya existen migraciones V1 independientes para Identidad, Catálogo, Reservas, Pagos, Operación, Notificaciones y Consultas. No hay tablas, claves foráneas ni transacciones compartidas entre estas bases.

V2 reemplaza la base única de V1 por propiedad de datos por microservicio. Cada dominio conserva su fuente de verdad y comparte datos mediante eventos y snapshots, no mediante relaciones SQL entre bases.

![Modelo de dominios y eventos V2](images/modelo-v2-dominios.png)

| Servicio | Fuente de verdad |
| --- | --- |
| Identidad | Usuarios, roles, sesiones y tokens. |
| Catálogo | Experiencias, imágenes y servicios ofrecidos. |
| Reservas | Salidas, cupos, bloqueos, reservas y asistencia. |
| Pagos | Pagos, intentos y referencias. |
| Operación | Guías, conductores, vehículos y ejecución real. |
| Notificaciones | Plantillas, entregas y reintentos. |
| Consultas | Proyecciones CQRS para lectura. |

## Reglas de persistencia

- Una base, usuario técnico e historial Flyway por servicio.
- Las bases pueden ejecutarse en una misma instancia PostgreSQL local, pero no comparten tablas ni historial de migraciones.
- Los UUID externos no son llaves foráneas entre bases.
- Las proyecciones de lectura no son fuente de verdad para comandos.
- Los productores guardan eventos en outbox; los consumidores usan inbox para idempotencia.

El modelo lógico completo se conserva como `docs/database/modelo-v2.dbml` en el repositorio principal.
