---
name: bb-graphql-pothos
description: >
  Reglas para construir consultas y mutaciones GraphQL usando Yoga y Pothos con resolvers delgados.
  Trigger: Use cuando agregue un endpoint, tipo, query o mutación GraphQL en cualquiera de las APIs.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al agregar un nuevo Query o Mutation en `bruno-brown-bk`, `internal-api` u `orders-api`.
- Al modificar o definir Types en GraphQL usando el builder de Pothos.

## Critical Patterns

- **Thin Resolvers (Resolvers Delgados)**: Los resolvers GraphQL están estrictamente limitados a recibir los parámetros HTTP/GQL y retornarlos. NO contienen lógica de negocio.
- **Responsabilidad Clara**: El resolver debe delegar el 100% de la lógica a la capa de Servicios pasando los argumentos (DTOs). El resolver NUNCA habla con la DB directamente.
- **Separación de Capas**: Mantener la definición de los inputs y tipos fuera de la lógica interna de los servicios.

## Code Examples

### DO: Resolver que delega al servicio

```typescript
builder.mutationField('createOrder', (t) => t.field({
  type: OrderObject,
  args: { input: t.arg({ type: CreateOrderInput, required: true }) },
  resolve: async (root, args, ctx) => {
    // 100% de la lógica delegada al servicio respectivo
    return await ctx.services.orderService.create(args.input);
  }
}));
```

### DON'T: Resolver inflado con lógica condicional / uso de base de datos

```typescript
// ANTI-PATTERN: Lógica y validación en la capa GraphQL
resolve: async (root, args, ctx) => {
  if (args.input.amount <= 0) throw new Error("Invalid amount");
  
  const user = await ctx.prisma.user.findUnique({ where: { id: ctx.userId } });
  if (!user) throw new Error("User not found");
  
  // NUNCA procesar la lógica de negocio aquí.
}
```
