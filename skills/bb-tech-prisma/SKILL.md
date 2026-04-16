---
name: bb-tech-prisma
description: >
  Mejores prácticas para Prisma ORM. Modificadores de índices de DB y prohibición de borrado físico.
  Trigger: Use al modificar los esquemas schema.prisma o escribir sentencias SQL / PrismaClient complejas.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al crear o alterar modelos en el archivo global de `schema.prisma`.
- Al crear métodos que actualizan o eliminan instancias de la base de datos.

## Critical Patterns

- **Prohibición de Borrados Físicos (Soft Deletes):** Jamás usar `prisma.model.delete()` en entidades transaccionales (Órdenes, Pagos, Movimientos, Usuarios). Se debe implementar "Soft Delete" actualizando de `true/false` o asignando fecha a variables de auditoría (`deletedAt`).
- **Indexación Consciente:** Toda `foreign key` así como las columnas frecuentemente consultadas en condiciones `WHERE` u `ORDER BY` deben llevar bloque `@@index` a nivel modelo.
- **Bulk Operations Seguras:** Priorizar `updateMany` y `createMany` en reemplazo de ciclos incondicionales.

## Code Examples

### DO: Utilizar Soft Delete y @@index

```prisma
model UserAccount {
  id        String    @id @default(uuid())
  companyId String
  deletedAt DateTime?

  @@index([companyId]) // Siempre indexar claves foráneas
}
```

```typescript
// En el servicio
await this.prisma.userAccount.update({
  where: { id },
  data: { deletedAt: new Date() } // Soft delete
});
```

### DON'T: Borrado duro de registro crítico

```typescript
// ANTI-PATTERN
await this.prisma.userAccount.delete({ where: { id } }); // Pérdida histórica
```
