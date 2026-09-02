# Reconciliation — round 6's ordered corrections against the drafts

**Dated 2026-09-01. Written after v11 was deposited, before v12 was called done.**

Round 6 (arm A) returned thirteen ordered corrections. v11 applied the four U8
defects and reported the two-arm result, and the standing record said "every
addition was ordered by this round" — which was true of the additions and said
nothing about the list. Nobody checked the list against the text. Round 6 had
itself found the same gap in round 5 ("ten of fourteen applied as written"), and
the paper's §7 names the mechanism: a located correction treated as done because
it was specific.

This file is the step that was missing. One row per ordered correction: what v11
did, what v12 does, and **what each was checked against before being applied** —
because the other defect the record names is *inheriting locators from an audit
return without primary confirmation*, and round 5 injected an error that way.

| # | Correction (round 6) | v11 | v12 | Verified against |
|---|---|---|---|---|
| 1 | ISA 700 locators back to 38(b)/39(b)(i) with edition note; settle ISA 200 on one edition (A36, A57) | Locators + edition note applied; ISA 200 left as A35 (2009) / A57 — draft note called it "the last known-inconsistent citation" | ISA 200 cited as A36 and A57 from the one edition | **Primary, paragraph numbers in view**: 2023–2024 IAASB Handbook Vol. 1 (ifacweb, downloaded 2026-09-01). ISA 700 (Revised) 38(b), 39(b)(i), 41, 42 verbatim; ISA 200 A36 ("audit risk does not include… ordinarily insignificant") and A57 (inherent limitations) verbatim |
| 2 | SBOM: cite 2026 elements, note renaming, replace "mandatory" with the accurate modality in abstract, §2, §4, §7 | Citation and renaming applied; "mandatory" retained in abstract, §2 ("mandatory and published"), §4 ("every component… mandatory somewhere"; "make the second limb… mandatory") | All four changed; §2 now quotes the 2026 "should" and the disclaimer | **Primary**: *2026 Minimum Elements for an SBOM* (ic3.gov PDF, 29 July 2026). "the SBOM author **should** explicitly state whether the information is unknown… or… withholding"; "The minimum elements specify the baseline an SBOM should meet"; "not intended to, and does not constitute advice for compliance, regulatory, or legal purposes". The word "must" occurs once in the document, about machine-processability |
| 3 | §7 measurement passage: five audits, four tabulated rounds, 37 of 38, 97% | **Not applied** — "audited four times", "three rounds", "32 of 33" unchanged from v10, while a later paragraph of the same section says "thirty-eight rows" | Applied | Round-5 disposition (0/5/0 across T1–T5) and PRE-COMMITMENT-R6 ("37 of 38 rows"); arithmetic 37/38 = 97.4% |
| 4 | Name the recurring defect in §7 with its count; list the citations unverified at the time of writing | Mechanism described in §7 ("as verified because it was specific"); the defect's name, its count and the unverified citations were in the draft NOTES only | In §7: "verifies quoted text and inherits locators", sixth instance, the three still-unverified citations named, and which ones are now confirmed | The project's own record (STANDING-R5, STANDING-R6, draft notes v10/v11) |
| 5 | Credit Rivest (2008) and VVSG 2.0 Principle 9; tabulate the fields or delete "Seven fields… six different places" | Table added (8 rows); Rivest/VVSG **not** added; "Seven fields… six different places" **retained** in the abstract; §3 still said "§6 shows that six other fields… six different points" (wrong section, wrong count against an 8-row table) | Rivest and VVSG credited in §4's list and as a ninth table row; abstract states the pattern without numbers; §3 points to §4's table | **Primary**: Rivest, *Phil. Trans. R. Soc. A* 366(1881): 3759–3767, definition verbatim from the abstract; VVSG 2.0 (eac.gov PDF, adopted 10 Feb 2021): Principle 9 "Auditable", 9.1, 9.1.1-A "The voting system must be software independent", documentation "must include the method used" |
| 6 | Rubin deviation figure: around three-quarters across five fields, 41%–93% | **Not applied** ("across five sources… 59% to 93%") | Applied | **Primary**: Rubin (2025), section on descriptive deviation rates (arXiv 2408.12347 text, p. 16–17): "On average, across these five fields, around three-quarters of preregistered studies included at least one deviation"; psychology 59%/93%, neuroscience 84%, exercise oncology 87%, gambling 65%, clinical-trials meta-analysis 41%–75%. The Synthese version was not fetched; the arXiv text is the author's final preprint |
| 7 | Narrow the two §3 universals to the unmodified report; cite ISA 705 (Revised) para. 24 and say why it is not the condition | **Not applied** | Applied | **Primary, paragraph number in view**: 2023–2024 Handbook, ISA 705 (Revised) para. 24 verbatim. Cross-check: the 2015 clarified edition carries the same requirement at para. 20 with "basis for modification paragraph" — an edition trap of exactly the ISA 700 kind, which is why the paper's IAASB entry now names the edition |
| 8 | Annex XI systemic-risk scope (outstanding from round 5's correction 11); ISA 700 para. 41 relocation | **Not applied, second round running** | Applied | **Primary**: artificialintelligenceact.eu/annex/11 — Section 2 heading "Additional information to be provided by providers of general-purpose AI models with systemic risk", 2(1) verbatim. ISA 700 para. 41: "required by paragraphs 39–40 shall be included… (b) within an appendix… (c)… on a website of an appropriate authority"; 38(b) is outside its scope |
| 9 | Restore mutation testing to §4 as the constructive case | **Not applied** (v10 dropped it; v11 did not restore it) | Applied, without a paragraph locator | **Inherited from round 5**, which reported IEC 61508-3/-7 error seeding as verified. Not re-opened here; the passage is written so that it cites no paragraph and claims only what round 5 quoted |
| 10 | Methods paragraph for the decisive probe | Applied | Unchanged | — |
| 11 | Self-report paragraph; defend or drop "most accurate" | Paragraph applied (§5); "the cheapest and the most accurate party" **retained** in §1 without defence | "most accurate" dropped; "cheapest" stands, which §1 defends | U4's own grounds: the paper's two examples of invisible classes established (Rubin, Heirene) were established from outside |
| 12 | Bibliography and editorial (eleven items) | Carson, CONSORT 2025, Chu 2024, Gelman deleted, Chan ordered, §3 sentence closed, RoB 2 "permit": applied. **Not applied**: "unqualified" before "US public-company"; Sharma quotation still attached to the behaviour claim; second Software Heritage identifier neither restored nor noted (outstanding from round 5's correction 12); reference list still in two alphabetical sequences | All applied. Reference list in one sequence; AS 3105, ISA 705, Rivest, VVSG added; three snapshots cited with dates | AS 3101 title "…When the Auditor Expresses an Unqualified Opinion" and .09(4) verbatim; AS 3105 title (pcaobus.org). Sharma et al. (2023) abstract: the "matches a user's views" sentence is a preference-data finding; the model-behaviour finding is "five state-of-the-art AI assistants consistently exhibit sycophancy across four varied free-form text-generation tasks". Software Heritage visits API for the deposit origin: full visits 2026-08-28 (43237ad7…, the identifier dropped between v8 and v9), 08-30 (30e2d957…), 09-01 (25d2ed85…, rounds 5–6 and v11) |
| 13 | Verify at primary before submission: Mayo (2018) locators incl. Souvenir P p. 237; statcheck ranges (Nuijten & Polanin 2020) | Open, acknowledged in notes | **Still open**, now stated in §7 body as well as the notes | Not attempted here: no primary copy of Mayo (2018) or of Nuijten & Polanin in reach of this session. Listed for the human reader |

**Tally.** v11: 3 applied in full (1 in part), 5 partial, 5 not applied — two of the
five (8, 12/SWH) outstanding since round 5. v12: 12 applied, 1 open (13), every
sourced correction confirmed at primary except #9, which is marked as inherited.

## What this changes in the pipeline

Every round from here ends with this file, filled in **before** the next draft is
called done and **before** the deposit is rebuilt. Its columns are the ones a
reader needs to distrust it: what the round ordered, what the draft did, and what
the change was checked against. A correction with "audit return" in the last
column is a locator inherited on trust, and the paper's own §7 says what that is
worth.

Two rules, learned twice now:

1. **The ordered-corrections list is the deliverable, not the headline findings.**
   v10 was assembled from round 5's headlines and applied 10 of 14; v11 from
   round 6's and applied 3 of 13 in full. The list is short and numbered for a
   reason.
2. **An audit return is a source like any other.** Round 5 moved a correct ISA 700
   locator to a wrong one and the author obeyed; this reconciliation found the
   ISA 705 number sitting on the same edition trap. Nothing that names a
   paragraph goes into the paper from a return without the paragraph number in
   view.
