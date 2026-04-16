---
name: bb-access-data
description: >
  Estandariza el uso de la base de datos, modelos Prisma y DTOs compartidos mediante el paquete access-data.
  Trigger: Use cuando escriba accesos a base de datos, cambie el esquema de Prisma o importe modelos entre APIs.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al realizar consultas, inserciones o modificaciones a la base de datos.
- Al agregar nuevas entidades y actualizar `schema.prisma`.
- Al crear DTOs, Enums o Servicios de propósito general que necesitan más de un API.

## Critical Patterns

- **Acceso Centralizado**: Ninguna aplicación (`bruno-brown-bk`, `orders-api`, etc.) puede instanciar directamente `PrismaClient` ni tener su propia capa cruda de acceso a la DB evadiendo `access-data`.
- **Re-exportación Obligatoria**: Todos los Tipos generados, Modelos, Enums, DTOs y Funciones exportables deben re-exportarse desde el index de `access-data`: `packages/access-data/src/index.ts`.
- **Esquema de Prisma Único**: Todas las modificaciones a la estructura de la base de datos se hacen únicamente en `packages/access-data/src/lib/db/schema.prisma`.

## Code Examples

### DO: Importar de access-data

```typescript
import { PrismaService, OrderModel, OrderStatus } from '@bruno-brown/access-data';

export class OrderService {
  constructor(private readonly prisma: PrismaService) {}
  
  async getOrder(id: string) {
    return this.prisma.order.findUnique({ where: { id } });
  }
}
```

### DON'T: Instanciar o importar PrismaClient crudo en la aplicación

```typescript
// ANTI-PATTERN: NUNCA hacer esto en una API
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();
```

## Commands

```bash
# Comandos importantes de Prisma y el paquete
pnpm generate-schema
pnpm actualize-db
pnpm nx build access-data
```
