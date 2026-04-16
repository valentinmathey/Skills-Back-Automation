---
name: bb-service-layer
description: >
  Reglas de organización de lógica de negocio en Servicios y procesamiento de control de flujo asíncrono.
  Trigger: Use cuando agregue lógica de negocio, manipule arrays/datos masivos, o implemente validaciones principales.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al agregar funciones complejas que involucran validaciones del negocio.
- Cuando se deba procesar lotes o flujos masivos de datos.
- Al orquestar operaciones entre distintos modelos de información.

## Critical Patterns

- **Servicios Puros**: Toda lógica de negocio debe vivir obligatoriamente en la capa de servicios, completamente aislada de la capa de transporte (GraphQL/REST).
- **Control Estricto de Promesas**: Solo está permitido el uso de `async/await`. Las cadenas utilizando `.then()` o `.catch()` están estrictamente **prohibidas**.
- **Procesamiento de Lotes (Batch Processing)**: Si emplea `Promise.all` para resolver arreglos de forma concurrente, CADA ITERACIÓN interna DEBE estar encapsulada en un bloque `try/catch`. 
  - *Contexto de fallo*: Un error en un único ítem de un lote **no debe** detener la ejecución ni fallar silenciosamente el resto del trabajo asíncrono.

## Code Examples

### DO: Procesamiento asíncrono seguro

```typescript
async bulkProcessOrders(orders: OrderModel[]): Promise<void> {
  await Promise.all(orders.map(async (order) => {
    try {
      await this.processSingleOrder(order);
    } catch (error) {
      // Capturar localmente para no romper todo el batch en Promise.all
      this.logger.error(`Error al procesar orden ${order.id}`, error);
    }
  }));
}
```

### DON'T: Bloques frágiles o encadenados prohibidos

```typescript
// ANTI-PATTERN 1: Rompe todo el proceso si uno de los pedidos falla
await Promise.all(orders.map(o => this.processSingleOrder(o)));

// ANTI-PATTERN 2: Uso de cadenas .then / .catch (prohibido)
this.processSingleOrder(order)
  .then(res => this.logger.info("Bien"))
  .catch(err => this.logger.error("Mal"));
```
