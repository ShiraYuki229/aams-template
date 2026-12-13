---
name: workspace-bootstrap
description: Read-only bootstrap of an Agentic Artifact Management workspace (parent folder of workshops plus optional knowledge vault). Classifies siblings as vault, extract, workshop, incomplete factory, or out of scope. Nested extract is found via AAMS_EXTRACT. Use at parent session start, /workspace-bootstrap, "bootstrap this workspace", or when parent-root files sit beside workshops. Empty vault is COMPLETE. Does not harvest or run workshop work.
---

# workspace-bootstrap

Read-only. Classification source of truth: `templates/workspace/BOOTSTRAP.md`. Do not invent extra steps.

## Do

1. Confirm the **parent** path (folder that contains workshops). Do not assume an owner machine path.
2. Read `workspace.env` if present.
   - Vault: `linked` | `not configured` | missing-path. Unset or empty `KNOWLEDGE_VAULT` → **not configured**. Status may still be **COMPLETE**.
   - Extract pointer: `AAMS_EXTRACT`. Relative paths resolve against the parent. Unset or empty → scan top-level siblings for the three markers (`templates/workspace/`, `templates/workshop/`, `skills/workspace-bootstrap/`). Set → that folder must exist **and** have the three markers, or status is **NEEDS ATTENTION**.
3. Glance **top-level** siblings only. **Re-count from disk**; a dated README glance can be stale. First match wins:
   - **Vault** — name matches `KNOWLEDGE_VAULT`, or has numbered `00_`–`10_` layers
   - **Extract** — three markers at that sibling, unless `AAMS_EXTRACT` already linked a nested extract (do not also require a top-level extract sibling)
   - **Workshop** — `README.md` and `BOOTSTRAP.md`, and not the extract
   - **Incomplete factory** — `BOOTSTRAP.md` without `README.md` (not a leftover). The class stays valid even if this instance currently has none.
   - **Out of scope** — everything else. Do not load a vault portfolio map from this skill.
4. List **loose files** at the parent root (see `templates/workspace/BOOTSTRAP.md` §4). Folders are not loose. Report names or **none**. Do not open, route, or write an index.
5. Record the owner’s **active workshop** or **none**. Do not pick a default. **none** is still COMPLETE.
6. Report: parent path; vault; extract; sibling glance by class; loose files; active workshop; **Bootstrap Status**; next action.
7. **Stop.**

## Do not

- Create a vault, a workshop, or `workspace.env`.
- Harvest factories or treat leftovers as defects.
- Call the extract a workshop (including when it nests under one).
- Recurse into workshops to hunt for an extract when `AAMS_EXTRACT` is unset.
- Call an incomplete factory a leftover.
- Treat loose files as leftover folders, or leftover folders as loose files.
- Open, route, or index loose files (no workshop/vault destination from this skill).
- Run workshop tools or enter a workshop BOOTSTRAP unless the owner just named that workshop as the next action.

## Status

| Status | When |
|--------|------|
| COMPLETE | Parent readable; glance finished (siblings + loose-files line, which may be **none**); vault linked **or** not configured; extract linked **or** none. Active workshop may be none. Loose files do not lower status. |
| PARTIAL | Parent readable but parent has no `BOOTSTRAP.md`. Still stop. |
| NEEDS ATTENTION | Parent missing; or `KNOWLEDGE_VAULT` / `AAMS_EXTRACT` set but path missing; or `AAMS_EXTRACT` set but three markers fail |
