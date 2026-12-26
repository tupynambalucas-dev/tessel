<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Tessel Desktop Client Shell Agent Context Router (`@tessel/platform-desktop`)

Layer-3 context router for `@tessel/platform-desktop` (`platforms/desktop/`), the cross-platform Electron 41 desktop host shell built with `electron-vite`, React 19, and `electron-builder`.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/platform-desktop typecheck
pnpm --filter @tessel/platform-desktop build
```

## Architectural Boundaries & Ubiquitous Language

- **Process Separation**: Strictly isolates Electron `src/main/` (process lifecycle, native windows), `src/preload/` (context-isolated IPC bridges), and `src/renderer/` (React 19 + WebGPU UI hosting `@tessel/hub` and `@tessel/game`).
- **Shared Dependencies**: Consumes domain logic from `@tessel/hub`, `@tessel/game`, `@tessel/core`, and `@tessel/studio`.

## Navigation Table

| Layer | Structural Unit                 | Context Router                       | Documentation                        | Responsibility                                                  |
| :---: | :------------------------------ | :----------------------------------- | :----------------------------------- | :-------------------------------------------------------------- |
| **1** | **Monorepo Root (`../../`)**    | [`../../AGENTS.md`](../../AGENTS.md) | [`../../README.md`](../../README.md) | Workspace orchestration, catalogs, and global pipeline scripts. |
| **2** | **Platforms Subsystem (`../`)** | [`../AGENTS.md`](../AGENTS.md)       | [`../README.md`](../README.md)       | Delivery shells boundary rules and navigation.                  |
| **3** | **Desktop Shell (`.`)**         | [`AGENTS.md`](./AGENTS.md)           | [`README.md`](./README.md)           | Electron architecture, local launch, and packaging scripts.     |

## Operational & Security Guardrails

- **Context Isolation**: Keep Electron `contextIsolation: true` and `nodeIntegration: false`; expose only minimal typed IPC APIs via `src/preload/`.
- **3-Layer Ceiling**: Never create child `AGENTS.md` or boilerplate `README.md` files inside `src/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
