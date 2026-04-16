---
name: bb-backoffice-payments
description: >
  Reglas del Dominio de Cuentas Corrientes, aplicación de Pagos (PaymentApplication) y actualización de Órdenes usando FIFO.
  Trigger: Use al interactuar con pagos, cobrar recibos, modificar valores de órdenes, o reflejar saldos de clientes.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al agregar lógicas monetarias de clientes en el Backoffice.
- Cuando una orden de tipo B2B/B2C varíe su costo y requiera compensación.
- Procedimientos de recibos financieros.

## Critical Patterns

- **AccountMovement es la Fuente de la Verdad:** El balance de un cliente no es un estático sino el resultado del cruce de la tabla de movimientos monetarios.
  - Generar *Ordenes* inyecta movimientos **Negativos** en la cuenta.
  - Generar *Pagos/Recibos* inyecta movimientos **Positivos**.
- **Aplicación FIFO:** Al procesar múltiples órdenes y pagos no emparejados, utilizar rigurosamente algoritmos de Primeras-Entradas-Primeras-Salidas (First in, First out) para enlazar el dinero hacia la deuda más vieja.
- **Relaciones Parciales:** Los pagos pueden saldar órdenes parciales usando el modelo conector (`PaymentApplication`). Se puede repartir $100 sobrante a tres deudas de $33.3.

## Code Examples

*(Los ejemplos financieros se basan en transacciones ACID con `prisma.$transaction`)*

```typescript
// Principio Básico:
// Una orden por $100 despacha deuda.
await ctx.prisma.accountMovement.create({
    data: { amount: -100, referenceId: newOrder.id, isCharge: true ... }
});

// Un pago recibido abona saldo.
await ctx.prisma.accountMovement.create({
    data: { amount: 100, referenceId: newPayment.id, isCharge: false ... }
});
```
