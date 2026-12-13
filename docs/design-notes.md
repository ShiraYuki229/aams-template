# Design notes

How this template was derived, what it deliberately leaves out, and where it can grow. These notes record **decisions**, not the state of any one machine.

## The three objects

| Object | Role |
|--------|------|
| **Living instance** | A real parent folder of workshops. Messy on purpose. Leftovers are allowed. |
| **Extract (this repo)** | The portable grammar: folder contracts, one generic workshop scaffold, two skills. No domain payload. |
| **Knowledge vault** | Optional peer that remembers method. Empty or absent is valid. |

The strongest idea in the design is keeping these three apart. Every `AGENTS.md` repeats it.

## How rules enter the template: harvest

The template grows by **harvest**:

1. Read the doctrine files (README, BOOTSTRAP, AGENTS, method docs) of two or more real workshops. Never read their payload.
2. Give every rule a verdict in a dated table: **lift** (both sources agree, or it was locked in the original capture), or **decline** (one workshop's taste, a tool pin, a domain name).
3. Only lifted rules reach `templates/`. Later harvests are records unless they say otherwise.

One workshop's taste is not the template. A rule present in only one source stays declined until a second source corroborates it.

### What the first harvest lifted

- Workshop executes; the vault remembers method. Do not clone the vault into a workshop.
- Workshop root has `README.md` (purpose, layout) and `BOOTSTRAP.md` (session start), plus `AGENTS.md`.
- `docs/` at workshop root is shared doctrine, not work payload.
- Bootstrap asks four things: active item, goal for the session, vault linked or not, promote or not.
- Promote durable method, never identifying payload. A confidentiality gate sits at the workshop-to-vault boundary.
- Inspect before mutating; propose before large restructures.
- Timestamps use local time, `yyyy-MM-dd HH:mm`.
- Parent grammar: a parent is a directory of workshops, not one repo and not a vault. Parent bootstrap reports status and then stops.
- Optional vault: an empty `KNOWLEDGE_VAULT=` is **COMPLETE**. Required-vault creep is a bug.
- Two skills: `workspace-bootstrap` (read-only) and `new-workshop` (new sibling only).

### What stayed declined

- Any domain folder tree (`projects/`, `papers/`, `devices/`) as a generic rule.
- Runtime pins: simulator binaries, MCP servers, editor or compiler setup.
- Shared `tools/` as a required workshop folder; sandbox folders.
- Nested bootstrap files in leaves as a required template file.
- Hard-coded owner paths as law. Examples are allowed if labeled as examples.
- Converting every leftover folder into a workshop.
- A CLI, a registry database, workshop "types", or a second vault.

## Later decisions

| Change | Why |
|--------|-----|
| **No payload folder in the scaffold.** The generic workshop ships without `work/`. | Any placeholder name is still an invented name. A new workshop names its payload folder in its own README, or has none yet. |
| **Nested extract.** The extract may live under a workshop's product folder and is found through `AAMS_EXTRACT` in `workspace.env`. | Keeps product repos together. The glance stays top-level for vault, workshop and leftover; the extract is found by pointer, not by recursion. |
| **Workshop status card.** One `docs/workshop-status.md` per workshop holds current state, open limitations and local identifiers. | Sessions need somewhere to keep local detail without losing it or writing it into the vault. The card is never promoted. |

## Review findings worth acting on

A design review of the extract and a living instance found mostly mechanical debt, not conceptual flaws. These are the suggestions that still stand:

1. **Keep the working tree clean.** The extract exists to be portable truth. Add `git status --short` to the authoring status report and treat dirty as PARTIAL.
2. **Compute the classifier.** The sibling class table (vault / extract / workshop / incomplete workshop / out of scope) is a pure function of which files exist. A short read-only script beats restating the table in several files.
3. **Add a read-only workshop lint.** Report missing contracts and non-contract files at a workshop root, instead of recording gaps in prose.
4. **Install the two skills at workspace scope** (a workspace-local skills folder), not user-global, so the skill the bootstrap names is the skill that exists.
5. **Declare the payload root as data**, for example a `PAYLOAD_DIRS=` key in a `workshop.env`, only if a lint consumes it.
6. **Two tiers of write policy.** Proceed-then-present for reversible actions (copy the scaffold to a new sibling, append to a changelog). Propose-first for renames, moves, deletions and vault writes.
7. **One word for the unit of work.** "Workshop" and "factory" are used interchangeably in places. Prefer "workshop".
8. **Make `new-workshop` converge.** Refuse only if the target holds files outside the template set; otherwise copy the missing files and report what was added.
9. **Ignore `workspace.env`** in version control, or state that it must hold relative names only.

### Open question: what does "artifact management" manage?

The grammar manages folders and contracts around artifacts. It is not a digital-asset manager. Two honest options:

- **A. Narrow the claim.** Artifacts stay inside workshops and the parent never indexes them. Cheapest, and the current position.
- **B. Add a minimal artifact concept.** A declared payload root, plus a "Reads from" section in a workshop README that links to another workshop's artifact instead of copying it. Worth doing only once a second cross-workshop read appears and copying has actually caused a problem.
