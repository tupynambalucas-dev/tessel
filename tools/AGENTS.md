<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tessel Workspace Tools Agent Context Router (`@tessel/tools`)

Layer-2 context router for `@tessel/tools` (`tools/`), providing developer automation utilities, asset code generators (`scripts/`), and local MCP container infrastructure (`mcp/`).

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/tools typecheck
```

## Architectural Boundaries & Ubiquitous Language

- **Code Generation (`scripts/`)**: Houses automated React icon and studio asset barrel generators consumed during design-system updates.
- **Local MCP Infrastructure (`mcp/`)**: Maintains isolated container compose definitions (`mcp/compose.yaml`) for local design and repository inspection bridges.

## Navigation Table

| Layer | Structural Unit           | Context Router                               | Documentation                                | Responsibility                                                     |
| :---: | :------------------------ | :------------------------------------------- | :------------------------------------------- | :----------------------------------------------------------------- |
| **1** | **Monorepo Root (`../`)** | [`../AGENTS.md`](../AGENTS.md)               | [`../README.md`](../README.md)               | Workspace orchestration, catalogs, and global pipeline scripts.    |
| **2** | **Workspace Tools (`.`)** | [`AGENTS.md`](./AGENTS.md)                   | [`README.md`](./README.md)                   | Automation scripts, MCP compose setup, and typecheck usage.        |
| **2** | **Studio (`../studio/`)** | [`../studio/AGENTS.md`](../studio/AGENTS.md) | [`../studio/README.md`](../studio/README.md) | Target asset barrels and design tokens maintained by tool scripts. |

## Operational & Security Guardrails

- **Tooling-Only Scope**: Never import `@tessel/tools` into production runtime apps (`apps/*`, `packages/*`, `platforms/*`).
- **Secret Hygiene**: Never commit credentials or tokens into `mcp/` compose files or automation scripts.

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `pnpm-workspace-architect`, `router-architect`, `readme-architect`.
