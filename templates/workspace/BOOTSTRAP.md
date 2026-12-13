# Bootstrap — workspace (parent)

Read-only orientation. After this file: **stop** unless the owner named a workshop to enter.

Skill: `workspace-bootstrap`. This file is the classification source of truth.

## 1. Parent path

Record the workspace root (the folder that contains workshops). Do not assume a machine-specific path.

## 2. Vault and extract pointers

Read `workspace.env` if present.

### Vault (`KNOWLEDGE_VAULT`)

| Value | Report as |
|-------|-----------|
| Unset or empty | **not configured** — this is **COMPLETE**, not a defect |
| Set to an existing folder | **linked** — do not open the vault unless the session is knowledge work |
| Set but missing on disk | **NEEDS ATTENTION** |

Do not create a vault from this bootstrap.

### Extract (`AAMS_EXTRACT`)

Path to the portable grammar repo (three markers: `templates/workspace/`, `templates/workshop/`, `skills/workspace-bootstrap/`). Relative paths resolve against the parent.

| Value | Report as |
|-------|-----------|
| Unset or empty | Scan **top-level** siblings for the three markers. Extract may be **none**. |
| Set to an existing folder that has the three markers | **linked** (may be nested under a workshop) |
| Set but missing, or markers fail | **NEEDS ATTENTION** |

Do not call the extract a workshop even when it nests under one.

## 3. Sibling glance (not a full inventory)

Top-level only. Re-count from disk; a dated README glance can be stale. First matching class wins. Do not open nested trees. Do not rewrite leftovers. Do not load a knowledge-vault portfolio map from this bootstrap (portfolio maps belong to the vault when one is linked). Incomplete-factory class stays valid even if this instance currently has none.

If `AAMS_EXTRACT` is linked, do **not** also require a top-level extract sibling.

| Class | How to recognize | Report as |
|-------|------------------|-----------|
| **Vault** | Name matches `KNOWLEDGE_VAULT`, or the folder has a knowledge tree (numbered `00_`–`10_` layers) | vault (optional) |
| **Extract** | Has `templates/workspace/` **and** `templates/workshop/` **and** `skills/workspace-bootstrap/` | extract (not a workshop). Prefer `AAMS_EXTRACT` when set. |
| **Workshop** | Has `README.md` **and** `BOOTSTRAP.md`, and is not the extract | workshop |
| **Incomplete factory** | Has `BOOTSTRAP.md` **without** `README.md` | incomplete factory — **not** a leftover |
| **Out of scope** | Everything else (README-only, dumps, archives, `.grok`) | out of scope |

`AGENTS.md` is optional. A workshop without it is still a workshop.

A nested extract does not make its parent workshop a vault. Do not put numbered vault layers on a workshop root.

## 4. Loose files (parent root only)

Top-level **files** that are not workspace contracts. **Folders are not loose** (workshops, leftovers, `.grok`, the vault, the extract — already classified in §3).

**Contracts (not loose):** `README.md`, `AGENTS.md`, `BOOTSTRAP.md`, `workspace.env`, `workspace.env.example`.

Report short names only. **none** if there are no such files. Presence is not a defect and does not lower status.

Do not open the files. Do not propose a workshop or vault destination. Do not write an index. Do not recurse.

## 5. Active workshop

If the owner named one, record it. If not, record **none** and stop. Do not pick a default factory. **none** does not lower status to PARTIAL.

## 6. Status report

1. Parent path
2. Vault: `linked` | `not configured` | missing-path
3. Extract: `linked` (path) | `none` | missing-path
4. Sibling glance by class (short names; no payload)
5. Loose files at parent root: names | none
6. Active workshop: name | none
7. Bootstrap Status: **COMPLETE** | PARTIAL | **NEEDS ATTENTION**
8. Next action (usually: stop, or enter a named workshop BOOTSTRAP)

| Status | When |
|--------|------|
| COMPLETE | Parent readable; glance finished; vault linked **or** not configured; extract linked **or** none. Active workshop may be **none**. |
| PARTIAL | Parent readable but this folder has no `BOOTSTRAP.md` (contracts not applied). Still stop. |
| NEEDS ATTENTION | Parent missing; or `KNOWLEDGE_VAULT` / `AAMS_EXTRACT` set but that path is missing or extract markers fail. |

**COMPLETE** with an empty vault is the happy path.

## 7. Stop

Do not harvest. Do not run workshop tools. Do not promote notes from here.
