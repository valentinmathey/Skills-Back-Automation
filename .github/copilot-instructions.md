# GitHub Copilot Instructions

> **Auto-generated from AGENTS.md** - Do not edit directly.
> Run `./skills/setup.sh --copilot` to regenerate.

# Bruno Brown Monorepo AI Guide

> Single source of truth for AI assistants in this repository.
> Run `./skills/setup.sh --all` to sync these instructions to `CLAUDE.md`, `GEMINI.md`, `CODEX.md`, and `.github/copilot-instructions.md`.

## Repository Overview

This repository is an Nx monorepo focused on backend services for Bruno Brown.

### Applications

| Project | Purpose | Main stack |
|-------|-------------|------|
| `bruno-brown-bk` | Main backend with GraphQL, routes, and domain services | Express, GraphQL Yoga, Pothos |
| `internal-api` | Internal-facing API for operational workflows | Express, GraphQL Yoga, Pothos |
| `orders-api` | Order-focused API and supporting services | Express, GraphQL Yoga, Pothos |

### Shared Packages

| Package | Purpose | Notes |
|-------|-------------|------|
| `access-data` | Shared Prisma client, DTOs, enums, utils, templates, DB config | Central data layer for the monorepo |
| `contabilium` | Contabilium integration logic | Billing/accounting integration |
| `notifications` | Notification helpers and transport logic | Email and operational notifications |

## Architecture Notes

- Nx is the workspace orchestrator. Prefer `nx run <project>:<target>` and `nx build <project>` over ad hoc commands.
- The shared Prisma schema lives in `packages/access-data/src/lib/db/schema.prisma`.
- `access-data` exports Prisma models, DTOs, enums, shared services, logger helpers, and utility functions used by the apps.
- The apps follow a similar structure: `config/`, `graphql/`, `services/`, `data/`, and `server` bootstrap files.
- GraphQL is built with Pothos and Yoga. Resolver and type changes often require matching updates in app-level `graphql/` folders and shared data access code.
- Business logic is distributed between app-level services and shared services inside `packages/access-data`.

## Available Skills

### Repository Skills

| Skill | Description | File |
|-------|-------------|------|
| `skill-creator` | Create new repository skills with monorepo-aware structure and triggers | [SKILL.md](skills/skill-creator/SKILL.md) |
| `skill-registry` | Build/update a local registry of available skills and project conventions | [SKILL.md](skills/skill-registry/SKILL.md) |
| `bb-nx-workspace` | Límites, propósito y responsabilidades de cada app y paquete. | [SKILL.md](skills/bb-nx-workspace/SKILL.md) |
| `bb-access-data` | Estandariza el uso de la base de datos centralizada y DTOs en Prisma. | [SKILL.md](skills/bb-access-data/SKILL.md) |
| `bb-graphql-pothos` | Reglas estrictas para resolvers delgados con GraphQL y Pothos. | [SKILL.md](skills/bb-graphql-pothos/SKILL.md) |
| `bb-service-layer` | Manejo de lógica de negocio y procesamiento asíncrono en batch. | [SKILL.md](skills/bb-service-layer/SKILL.md) |
| `bb-tech-typescript` | Forzar tipos estrictos, evitar any y ReturnTypes explícitos. | [SKILL.md](skills/bb-tech-typescript/SKILL.md) |
| `bb-tech-prisma` | Soft deletes y declaraciones de índices forzosas. | [SKILL.md](skills/bb-tech-prisma/SKILL.md) |
| `bb-tech-pothos` | Resolución del problema N+1 en GraphQL con Pothos Dataloaders. | [SKILL.md](skills/bb-tech-pothos/SKILL.md) |
| `bb-tech-express` | Sanitización de APIs de error backend Node.js y Express. | [SKILL.md](skills/bb-tech-express/SKILL.md) |
| `bb-tech-error-handling` | Errores robustos usando NotFoundError, Logging y Sanitizado. | [SKILL.md](skills/bb-tech-error-handling/SKILL.md) |
| `bb-backoffice-payments` | Reglas del Backoffice para Cuentas corrientes y manejo FIFO. | [SKILL.md](skills/bb-backoffice-payments/SKILL.md) |

## Expected Assistant Behavior

- Read this file first when working in the repo.
- Prefer repository-local skills before generic advice.
- Use project terminology from this monorepo: apps, packages, GraphQL, Prisma, access-data, orders, notifications.
