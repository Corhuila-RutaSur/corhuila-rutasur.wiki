# Instalación y ejecución local

## Requisitos

- Java 25.
- Node.js y npm compatibles con Angular 22.
- PostgreSQL en ejecución.

## Base de datos

Crear una única vez la base de datos `rutasur`:

```sql
CREATE DATABASE rutasur;
```

Al iniciar el backend, Flyway aplica automáticamente las migraciones. No se deben crear tablas manualmente.

Variables locales esperadas:

```text
DB_URL=jdbc:postgresql://localhost:5433/rutasur
DB_USERNAME=postgres
DB_PASSWORD=tu_contrasena
CORS_ALLOWED_ORIGINS=http://localhost:4200
SERVER_PORT=8090
```

## Backend

Desde la raíz del repositorio:

```powershell
cd apps/api
.\mvnw.cmd spring-boot:run
```

Servicios disponibles:

| Servicio | Dirección |
| --- | --- |
| API | `http://localhost:8090` |
| Salud | `http://localhost:8090/actuator/health` |
| Swagger UI | `http://localhost:8090/swagger-ui/index.html` |
| Scalar | `http://localhost:8090/scalar` |
| OpenAPI | `http://localhost:8090/v3/api-docs` |

## Frontend

En otra terminal, desde la raíz del repositorio:

```powershell
cd apps/web
npm install
npm start
```

El frontend queda disponible en `http://localhost:4200`.

## Verificación inicial

1. Consulta `http://localhost:8090/actuator/health` y verifica el estado `UP`.
2. Abre Swagger UI o Scalar para consultar el contrato de la API.
3. Abre el frontend en el navegador.

Si una migración falla, no modifiques una versión Flyway ya ejecutada; crea una migración nueva para el cambio requerido.

## Datos de prueba V1: experiencia reservable

1. Inicia sesión con `admin@rutasur.local` y contraseña `RutaSurAdmin2026!`.
2. En Swagger, usa **Authorize** con `Bearer <data.accessToken>`.
3. Crea una experiencia en `POST /api/v1/experiencias`, con un tipo y creador válidos. En una base nueva, `tipoExperienciaId: 1` es `ASTROTURISMO` y `creadoPorUsuarioId: 1` es el administrador.
4. Crea uno o más servicios en `POST /api/v1/experiencias/{experienciaId}/servicios`.
5. Crea una salida con estado `ABIERTA` en `POST /api/v1/experiencias/{experienciaId}/salidas`.
6. Programa cada servicio de esa salida con precio y cupos en `POST /api/v1/salidas/{salidaId}/programaciones`.

El detalle completo de JSON, campos y verificaciones se mantiene junto al código del legado en el [README de legacy-v1](https://github.com/Corhuila-RutaSur/corhuila-rutasur/blob/main/apps/api/legacy-v1/README.md).
