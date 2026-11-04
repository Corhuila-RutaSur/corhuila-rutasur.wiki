# ADR-003 — Pago explícito posterior a la reserva

**Estado:** Aceptada · **Fecha:** 2026-10-31

RutaSur conserva el flujo V1: crear una reserva y pagarla son acciones distintas. La reserva queda pendiente; el cliente decide posteriormente pagarla. `ReservaCreada` no llega a Pagos ni crea una intención de pago. Pagos procesa únicamente el comando explícito de pago y publica su resultado; Reservas consume ese resultado y actualiza su estado local.

La cola `pagos-reserva` no recibe `ReservaCreada`: recibe exclusivamente `ReservaCancelada`. Así Pagos puede devolver un pago que ya estaba aprobado, sin convertir la creación de una reserva en una intención de pago automática.
