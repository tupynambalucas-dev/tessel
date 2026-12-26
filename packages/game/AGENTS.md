<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Tessel Spatial Engine Agent Context Router (`@tessel/game`)

Layer-3 context router for `@tessel/game` (`packages/game/`), the WebGPU-first 3D spatial simulation engine built on Three.js (TSL), React Three Fiber v9, Rapier 3D physics, XState v5, and Zustand.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/game typecheck
pnpm --filter @tessel/game lint
pnpm --filter @tessel/game build
```

## Architectural Boundaries & Ubiquitous Language

- **WebGPU & R3F Rendering (`src/canvas/`)**: Uses Three.js Node API / Three Shading Language (TSL) and React Three Fiber v9 for platform-agnostic 3D scene graphs mounted inside `@tessel/platform-web` and `@tessel/platform-desktop`.
- **Client Prediction & Simulation (`src/player/`, `src/world/`, `src/hooks/`)**: Executes deterministic client-side Rapier 3D WASM physics reconciled against authoritative `@tessel/game-server` snapshots.
- **Hybrid State (`src/store/`)**: Pairs XState v5 machines imported from `@tessel/core` with local Zustand reactive stores.

## Navigation Table

| Layer | Structural Unit                 | Context Router                           | Documentation                            | Responsibility                                                     |
| :---: | :------------------------------ | :--------------------------------------- | :--------------------------------------- | :----------------------------------------------------------------- |
| **1** | **Monorepo Root (`../../`)**    | [`../../AGENTS.md`](../../AGENTS.md)     | [`../../README.md`](../../README.md)     | Workspace orchestration, catalogs, and global pipeline scripts.    |
| **2** | **Packages Subsystem (`../`)**  | [`../AGENTS.md`](../AGENTS.md)           | [`../README.md`](../README.md)           | Shared domain packages boundary rules and navigation.              |
| **3** | **Spatial Engine (`.`)**        | [`AGENTS.md`](./AGENTS.md)               | [`README.md`](./README.md)               | Engine stack, directory layout, and build scripts.                 |
| **3** | **Core Contracts (`../core/`)** | [`../core/AGENTS.md`](../core/AGENTS.md) | [`../core/README.md`](../core/README.md) | Shared XState machines, Zod schemas, and Rapier physics constants. |

## Operational & Security Guardrails

- **Host-Agnostic Engine**: Never import Electron or platform-specific APIs directly; consume host capabilities via injected props/providers and shared contracts from `@tessel/core`.
- **3-Layer Ceiling**: Never create child `AGENTS.md` or boilerplate `README.md` files inside `src/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
