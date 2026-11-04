# Clases V2 — Reservas con arquitectura hexagonal

El microservicio de Reservas protege la regla de cupos mediante casos de uso y puertos. Los detalles de REST, JPA y mensajería son adaptadores intercambiables.

![Clases del dominio de Reservas V2](images/clases-reserva-v2.png)

La regla esencial es que las dependencias apuntan al dominio. Así se pueden probar los casos de uso con dobles de repositorio o publicador de eventos, sin depender de HTTP, una base real o Floci.
