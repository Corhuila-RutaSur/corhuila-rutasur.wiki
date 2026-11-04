# 002 — Identidad, autorización y sesiones

**Estado:** Borrador · **Dueño:** Identidad

Migra registro público CLIENTE, administración de usuarios/roles, BCrypt 12, JWT, refresh de único uso, sesiones e invalidación lógica. Documento, correo y teléfono son únicos. Identidad publica hechos mediante Outbox; los demás servicios consumen referencias externas, nunca sus tablas.

Contratos previstos: registro, login, refresh, logout, perfil y administración autorizada. Access token expirado se diferencia de token inválido/revocado para renovar solo cuando proceda.

## Seed administrativo local

La migración V2 crea una única cuenta administrativa académica cuando no existe: correo `admin@rutasur.local`, contraseña pública `RutaSurAdmin2026!` y rol `ADMINISTRADOR`. La base conserva exclusivamente su hash BCrypt con factor 12. Es una excepción permitida solo para facilitar el arranque local académico; no puede trasladarse a un ambiente compartido o productivo.

## Primer flujo operativo

`POST /api/v2/public/usuarios` ya materializa el registro público: valida campos, correo y teléfono colombiano; impide documento, correo o teléfono duplicados; cifra la contraseña con BCrypt 12; asigna únicamente `CLIENTE` y registra `UsuarioCreado` en Outbox con correlación. Responde el envoltorio uniforme `codigoHttp`, `codigo`, `mensaje` y `data`: la clave técnica se conserva como código estable y el mensaje que ve el cliente es localizado y legible.

La cuenta académica se crea de forma reproducible con la migración; no requiere configurar una variable de contraseña en IntelliJ ni en la terminal.

## Inicio de sesión implementado

`POST /api/v2/public/autenticacion/login` valida el correo y la contraseña con BCrypt 12; si la identidad está activa, crea una sesión, emite un access token JWT con usuario, sesión y roles, y genera un refresh token aleatorio. En PostgreSQL se guarda únicamente el hash SHA-256 del refresh token. Los intentos se auditan con correlación, sin registrar contraseñas, tokens ni datos personales en los logs. La firma JWT requiere la variable local `IDENTIDAD_JWT_SECRET`, de mínimo 32 caracteres.

## Renovación de sesión implementada

`POST /api/v2/public/autenticacion/refresh` rota el refresh token una sola vez. Identidad bloquea su fila en PostgreSQL durante la transacción local, guarda el hash del token nuevo y marca el anterior como usado. Si alguien intenta reutilizar el refresh anterior, la sesión completa se invalida y no se emite ningún token. El vencimiento máximo de la sesión no se extiende con cada rotación.

## Cierre y validación de sesión implementados

`POST /api/v2/autenticacion/logout` requiere `Authorization: Bearer`. Registra el `jti` del access token en la lista de revocados, invalida la sesión y deja auditoría. El filtro JWT protege todas las rutas no públicas: comprueba firma, vencimiento, sesión activa y que el token no haya sido revocado. Un token vencido retorna HTTP 401 con `autenticacion.token.expirado`, de modo que el frontend puede intentar refresh; los tokens inválidos, revocados o de sesión inactiva retornan `autenticacion.token.invalido` con la misma estructura estándar de respuesta.

## Perfil, roles y creación administrativa

`GET /api/v2/usuarios/me` devuelve el perfil del JWT autenticado mediante una proyección segura, sin hashes, sesiones ni tokens. `GET /api/v2/administracion/roles` consulta los roles activos desde la tabla `rol`; no confía en valores enviados por el navegador. `POST /api/v2/administracion/usuarios` exige `ADMINISTRADOR`, valida unicidad, cifra con BCrypt 12 y asigna uno o varios roles existentes y activos mediante `usuario_rol` en una transacción ACID. El registro público mantiene su regla propia: solo puede crear `CLIENTE`.

La administración también dispone de listado, detalle, actualización e inactivación lógica bajo `/api/v2/administracion/usuarios`. Solo `ADMINISTRADOR` puede usarlos. La actualización reemplaza los roles por la selección vigente del catálogo persistido; la inactivación conserva el usuario, marca su estado inactivo y revoca todas sus sesiones activas.
