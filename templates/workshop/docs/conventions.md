# Conventions (generic workshop)

Keep this file **domain-free**. Add factory-specific pins in a separate `docs/` note, not by overwriting this scaffold.

## Time

Session notes and changelogs use local time, `yyyy-MM-dd HH:mm` (PowerShell example: `Get-Date -Format "yyyy-MM-dd HH:mm"`).

## Propose-before-write

Large layout changes, toolchain swaps, and mass moves need owner approval. Inspect existing work before mutating it.

## `docs/` vs payload

| `docs/` | Payload folder (named in this factory’s README when it exists) |
|---------|----------------------------------------------------------------|
| Doctrine, promotion rule, session handoffs that are *method*. Status card (`workshop-status.md`) stays in `docs/`. It is not promoted. | Active items, binaries, confidential payload |

Do not put client/ops dumps in `docs/`. Do not dump payload at workshop root.

## Nested bootstrap

A leaf under a documented payload folder **may** grow its own `README` / `BOOTSTRAP`. That is allowed. It is **not** required by this template.
