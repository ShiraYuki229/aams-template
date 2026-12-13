# Knowledge promotion (workshop → vault)

Workshop-side rule. If a vault is linked, promote **method**. If not, keep durable notes in this `docs/` folder.

## Dual system (one sentence)

**This repo executes; the vault remembers method.** Promote durable lessons; do not clone the vault here.

## When to promote

Promote when **any** of these is true:

1. A failure cost significant time and has a durable fix.
2. A judgment will likely recur on another item or engagement.
3. A tool pin or environment quirk was confirmed (twice preferred) or blocked a run.
4. A pattern should become standard.

## What to create (when a vault is linked)

| Capture in workshop | Promote to vault |
|---------------------|------------------|
| Status delta / known limitation | One atomic concept |
| Costly session narrative | Reflection + 2–5 concepts |
| New factory structure | Hub / charter progress (if those notes exist) |
| Identifying story | **Stripped** pattern only |

## Cadence

| When | Action |
|------|--------|
| Mid-work | Short note in `docs/` — do not build ontology mid-delivery |
| End of milestone | Promote **2–5** items, or write them here if no vault |
| If no vault | Same tests; destination is `docs/`, not a new vault |

## Confidentiality gate (mandatory)

Before a vault write, strip:

- Client, site, student, and account identifiers
- Hostnames, serials, license UUIDs, emails
- Proprietary drawings and unreleased stills that identify a party
- Contractual constraints not needed for the method lesson

Keep method, failure modes, and generic patterns.

## Do **not** promote

- One-off absolute paths with no method content
- Unstable WIP opinions (wait for a second confirmation)
- Entire chat logs
- Content that already lives as literature in the vault (link instead of paraphrase)

## Candidate promotion (copy)

```markdown
### Candidate promotion
- **Title slug:** ...
- **One-sentence definition:** ...
- **Evidence in this repo:** path + short fact
- **Links to existing vault notes:** ...
- **Identities stripped?** yes/no — what
- **Hub update needed?** yes/no
```

## Workshop status card

Current state, open limitations, and local identifiers live in [`workshop-status.md`](workshop-status.md). That file stays in this workshop. Atoms and maps still go only to the vault. Do not promote the status card.
