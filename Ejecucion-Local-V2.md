# Ejecución local V2

> La fuente versionada de esta guía está en el repositorio: [`docs/operations/ejecucion-local-v2.md`](https://github.com/Corhuila-RutaSur/corhuila-rutasur/blob/main/docs/operations/ejecucion-local-v2.md). Esta página se mantiene como copia de consulta rápida.

## Orden obligatorio

1. Instalar Java 25, Maven, Docker Desktop, PostgreSQL local, Node.js y npm.
2. Ejecutar una sola vez [`infra/postgres/crear-bases-v2-locales.sql`](https://github.com/Corhuila-RutaSur/corhuila-rutasur/blob/main/infra/postgres/crear-bases-v2-locales.sql) contra PostgreSQL local. Flyway crea tablas dentro de esas bases; no crea bases.
3. Desde `infra/docker/floci`, ejecutar:

```bash
docker compose up -d
bash inicializar-recursos.sh
```

4. Instalar el contrato común:

```powershell
cd apps\api\contracts
mvn clean install
```

5. La migración de Identidad crea el administrador académico local: correo `admin@rutasur.local`, contraseña `RutaSurAdmin2026!` y rol `ADMINISTRADOR`. La base guarda únicamente el hash BCrypt 12.
6. Iniciar, cada uno en una terminal, Identidad (8091), Catálogo (8092), Reservas (8093), Pagos (8094), Operación (8095), Notificaciones (8096), Consultas (8097) y Gateway (8080), con `mvn spring-boot:run` desde el directorio de cada microservicio.
7. Verificar `http://localhost:<puerto>/actuator/health` para cada servicio y `http://localhost:4500` para la consola Floci.

Cada microservicio V2 publica su contrato en:

```text
http://localhost:<puerto>/scalar
http://localhost:<puerto>/swagger-ui/index.html
http://localhost:<puerto>/v3/api-docs
```

Tras actualizar dependencias Maven, se debe detener e iniciar nuevamente cada proceso para que Scalar y Swagger queden disponibles.

Durante la migración local, Catálogo se consume directamente para pruebas. El formulario automático `Please sign in` de Spring Security no era autenticación RutaSur y se eliminó. La seguridad de borde será responsabilidad del Gateway antes de un despliegue fuera del entorno académico local.

Angular se ejecuta normalmente en `http://localhost:4200`. Hasta implementar el Gateway local, `apps/web/src/app/core/config/api.config.ts` centraliza las rutas directas a Identidad `8091`, Catálogo `8092`, Reservas `8093`, Pagos `8094` y Consultas `8097`; esta excepción solo aplica al desarrollo académico local.

Los microservicios HTTP permiten explícitamente `http://localhost:4200` y `http://localhost:4201`. Después de actualizar código CORS, reinicie los micros: la configuración solo se aplica al iniciar Spring Boot.

## Decisiones operativas relevantes

- PostgreSQL no se ejecuta en Docker ni lo crea Floci.
- Floci emula SNS/SQS en `http://localhost:4566`; la UI está en `http://localhost:4500`.
- `inicializar-recursos.sh` no requiere AWS CLI en Windows: usa una imagen temporal de AWS CLI dentro de Docker y puede ejecutarse nuevamente sin duplicar suscripciones.
- Si la migración V2 de Identidad falló antes de esta corrección, basta actualizar el proyecto y reiniciar el servicio; no se usa `flyway clean` ni se borra la base.
- La contraseña administrativa documentada es pública y existe exclusivamente para el entorno académico local. Los secretos de ambientes reales nunca se versionan ni se publican.

Consulta la guía fuente para variables de conexión, colas/tópicos exactos y solución de problemas.
