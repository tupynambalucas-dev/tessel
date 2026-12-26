<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tessel Backend Authority Agent Context Router (`@tessel/api`)

Layer-3 context router for `@tessel/api` (`apps/api/`), the stateless Fastify v5 backend authority handling authentication, social graph persistence, Redis/BullMQ queues, and Dedicated Game Server (DGS) matchmaking orchestration.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/api typecheck
pnpm --filter @tessel/api lint
pnpm --filter @tessel/api build
```

## Architectural Boundaries & Ubiquitous Language

- **Persistent Authority**: Owns MongoDB/Mongoose document models (`src/models/`), Redis caching, and BullMQ background job queues (`src/config/`).
- **Bounded Domains (`src/domains/`)**: Isolates `auth` (JWT/session lifecycle, CSRF), `social` (timelines, friendships, feed interactions), and `rooms` (spatial room registry, matchmaking, DGS provisioning).
- **Contract-Driven Validation**: Validates all request and response payloads against shared Zod v4 schemas exported by `@tessel/core`.

## Navigation Table

| Layer | Structural Unit                             | Context Router                                                   | Documentation                                                    | Responsibility                                                       |
| :---: | :------------------------------------------ | :--------------------------------------------------------------- | :--------------------------------------------------------------- | :------------------------------------------------------------------- |
| **1** | **Monorepo Root (`../../`)**                | [`../../AGENTS.md`](../../AGENTS.md)                             | [`../../README.md`](../../README.md)                             | Workspace orchestration, catalogs, and global pipeline scripts.      |
| **3** | **Backend API (`.`)**                       | [`AGENTS.md`](./AGENTS.md)                                       | [`README.md`](./README.md)                                       | Fastify v5 authority architecture, domains, env config, and scripts. |
| **3** | **Core Contracts (`../../packages/core/`)** | [`../../packages/core/AGENTS.md`](../../packages/core/AGENTS.md) | [`../../packages/core/README.md`](../../packages/core/README.md) | Shared Zod v4 contracts, XState machines, and types.                 |

## Operational & Security Guardrails

- **Unidirectional Contracts**: Import shared schemas exclusively from `@tessel/core`; never duplicate validation contracts inside `apps/api`.
- **Secret Hygiene**: Never commit `MONGO_URI`, `JWT_SECRET`, or `SESSION_SECRET`; inject via Infisical or gitignored `.env`.
- **3-Layer Ceiling**: Never create child `AGENTS.md` or boilerplate `README.md` files under `src/`.

## Required Skills

- `pnpm-workspace-architect`, `infisical-vault-operator`, `router-architect`, `readme-architect`.
