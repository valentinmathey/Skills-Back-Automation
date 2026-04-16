---
name: bb-tech-typescript
description: >
  Mejores prácticas de TypeScript. Forzar tipos estrictos, evitar 'any' y definir ReturnTypes.
  Trigger: Use al escribir lógica centralizada en servicios, DTOs o utilidades compartidas.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Al tipar respuestas de métodos y servicios.
- Al procesar payloads externos (Ej. de Contabilium o Webhooks).
- Al modelar entidades de negocio no cubiertas por Prisma.

## Critical Patterns

- **`any` está prohibido:** Nunca usar `any` o `@ts-ignore`. Frente a datos sin estructura, se debe usar `unknown` e implementar validaciones manuales o esquemas (como Zod) en tiempo de ejecución.
- **Tipado Intencional (ReturnTypes):** Todos los métodos públicos dentro de las clases `XService` deben declarar explícitamente su tipo de retorno (ej. `Promise<OrderDTO>`). Evitar la auto-inferencia excesiva en API de contrato.
- **Interfaces preferenciales:** Usar `interface` en lugar de `type` para declarar diccionarios genéricos y modelos ya que facilitan el mergeo y el debugging unificado.

## Code Examples

### DO: Tipado explícito y unknown

```typescript
export class ExampleService {
  async fetchExternalData(payload: unknown): Promise<ResultInterface> {
    if (typeof payload === 'object' && payload !== null && 'id' in payload) {
      return { success: true, ref: payload.id as string };
    }
    throw new Error('Invalid payload');
  }
}
```

### DON'T: Omitir los retornos o usar any

```typescript
// ANTI-PATTERN
export class ExampleService {
  async fetchExternalData(payload: any) { // Mal uso de Any y falta de ReturnType
    return payload.data;
  }
}
```
