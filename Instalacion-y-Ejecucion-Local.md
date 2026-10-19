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
