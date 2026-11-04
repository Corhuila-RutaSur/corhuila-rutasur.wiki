# 006 — Pagos, reembolsos y Saga

**Estado:** Borrador · **Dueño:** Pagos

Pagos no consume la creación de reserva. Administra el comando explícito de pago y publica aprobación, rechazo o expiración. No modifica la base de Reservas; usa identificación externa, correlación, Outbox e idempotencia.

Cuando recibe `ReservaCancelada` desde su cola exclusiva `pagos-reserva`, consulta únicamente su propia base. Si encuentra un pago aprobado y no existe devolución para ese pago, registra el reembolso simulado como `CONFIRMADO` y publica `ReembolsoConfirmado`. Si no hubo pago aprobado, registra el evento en Inbox sin crear una devolución. Esto evita pagos automáticos y reembolsos duplicados.
