# Method: per-country currentness check (pilot form)

- **Status**: M1 minimum setup for the single-country pilot started 2026-12-15. Drafted by Claude. Not yet reviewed by Antigravity or Codex.
- **Canonical rules**: `docs/plans/information-update-plan.md` v0.3 (agreed at `020eb3d`). This note only turns §2.2, §3, §5.3 and §6.1 of that plan into a checklist. Where they differ, the plan wins. This note adds no new rule.
- **Public boundary**: `AGENTS.md` §0. Claims, change lists, counts, company scope and private evidence are kept privately. This repository holds the method, schemas, public official-source metadata and task handoffs only.

## 1. Inputs

1. A fixed **cutoff**: date, time zone and the time the check was run.
2. The accepted private baseline and private scope, referenced only as `PRIV-<id>`.
3. The **check pack** for the country (plan §3): publisher lists, gazette, consolidated-law repository, commencement and court items (bounded), rate tables, and any new material.

## 2. Check items (plan §2.2 order)

| # | Item | Typical public source |
|---|---|---|
| 1 | Current cap value and its certified or benchmark rate | regulator's certificate, as published in the official gazette |
| 2 | Commencement and in-force status of the governing instruments | consolidated-law repository version list; gazette |
| 3 | Applicability by lender category and product (stated in public only as statutory categories) | statute; regulator rules |
| 4 | Fees: permitted? counted toward the cap? disclosure duty? (three separate answers) | statute; regulator rules |
| 5 | Known high-impact open items from the baseline | as listed privately |

Every item gets exactly one outcome from plan §2.2: verified change / no change seen / access blocked / interpretation open / user fact missing or deliberately deferred. The outcome belongs to the item, never to the whole country.

## 3. Certified-rate countries (plan §6.1 tier A)

For a cap that is re-certified on a schedule, record these dates separately and never merge them:

| Date | Meaning |
|---|---|
| Calculation period | the period whose market data the regulator averaged |
| Signature date | date on the certificate |
| Advance copy date | date the regulator posts a copy on its own website, if it does so |
| Gazette publication date | date of the official-gazette entry (edition number and entry identifier recorded) |
| Effective period | what the instrument itself says, for example "from publication until the day before the next publication" |

Rules:

- A regulator's advance copy, its announcement of a publication date or a publication schedule is **not** proof that the gazette entry exists. If the instrument takes effect on gazette publication, the effective date is recorded only after the gazette entry, or a reliable certified official reproduction of it, has been read.
- If the gazette edition cannot be read or shows no entry yet, the effectivity item is **access blocked** or **pending**, with the check times recorded. It is never "no change seen". The previous instrument's own continuation clause, read from its text, governs the meantime.
- An empty search result or an empty current edition is not proof that nothing was published.

## 4. Comparing values (plan §5.3)

Compare a band only with the same band. Both sides must match on: metric and its legal definition, unit, currency, indexation, fee-inclusion basis, interest basis (linear or compound; day-count base; interest in arrears or in advance), tenor and amount bands, and repayment assumptions. If all match, the pair is directly comparable. Otherwise record both definitions and mark the pair as conditionally comparable or not comparable. Do not force a conversion. A changed statutory definition is itself a change of kind "definition change".

Also re-check any statutory formula that links the cap to the certified rate, using the figures in the instrument itself.

## 5. Recording

- Keep four things apart (plan §3): local bytes (hash), what text was read, the inference, and applicability.
- Each source record keeps `retrieved_at` and the check time. Carried-forward evidence keeps its original retrieval date plus `content_last_checked` and `currentness_checked_as_of`.
- Pending bills or consultation drafts that appear on a checked list are logged as `draft` early warnings only. They are not current law and are not tracked further.

## 6. Review binding (plan §4.1, §5.3)

An independent review names: the reviewer (not the author), the review type (`full primary-text re-read` / `logic-only` / `not reviewed`), the input it reviewed (commit id or content hash), the source ids and pinpoints, the date and the result. If the reviewed text or evidence later changes, only the affected review coverage lapses.
