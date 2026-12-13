---
name: new-workshop
description: Copy the generic Agentic Artifact Management workshop scaffold to a new sibling folder under a workspace parent. Propose-before-write. Reads the extract from AAMS_EXTRACT when set. Does not migrate existing messy folders or invent a payload tree (projects/, papers/, work/). Use when creating a new workshop, /new-workshop, or "scaffold a factory folder".
---

# new-workshop

Contracts: extract `templates/workshop/` (copy that tree). Parent rules: extract `templates/workspace/AGENTS.md`.

Resolve the extract: `AAMS_EXTRACT` in the parent `workspace.env` if set and valid; else a top-level sibling with the three markers. If neither, stop (**NEEDS ATTENTION**). Do not invent a path.

## Do

1. Confirm the **parent** workspace path. If unclear, run `workspace-bootstrap` first (read-only).
2. Ask for a **new sibling name**. Refuse names that already exist as a top-level folder.
3. **Propose** the destination path and the file list to copy. Wait for owner approval.
4. Copy `<extract>/templates/workshop/` to `<parent>/<Name>/` (README, AGENTS, BOOTSTRAP, `docs/conventions.md`, `docs/knowledge-promotion.md`, `docs/workshop-status.md`).
5. Do not add a payload folder (`work/`, `projects/`, `papers/`), `tools/`, or domain docs.
6. Report what was written. Suggest the owner open that workshop’s `BOOTSTRAP.md` next.

## Do not

- Overwrite or “upgrade” an existing messy folder.
- Rename or move other siblings.
- Invent a domain layout (`projects/` vs `papers/` vs `devices/` vs `work/`).
- Link or create a knowledge vault.
- Promote notes.

If the owner wants to **migrate** an existing folder, stop and say this skill does not do that. Moving leftover files into a payload folder **this factory documents** is a **later** sitting, not this skill.
