<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/knowledge-base. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel knowledge-base Agent Context Router (`tessel/knowledge-base`)

Layer-2 context router for `tessel/knowledge-base/`: Docusaurus documentation and lore/architecture knowledge base for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/knowledge-base typecheck
pnpm --filter @tessel/knowledge-base build
```

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
