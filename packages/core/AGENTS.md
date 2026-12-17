<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/packages/core. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel packages/core Agent Context Router (`tessel/packages/core`)

Layer-3 context router for `tessel/packages/core/`: Shared TypeScript contracts and domain primitives for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/core typecheck
pnpm --filter @tessel/core build
```

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
