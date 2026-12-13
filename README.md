# Agentic Artifact Management System (AAMS)

A shareable **template** for organizing a parent workspace of *workshops* (folders that produce artifacts) with an optional *knowledge vault* that remembers method.

AAMS is a grammar for AI-assisted work: which files each folder carries, how an agent starts a session, and what may be promoted into long-term notes. It is not a digital-asset manager and not PARA.

Built with Grok Build and Grok Bot.

## The three objects

| Object | Role |
|--------|------|
| **Living instance** | Your real parent folder. Messy; leftovers are allowed. |
| **This repo (the extract)** | Folder grammar, one generic workshop scaffold, and two skills. No domain payload. |
| **Knowledge vault** | Optional peer that remembers method. Empty or absent is valid. |

Keep these three apart. See [`docs/INSTANCE-AND-TEMPLATE.md`](docs/INSTANCE-AND-TEMPLATE.md) and [`docs/design-notes.md`](docs/design-notes.md).

## Quick start

1. **Make a parent folder** your workspace. Copy the files from `templates/workspace/` into it (`README.md`, `AGENTS.md`, `BOOTSTRAP.md`).
2. **Configure it.** Copy `templates/workspace/workspace.env.example` to `workspace.env` in the parent. Leave `KNOWLEDGE_VAULT=` empty if you have no vault. Set `AAMS_EXTRACT=` to the path of this repo (relative to the parent) if it is not a top-level sibling.
3. **Bootstrap.** Start an agent session at the parent with the `workspace-bootstrap` skill. It is read-only: it reports the vault, the extract, your workshops and any loose files, then stops.
4. **Add a workshop.** Use the `new-workshop` skill. It proposes a destination, then copies `templates/workshop/` to a new sibling folder.
5. **Work inside a workshop.** Each workshop has its own `BOOTSTRAP.md`, `AGENTS.md` and `docs/`.

Skills are plain Markdown instructions in `skills/`. Copy them into your agent's skills folder to invoke them by name.

## Folder layout

```text
aams-template/
├── README.md                 # this file
├── LICENSE                   # MIT
├── AGENTS.md                 # rules for authoring this extract
├── BOOTSTRAP.md              # session start when authoring the extract
├── templates/
│   ├── workspace/            # parent-folder contracts + workspace.env.example
│   └── workshop/             # one generic workshop scaffold
├── skills/
│   ├── workspace-bootstrap/  # read-only parent report
│   └── new-workshop/         # copy the scaffold to a new sibling
└── docs/
    ├── INSTANCE-AND-TEMPLATE.md
    └── design-notes.md       # how the template was derived and where it can grow
```

The generic workshop has no payload folder. Each workshop names its own payload folder (for example `projects/`, `papers/` or `work/`) in its README when it needs one.

## Guards

- This repo is not a cleaned clone of a living workspace.
- It is not a second knowledge vault (no numbered `00_`–`10_` tree here).
- Skills never rewrite a living instance.
- A required vault is a bug: an empty `KNOWLEDGE_VAULT=` is a complete setup.

## License

MIT. See [`LICENSE`](LICENSE).
