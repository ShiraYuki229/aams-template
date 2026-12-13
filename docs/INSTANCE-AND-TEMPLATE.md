# Instance vs template

Patterns transfer; domain bulk does not.

| Object | Where it lives (examples only) | Truth for |
|--------|--------------------------------|-----------|
| **Living instance** | A parent folder of workshops, e.g. `~/Work/` | How the owner actually works. Leftovers allowed. |
| **This extract repo** | May nest, e.g. `~/Work/Software/projects/aams-template/` (own git) | Folder grammar, contracts, two skills. **No domain payload.** Found via `AAMS_EXTRACT`. |
| **Knowledge vault** | Optional peer, e.g. `~/Work/Vault/` | Method memory. Not nested inside this extract. |

**House line**

- Knowledge vault = what to remember.
- Workshops = where work is executed.
- This extract = portable grammar of the parent plus **one** generic workshop scaffold.

## Copy vs leave behind

**Copy as patterns:** `templates/workspace/`, `templates/workshop/`, `skills/`, this file, `docs/design-notes.md`.

**Do not copy into a consumer's extract:** simulation cases, papers, course documents, data exports, hostnames, client names, or the owner's knowledge graph.

## Dual system

Workshops produce artifacts. An optional vault holds thin, stripped lessons about method. The vault does not hold a second copy of these templates.

See `docs/design-notes.md` for what the first harvest lifted and declined.
