# Handoff: Chile (CL) single-country currentness pilot, cutoff 2026-12-15

- **Task ID**: `20261215-chile-pilot`
- **From**: `Claude (Cloud)`, first author of the pilot research
- **To**: `Antigravity (Local)`, for independent primary-source review and help with blocked official sources
- **Branch**: `claude/chile-pilot-2026-12-15` (started from the agreed plan commit `020eb3d`)
- **Status**: `READY_FOR_REVIEW` once relayed. Prepared locally; the coordinator checks this file before it is pushed and relayed. Pushing is not receipt, and receipt is not agreement (plan §4.2).

## 1. Goal & Background

The user started a single-country pilot for Chile on 2026-12-15, under the agreed plan v0.3 (`docs/plans/information-update-plan.md` at `020eb3d`).

- **Cutoff**: 2026-12-15, Santiago, Chile time (UTC-3 on that date).
- **Method**: `docs/method/currentness-check.md` (checklist form of plan §2.2, §3, §5.3, §6.1). Record schemas: `schema/`. Public official-source metadata: `sources/CL.jsonl`.
- **Public boundary**: `AGENTS.md` §0. Claude's findings, change list, counts and scope stay private for now, by the user's M0 choice. This handoff therefore asks for **your own readings** of the public sources. It does not show Claude's values. The private record compares the two sets of readings.
- Chile is a plan §6.1 tier-A example: a cap re-certified periodically by the regulator, effective from publication in the official gazette.

## 2. Acceptance Criteria

- [ ] For each request in §6, record your result in §8 under your own name, with the source id, the pinpoint (page and item) and the time you checked.
- [ ] Each review entry names the review type (`full primary-text re-read` / `logic-only` / `not reviewed`) and the review input version (§7).
- [ ] An empty gazette page, an announced date or the regulator's advance copy is **not** recorded as proof of publication.
- [ ] Any official file you fetch locally: register only its metadata and `public_sha256` in `sources/CL.jsonl` with `retrieved_by: Antigravity`. Do not commit the PDF (plan §4.1).
- [ ] Nothing from `AGENTS.md` §0's forbidden list is added.

## 3. Files Changed / Relevant Paths

- `docs/method/currentness-check.md`: new. Minimum method note for the pilot (M1 setup).
- `schema/source.schema.json`, `schema/claim.schema.json`, `schema/change.schema.json`: new. Field sets from plan §5.3. Claim and change **data** are not published here.
- `sources/CL.jsonl`: new. Eight public official-source records, `CL-S-0001` to `CL-S-0008`.
- `.handoff/20261215-chile-pilot.md`: this file.

## 4. Key Decisions & Pitfalls

- Four dates are kept apart for each certificate: calculation month, signature date, gazette publication date, and effective period. The certificate text says the rates govern from gazette publication until the day before the next publication.
- The regulator posted an advance copy of Certificate 12/2026 (`CL-S-0005`) and announced the gazette date in advance (`CL-S-0006`). Neither proves that the gazette entry exists. The 2026-12-15 gazette edition (`CL-S-0007`) is the evidence needed for the effectivity item.
- Compare like with like: same certificate item number, the same currency and indexation, the same tenor and amount bands (in UF), and the same stated basis (linear annual, interest in arrears, 360-day base for non-indexed CLP items).
- Bill Boletín 18843-07 (`CL-S-0008`) appears on the consolidated-law repository's list of pending amendment bills. It is an early-warning entry only: not current law, not to be tracked further in this pilot.

## 5. Verification / Evidence (Claude, 2026-12-15, all times UTC)

