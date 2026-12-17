<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/apps/api. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel apps/api Agent Context Router (`tessel/apps/api`)

Layer-3 context router for `tessel/apps/api/`: Backend API service for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/api typecheck
pnpm --filter @tessel/api build
```

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
