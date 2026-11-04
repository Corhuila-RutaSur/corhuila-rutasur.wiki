# Estándares V2

## Backend

- Cada microservicio es dueño de su base, migraciones, modelo y eventos; no hay tablas, entidades, repositorios ni claves foráneas compartidas.
- Hexágono interno: adaptadores HTTP/JPA/mensajería en el borde; casos de uso y puertos protegen el dominio.
- Request, response y eventos son `record`; API documentada con OpenAPI; respuesta uniforme `RespuestaGeneral<T>`.
- MapStruct en bordes, `@RequiredArgsConstructor`, validación de entrada, nombres en español sin `ñ`, Javadoc público y complejidad máxima 8.
- ACID protege invariantes locales; Outbox/Inbox e idempotencia protegen eventos; Saga compensa efectos distribuidos.
- Flyway no crea bases: migra la base propia ya creada. Las migraciones aplicadas son inmutables y documentan objetos con `COMMENT ON`.
- Errores centralizados e internacionalizados; logs de migas de pan con correlación sin secretos ni datos sensibles.

## Frontend

- Angular consume exclusivamente Gateway.
- Componentes reutilizables en `shared/`: campos, validadores, modal, toastr, cards, botones, paneles, iconos y mascota.
- Formularios con etiquetas, mensajes, carga y recuperación tras error. Guards/interceptor ayudan a UX, pero backend autoriza.

## Pruebas

- JUnit para dominio/casos de uso; ArchUnit para límites hexagonales.
- Integración para adaptadores, Flyway/PostgreSQL y Floci cuando corresponda.
- Contrato HTTP/eventos, concurrencia de cupos, Outbox/Inbox, reintentos y compensación Saga en flujos críticos.
