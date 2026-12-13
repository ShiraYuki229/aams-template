# Agent rules — extract repo

Applies when **authoring or updating this extract**, not when running a living workspace.

## Bootstrap first

Load `BOOTSTRAP.md`. Identify whether this session is harvest, template edit, or skill edit.

## Non-negotiables

1. **Three objects.** Do not collapse living instance, this extract, and the knowledge vault. This extract may nest under a workshop as a product git. It is still not a workshop.
2. **No domain payload** in this git (no client trees, papers, DOCX, identities).
3. **Lift only what two sources agree on** (see `docs/design-notes.md`). Do not reshape `templates/workshop/` from one workshop’s taste without a new harvest note.
4. **Propose-before-write** for large template restructures.
5. **No hard-coded owner paths** as law. Examples may use a machine path and must say they are examples.
6. **Do not** write numbered `00_`–`10_` knowledge-vault layers here.
7. **Do not** migrate or rewrite living workshops from these skills.
8. **Local time** for dated docs, `yyyy-MM-dd HH:mm` (PowerShell: `Get-Date -Format "yyyy-MM-dd HH:mm"`).

## Skills in this repo

| Skill | Does | Does not |
|-------|------|----------|
| `workspace-bootstrap` | Read-only parent report (siblings + loose parent-root files; nested extract via `AAMS_EXTRACT`) | Harvest, run workshop work, require a vault, route loose files |
| `new-workshop` | Copy `templates/workshop/` to a **new** sibling from the extract | Invent a payload tree (`projects/` / `papers/` / `work/`); migrate messy folders |

v0 does not install these into `~/.grok/skills/`.
