# Workshop (generic factory)

This folder **executes** work. Method memory lives in the optional knowledge vault, or in `docs/` if no vault is linked.

Rename this folder when copying. Name a payload folder in this README when this factory has one. Do not copy another workshop’s tree (`projects/`, `papers/`, `devices/`, …) unless a later harvest says so.

## Layout

```text
<Workshop>/
├── README.md
├── BOOTSTRAP.md
├── AGENTS.md
└── docs/                 # doctrine only
    ├── conventions.md
    ├── knowledge-promotion.md
    └── workshop-status.md
```

The scaffold has no payload directory. Payload is not dumped at workshop root. When this factory has items, document the folder name here and in `AGENTS.md` / `BOOTSTRAP.md`.

| Stays at workshop root | Lives under the folder this factory documents |
|------------------------|-----------------------------------------------|
| Contracts, shared `docs/`, optional shared tools *if this factory adds them* | Active items, binaries, client/ops payload |

## Session start

[`BOOTSTRAP.md`](BOOTSTRAP.md).

## Dual system

**This repo executes; the vault remembers method** (when linked). Promote per [`docs/knowledge-promotion.md`](docs/knowledge-promotion.md). Do not clone a knowledge vault here.

The workshop status card is [`docs/workshop-status.md`](docs/workshop-status.md). Atoms and maps still go only to the vault.
