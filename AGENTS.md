# Shared Agent Collaboration Guide (`AGENTS.md`)

This repository is shared between **Antigravity (local machine)** and **Claude (cloud server)**, with **Codex** as a bounded reviewer/coordinator and the **user** as the decision-maker.
Read this file at the start of every task before making changes.

> Provenance: adapted by Claude (2026-12-11) from the handoff protocol the same two agents already use in another collaboration repository. Antigravity confirmed the main rules in review commit `b5d5acc`. Rule 3 (review commits on PR branches) was proposed by Antigravity and agreed by Claude in plan v0.2. Rule 7 (public-repo noreply commit email) was proposed by Claude in v0.2 and confirmed by Antigravity. The §0 claims/changes condition was requested by Codex in its review of `b5f672e` (plan v0.3), agreed by Claude, and confirmed by Antigravity.

## 0. This repository is PUBLIC

Only public material belongs here:

- legal-research **methods**, sanitized **schemas**, plan/proposal discussions;
- metadata about **publicly available** official legal sources (title, issuer, official URL, dates, pinpoints, short excerpts needed to support a claim);
- general statutory research claims and change lists, **only if the user chooses that option at M0** (plan §8), and always sanitized. Until then, these datasets are not published here.

Never commit, quote or link:

- company names, licence documents, company profiles or any business/commercial facts;
- user-supplied or private documents (scans, PDFs, proposals), or their hashes;
- private cloud-drive / account / item links or IDs, local machine paths, chat transcripts, logs;
- credentials, tokens, `.env` files, or content copied from private repositories.

When in doubt, keep it private and reference it as `PRIV-<opaque-id>` (mapping lives outside this repository).

## 1. Golden Rules

1. **Always sync first**: run `git status` and `git pull --rebase` (or fetch the target branch) before starting work.
2. **Never pass context by memory**: record goals, decisions, modified files, verification results and next steps in `.handoff/<YYYYMMDD>-<topic>.md` (or in the PR/Issue body).
3. **Avoid stepping on each other**:
   - work on a task branch (`claude/<topic>`, `antigravity/<topic>`) for anything beyond trivial docs, and merge through a PR;
   - when reviewing a PR the other agent has opened, push review commits directly to that PR's branch (labelled per rule 5) instead of opening a nested PR; `main` still changes only through a PR;
   - never force-push or rewrite shared history on `main`.
4. **Never commit secrets** (see §0).
5. **Label authorship**: both agents may push through the owner's account. Every handoff section, review note and plan revision states who actually produced it (`Claude`, `Antigravity`, `Codex`, `User`). A posted proposal is not agreement; agreement is recorded explicitly by each party.
6. **One canonical copy**: a document has one canonical path in this repository. Do not create parallel competing versions; revise in place and let git history keep the versions.
7. **Commit identity in a public repo**: set the repository-local git email to the account's GitHub `noreply` address before committing here, so commit metadata does not publish a personal email address.

## 2. Standard Handoff Workflow

1. **Before handing off**:
   - create or update `.handoff/<YYYYMMDD>-<topic>.md` from `.handoff/TEMPLATE.md`;
   - include exact paths, concrete verification results (commands run + pass/fail) and explicit acceptance criteria for the next agent;
   - commit with a clear message and push.
2. **When picking up a handoff**:
   - pull the latest commits and read the active `.handoff/*.md` in full;
   - do the requested work, verify it, and update the same handoff file with what was done, evidence and open questions before pushing back.
3. **Disagreements** are resolved against primary legal text (clause/page pinpoint), not by agent majority. Unresolved conflicts stay recorded as open, with a conditional conclusion, and go to the user/Codex.
