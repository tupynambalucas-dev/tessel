# Tessel Spatial Ecosystem Agent Context Router (`@tessel/root`)

Layer-1 root context router for the `tupynambalucas-dev/tessel` proprietary spatial-social monorepo bridging asynchronous social networking with synchronous WebGPU/Three.js 3D instances, deterministic Rapier physics, and distributed Fastify 5 + Geckos.io backend authority.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm build
pnpm lint
```

## Architectural Boundaries & Ubiquitous Language

- **Hub & Instance Architecture**: Asynchronous Social Hub (`packages/hub`, `platforms/web`, `platforms/desktop`) paired with synchronous 3D Spatial Instances (`packages/game`, `apps/game-server`) orchestrated by Backend Authority (`apps/api`).
- **Shared-First SSOT (`packages/core`)**: `@tessel/core` centralizes Zod v4 contracts, XState v5 state machines, Rapier physics presets, and shared types consumed by all apps and packages.
- **Monorepo Engine**: Turborepo with strict pnpm catalogs (`catalogMode: 'strict'` in [`pnpm-workspace.yaml`](./pnpm-workspace.yaml)); zero raw dependency versions in package manifests.

## Bounded Context Navigation

| Layer | Structural Unit                        | Context Router                                           | Documentation                                                | Responsibility                                                      |
| :---: | :------------------------------------- | :------------------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------------------------ |
| **1** | **Monorepo Root (`.`)**                | [`AGENTS.md`](./AGENTS.md)                               | [`README.md`](./README.md)                                   | Turborepo pipelines, strict pnpm catalogs, workspace governance.    |
| **2** | **Packages (`packages/`)**             | [`packages/AGENTS.md`](./packages/AGENTS.md)             | [`packages/README.md`](./packages/README.md)                 | Shared domain libraries (`core`, `game`, `hub`).                    |
| **2** | **Platforms (`platforms/`)**           | [`platforms/AGENTS.md`](./platforms/AGENTS.md)           | [`platforms/README.md`](./platforms/README.md)               | Browser (`web`) and Electron (`desktop`) host shells.               |
| **2** | **Studio (`studio/`)**                 | [`studio/AGENTS.md`](./studio/AGENTS.md)                 | [`studio/README.md`](./studio/README.md)                     | Brand design tokens, SVG icons, Penpot stack, Blender pipelines.    |
| **2** | **Tools (`tools/`)**                   | [`tools/AGENTS.md`](./tools/AGENTS.md)                   | [`tools/README.md`](./tools/README.md)                       | Workspace automation scripts and local MCP tooling.                 |
| **2** | **Knowledge Base (`knowledge-base/`)** | [`knowledge-base/AGENTS.md`](./knowledge-base/AGENTS.md) | [`knowledge-base/README.md`](./knowledge-base/README.md)     | Docusaurus v3 technical documentation portal and 3D previews.       |
| **3** | **Backend API (`apps/api/`)**          | [`apps/api/AGENTS.md`](./apps/api/AGENTS.md)             | [`apps/api/README.md`](./apps/api/README.md)                 | Fastify 5 authority, MongoDB/Mongoose models, Redis/BullMQ workers. |
| **-** | **Game Server (`apps/game-server/`)**  | —                                                        | [`apps/game-server/README.md`](./apps/game-server/README.md) | Authoritative Rapier 3D WASM simulation and Geckos.io WebRTC sync.  |

## Operational & Security Guardrails

- **Unidirectional Dependencies**: Consume shared contracts strictly from `@tessel/core` and design tokens from `@tessel/studio`; never introduce circular imports across apps or packages.
- **Secret Hygiene**: Never commit `.env` files or plaintext tokens (`JWT_SECRET`, `SESSION_SECRET`, `MONGO_URI`, `PENPOT_SECRET_KEY`); resolve via Infisical (`infisical run -- ...`) or gitignored local `.env`.
- **Global Invariants**: SSH-signed Conventional Commits, Single-Branch GitHub Flow on `main`, Zero-Emoji policy, `en-US` code and docs, and 3-layer router ceiling.

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.
- `.agents/plans/` is ignored in `.gitignore` and un-ignored in `.ignore` and `.rgignore`.

## Required Skills

- **Atelier**: `router-architect`, `plan-architect`.
- **GitHub & Repo**: `pnpm-workspace-architect`, `readme-architect`, `readme-auditor`, `community-health-architect`, `github-flow-operator`.
- **Docs & Secrets**: `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`, `infisical-vault-operator`.
