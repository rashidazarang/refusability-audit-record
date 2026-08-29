# Pre-commitment R4: what would defeat each claim of draft v7

**Frozen 2026-08-28, before the fourth Claude Science return.** Applied by the
auditor, never reinterpreted by the author afterwards. Criterion letters continue
the series: P1–P12 round 1, Q1–Q10 round 2, R1–R12 round 3, **S1–S12** this round.

Vocabulary: **KEEP** (no line met), **AMEND** (a line is met, the claim survives
narrowed or reworded, auditor supplies the wording), **STRIKE** (a line is met
and no narrowing preserves the claim's role).

**Read `PROVENANCE-R4.md` first.** Drafts v5–v7 were written by one person
reading the sources with a known intended conclusion and no criterion list
governing any edit. This round is the first audit of a draft made that way, and
several criteria below exist because of it.

---

## The criteria

| # | Claim (v7 section) | STRIKE if | AMEND if |
|---|---|---|---|
| **S1** | **The paper's new spine**: Mayo's constraint (disclosure has force only where a system can appraise it) plus Rubin's result (a case where none can) open a gap neither closes (§1, §4) | The gap is not real: Mayo addresses the uncomputable-severity case elsewhere in SIST and supplies an answer to it; **or** Mayo's rationale ("in the case at hand") and Rubin's long-run argument are about different things, so the two results do not in fact meet; **or** Mayo's constraint does not entail that a reader must be *told* when appraisal is unavailable | The gap holds only under a restriction the paper does not state; then the restriction is written in |
| **S2** | **The Souvenir P reading** (§§1, 2, 4), culminating in "the fourth condition is Souvenir P made operational" | The quotations misrepresent the passage — in particular if Souvenir P argues against a requirement of the kind the paper draws from it, or if the elisions change its sense | The reading is defensible but "made operational" overclaims the relation; then the relation is restated |
| **S3** | **The occupancy sweep of Mayo** (v7 draft note 2: "the fourth condition is not in SIST") | The condition, or a requirement materially equivalent to it, **is** somewhere in SIST that an eight-phrase keyword sweep missed. Run your own sweep; Excursion 4 ("Objectivity and Auditing"), its Tour III, and the sections on preregistration and registered reports are where a competent search would start | Mayo states a *rival answer* to the problem the condition addresses, rather than the condition itself; then the paper must state and answer that rival, and the "not in SIST" note must be reworded |
| **S4** | **Absence from the ML/AI transparency literature** (§6: model cards and red-team disclosure do not state the invisible class) | A verified source in that literature requires an artifact's documentation to state what it would not reveal. Candidates to test: Model Cards (Mitchell et al.), Datasheets for Datasets (Gebru et al.), system cards, the algorithmic-auditing literature, NIST AI RMF, EU AI Act transparency articles | A source states part of it — e.g. requires disclosure of known limitations but not of undetectable departures; then §6 credits it and narrows |
| **S5** | **Absence from metascience outside the Rubin–Lakens axis** (§4's "stated nowhere I have found") | A verified source requires it. Candidates: TOP guidelines, CONSORT/SPIRIT, PRISMA, the many-analysts literature, Devezer et al. 2021, registered-report outcome studies, forensic metascience and research-integrity screening | A partial statement exists; then it is credited |
| **S6** | **The disjunct is contentful**: "or state that the class cannot be enumerated and why" (§4) | The disjunct makes the condition trivially satisfiable — any arrangement can discharge it with a formulaic sentence conveying nothing a reader could act on — and no reformulation restores its bite | It needs a specification of what an adequate unenumerability statement must contain; then the auditor supplies it |
| **S7** | **§7's self-application, given the provenance** | §7 is false or materially misleading as it stands: it reports three audits with mechanically applied verdicts and does not report that the submitted draft was itself written with no such arrangement | §7 is incomplete rather than false; then the auditor supplies the sentence disclosing the v5–v7 provenance |
| **S8** | **Compliance with round 3** | v7 reinstates a claim round 3 struck — novelty A (the S/σ separation as the paper's own), novelty C (two-parameter discrimination as the paper's own), "the four conditions are never stated as a conjunction", the four-routes necessity argument as an exhaustiveness claim | Drift from round 3's returned wording without argumentative consequence; then it is noted |
| **S9** | **The citation standard is adequate for submission** | The paper cannot honestly be submitted at its present standard of verification — five assurance citations auditor-reported only, Mayo 2015 p. 61 secondary via Rubin, Gelman & Loken's page via Rubin 2024, Rubin & Donkin cited from the author's public summary | Some citations must be fixed or dropped; then the auditor lists which, in order |
| **S10** | **The ISAE 3000 concession** (§3): three of the four conditions are stated jointly, with a sanction | The mapping is wrong in the paper's favour — a condition claimed present is not, so the concession over-credits and the residue is larger than stated | The mapping is wrong against the paper — a fourth is also present, so the residue is smaller; or a mapping needs qualification |
| **S11** | **Form and venue**: a *Synthese* paper at ~4,200 words | The material does not support a stand-alone paper in that venue and belongs in another form; say which | The form is right and the framing needs work; then the auditor states how |
| **S12** | **Defects no criterion anticipated** | — | — |

## S12 is a required deliverable, not a criterion

Rounds 2 and 3 each found their sharpest defect by exceeding the criterion list —
the always-refuse machine, and the claim-selection route. Round 3's own
disposition recorded that a frozen list "has σ = 0 against any defect class the
author did not think to write a row for, and the classes an author cannot imagine
are precisely the ones a paper about self-audit most needs found."

So: **name at least one defect that no criterion above covers, or state
explicitly that you looked for one and found none.** A return that reports
neither has not discharged S12. This instruction cannot make the list complete;
it can only stop the list from being mistaken for the audit.

## The withdrawal rule

**Withdraw from the submission path if S4 and S5 are both STRIKE.** The condition
would then be occupied outside the axis the paper has been reading, which is the
one occupancy risk three rounds have never tested.

## The spine-collapse rule

**If S1 or S2 is STRIKE, report "spine collapse."** The Mayo framing then goes,
and the paper reverts to the argument of draft-v6, which is weaker but was not
refuted. In that case say explicitly whether v6's argument still stands on its
own, so the author knows whether he is revising or starting again.

## Standing instruction

Three rounds have each returned a narrowing, and the criteria have been written
each time by the party whose work is judged. That pattern is at least as
consistent with an instrument that always refuses as with a sharp one. If the
honest verdict this round is that the paper is sound as it stands, return that;
"KEEP" is a permitted outcome and has not yet occurred for any load-bearing
claim in four rounds.
