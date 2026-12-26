# Tessel Shared Packages (`tessel/packages`)

Shared domain packages (`@tessel/core`, `@tessel/game`, `@tessel/hub`) powering the Tessel spatial social ecosystem across web, desktop, and backend runtimes.

---

## 1. Packages & Navigation

| Package        | Path             | Documentation                        | Agent Context                        | Responsibility                                                                                    |
| :------------- | :--------------- | :----------------------------------- | :----------------------------------- | :------------------------------------------------------------------------------------------------ |
| `@tessel/core` | `packages/core/` | [`core/README.md`](./core/README.md) | [`core/AGENTS.md`](./core/AGENTS.md) | Single Source of Truth (SSOT) for Zod v4 schemas, XState v5 machines, and Rapier physics presets. |
| `@tessel/game` | `packages/game/` | [`game/README.md`](./game/README.md) | [`game/AGENTS.md`](./game/AGENTS.md) | WebGPU-first Three.js (TSL), React Three Fiber v9, and Rapier 3D spatial simulation engine.       |
| `@tessel/hub`  | `packages/hub/`  | [`hub/README.md`](./hub/README.md)   | [`hub/AGENTS.md`](./hub/AGENTS.md)   | Asynchronous React 19 social network UI layer, timelines, and Zustand state stores.               |

---

## 2. Governance & Context

- [Context Router](./AGENTS.md)
- [Tessel Root Documentation](../README.md)
