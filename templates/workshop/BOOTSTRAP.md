# Bootstrap — generic workshop

Run at the start of a session in **this** factory.

## 1. Intent

- [ ] Active item (path this factory’s README documents, or **none**)
- [ ] Goal this session
- [ ] Knowledge vault linked? (`KNOWLEDGE_VAULT` on the parent, or **not configured**)
- [ ] Promote this session? yes / no / only if a durable lesson appears

## 2. Read

1. `README.md` — purpose and layout
2. `AGENTS.md` — non-negotiables
3. This file
4. `docs/conventions.md`
5. `docs/workshop-status.md` — current state; update it when the mainline moves
6. `docs/knowledge-promotion.md` if promoting

Do not treat this folder as a second personal knowledge base.

## 3. Work

Stay in the payload folder this factory documents (if any). Shared doctrine stays in root `docs/`. Do not dump payload at workshop root.

Inspect before mutating existing work. Propose before large layout changes.

## 4. End of session

- [ ] Persist workshop state (save files; note dirty work)
- [ ] Update `docs/workshop-status.md` if the mainline moved (one section per in-play item; do not add a second status file)
- [ ] **Promote** 0–5 durable lessons if a vault is linked; otherwise write method into `docs/`
- [ ] Strip identities before any vault write

## 5. Status report (agents)

1. Workshop root confirmed
2. Active item path or none
3. Vault: linked | not configured
4. Bootstrap Status: COMPLETE | PARTIAL | NEEDS ATTENTION
5. Next action
