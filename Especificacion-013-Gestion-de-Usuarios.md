# Especificación 013 — Gestión de usuarios

## Objetivo

Permitir el registro y la administración lógica de cuentas de usuario sin exponer contraseñas ni eliminar su trazabilidad histórica.

## Reglas de negocio

1. Tipo y número de documento, nombres, apellidos, correo, teléfono y contraseña son obligatorios al registrar una cuenta.
2. Documento, correo y teléfono son únicos.
3. El correo se normaliza a minúsculas antes de validar su unicidad.
4. El teléfono debe iniciar en `3` y tener exactamente diez dígitos.
5. La contraseña se persiste exclusivamente como hash BCrypt con factor de trabajo 12.
6. La eliminación es lógica: la cuenta queda con `activo = false`, sin borrar su historia.
7. Las cuentas inactivas no se muestran ni se actualizan desde el flujo ordinario.
8. El registro es público; las demás operaciones requieren autenticación cuando se implemente JWT.
9. Cada cuenta nueva recibe automáticamente el rol activo `CLIENTE`.

## API

| Operación | Ruta | Resultado |
| --- | --- | --- |
| Registrar | `POST /api/v1/public/usuarios` | `201 Created` y datos sin credenciales. |
| Consultar | `GET /api/v1/usuarios/{id}` | Usuario activo o `404`. |
| Listar | `GET /api/v1/usuarios` | Solo usuarios activos. |
| Actualizar | `PUT /api/v1/usuarios/{id}` | Perfil actualizado. |
| Inactivar | `DELETE /api/v1/usuarios/{id}` | `204 No Content`, sin borrado físico. |

La especificación canónica, con criterios de aceptación y alcance completo, vive en el repositorio principal: `docs/specs/013-gestion-de-usuarios.md`.
