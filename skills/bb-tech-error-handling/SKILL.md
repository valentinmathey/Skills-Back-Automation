---
name: bb-tech-error-handling
description: >
  Manejo robusto de errores inesperados, limpieza de logs en el backend y Sanitización.
  Trigger: Use al capturar excepciones, diseñar middlewares de Express o devolver respuestas fallidas al cliente.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al agregar bloques `try/catch` en cualquier servicio.
- Al implementar enrutadores HTTP (REST) o *middlewares* en Express.
- Al decidir qué nivel de detalle incluir en respuestas fallidas.

## Critical Patterns

- **Seguridad en Stack Traces:** Nunca devolver Stack Traces ni mensajes crudos (Ej. Error SQL directo) de vuelta al cliente, a menos que el ambiente sea estrictamente `dev`.
- **Clases de Error Customizadas:** Las validaciones deben usar clases semánticas (Ej. `NotFoundError`, `BusinessLogicError`, `UnauthorizedError`) mapeadas internamente a los StatusCode HTTP o códigos de error GraphQL esperados.
- **Logger Centralizado + Sanitización:** Si un proceso falla, el error técnico completo debe imprimirse en consola mediante el componente `Logger` (exportado globalmente desde `access-data`). El error relanzado o retornado hacia el cliente debe ser genérico y "sanitizado" (Ej. *"Hubo un error de lado del servidor"*).

## Code Examples

### DO: Usar clases de error y delegar al Logger

```typescript
import { NotFoundError, BusinessLogicError, Logger } from '@bruno-brown/access-data';

export class PaymentService {
  constructor(private readonly logger: Logger) {}

  async applyPayment(orderId: string) {
    const order = await findOrder(orderId);
    if (!order) {
      // 1. Manejo funcional esperado: Retornar/Lanzar error customizado
      throw new NotFoundError('Order payment not found');
    }

    try {
      await processFragileTransaction();
    } catch (e: unknown) {
      // 2. Manejo de fallo severo: Logueo complejo de consola y sanitización de salida

      // Queda en la consola del server para que los devs investiguen:
      this.logger.error(`Core failure during payment application in ${orderId}`, e);
      
      // El cliente recibe una alerta controlada:
      throw new BusinessLogicError('No se pudo aplicar el pago en este momento.');
    }
  }
}
```

### DON'T: Exponer excepciones de software frágiles

```typescript
// ANTI-PATTERN: Mata la seguridad al filtrar datos de bases de datos
catch (e) {
  res.status(500).json({ error: e.message, stack: e.stack });
}
```
