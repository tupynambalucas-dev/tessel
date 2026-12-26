<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Tessel Knowledge Base Agent Context Router (`@tessel/knowledge-base`)

Layer-2 context router for `@tessel/knowledge-base` (`knowledge-base/`), the internal Docusaurus v3 technical documentation portal and interactive React Three Fiber 3D component showcase.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/knowledge-base typecheck
pnpm --filter @tessel/knowledge-base build
```

## Architectural Boundaries & Ubiquitous Language

- **Documentation Portal**: Built on Docusaurus 3.10 (`@docusaurus/core`, `@docusaurus/faster`, `@docusaurus/theme-mermaid`) serving engineering architecture, product specifications, and release notes (`docs/`, `releases/`).
- **Interactive 3D Previews**: Embeds `@react-three/fiber` and `@react-three/drei` live scenes inside MDX pages and custom landing pages (`src/pages/`).
- **Design Tokens**: Consumes brand styling and tokens exclusively from `@tessel/studio`.

## Navigation Table

| Layer | Structural Unit           | Context Router                               | Documentation                                | Responsibility                                                            |
| :---: | :------------------------ | :------------------------------------------- | :------------------------------------------- | :------------------------------------------------------------------------ |
| **1** | **Monorepo Root (`../`)** | [`../AGENTS.md`](../AGENTS.md)               | [`../README.md`](../README.md)               | Workspace orchestration, catalogs, and global pipeline scripts.           |
| **2** | **Knowledge Base (`.`)**  | [`AGENTS.md`](./AGENTS.md)                   | [`README.md`](./README.md)                   | Docusaurus portal setup, localization scripts (`en`, `pt-BR`), and stack. |
| **2** | **Studio (`../studio/`)** | [`../studio/AGENTS.md`](../studio/AGENTS.md) | [`../studio/README.md`](../studio/README.md) | Brand design tokens and icons consumed by the portal.                     |

## Operational & Security Guardrails

- **MDX v3 Compliance**: Ensure all MDX files compile cleanly under Docusaurus v3 with zero broken internal links and zero Unicode emojis.
- **Anti-Proliferation**: Never create `AGENTS.md` or boilerplate `README.md` files inside `docs/`, `releases/`, or `src/`.

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`, `router-architect`, `readme-architect`.
