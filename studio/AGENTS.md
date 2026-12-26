<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tessel Design & Asset Studio Agent Context Router (`@tessel/studio`)

Layer-2 context router for `@tessel/studio` (`studio/`), housing brand design tokens, SVG React icon library, 3D Blender/VRoid pipelines, and self-hosted Penpot orchestration.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/studio typecheck
pnpm --filter @tessel/studio lint
```

## Architectural Boundaries & Ubiquitous Language

- **Design System Exports (`src/`)**: Exposes subpath entrypoints `@tessel/studio/icons`, `@tessel/studio/logos`, `@tessel/studio/tokens`, `@tessel/studio/tokens.css`, and `@tessel/studio/theme.css` (Tailwind v4 theme).
- **Creative Pipelines (`assets/`, `blender/`, `penpot/`)**: Hosts raw brand vectors, Blender/VRoid 3D scenes with MCP integration, and the self-hosted Penpot Docker Compose stack (`penpot/compose.yaml`).

## Navigation Table

| Layer | Structural Unit           | Context Router                 | Documentation                  | Responsibility                                                    |
| :---: | :------------------------ | :----------------------------- | :----------------------------- | :---------------------------------------------------------------- |
| **1** | **Monorepo Root (`../`)** | [`../AGENTS.md`](../AGENTS.md) | [`../README.md`](../README.md) | Workspace orchestration, catalogs, and global pipeline scripts.   |
| **2** | **Studio Package (`.`)**  | [`AGENTS.md`](./AGENTS.md)     | [`README.md`](./README.md)     | Subpath exports, Penpot container scripts, and env configuration. |

## Operational & Security Guardrails

- **Secret Hygiene**: Never commit `studio/penpot/.env` or plaintext `PENPOT_SECRET_KEY`, database URIs, or bucket credentials; inject via Infisical or gitignored `.env`.
- **Zero Runtime App Coupling**: Keep `@tessel/studio` free of application state or backend dependencies so every UI package can safely import its tokens and icons.

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `pnpm-workspace-architect`, `infisical-vault-operator`, `router-architect`, `readme-architect`.
