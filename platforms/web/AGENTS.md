<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/platforms/web. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel platforms/web Agent Context Router (`tessel/platforms/web`)

Layer-3 context router for `tessel/platforms/web/`: Web browser runtime shell for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tessel/platform-web typecheck
pnpm --filter @tessel/platform-web build
```

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
