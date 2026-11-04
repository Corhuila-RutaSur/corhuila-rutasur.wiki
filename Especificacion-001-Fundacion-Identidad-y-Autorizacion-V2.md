# Documento reemplazado — Identidad V2

La numeración V2 se normalizó para reservar el **001** al lenguaje ubicuo y límites de contexto. La especificación vigente de identidad es [002 — Identidad, autorización y sesiones](Especificacion-002-Identidad-Autorizacion-y-Sesiones-V2).

**Estado:** Borrador  
**Servicio dueño:** Identidad

Este spec extrae usuarios, roles, sesiones y tokens desde V1 al microservicio de Identidad. Otros servicios usarán identificadores externos y eventos; no tendrán acceso a sus tablas.

## Alcance

- Registro público de clientes con rol inicial `CLIENTE`.
- Administración de usuarios y roles.
- Login, logout, access token y refresh token de único uso.
- Inactivación lógica de usuarios y auditoría de seguridad.
- Persistencia en `rutasur_identidad_db` con Flyway propio y outbox.

## Reglas críticas

1. Documento, correo y teléfono son únicos.
2. El teléfono colombiano comienza en `3` y tiene diez dígitos.
3. La contraseña usa BCrypt con factor 12 y nunca aparece en logs o respuestas.
4. Un refresh reutilizado invalida toda la sesión.
5. Inactivar un usuario invalida sus sesiones, pero no elimina evidencia histórica.
6. Cada cambio local es ACID; `UsuarioCreado`, `UsuarioInactivado` y `RolActualizado` se publican mediante outbox.

## Criterios de aceptación destacados

- Un registro público crea un usuario con rol `CLIENTE` y publica `UsuarioCreado`.
- Un refresh token no puede renovar una sesión por segunda vez.
- Un administrador puede inactivar lógicamente a un usuario y sus sesiones quedan inválidas.
- Reservas, Operación y demás servicios solo conservan `usuario_id_externo`, nunca una relación SQL con Identidad.

La versión completa, con flujos, contratos HTTP, eventos y pruebas requeridas, está en `docs/specs/002-identidad-autorizacion-y-sesiones.md` del repositorio principal.
