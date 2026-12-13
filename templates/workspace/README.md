# Workspace (parent folder)

A **workspace** is a directory of workshops, not one git repository and not a knowledge vault.

Copy these files to a living parent (or keep them in this template and apply by hand). The template does **not** require retrofitting an existing parent.

## What belongs here

| Kind | How to recognize | What to do |
|------|------------------|------------|
| **Workshop** | `README.md` + `BOOTSTRAP.md`, and not the extract | Execute work there. Optional `AGENTS.md` + `docs/`. |
| **Extract** | `templates/workspace/` + `templates/workshop/` + `skills/workspace-bootstrap/` (at `AAMS_EXTRACT` when set, else a top-level sibling) | Portable grammar. Not a factory. May nest under a workshop. |
| **Incomplete factory** | `BOOTSTRAP.md` without `README.md` | Still a factory. Not a leftover. Do not convert this session. |
| **Knowledge vault** | Linked via `KNOWLEDGE_VAULT` (see `workspace.env.example`) | Method memory. Optional. Empty env is valid. |
| **Out of scope** | Leftovers, archives, one-off dumps | Leave them. Do not convert them into workshops this session. |

## Layout (conceptual)

```text
<workspace>/
├── README.md                 # this contract, if applied
├── AGENTS.md
├── BOOTSTRAP.md              # names active workshop + vault, then stops
├── workspace.env             # from workspace.env.example; gitignore if it holds local paths
├── <Workshop A>/
├── <Workshop B>/
└── <optional vault>/
```

The extract may live as a top-level sibling **or** nest under a workshop product folder. Parent bootstrap finds it via `AAMS_EXTRACT` when set.

The living instance may also hold leftovers. That is allowed.

## Session start

Skill **`workspace-bootstrap`** (read-only). Then open the **workshop** BOOTSTRAP if work will run.

Do not harvest. Do not invent a vault. Do not run domain tools from the parent bootstrap.
