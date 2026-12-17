<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/packages/game. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel packages/game Agent Context Router (`tessel/packages/game`)

Layer-3 context router for `tessel/packages/game/`: Core game simulation and rendering domain package for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/game typecheck
pnpm --filter @tessel/game build
```

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