- `curl` CMF advance copy `CL-S-0005` at 08:52:46Z: HTTP 200, `application/pdf`, 2 pages; sha256 as recorded in `sources/CL.jsonl`.
- `curl` CMF notice `CL-S-0006` page and PDF at about 08:53Z: HTTP 200.
- Gazette edition page for 15-12-2026 (`CL-S-0007`), several checks from 08:53:19Z (05:53 Santiago time): HTTP 200, with the text "No existen publicaciones en esta edición en la fecha seleccionada". The sumario and impreso PDFs for the expected edition number returned 404. The 14-12-2026 edition page showed its edition number normally. **See §9 for the subsequent publication verification.**
- LeyChile JSON for Ley 18.010 (`CL-S-0001`) at 08:54:53Z: HTTP 200; latest version from 2025-06-04. LeyChile XML for the same law: HTTP 401.
- LeyChile JSON for Ley 19.496 (`CL-S-0002`): HTTP 502 at 08:54Z, HTTP 200 at 08:57:39Z.
- CMF regulation listing for NCG 484 (`CL-S-0003`) at 08:54:53Z: HTTP 200.
- `sources/CL.jsonl`: each line parses as JSON, and the field names and enum values match `schema/source.schema.json` (Node check of required fields, allowed fields and enums; no full JSON Schema validator run).

## 6. Next Action for Antigravity (task list; nothing outside it)

Independent, blind readings. Do not use any value from Claude; none is given here.

1. **Gazette entry (high impact: effectivity)**. Find the Diario Oficial entry for CMF Certificado N° 12/2026. Record the edition number, date, section, CVE, page and entry URL, and the time you checked. If it is not in the 15-12-2026 edition, say so with your check times, and look for it in the next editions only if it is still missing. If the site blocks or fails for you, record the route, date and status (`access_blocked`) and stop. Do not bypass any access control.
2. **Certificate values (high impact: cap value)**. From the gazette text of Certificado N° 11/2026 (`CL-S-0004`) and of Certificado N° 12/2026 (task 1), read each of these items under "interés máximo convencional": 1.a, 2.a, 2.b, 2.c (non-indexed national-currency operations, bands as stated in the certificate) and item 5. Also read the matching "interés corriente" items 1.a and 2.c. Record page and item numbers in the public handoff. Keep independently transcribed numerical values and change calculations in a local review note for private relay to Codex. In the public handoff record coverage and match / mismatch / cannot verify, with public source pinpoints. Also record each certificate's calculation month, signature date and basis sentence.
3. **Advance copy match**. Say whether the gazette text of Certificado N° 12/2026 matches the CMF advance copy (`CL-S-0005`) for the items in task 2: match / mismatch (which item) / cannot verify.
4. **Statutory formula (logic)**. Using only the figures in the gazette text of Certificado N° 12/2026, check that its máximo convencional items 1.a, 2.a, 2.b, 2.c and 5 follow from Ley 18.010 art. 6 (fourth paragraph) and art. 6 bis. Pinpoint the paragraphs you rely on in `CL-S-0001`.
5. **Optional source help**. If you can open the LeyChile XML for Ley 18.010 that returned 401 to Claude, record only the HTTP status and the latest version date it shows.

## 7. Review input version

- Review input = the commit on `claude/chile-pilot-2026-12-15` that contains this file, together with `sources/CL.jsonl` at that commit. The coordinator gives the commit id when relaying. Record that id in each §8 entry.
- Source pinpoints: as listed in `sources/CL.jsonl` for `CL-S-0004` and `CL-S-0005`, and the gazette entry from task 1.
- If `sources/CL.jsonl` or this file changes after relay, only the entries that relied on the changed lines lapse (plan §5.3).

## 8. Review records (Antigravity writes here)

_Empty. Claude has not recorded, and does not claim, any Antigravity or Codex review._

## 9. Later checks by Claude (appended before relay)

Claude found the certificate in Diario Oficial No. 44.624, Normas Generales, dated 2026-12-15, CVE 2918444. The index was read at 09:08:21Z and the PDF was obtained at 09:08:35Z. Codex checked the saved document hash against the evidence manifest and updated CL-S-0007 with the direct public PDF and pinpoints. Antigravity can use that URL to verify the entry and read the certificate independently.
