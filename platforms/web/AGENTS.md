<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Tessel Web Client Shell Agent Context Router (`@tessel/platform-web`)

Layer-3 context router for `@tessel/platform-web` (`platforms/web/`), the Vite 8 + React 19 browser host shell that initializes `@tessel/game` and `@tessel/hub`.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/platform-web typecheck
pnpm --filter @tessel/platform-web lint
pnpm --filter @tessel/platform-web build
```

## Architectural Boundaries & Ubiquitous Language

- **Thin Browser Host**: Bootstraps the React Three Fiber WebGPU canvas (`@tessel/game`) and mounts `@tessel/hub` social views inside browser environment providers (`src/App.tsx`, `src/main.tsx`).
- **Bundler & Styling**: Uses Vite 8 (`@vitejs/plugin-react-swc` + `@tailwindcss/vite`) and consumes brand tokens from `@tessel/studio` and contracts from `@tessel/core`.

## Navigation Table

| Layer | Structural Unit                 | Context Router                       | Documentation                        | Responsibility                                                  |
| :---: | :------------------------------ | :----------------------------------- | :----------------------------------- | :-------------------------------------------------------------- |
| **1** | **Monorepo Root (`../../`)**    | [`../../AGENTS.md`](../../AGENTS.md) | [`../../README.md`](../../README.md) | Workspace orchestration, catalogs, and global pipeline scripts. |
| **2** | **Platforms Subsystem (`../`)** | [`../AGENTS.md`](../AGENTS.md)       | [`../README.md`](../README.md)       | Delivery shells boundary rules and navigation.                  |
| **3** | **Web Shell (`.`)**             | [`AGENTS.md`](./AGENTS.md)           | [`README.md`](./README.md)           | Vite 8 configuration, dev server (`5173`), and build scripts.   |

## Operational & Security Guardrails

- **No Domain Coupling**: Keep core contracts and simulation logic in `packages/*`; never hardcode backend secrets into browser bundles.
- **3-Layer Ceiling**: Never create child `AGENTS.md` or boilerplate `README.md` files inside `src/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
