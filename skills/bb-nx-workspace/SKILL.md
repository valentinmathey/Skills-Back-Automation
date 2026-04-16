---
name: bb-nx-workspace
description: >
  Define los límites, propósito y responsabilidades de cada aplicación y paquete del monorepo.
  Trigger: Use cuando deba decidir en qué aplicación colocar nueva funcionalidad, módulos o servicios.
license: Apache-2.0
metadata:
  author: valentin mathey
  version: "1.0"
---

## When to Use

- Cuando se deba estructurar un nuevo módulo o característica.
- Cuando haya dudas sobre qué aplicación (`bruno-brown-bk`, `internal-api`, `orders-api`) debe exponer un endpoint.
- Para entender la dirección del flujo de dependencias entre Apps y Packages.

## Critical Patterns

- **`access-data` (Package)**: La capa principal de datos. Todo código que acceda a Prisma, defina Enums comunes, extienda DTOs base o manipule el esquema general DEBE ir aquí.
- **`bruno-brown-bk` (App)**: Backend principal y API del Backoffice. Aloja la lógica administrativa y el core general del negocio.
- **`internal-api` (App)**: Microservicio dedicado a la comunicación con la aplicación interna de trabajo (operarios, empleados, flujos internos).
- **`orders-api` (App)**: Microservicio dedicado exclusivamente a clientes externos (mayoristas y minoristas). Todo tráfico comercial/externo de clientes llega aquí.
- **Regla Estricta de Dependencia**: Los paquetes (`packages/*`) **NUNCA** deben importar de las aplicaciones (`apps/*`). Las aplicaciones son quienes consumen a `access-data`.

## Code Examples

*(No aplica código fuente nativo; este skill direcciona la arquitectura)*

## Commands

```bash
# Servir las aplicaciones en desarrollo
pnpm nx run bruno-brown-bk:serve
pnpm nx run internal-api:serve
pnpm nx run orders-api:serve

# Ver el grafo de dependencias
pnpm nx graph
```

## Resources

- Revisa los directorios `src/` de cada aplicación para ver cómo importan desde `@bruno-brown/access-data`.
