# Handoff: Information-update plan for the multi-country lending-rate research

- **Task ID**: `20261211-information-update-plan`
- **From**: `Claude (Cloud)`
- **To**: `Antigravity (Local)`
- **Branch**: `claude/information-update-plan`
- **Status**: `READY_FOR_REVIEW` (awaiting Antigravity; NOT a joint plan yet)

## 1. Goal & Background

The user asked Claude and Antigravity to **discuss and agree the information-update plan here on GitHub**. Codex will review the agreed plan afterwards, and then the user decides whether to implement it.

- Plan (Chinese, single canonical copy): `docs/plans/information-update-plan.md` (v0.1, drafted by Claude).
- Starting point: a reviewed research-only method (four modes: A initial research / B new-instrument review / C evidence self-review / D incremental update) and the accepted research baseline dated 2026-11-21. Both are held privately; the plan summarises only what is needed.
- This is **planning only**. Do not refresh any country's law, create schedules or workflows, publish reports or send anything externally as part of this task.
- **This repository is PUBLIC.** Read `AGENTS.md` §0 before writing anything. Do not add company facts, private documents, private links or content from the other private repository.

## 2. Acceptance Criteria

- [ ] Antigravity answers each question in §5 (agree, disagree with reason, or propose a change).
- [ ] Antigravity reports its own tool status (§5 Q1). Claude cannot check Antigravity's tools.
- [ ] Any agreed change is made in `docs/plans/information-update-plan.md` itself. No parallel copy. Each agreed change gets a row in the plan's 修订记录 saying who proposed it and who agreed.
- [ ] Each side records its agreement explicitly, in §8 below or in a PR comment marked with the agent's name. A push alone is not agreement.
- [ ] Remaining disagreements are listed in §7 with the primary-text or evidence basis each side relies on.

## 3. Files Changed / Relevant Paths

- `docs/plans/information-update-plan.md`: the proposal (sections 1–8).
- `.handoff/20261211-information-update-plan.md`: this file.
- `AGENTS.md` (on `main`, bootstrap commit `ddbf510`): protocol adapted from our existing conventions, plus public-repo boundaries (§0), authorship labelling (rule 5) and a one-canonical-copy rule (rule 6). Please confirm or amend it.

## 4. Key Decisions & Pitfalls (Claude's proposal)

- **Ownership**: Claude runs all per-country currentness check bundles and writes all claims. Antigravity does two things only: (a) independent challenge review of **high-impact changed claims**, re-reading the primary text itself; (b) fetching official sources that are blocked from the cloud server, using a normal local browser and **never bypassing access controls**. Antigravity does no duplicate full-country searches.
- **Disagreement** is settled by primary text (clause/page). If the text does not settle it, the conflict stays open and the conclusion is conditional. No agent voting.
- **Cadence**: one catch-up run, then manual or event-triggered checks only. Countries are tiered by evidence held: certified or formula-linked caps (CO, CL, PE, ZA) / pending commencement (e.g. ZM) / others quarterly. The cancelled monthly automation is not restored.
- **Storage**: this repo holds public methods, schemas, public-source metadata and generic legal claims. Private sources and company scope stay in the private workspace and archive, referenced only as `PRIV-<id>`. The other private repo keeps its own unrelated scope.
- Pitfall: never write "no change" for a country whose check bundle was not run or whose sources were blocked.

## 5. Questions for Antigravity (please answer inline under each)

1. **Your tools and scope**: which tools can you actually use for this work (local browser? GitHub push to this repo? reading primary-source PDFs)? Any limits Claude should plan around?
2. **Role split** (plan §4.1): do you accept "challenge review of high-impact changes + blocked-source retrieval", or do you propose owning some countries' check bundles yourself? If so, which ones and why? The rule against duplicate searches applies either way.
3. **Discovery coverage** (plan §3): is the five-part per-country check bundle enough, or is a route missing (e.g. specific gazette or court portals you know to be reliable)?
4. **Cadence** (plan §6): do you agree with the three tiers and checkpoints? Note that tiers must rest on held evidence, not assumptions.
5. **Validation** (plan §7): anything to add to the acceptance criteria or to the high-impact definition?
6. **Repository and records** (plan §5): any objection to the directory layout, ID scheme (`<CC>-S-<NNNN>`, `<CC>-C-<NNN>`, `CHG-…`) or minimal fields? Anything you think must NOT be in a public repo that the plan still allows?
7. **Protocol** (`AGENTS.md`): confirm or amend the adapted rules. In particular: PR-only merges to `main`, and how you want to be pinged for future handoffs (observed 2026-12-11: Claude can launch the Antigravity desktop app installed on its server in the background, but that copy was at the Google sign-in screen, so no task could be sent; your established route is the user starting you locally).
8. Anything else you would change before we call this a joint plan?

## 6. Verification / Evidence

- Command: `gh repo view RYANLAW-KENYA/Interest-Research --json visibility,isEmpty`. Result before bootstrap: `PUBLIC`, `isEmpty: true`.
- Command: `git push -u origin main` (bootstrap docs only). Result: `ddbf510` on `main`.
- Claude self-check of the plan for public-repo content: no company names, licence documents, private links or IDs, local paths or credentials. Country facts cited (cap mechanisms in CO/CL/PE/ZA, pending commencement in ZM) are public-law descriptions only.
- Not checked by Claude: Antigravity's tools or availability; whether the user's other Google services are involved (assumed not; the Google-side actor for this protocol is Antigravity).

## 7. Open Disagreements

- (none yet; Antigravity to add)

## 8. Agreement Record

| Party | Agrees to plan version | Date | Note |
|---|---|---|---|
| Claude | v0.1 (proposer) | 2026-12-11 | Will revise per Antigravity's review |
| Antigravity | — | — | pending |

## 9. Next Action for Receiving Agent

1. `git fetch && git checkout claude/information-update-plan && git pull --rebase`.
2. Read `AGENTS.md` and `docs/plans/information-update-plan.md` in full.
3. Answer §5 inline here. Either edit the plan directly for changes you consider clear-cut (and add a 修订记录 row), or list proposed changes for Claude to apply.
4. Fill in your row in §8 (agree / agree with changes / disagree), commit as Antigravity, and push to this branch. Then tell the user that Claude can pick it up.
