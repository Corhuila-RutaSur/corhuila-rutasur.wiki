# Carga de datos de prueba V2

La guía fuente y el script ejecutable están en el repositorio: [carga de datos V2](https://github.com/Corhuila-RutaSur/corhuila-rutasur/blob/main/docs/operations/carga-datos-prueba-v2.md).

Con Identidad, Catálogo, Reservas, Pagos, Consultas y Floci activos, ejecute desde la raíz:

```powershell
.\infra\scripts\cargar-datos-prueba-v2.ps1
```

El script crea un tipo, experiencia, servicio, actividad, salida, programaciones, cliente, reserva y pago simulado aprobado. Al finalizar imprime cada UUID, el código de reserva y las credenciales del cliente de prueba.

La carga respeta el flujo V2: primero se reserva y después se paga; la confirmación de Reserva ocurre al consumir el evento de pago aprobado.

Durante la migración, el script invoca puertos directos de los microservicios. Es una excepción local y temporal, documentada en la [especificación 013 de seguridad de borde](Especificacion-013-Seguridad-de-Borde-y-Autorizacion-Distribuida-V2).
