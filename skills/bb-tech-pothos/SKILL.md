---
name: bb-tech-pothos
description: >
  Resolución del problema N+1 en GraphQL mediante Dataloaders y la configuración de tipos Pothos.
  Trigger: Use al crear campos relacionales (conexiones a otros objetos de DB) en constructores de tipos GraphQL.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al exponer relaciones Many-to-One o One-to-Many en un endpoint GraphQL (Ej. Obtener una lista de Ordenes y dentro solicitar el Usuario).
- Al lidiar con problemas de latencia o logs masivos de DB.

## Critical Patterns

- **Problema N+1 (Severo):** Cuando construyas objetos con el `builder` de Pothos, si se invoca un sub-modelo, **JAMÁS** ejecutar `prisma.findUnique` dentro del `t.field`. Esto multiplicará las queries DB según los ítems retornados en la capa superior.
- **Ubicación del Batching:** Se recomienda fuertemente extraer el agrupamiento de queries usando DataLoaders o mediante utilidades de `include` selectivos desde la consulta raíz, de manera de enviar entidades ya enlazadas al esquema y prevenir el fetch interno.

## Code Examples

### DO: Usar un loader centralizado 

```typescript
builder.objectType(Order, {
  name: 'Order',
  fields: (t) => ({
    user: t.loadable({
      type: User,
      load: (ids, context) => context.loaders.userLoader.loadMany(ids), // Carga masiva única de N+1
      resolve: (order) => order.userId,
    }),
  }),
});
```

### DON'T: Llamar individualmente a la base de datos por propiedad

```typescript
// ANTI-PATTERN: Mata el servidor si son cientos de filas devueltas
user: t.field({
  type: User,
  resolve: async (order, args, ctx) => {
    return await ctx.prisma.user.findUnique({ where: { id: order.userId } }); 
  }
})
```
