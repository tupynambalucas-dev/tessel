<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Tessel Social Hub Agent Context Router (`@tessel/hub`)

Layer-3 context router for `@tessel/hub` (`packages/hub/`), the asynchronous social network UI layer, timeline components, private messaging interfaces, and Zustand state stores.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/hub typecheck
pnpm --filter @tessel/hub lint
pnpm --filter @tessel/hub build
```

## Architectural Boundaries & Ubiquitous Language

- **Shared Social UI**: Provides React 19 components, GSAP animations, and i18next localization consumed by both `@tessel/platform-web` and `@tessel/platform-desktop`.
- **Contract-Driven Identity & Feeds**: Backs auth, profile, and feed interactions with `@tessel/core` Zod v4 schemas and `@tessel/studio` design tokens.
- **Reactive State**: Coordinates social notifications and room matchmaking transitions with `@tessel/game` via Zustand stores.

## Navigation Table

| Layer | Structural Unit                 | Context Router                           | Documentation                            | Responsibility                                                  |
| :---: | :------------------------------ | :--------------------------------------- | :--------------------------------------- | :-------------------------------------------------------------- |
| **1** | **Monorepo Root (`../../`)**    | [`../../AGENTS.md`](../../AGENTS.md)     | [`../../README.md`](../../README.md)     | Workspace orchestration, catalogs, and global pipeline scripts. |
| **2** | **Packages Subsystem (`../`)**  | [`../AGENTS.md`](../AGENTS.md)           | [`../README.md`](../README.md)           | Shared domain packages boundary rules and navigation.           |
| **3** | **Social Hub (`.`)**            | [`AGENTS.md`](./AGENTS.md)               | [`README.md`](./README.md)               | Social UI exports, usage, and build scripts.                    |
| **3** | **Core Contracts (`../core/`)** | [`../core/AGENTS.md`](../core/AGENTS.md) | [`../core/README.md`](../core/README.md) | Shared Zod v4 contracts and state machines.                     |

## Operational & Security Guardrails

- **Host-Agnostic UI**: Never couple components to Electron IPC or Vite-only globals; consume shared tokens from `@tessel/studio` and contracts from `@tessel/core`.
- **3-Layer Ceiling**: Never create child `AGENTS.md` or boilerplate `README.md` files inside `src/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
