# 003 — Catálogo de experiencias

**Estado:** Implementado parcialmente · **Dueño:** Catálogo

Conserva creación, edición, inactivación, imágenes, servicios y actividades de las experiencias. Publica el catálogo sin autenticación y limita administración a roles autorizados. Eventos de publicación/actualización alimentan a otros servicios y proyecciones; Catálogo no gestiona cupos ni reservas.

## Modelo de actividades y servicios

Una actividad y un servicio pertenecen a una única experiencia. No existe un plan comercial: al reservar una salida, el usuario selecciona directamente las actividades y servicios que esa salida habilita. Todos los participantes de la misma reserva reciben la misma selección; así se permiten combinaciones válidas como alojamiento más actividades, transporte más actividades o la experiencia completa, sin mezclar experiencias o destinos.

## Corte implementado: creación administrativa

El primer contrato extraído es `POST /api/v2/administracion/experiencias`. Recibe
los datos obligatorios de la experiencia, normaliza textos, valida duración positiva
y responde mediante `RespuestaGeneral<T>`, sin exponer entidades de persistencia.

La autorización administrativa se conectará en el Gateway V2. Mientras se desarrolla
localmente, esta ruta no se publica fuera del equipo y el frontend puede comunicarse
directamente con el microservicio dueño. Floci se usa únicamente para SNS/SQS, no para
simular el API Gateway.

## Corte implementado: tipos de experiencia

`V3__create_experience_types.sql` crea el catálogo administrable `tipo_experiencia`
y sus clasificaciones iniciales. El CRUD administrativo está disponible bajo
`/api/v2/administracion/tipos-experiencia`: crea, consulta activos, actualiza e
inactiva de forma lógica. Los nombres se normalizan y no pueden duplicarse entre
tipos activos.

## Corte implementado: CRUD de experiencias

La migración `V4__relate_experience_to_type.sql` asocia cada experiencia con un
`tipo_experiencia_id` activo y conserva el nombre del tipo como dato histórico de
lectura. El CRUD administrativo de experiencias permite crear, listar activas,
consultar detalle, editar e inactivar lógicamente. No se permite eliminación física.

## Corte implementado: servicios por experiencia

`V5__complete_experience_services.sql` agrega trazabilidad y unicidad por experiencia
a `servicio_experiencia`. El CRUD administrativo está bajo
`/api/v2/administracion/experiencias/{experienciaId}/servicios`; permite crear,
consultar activos, editar e inactivar lógicamente. Solo se gestiona si la experiencia
propietaria permanece activa.

## Corte implementado: actividades por experiencia

`V6__complete_activities.sql` asegura unicidad del nombre de la actividad dentro de
su experiencia. El CRUD vive bajo
`/api/v2/administracion/experiencias/{experienciaId}/actividades`; exige duración
positiva y permite crear, consultar activas, editar e inactivar lógicamente. No se
puede operar una actividad de una experiencia inexistente o inactiva.
# Galería de imágenes

Catálogo es dueño de `experiencia_imagen`. En desarrollo, el binario se almacena en disco bajo `CATALOGO_DIRECTORIO_IMAGENES` y la base de datos conserva una ruta pública segura; una futura migración a S3 sustituirá el adaptador de almacenamiento sin modificar el caso de uso.

El administrador carga `multipart/form-data` mediante `POST /api/v2/administracion/experiencias/{experienciaId}/imagenes` (`archivo`, `principal`, `orden`), lista la galería, modifica portada/orden con `PUT` e inactiva de forma lógica con `DELETE`. La primera imagen se vuelve portada automáticamente. Al retirar una portada se promueve la siguiente imagen activa ordenada.

La operación usa transacción, bloqueo pesimista sobre la experiencia e índice parcial de PostgreSQL para imponer una sola portada activa por experiencia. Cada modificación publica `ImagenExperienciaActualizada` por Outbox.

