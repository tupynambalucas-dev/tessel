<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tessel Platforms Agent Context Router (`tessel/platforms`)

Layer-2 context router for `tessel/platforms/`, coordinating thin host runtime shells (`@tessel/platform-web` and `@tessel/platform-desktop`) that mount `@tessel/hub` and `@tessel/game`.

## Verification Commands (Commands-First)

```bash
pnpm --filter "./platforms/*" typecheck
pnpm --filter "./platforms/*" build
```

## Architectural Boundaries & Ubiquitous Language

- **Thin Host Shells**: Platform packages handle environment bootstrapping, viewport layout, and native packaging (`Vite 8` for web, `Electron 41` + `electron-vite` for desktop) while delegating social UI to `@tessel/hub` and 3D spatial simulation to `@tessel/game`.
- **Shared Contracts & Tokens**: Both shells consume Zod schemas from `@tessel/core` and brand styling from `@tessel/studio`.

## Bounded Context Navigation

| Layer | Structural Unit               | Context Router                             | Documentation                              | Responsibility                                                           |
| :---: | :---------------------------- | :----------------------------------------- | :----------------------------------------- | :----------------------------------------------------------------------- |
| **1** | **Monorepo Root (`../`)**     | [`../AGENTS.md`](../AGENTS.md)             | [`../README.md`](../README.md)             | Workspace orchestration, strict catalogs, and global pipeline scripts.   |
| **2** | **Platforms Subsystem (`.`)** | [`AGENTS.md`](./AGENTS.md)                 | [`README.md`](./README.md)                 | Host platform shells index and boundary rules.                           |
| **3** | **Desktop (`desktop/`)**      | [`desktop/AGENTS.md`](./desktop/AGENTS.md) | [`desktop/README.md`](./desktop/README.md) | `@tessel/platform-desktop`: Electron 41 + `electron-vite` desktop shell. |
| **3** | **Web (`web/`)**              | [`web/AGENTS.md`](./web/AGENTS.md)         | [`web/README.md`](./web/README.md)         | `@tessel/platform-web`: Vite 8 + React 19 browser shell.                 |

## Operational & Security Guardrails

- **No Domain Logic in Shells**: Keep business logic, state machines, and 3D world code inside `packages/*`; shells should only wire host providers, routing, and native bridges.
- **Strict Catalogs**: Resolve all dependencies through `catalog:` entries in [`../pnpm-workspace.yaml`](../pnpm-workspace.yaml).

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
