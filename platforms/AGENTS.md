<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/platforms. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel platforms Agent Context Router (`tessel/platforms`)

Layer-2 context router for `tessel/platforms/`: Desktop and web delivery platforms for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm build
```

## Platform Navigation

- [`desktop/AGENTS.md`](./desktop/AGENTS.md) ([`README.md`](./desktop/README.md)): Electron desktop host shell.
- [`web/AGENTS.md`](./web/AGENTS.md) ([`README.md`](./web/README.md)): Vite + React browser host shell.

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
