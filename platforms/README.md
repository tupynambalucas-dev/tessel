# Tessel Delivery Platforms (`tessel/platforms`)

Host runtime shells (`@tessel/platform-web` and `@tessel/platform-desktop`) that bootstrap the `@tessel/hub` social layer and `@tessel/game` WebGPU 3D spatial engine.

---

## 1. Platforms & Navigation

| Package                    | Path                 | Documentation                              | Agent Context                              | Responsibility                                              |
| :------------------------- | :------------------- | :----------------------------------------- | :----------------------------------------- | :---------------------------------------------------------- |
| `@tessel/platform-web`     | `platforms/web/`     | [`web/README.md`](./web/README.md)         | [`web/AGENTS.md`](./web/AGENTS.md)         | Vite 8 + React 19 browser host shell.                       |
| `@tessel/platform-desktop` | `platforms/desktop/` | [`desktop/README.md`](./desktop/README.md) | [`desktop/AGENTS.md`](./desktop/AGENTS.md) | Electron 41 + `electron-vite` cross-platform desktop shell. |

---

## 2. Governance & Context

- [Context Router](./AGENTS.md)
- [Tessel Root Documentation](../README.md)
