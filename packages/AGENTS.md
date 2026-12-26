<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
  <system-instruction>
    AGENT: You are operating in tessel/packages. If you have not read the parent AGENTS.md file(s) in this session, stop now and read them before proceeding. Global and subsystem constraints are mandatory.
  </system-instruction>
</context-hierarchy>

# Tessel packages Agent Context Router (`tessel/packages`)

Layer-2 context router for `tessel/packages/`: Shared domain packages (core, game engine, hub) for Tessel.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm build
```

## Package Navigation

- [`core/AGENTS.md`](./core/AGENTS.md) ([`README.md`](./core/README.md)): Shared contracts, Zod schemas, XState machines, and physics presets.
- [`game/AGENTS.md`](./game/AGENTS.md) ([`README.md`](./game/README.md)): Three.js WebGPU / TSL spatial canvas and Rapier physics engine.
- [`hub/AGENTS.md`](./hub/AGENTS.md) ([`README.md`](./hub/README.md)): Asynchronous social hub UI layer and state synchronization.

## Operational Guardrails

- Keep dependencies unidirectional and consume shared contracts from `packages/core`.
- See [`README.md`](./README.md) for package overview and local usage.

## Required Skills

- `router-architect`, `readme-architect`, `pnpm-workspace-architect`.
