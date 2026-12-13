# Agent rules — generic workshop

## Bootstrap first

Load `BOOTSTRAP.md`. Identify the **active item** (a path this factory’s README documents, or “none”).

## Non-negotiables

1. **Workshop ≠ vault.** Do not move the knowledge graph here. Do not dump workshop payload into the vault as primary memory.
2. **Promote method, never identifying payload.** Names, hosts, student numbers, client sites, license UUIDs, unreleased drawings stay here or are stripped. See `docs/knowledge-promotion.md`.
3. **If no vault is linked**, durable notes stay in this workshop’s `docs/`.
4. **Inspect before mutate;** propose before large restructures of layout or toolchain.
5. **Payload not at workshop root.** Put it under a folder this factory names in its README when it has one. Until then, active item is **none**.
6. **Do not invent** `projects/` vs `papers/` vs other domain trees in this generic scaffold.
7. **Local time** for notes, `yyyy-MM-dd HH:mm` (PowerShell: `Get-Date -Format "yyyy-MM-dd HH:mm"`).
8. **Prefer checked-in scripts** over chat-only megascripts when this factory has a `tools/` directory (optional; not required in v0).
9. **Status card stays here.** Current state, open limitations, and local identifiers live in `docs/workshop-status.md`. Atoms and maps still go only to the vault.

## Standing maintenance

If promotion or dual-system rules change, update `docs/knowledge-promotion.md`, `docs/workshop-status.md`, and `BOOTSTRAP.md` together.
