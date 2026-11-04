# 013 — Seguridad de borde y autorización distribuida

**Estado:** Pendiente crítico  
**Servicios dueños:** Gateway, Identidad y todos los microservicios protegidos.

## Situación actual verificable

Identidad emite y valida JWT para sus propios flujos. El API Gateway aún no concentra las rutas V2 ni valida los tokens en el borde. Por eso, durante la migración local algunos microservicios se consumen directamente por sus puertos y no deben considerarse protegidos ni aptos para exposición.

Esta condición es transitoria y exclusiva de desarrollo local; no representa el diseño objetivo.

## Diseño objetivo

El Gateway será el único punto público de entrada. Validará firma, emisor, expiración y revocación del JWT, resolverá autoridades y aplicará roles por ruta y operación. Las APIs devolverán `401` para token ausente, inválido, vencido o revocado; y `403` para rol insuficiente.

Solo serán públicas las rutas de registro, inicio de sesión, renovación, catálogo/consultas públicas, salud y documentación técnica. En el despliegue objetivo, los microservicios se mantendrán privados y no recibirán tráfico externo directo.

## Criterio de cierre

- Gateway enruta todas las APIs V2.
- Todas las rutas protegidas validan token y rol.
- Hay pruebas automatizadas de `401`, `403`, vencimiento y revocación.
- Scripts y pruebas de carga dejan de usar puertos directos y usan Gateway.

Mientras este pendiente, el acceso directo solo se permite para desarrollo, migración y carga local.
