# Agent rules — workspace (parent)

Applies at the **parent** folder of workshops.

## Bootstrap first

Load this folder’s `BOOTSTRAP.md`. Report vault and extract status. **Stop.** Workshop work uses that workshop’s `BOOTSTRAP.md`.

## Non-negotiables

1. **Parent ≠ vault ≠ one repo.** Each workshop may have its own git. The optional vault is a peer. The extract is the portable grammar (own git). It may nest under a workshop as a product folder. It is still not a workshop.
2. **Optional vault.** `KNOWLEDGE_VAULT` unset or empty is valid. Do not create a vault to make bootstrap look complete.
3. **Glance, don’t convert.** Classify top-level siblings as vault / extract / workshop / incomplete factory / out of scope. Nested extract is reported from `AAMS_EXTRACT`, not by recursing. Incomplete factories are not leftovers. Leftovers stay leftovers until the owner asks. Do not call the extract a workshop. Loose parent-root **files** are named at bootstrap; they are not routed. Folders are not loose.
4. **No domain payload** at parent root (no client files, papers, identities).
5. **`new-workshop`** copies the generic scaffold to a **new** sibling only, from the extract (`AAMS_EXTRACT` when set). It does not migrate existing messy folders and does not invent a payload tree (`projects/` vs `papers/` vs `work/`).
6. **No owner-path law.** Example paths are examples. `AAMS_EXTRACT` may be relative to the parent.
7. **Propose-before-write** for renaming the parent, mass-moving siblings, or applying these contracts onto a live parent that does not have them yet.
8. **Do not** put numbered `00_`–`10_` knowledge-vault layers on the parent or on a workshop root.

## Dual system

If a vault is linked: workshops execute; the vault remembers method. Promotion is default *when* a lesson is durable — still anonymize / strip identities.

If no vault: durable notes stay in the **workshop’s** `docs/`.
