<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Tessel Core Contracts Agent Context Router (`@tessel/core`)

Layer-3 context router for `@tessel/core` (`packages/core/`), the Single Source of Truth (SSOT) centralizing shared Zod v4 contracts, XState v5 state machines, Rapier physics constants, and i18n definitions.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/core typecheck
pnpm --filter @tessel/core lint
pnpm --filter @tessel/core build
```

## Architectural Boundaries & Ubiquitous Language

- **Shared-First Contract SSOT**: Guarantees 100% contract parity between asynchronous Social Hub runtimes (`@tessel/hub`, `@tessel/api`) and synchronous 3D Instances (`@tessel/game`, `@tessel/game-server`).
- **Domain Exports**: Houses Zod v4 validation schemas, deterministic XState v5 machines (matchmaking, room provisioning, character locomotion), Rapier 3D physics constants/bitmasks, and inferred TypeScript types.

## Navigation Table

| Layer | Structural Unit                | Context Router                       | Documentation                        | Responsibility                                                     |
| :---: | :----------------------------- | :----------------------------------- | :----------------------------------- | :----------------------------------------------------------------- |
| **1** | **Monorepo Root (`../../`)**   | [`../../AGENTS.md`](../../AGENTS.md) | [`../../README.md`](../../README.md) | Workspace orchestration, catalogs, and global pipeline scripts.    |
| **2** | **Packages Subsystem (`../`)** | [`../AGENTS.md`](../AGENTS.md)       | [`../README.md`](../README.md)       | Shared domain packages boundary rules and navigation.              |
| **3** | **Core Package (`.`)**         | [`AGENTS.md`](./AGENTS.md)           | [`README.md`](./README.md)           | Exported contracts, XState machines, physics presets, and scripts. |

## Operational & Security Guardrails

- **Zero Runtime Coupling**: Keep `@tessel/core` strictly platform-agnostic with zero browser, Electron, Fastify, or database dependencies.
- **3-Layer Ceiling**: Never create child `AGENTS.md` or boilerplate `README.md` files inside `src/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
