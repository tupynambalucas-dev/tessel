<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tessel Packages Agent Context Router (`tessel/packages`)

Layer-2 context router for `tessel/packages/`, coordinating shared domain libraries (`@tessel/core`, `@tessel/game`, `@tessel/hub`) consumed by host platforms and backend services.

## Verification Commands (Commands-First)

```bash
pnpm --filter "./packages/*" typecheck
pnpm --filter "./packages/*" lint
pnpm --filter "./packages/*" build
```

## Architectural Boundaries & Ubiquitous Language

- **Shared-First Dependency Flow**: `packages/core` is the zero-UI Single Source of Truth (Zod v4 schemas, XState v5 machines, Rapier physics constants); `packages/game` and `packages/hub` consume `packages/core` and `studio` tokens without cross-coupling to host platform shells.
- **Spatial vs. Social Split**: Keep synchronous WebGPU/Three.js/Rapier simulation inside `packages/game` and asynchronous React 19 social UI and Zustand stores inside `packages/hub`.

## Bounded Context Navigation

| Layer | Structural Unit              | Context Router                       | Documentation                        | Responsibility                                                         |
| :---: | :--------------------------- | :----------------------------------- | :----------------------------------- | :--------------------------------------------------------------------- |
| **1** | **Monorepo Root (`../`)**    | [`../AGENTS.md`](../AGENTS.md)       | [`../README.md`](../README.md)       | Workspace orchestration, strict catalogs, and global pipeline scripts. |
| **2** | **Packages Subsystem (`.`)** | [`AGENTS.md`](./AGENTS.md)           | [`README.md`](./README.md)           | Shared domain packages index and boundary rules.                       |
| **3** | **Core (`core/`)**           | [`core/AGENTS.md`](./core/AGENTS.md) | [`core/README.md`](./core/README.md) | `@tessel/core`: Zod v4 contracts, XState v5 machines, physics presets. |
| **3** | **Game (`game/`)**           | [`game/AGENTS.md`](./game/AGENTS.md) | [`game/README.md`](./game/README.md) | `@tessel/game`: WebGPU/Three.js TSL spatial engine and Rapier physics. |
| **3** | **Hub (`hub/`)**             | [`hub/AGENTS.md`](./hub/AGENTS.md)   | [`hub/README.md`](./hub/README.md)   | `@tessel/hub`: Asynchronous social UI components and Zustand stores.   |

## Operational & Security Guardrails

- **Unidirectional Dependencies**: Never import `platforms/*` or `apps/*` from any package under `packages/`.
- **Strict Catalogs**: All dependencies MUST resolve through `catalog:` entries in [`../pnpm-workspace.yaml`](../pnpm-workspace.yaml).

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
