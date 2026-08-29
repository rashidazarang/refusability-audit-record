# Disposition R4 — *What the Record Cannot Show: A Fourth Condition on Safeguards* (draft v7)

**Returned 2026-08-29.** Criteria S1–S12 frozen 2026-08-28 in `PRE-COMMITMENT-R4.md`, applied as
written and not amended. `PROVENANCE-R4.md` was read before anything else;
`BUILDER-DISCLOSURE-R4.md` was opened only after Parts 1, 2 and 3 were written in full, and the effect
of opening it is reported at Part 4(c).

## Verdict summary

**The spine-collapse rule fired: S1 is STRIKE.** The withdrawal rule did not fire. No disposal
instruction is issued. The paper stays on the submission path, rebuilt on a different argument from the
one draft v7 leads with.

| # | Claim | Verdict |
|---|---|---|
| S1 | Mayo's constraint + Rubin's result open a gap neither closes | **STRIKE** |
| S2 | The Souvenir P reading, "Souvenir P made operational" | AMEND |
| S3 | The occupancy sweep of Mayo, "the fourth condition is not in SIST" | AMEND |
| S4 | Absence from the ML/AI transparency literature | AMEND |
| S5 | Absence from metascience outside the Rubin–Lakens axis | AMEND |
| S6 | The disjunct is contentful | AMEND |
| S7 | §7's self-application, given the provenance | **STRIKE** |
| S8 | Compliance with round 3 | AMEND |
| S9 | The citation standard is adequate for submission | AMEND |
| S10 | The ISAE 3000 concession and its mapping | AMEND |
| S11 | Form and venue: a *Synthese* paper at ~4,200 words | AMEND |
| S12 | Defects no criterion anticipated | three returned |

- **S1 STRIKE.** Mayo addresses the uncomputable-severity case and rules on it. "Inability to compute
  error probabilities, even approximately, entails low severity in our system" (SIST 280), with the
  onus on the researcher; "If we cannot compute the severity even approximately … I'll say it's low …
  It's low because we don't have a clue how to compute it!" (201); the class named as "incapable of
  being assessed" (92); and a standing reporting convention, "Until audits are passed, the relevant
  statistical inference is to be reported as 'unaudited'" (94). Two of the row's three STRIKE disjuncts
  are met. Verified at primary on two independent routes. **The pointer to p. 201 was inside the Rubin
  sentence the paper quotes, and was dropped in transcription.**
- **S7 STRIKE.** §7 reports three audits with mechanically applied verdicts and does not report that
  the submitted draft was written under no such arrangement — the row's STRIKE line word for word.
  Two further defects run the same way: a false sentence ("its immediate predecessor"), and the
  selective application of round 3's returned wording, which dropped both sentences recording the
  arrangement's failure of its own conditions.
- **The largest new occupancy finding is against the paper and was not anticipated by any row's
  expected direction.** ISA 700 (Revised) paras 38(b) and 39(b)(i) make a published, mechanism-level
  statement of what an audit cannot detect **mandatory in every ISA audit report**. The paper's
  "no statement anywhere of what the documentation would fail to reveal" is false as a universal;
  what is absent is the engagement-specific class and any reasoned declaration of non-enumerability.
- **Both occupancy probes outside the axis returned NO**, so the withdrawal rule did not fire, and
  §6's own sentence about model cards survives verification intact. The partial statements to be
  credited are NIST AI RMF MEASURE 1.1, EU AI Act Annex XI §2(1) and Annex IV(3), Cochrane RoB 2's
  "no information" judgement, SPIRIT 2013's prespecification preamble, PRISMA 2020 item 24a, and
  Heirene et al. (2024) as a finding rather than a requirement.
- **On the textual charge against the Mayo quotations the paper is clean**: all four page numbers are
  correct, the quotations are accurate, and both suspected elisions are faithful. One charge raised
  during this audit was withdrawn because the error was in the auditor's own brief (A2.7(b)).
- **No struck claim from round 3 is reinstated in v7.** Four discharged acts, three partly discharged,
  three overtaken by deletion, one not reached.
- **§7's deposit claim is true**: the Software Heritage snapshot, its revision and its directory all
  resolve publicly without authentication.
- **The sealed disclosure was found unaided**, and in a stronger form than the party who planted it had
  seen; the builder's provisional reading of his own defect is wrong in a way that understates it
  (Part 4(c)).
- **No row returns KEEP, for the fourth consecutive round.** Part 2's item (g) assesses what that is
  and is not evidence of, and Part 4(f) act 10 names the two one-session experiments that would settle
  it. The three places where the paper was tested and found sound are listed above; they are sub-row
  findings, not KEEPs, and the distinction is the arrangement's problem, not the paper's.

## Source verification

232 ledger rows in `source-verification-ledger-r4.csv`: **217 verified in this session's own
retrieval, 3 secondary, 12 not reached.** Mayo (2018) was obtained independently of the builder's
evidence directory, as a continuous 201,348-word full text, and every positive was cross-checked
against the published edition. Rubin (2025) was read in the publisher's PDF. 45 assurance-standard
passages were verified at primary across four handbook editions. Nothing in `evidence/` was treated as
evidence: where a builder file and a primary source agree, the row cites the primary source.

*Two method caveats.* The programmatic quote-check used in the transparency sweep confirms that each
quoted string occurs in the retrieved corpus, not that it occurs in the specific source named in that
row; spot-checks of fourteen rows found source and quote correctly aligned, but the check is weaker
than the sweep file describes and rows from that lane should be read as quote-attested rather than
quote-to-source-attested. Every quotation relied on in Parts 1–4 was matched to its named source
individually.

*One vocabulary caveat on the ledger.* The `stance` column was applied consistently within each lane
but not across them: the assurance and citation lanes used `occupies` to mean "the cited text is
present at the cited locator", while the Mayo and transparency lanes used it in the criteria' sense of
"occupies the paper's condition". The 64 `occupies` rows are therefore not 64 occupancy findings. The
occupancy findings are the ones stated in Part 3 and in the three decisive probes.

---

# Part 1 — Compliance and regression

Audit steps in this part are numbered **A1.n** and are cited by number in Part 4. The object is
draft-v7 (body 4,287 words including the abstract, 4,036 excluding it, eight sections, 22
references, followed by seven author-facing draft notes — counted from the file, step A1.0). The comparison object is the round-3 disposition
(`round-3/disposition-r3-2026-08-28.md`, 20,288 words) and its standing record. Per the prompt, v7
is three drafts removed from the draft round 3 audited (v3), so divergence is expected; the
question asked here is only whether any divergence restores something struck, and whether the
returned wording and the ordered acts were carried out.

## A1.1 The four struck claims: is each absent, or reinstated under new wording?

**(1) Novelty A — the separation of outcome-blind selection from severity, claimed as the paper's
own. ABSENT, and credited to the sources that occupied it.** v7 §7: "The separation of a
hypothesis's a priori status from its test's severity is Lakens's and Rubin's. The generalisation
of outcome-blindness beyond timing is Munafò et al.'s and Nosek et al.'s." §1 presents both
results as the debate's, with quotations attributed to Lakens (2019) and Rubin (2020, 383). No
recurrence found. The word "novel" occurs once in v7 and only inside a proceedings title.

**(2) Novelty C — two-parameter discrimination, claimed as the paper's own. ABSENT, and
disclaimed twice.** v7 §5: "I claim nothing here: this is the ordinary sensitivity/specificity
pair, in routine use in research-integrity screening"; §7: "The two-parameter structure of
discrimination is standard." No recurrence.

Two observations attach, neither of them a reinstatement.

- The crediting round 3 ordered (act 4: "the index σ − ρ is Peirce's (1884)") is **gone**: "Peirce"
  occurs zero times in v7, as do σ, ρ, Λ⁺ and δ. This is consistent rather than delinquent — the
  formalism the citation was ordered to credit no longer exists in the paper — but it should be
  recorded that the crediting was discharged by deleting the claim, not by adding the citation.
- v7 replaces the struck claim with a **different and untested one**: that the *absence* of the
  second parameter is itself a finding. Abstract: "its absence has a signature: a profession that
  spent a century engineering a capacity to refuse defines its own risk one-sidedly and calls the
  other side 'ordinarily insignificant.'" §5: "The assurance corpus does not merely omit the
  false-refusal rate; it excludes it by name … has defined its own risk one-sidedly and declared
  the other side negligible **without measuring it**." No round has audited this claim; no S-row
  covers it. It is taken up under S12 (Part 4(b)), where the "without measuring it" clause fails.

**(3) "The four conditions are never stated as a conjunction." WITHDRAWN EXPLICITLY, in the
strongest available form.** v7 §3: "So any claim that these conditions have never been stated
jointly is false, and I make none." The abstract concedes it in advance: "Three adjacent
conditions are already stated jointly, with a sanction, in ISAE 3000 (Revised)." Zero occurrences
of "never stated". Faithful.

**(4) The four-routes necessity argument as an exhaustiveness claim. ABSENT.** Zero occurrences of
"routes" or "exhaustive"; v7 contains no necessity argument at all, because it contains no §4.4
and no numbered glosses of the four conditions. The fifth route round 3 opened — claim selection —
is retained and conceded in §5 ("The conditions govern a claim already fixed"), quoting Rubin
(2020, 385) as round 3 directed. Faithful.

**A1.1 verdict: no struck claim is reinstated in v7, under new wording or otherwise.** This is the
one part of the compliance record that is clean, and it should be stated as plainly as the failures
below.

## A1.2 The returned replacement wording: applied, applied with drift, or not applied?

Round 3 returned ten blocks of exact wording. The prompt names five for audit; the remaining five
are noted where they bear. The dominant fact is structural: **v7 deleted the apparatus that six of
the ten blocks were written for**, while continuing to rely on the four conditions in §§3, 5 and 7.
Deletion is a permissible response to a narrowing instruction, but it is not application, and where
the deleted text was doing work the paper still needs, the debt survives the deletion.

**(a) Condition (i) — NOT APPLIED (moot by deletion), with one component repurposed and one
component asserted but never written.** v7 states condition (i) only as a nine-word item in a §3
list: "that the standard of judgment not be steered by the inquirer's expectation". Of the four
components of round 3's returned wording:

| Component of the returned wording | Status in v7 |
|---|---|
| interventional reading ("evaluated as an intervention, not as a backtracking counterfactual") | absent (0 hits for "intervention", "backtrack") |
| the channel test ("a peek, a pilot on the same data, an interim look, an unblinded analyst") | **repurposed**: the list survives verbatim in substance in §4's "What stating it looks like" — "any pilot run on the same data before the entry was posted, any interim look not logged, any analysis executed and abandoned, any consultation with someone who had seen the outcome" — but now as an illustration of the *invisible class*, not as the test for condition (i) |
| the third-party extension ("steering by expectation, whoever holds it") | absent |
| the claim-selection clause | **conceded in substance** in §5, and this is the one place v7 discharges the instruction: "Either the outcome-blindness requirement extends to what is submitted, or the conditions must be stated as governing a verdict on a claim already fixed … I take the first, at the cost of one clause" |

The last row is drift with a consequence. The paper elects the option that requires a clause to be
added to condition (i), and then never states condition (i), so **the clause it says it is paying
for does not exist anywhere in the draft**. The concession is uncashable as written. Repair wording
is supplied at Part 4(a) under S8.

**(b) The contamination principle — NOT APPLIED (moot by deletion).** v7 has no "Contamination"
principle, no counterfactual definition, no σ. The steering formulation survives as a trace in §3's
one-line rendering of condition (i). This matters more than a deleted definition normally would,
because the *surrounding* apparatus still uses the term as though the paper defined it:
`PROVENANCE-R4.md` reasons that "by the paper's own condition (i), every one of those edits is
contaminated", and the paper it appeals to no longer contains condition (i) or a definition of
contamination. Recorded, not charged against the draft.

**(c) Condition (ii)'s transmission reading — APPLIED IN COMPRESSED FORM; the gloss round 3's act
5 ordered restored is ABSENT.** v7 §3 renders (ii) as "that the verdict returned be the verdict
delivered", which is the functional core of the returned wording. Absent: the illustrative
interference list, the Song et al. (2010) citation (0 hits), and the gloss distinguishing (ii) from
(i) ("interference with a verdict whose conditions are no longer in question"). Nothing in v7 turns
on the distinction, so the drift has no argumentative consequence inside the draft; act 5 is
nonetheless not discharged.

**(d) Condition (iv) and δ — APPLIED AND EXTENDED.** The condition round 2 returned as (iv) plus δ
is now the paper's whole subject: stated as a display in §4, with the disjunct as its second limb,
and rendered in §3's list as "that the record's blind spots be stated". The symbol δ is gone; the
content is expanded. This is the only returned block the draft does more than comply with.

**(e) §8.5's self-application → v7 §7 — APPLIED WITH DRIFT, and the drift is the most consequential
single finding in Part 1.** Round 3 returned five components. v7 keeps three and drops two, and the
two dropped are exactly the two that recorded the arrangement's failure of its own conditions.

| Returned component | v7 §7 |
|---|---|
| the three defect classes with near-zero severity (defects no criterion anticipated; occupancy by sources it cannot reach; whether the work is worth doing) | **kept, faithfully**, with the third reworded to "the possibility that a finding is true, unoccupied, and of no interest", and with a fourth added by the author himself — that three of four occupancy findings came from sources already in the paper's own bibliography |
| false-refusal rate unmeasured and, as designed, unmeasurable; by condition (iii) an exercised capacity to refuse rather than a discriminating one | **kept, faithfully**, in §7's closing movement |
| the qualitative high-severity half (against locatable occupancy, internal inconsistency, citation error) | dropped — this omission runs *against* the paper's interest and is not charged |
| "Selection of the criteria was outcome-blind in the first two rounds and was not in the third, where the builder read parts of two primary sources before writing the criteria" | **DROPPED.** Zero occurrences in §7 of any statement that criteria selection was not outcome-blind |
| "Independence at adjudication failed in all three rounds and in the same way" — the expectation file inside the criteria by design in rounds 1–2, and uploaded anyway in round 3 | **DROPPED.** Zero occurrences |

What replaces them is a sentence with the opposite valence: "This argument was audited three times
against criterion lists frozen before each audit returned, and the verdicts were applied
mechanically." Round 3's returned wording said the arrangement failed its own first condition in
round 3 and its own second condition in all three rounds. v7 reports neither, and reports instead
that the lists were frozen and the verdicts mechanical. **The wording was applied selectively, and
the selection dropped the adverse half.** This is S7's territory and is carried there; as a
compliance matter it is drift with argumentative consequence.

**(f) One factual error introduced by the drift.** §7: "of the three claims **its immediate
predecessor** made for itself, two were struck." v7's immediate predecessor is v6, which was never
audited by anyone. The draft whose three novelty claims were audited, two of them struck, is v3 —
three drafts removed. On the most generous reading ("the last audited draft"), the sentence is still
false, since v3 is not v7's immediate predecessor. The sentence was true in v4 and was carried
forward across three unaudited revisions without being re-indexed. Replacement wording at Part
4(a), S7.

**(g) The other five returned blocks**, for the record: §4.2's publicity principle, condition (iii)
with the Λ⁺ clause, §4.4's necessity paragraph and §2's (P) are all **moot by deletion** (0 hits for
"interior", "double", "(P)"); §3's new assurance paragraph is **applied and enlarged** (v7 §3 is
built on it, with the ISAE 3000 paragraph numbers, the "unless required by law or regulation to do
so" tail restored, and 74(l)(v) recharacterised as governing what a modified report must contain —
both corrections the author's own verification pass identified); §8.1's rival-proposals wording is
**applied by relocation** into §§1–2, where Rubin's contemporary transparency is quoted at p. 376
and Lakens's evaluability at both 2019 and 2024. Two locator softenings occurred in the transfer:
round 3's paragraph cited ISA 320 A4, ISA 200 13(m), IESBA 400.5 and ISQM 2 paras. 24(b), 26; v7's
§3 cites "ISA 320", "ISA 200", "IESBA Code s. 400", "ISQM 2; PCAOB AS 1220" with **no paragraph
numbers at all**. The softening is honest — the numbers were never verified — but it leaves four
standards cited without locators in a paper whose argument is that locators matter. S9.

## A1.3 The eleven ordered acts

| # | Act (round 3) | Status | Ground |
|---|---|---|---|
| 1 | Delete novelties A and C; withdraw "never stated as a conjunction" | **DISCHARGED** | A1.1(1),(2),(3) |
| 2 | Fix the two errors of fact (Sharma quotation, Schulz/Wood figures); delete the "inverts" clause | **DISCHARGED** | v7 §6 carries Sharma et al.'s own §3.2 wording and the 98% figure; Wood, Schulz and the 17% are absent from v7 entirely; "inverts" absent. Independent verification of the Sharma wording is at ledger rows for territory 5 |
| 3 | Add §3's assurance paragraph; rewrite §8.1 to name Rubin's and Lakens's positive proposals | **DISCHARGED** | A1.2(g) |
| 4 | Apply the remaining replacement wording in order | **OPEN, largely moot** | A1.2(a),(b),(c),(g). Of the seven blocks act 4 enumerates, one (the claim-selection clause) is applied in substance, one (the channel list) is repurposed, five are deleted along with the apparatus |
| 5 | Restore the (ii)/(i) distinguishing gloss and the indistinguishability disclaimer | **NOT DISCHARGED, moot** | A1.2(c); the indistinguishability disclaimer belonged to the inquirer/double apparatus, which v7 has withdrawn entirely (0 hits for "double", "interior", "indistinguish") |
| 6 | Rewrite §6.2 to report the record rather than prescribe; credit six existing practices; keep only the δ half | **DISCHARGED** | v7 §6 credits prover–verifier training, debate and consultancy "with a published null", LLM-as-judge with known biases, conformal prediction, calibration reporting, model cards and red-team disclosure, and retains only the invisible-class requirement as its own |
| 7 | Retitle; cut to 4,000 words inclusive for a *Philosophy of Science* Discussion Note | **PARTLY DISCHARGED** | Retitled as ordered. The length target is met on the body (4,036 words excluding the abstract) but the venue was changed to *Synthese* on new information (Rubin 2025 appeared there), with *Philosophy of Science* demoted to fallback in draft note 6. Divergence with a stated reason; S11 governs |
| 8 | Read Mayo 2018 pp. 222, 281 and 439 in a licensed copy; if p. 439 reads as transcribed, fold (i) into (iii) or defend the independence, and credit non-contamination to Mayo | **PARTLY DISCHARGED** | pp. 222 and 439 are reported confirmed, and pp. 236–7 and 49 added. **p. 281 is not addressed anywhere in v7 or its notes** (1 hit for "281" in the whole round-3 file, in act 8 itself; 0 hits in v7). The reduction is performed in §5 and repeated in §7. The crediting half is not done: v7 credits Mayo with the disclosure constraint but nowhere says non-contamination is hers |
| 9 | Deposit the audit records outside the author's control; then run the arrangement once against work believed sound and report how many rows fired | **PARTLY DISCHARGED** | The deposit is done and identified by SWHID in §7 (verification of resolution at territory 5). The ρ measurement is **not** done; §7 concedes it as unmeasurable-by-design rather than performing it. Round 3 said this was "the only thing that would let §8.5 claim condition (iii)"; that remains true and undone, and it is the direct antecedent of Part 2(g) |
| 10 | Fix the remaining locator defects (Zagzebski lead-in, Perez, Xiong, Tian scope statements, published Zhou and Perez versions; mark Longino, Zagzebski, Peirce as secondary) | **MOOT / OPEN** | Zagzebski, Longino, Perez, Tian, Zhou and Peirce are absent from v7 (deleted with their sections). Xiong survives in §6 and its scope statement is checked at territory 5 |
| 11 | Then submit | **NOT REACHED** | — |

**A1.3 count: three discharged outright (1, 2, 3, plus 6 — four), three partly discharged (7, 8, 9),
two not discharged but rendered moot by deletion (4, 5, and 10 in part), one not reached (11).**

## A1.4 The compliance claim in §7, tested against A1.3

§7 asserts that across three audits "the verdicts were applied mechanically". A1.3 shows four of
eleven acts discharged, three partly, and three overtaken by deletion. "Mechanically" is defensible
for the STRIKEs — every struck claim is gone (A1.1) — and is not defensible for the returned
wording, where the largest block relevant to the paper's own self-description was applied with the
adverse half removed (A1.2(e)). The claim needs the narrowing supplied in Part 4(a) under S7.

## A1.5 Regression check on material *added* after the last audit

Three claims now load-bearing in v7 have never been audited by any round, and all three entered in
the unaudited v5–v7 session recorded in `PROVENANCE-R4.md`:

1. that Mayo's constraint on disclosure plus Rubin's result "open a gap neither author closes"
   (§§1, 4) — tested at A2.1 and under S1;
2. that "the fourth condition is Souvenir P made operational" (§4) — tested at A2.2 and under S2;
3. that Rubin (2025) "is best understood as the first worked instance of the condition rather than
   as a verdict on preregistration" (§7) — tested at A2.1(e) and A2.4.

Round 3's residue was one clause plus a conjunction. v7 has **dropped the conjunction from its own
claim list** (§7 credits it to ISAE 3000) and **added three claims in its place**. The claim set the
paper now submits is therefore mostly younger than the last audit of it, which is the fact
`PROVENANCE-R4.md` exists to record and the reason Part 2 is longer than Part 1.

---

# Part 2 — Argument audit

Steps are numbered **A2.n**. Pagination convention for Rubin (2025): the article is *Synthese* 206, article 111, and the published
version carries no continuous journal pagination — each sheet is marked "111 Page N of 25". Citations
below are to that internal pagination, written "p. N/25", and were read in the publisher's PDF
(link.springer.com, retrieved this session). They do **not** correspond to the pagination of the
author manuscript supplied in `evidence/`, which is a different document.

Grades are VALID / ENTHYMEMATIC (missing premise named) / INVALID
(countermodel given). Where a step depends on a source, the ledger row is cited; where it depends on
a source I could not reach, the step is graded conditionally and the condition is stated.

## A2.1 §1's gap argument

**Reconstruction.** As stated across §1 ¶¶4–6:

1. *(Mayo's constraint, SIST 236–7.)* Transparency about what was done "certainly promotes
   objectivity, provided I can use that information to critically appraise the inference"; "you
   can't make your inference objective merely announcing your choices and your reasons; there needs
   to be a system in place to critically evaluate that information."
2. *(Rubin's result, 2025.)* A test procedure permitting sample-based validity-enhancing deviations
   "will include an unknown number of deviations during a hypothetical long run of its repetitions",
   which "cause an unknown inflation of the procedure's Type I error rate and, consequently, an
   unknown reduction of its capability to license inferences with Mayoian severity" (Rubin 2025, p. 2/25 — verified at primary, ledger L-001).
3. *(Prevalence.)* Deviations occur in 59%–93% of preregistered studies across five fields (Rubin 2025, p. 19/25 — verified, L-004).
4. *(What a reader gets.)* "A reader of such a study receives a registry entry, a deviation report,
   data and code."
5. Therefore no system exists that can appraise what is disclosed, "because the quantity that would
   be appraised is not merely unreported but uncomputable."
6. Therefore the reader "has no way to learn that the appraisal Mayo requires is unavailable."
7. "Nothing in any reporting framework obliges anyone to tell them."
8. Therefore: a case where no appraisal is possible and nobody is obliged to say so — the gap.
9. *(§4.)* Therefore an arrangement must state its invisible class, or state that the class cannot
   be enumerated and why.

**A2.1(a) Step 1+2 → 5: ENTHYMEMATIC, and the missing premise is contradicted by the paper's own
source.** The step slides from "one quantity is uncomputable" to "no system can appraise what is
disclosed". It needs:

> *(M)* The appraisal Mayo's condition requires is specifically the appraisal of the procedure's
> error probabilities, and no other appraisal of the disclosed material substitutes for it.

Half of (M) is defensible: Souvenir P's examples are auditing examples ("being told about stopping
rules, cherry picking, altered endpoints, and changed variables is useful in auditing your error
probabilities"). The other half is false on the paper's own evidence. Rubin (2025, p. 14/25 — L-006)
states that where an inconsistency between a reported inference and a computed error rate arises,
"[t]his inconsistency can be identified and rectified through a logical analysis of the relation
between the reported inference and error rate without needing to consult a preregistered plan."
Rubin (2020) offers three further appraisals — rationales, data and code, robustness demonstrations
— and Lakens (2024) offers appraisal of each deviation's validity rationale. So appraisal of the
disclosed material is available; what is unavailable is one number. §1's ¶6 ("no such system
exists") overstates ¶5 ("the quantity … is uncomputable"), and the overstatement is what makes the
gap look total.

**A2.1(b) Step 1 → 6: INVALID as stated. The equivocation the prompt asks about is present, and it
is locatable in one sentence.** Mayo's constraint is a condition on the *appraiser's equipment*, not
an obligation on the *discloser*. In Souvenir P the contrast is drawn between accounts: "If your
account doesn't use error probabilities, however, it's unclear how to use reports of what would
alter error probabilities" — the deficiency is charged to the appraiser's account. The p. 49 passage
makes visibility a property of the appraiser's method: selection effects are not "private or invisible
to us. They're visible to accounts with antennae to pick up on them!" (M15), and at p. 270, "if your
account has no antennae to pick up on them, then, to you, there's no effect" (M16). The paper's §4 makes the transition in one move: "She holds that disclosure has force only where
a system can appraise it; whether such a system exists for a given arrangement is therefore
something a reader needs to know, and only the arrangement is positioned to say."

The "therefore" is the paper's, not Mayo's, and the clause after it is false.

*Countermodel to step 6.* Let A be a preregistration-with-permitted-deviations arrangement. Let a
third party publish, in a specialist journal, the demonstration that A's k is unknown and its
severity uncomputable. Then premises 1–5 hold, and a reader **can** learn that the appraisal is
unavailable — by reading that paper — without A having stated anything. This is not a contrived
model: it is Rubin (2025), which the paper itself treats as the demonstration. So Mayo's constraint
plus Rubin's result do not yield "the arrangement must say so"; they yield at most "someone must
establish it, and someone has."

The paper contains the refutation of its own "only positioned to say" clause two paragraphs later:
"it took a philosophy paper in a specialist journal to establish the blind spot of *one* widely used
safeguard." A third party was positioned to say, and did.

**A2.1(c) What survives of step 9, and it is a different argument.** §4's fourth point is the sound
one: "If each arrangement's invisible class must be established by dedicated research, most will
never be established at all. Requiring the declaration converts a research programme into a line in
a report." That is a **scaling** argument — a claim about the cost and coverage of third-party
establishment — not a gap argument, and it does not need Mayo at all. It survives A2.1(b) intact.
The paper should be built on it. The consequence for the paper's self-description is direct: the
condition is not "what Mayo's own criterion requires" (§7) but "a cheaper substitute for the
dedicated research Mayo's criterion makes necessary."

**A2.1(d) Mayo's "case at hand" rationale versus Rubin's long run: the two are NOT talking past each
other, and S1's second STRIKE line does not fire.** The prompt asks whether Mayo's stated rationale
— that what bothers us about cherry picking is the case at hand, not long-run performance (SIST 439)
— is compatible with Rubin's argument, which is explicitly about "a hypothetical long run of
sampling". It is compatible, and the reason is in Rubin's own exposition of Mayo: her severity
"refers to a test procedure's experimental testing context and its frequentist error probabilities
across a hypothetical series of its repetitions (Mayo & Spanos, 2010, p. 21; see also Mayo, 1996, p.
72; Mayo, 2018, pp. 72–73)" (Rubin 2025, p. 7/25 — L-007). Mayo's p. 439 remark distinguishes the
*evidential rationale* for caring about selection effects (the case at hand) from the *quantity* by
which they are diagnosed (error probabilities defined over hypothetical repetitions). Rubin's unknown
*k* attacks the quantity. There is no mismatch, and the gap does not dissolve on this ground.

**A2.1(e) But the "case at hand" rationale supplies Mayo's rival answer, and that does bite.** If
what matters is the case at hand, the appraiser needs no announcement: an undemonstrated severity is
a failed severity. And Mayo appears to state precisely that rule. Rubin's sentence, which the paper
quotes, is:

> "the only conclusion we can draw is that Mayoian severity is 'low because we don't have a clue how
> to compute it!' (Mayo, 2018, p. 201; see also Mayo, 1996, p. 313; Mayo, 2018, p. 280)"
> (Rubin 2025, p. 17/25 — verified at primary, L-002)

**The inner quotation is Mayo's, at SIST p. 201, with a second SIST locator at p. 280.** The paper
(§1) reproduces the sentence as Rubin's and drops the attribution; its occupancy note reports an
eight-phrase sweep of SIST that reached neither page. Whatever p. 201 turns out to say in full
(territory 1, M34/M35), two things already follow from the paper's own primary source:

- the "not in SIST" note is unsafe on the evidence the paper itself carries into the draft; and
- there is a candidate **rival answer** to the problem the fourth condition addresses — where
  severity cannot be computed, the verdict is that severity is low — which requires no disclosure
  duty of anyone, because the default does the work.

The paper's best rejoinder is that a reader cannot apply Mayo's default without knowing whether they
are in the uncomputable case, and the record does not tell them. That rejoinder is good, and it
locates the restriction the gap actually needs:

> The gap holds for an audience that credits a severity claim it has not seen demonstrated. For an
> audience applying Mayo's default — treat severity as low wherever it cannot be computed — the
> reader's problem is already solved without any statement from the arrangement, since the burden
> lies on whoever asserts severity.

That restriction is nowhere in the paper. It is S1's AMEND line, and Part 4 writes it in.

**A2.1(f) Step 7 ("nothing in any reporting framework obliges anyone to tell them"): UNVERIFIED as
stated, and inconsistently hedged across the draft.** The abstract hedges correctly — "stated
nowhere I have found" — and §4 and §7 then drop the hedge: "Nothing in any reporting framework
obliges anyone to tell them"; "this is absent from the assurance corpus, from the preregistration
reporting frameworks, and from the machine-learning transparency literature alike." A universal
negative over all reporting frameworks was, at the time of drafting, supported by keyword sweeps of
five papers in one debate plus three assurance standards. Whether it is true is the business of Part
3 territories 2–4; whether the paper is entitled to assert it unhedged is decided now: it is not.
The abstract's formulation is the only one the evidence supports and should be used in all three
places.

## A2.2 §2's two halves

### The practical half (Lakens 2024, Willroth & Atherton 2024)

1. Both frameworks concern deviations that occurred and are reported.
2. Meeting the case that cannot be enumerated in advance, Willroth and Atherton advise researchers
   "to make their preregistrations and back-up plans as detailed as they possibly can to avoid
   unregistered steps."
3. Therefore "declaring that the class is unenumerable, and saying what follows for a reader, is not
   among the options."

**Grade: VALID, conditional on the quotations (territory 5, CT15, CT16, CT18, CT19).** Step 3 follows from 1
and 2 as a claim about what those two documents contain. The rhetorical compression — "the field's
advice is to enumerate harder" — is fair as a description of the quoted sentence.

**A2.2(a) One rival remedy in the same literature is not engaged, and round 3 forbade that
silence.** Rubin (2025, p. 3/25 — L-008) records a third option: "it has been proposed that, ideally,
preregistered research protocols should include machine-readable code that limits undisclosed
analytical flexibility by automatically analyzing the data and evaluating the results (Lakens &
DeBruine, 2021, pp. 10–11; Lakens et al., 2024, p. 16)." That is neither "enumerate harder" nor
"declare the class": it is *make the class empty by construction*. The paper asserts against it
without argument — "The condition is not that the class be empty; for any real arrangement it is
not" (§4) — so §2's dichotomy (enumerate harder / declare) is incomplete and §4's assertion is
**ENTHYMEMATIC**, missing:

> *(E)* No practically available arrangement reduces its invisible class to the empty set; automated
> execution of a machine-readable plan removes some channels but leaves others (which pilot was run
> before the plan was posted, which consultation preceded it, whether the executed code is the
> posted code).

(E) is true and easy to defend; it is also the strongest thing the paper could say to the automation
proposal, and it is missing. Round 3's R4 instruction — silence about a rival positive proposal is
not an option — applies to this one, which entered the literature after that instruction was
written.

### The philosophical half (Souvenir P, p. 49, p. 222)

4. Mayo limits transparency's force to cases where appraisal is possible (Souvenir P).
5. Mayo is confident such techniques generally exist: selection effects are "visible to accounts
   with antennae to pick up on them" (49); registering how hunting and cherry picking "alter their
   error-probing capacities is a crucial part of a method's objectivity" (222).
6. Rubin (2025) proves a limit: "no account with any antennae can register how the deviations altered
   the error-probing capacity, since the relevant count ranges over samples that do not exist."
7. Therefore "Mayo's own criterion then condemns the disclosure as without force — and her criterion
   is nowhere operationalised as a reporting requirement, so the condemnation never reaches the
   reader."

**A2.2(b) Step 6: OVERSTATED, and the overstatement is load-bearing.** Rubin's result is that the
deviations "cause an **unknown inflation**" of the error rate (L-001): the *direction* is known, only
the *magnitude* is unknown. An account with antennae therefore registers a great deal — that the
procedure permits sample-based deviations, that its computed error rate is a lower bound, and that
its severity is accordingly not the figure reported. What it cannot do is put a number on the
shortfall. §2's "no account with any antennae can register how the deviations altered the
error-probing capacity" should read "cannot register by how much", and once it does, step 7's
"condemns the disclosure as without force" weakens to "condemns the reported figure as an upper
bound on severity" — which is still a real finding, and is Mayo's own p. 201 verdict rather than a
gap in her account.

**A2.2(c) Step 7's second clause is the paper's actual novelty claim** ("her criterion is nowhere
operationalised as a reporting requirement"), and it is an occupancy claim, not an argument. It is
decided in Part 3, not here.

## A2.3 §4's statement, and the disjunct (prompt item (d))

**The statement.** "An arrangement offered as a safeguard must state the class of deviations from its
stated operation that would leave its inspectable record unchanged — or, where that class cannot be
enumerated, state that it cannot, and why."

**A2.3(a) The disjunct as written is not contentful. S6's STRIKE line is approached and does not
quite close.** Here is the most formulaic sentence that discharges it as written:

> "The class of deviations from our stated procedure that would leave this record unchanged cannot be
> enumerated, because unforeseeable features of future samples may require unplanned changes to the
> analysis."

That sentence is true; it is generic; it would remain true if pasted into the report of any empirical
study ever conducted; and it tells a reader nothing they could act on. Worse, it is *easier* to
produce the worse the arrangement is: an arrangement that has thought hard about its record must do
work to enumerate the class, while one that has thought about nothing can always plead
unenumerability. By the paper's own §5 standard that is a one-sided capacity — the disjunct is
discharged at will and its discharge carries no information.

The condition survives because the deficiency is repairable by specification rather than by
withdrawal, so the verdict is AMEND. **What an adequate unenumerability statement must contain** —
five components, extracted from the paradigm case the paper itself nominates, Rubin (2025):

1. **The generator.** The specific mechanism that makes the class open-ended, named narrowly enough
   to be false of some other arrangement. Rubin's is "sample-based validity-enhancing deviations
   chosen after inspecting the current sample's assumption checks". "Unforeseen circumstances" is not
   a generator.
2. **The inspection point.** What in the record is identical under compliance and under a member of
   the class — the sentence must name the artifact that fails to discriminate (a timestamp, a
   deviation report, a code repository), not merely assert that something does.
3. **The consequence for a named appraisal, with its direction.** Which quantity or inference becomes
   unavailable, and whether the reported value is thereby an upper or a lower bound. Rubin's is: the
   procedure's familywise error rate cannot be computed; the deviations inflate it by an unknown
   amount, so any computed rate understates it.
4. **The default the reader should apply in the absence of the appraisal.** A statement that
   something is missing without saying what follows leaves the reader where they were. Mayo's p. 201
   rule is the model of an adequate default: treat severity as low where it cannot be computed.
5. **The enumerable residue.** Unenumerability of the class as a whole never excuses failing to list
   the members that can be listed. The pilot run before posting, the unlogged interim look and the
   consultation with someone who had seen the outcome are enumerable, and §4's own "What stating it
   looks like" paragraph enumerates them.

And one negative test, which is the operative part: **a statement that would remain true if
transplanted into another arrangement's report has not discharged the condition.**

**A2.3(b) The paradigm claim, checked.** §4 claims Rubin's case is the first worked instance of the
condition being met. Against the five components: Rubin supplies 1 (explicitly, at pp. 15–16/25), 3
(explicitly, at pp. 16–17/25), 4 (by quoting Mayo's default, at p. 17/25), and 2 only implicitly (the argument is
about what cannot be computed, not about what a reader cannot distinguish in a record). 5 is not
attempted. So "first worked instance" is defensible for a *three-fifths* instance, and the paper
should say which parts Rubin supplies rather than asserting the whole. This is also, incidentally,
where the paper's own contribution is clearest: components 2 and 5 are the ones the debate has not
formulated.

## A2.4 §5's three subsections

### (i) "A one-sided capacity is not a discriminating one"

1. A safeguard characterised only by its probability of refusing a false claim is characterised on
   one side.
2. The complement is its probability of refusing a true one; an arrangement that refuses everything
   maximises the first while being useless.
3. This is the standard sensitivity/specificity pair, in routine use in integrity screening
   (statcheck figures quoted from Nuijten & Polanin 2020 — CT22).
4. The assurance corpus "does not merely omit the false-refusal rate; it excludes it by name" (ISA
   200, A35).
5. Therefore "a profession that has spent a century engineering a capacity to refuse has defined its
   own risk one-sidedly and declared the other side negligible **without measuring it**."

**Grade: steps 1–3 VALID and disclaimed as unoriginal, as round 3 required. Step 5 does not follow
from step 4 and is false as stated on the "without measuring it" clause** — the standard's *exclusion
of a risk from a defined term* is not the profession's failure to measure the quantity, and the
auditing research literature measures it under the name "Type I error" in the going-concern
reporting setting. Territory 4 (L-06x) carries the verification. Repair wording at Part 4(a), S12.

### (ii) "The conditions govern a claim already fixed"

Reconstruction: each condition is indexed to a submitted claim; none constrains which claims are
submitted; so an inquirer submitting only claims they expect to pass gets an arrangement that agrees
every time with impeccable verdicts; this is Rubin's "irrelevant a priori hypotheses" and
"theoretically meaningless studywise hypotheses" (2020, 385); either outcome-blindness extends to
what is submitted, or the conditions must be restated as governing a verdict on a fixed claim.
**Grade: VALID**, and it is round 3's returned content carried faithfully in substance. The defect is
the one recorded at A1.2(a): the paper elects the first horn "at the cost of one clause" and then
never states the clause, because v7 no longer states condition (i).

### (iii) "A reduction, which sharpens rather than weakens" (prompt item (e))

Reconstruction:
1. Mayo holds that biasing selection effects matter insofar as they alter error probabilities (439),
   and that how a hypothesis was constructed is not itself the defect (2015, 61).
2. So outcome-blind selection is instrumental to severity: condition (i) folds into condition (iii).
3. The paper does not resist this.
4. "It strengthens the case for the fourth condition, which folds into nothing: severity is a
   property of the test, the invisible class is a property of what an audience can see, and no
   statement of error probabilities entails it."
5. Rubin (2025) is the demonstration — "a fully worked severity analysis whose conclusion is that
   severity is unavailable".

**A2.4(a) Step 4 is UNSOUND: the reduction generalises, and the fourth condition folds into the
third by exactly the same move.** Countermodel. Define the invisible class of an arrangement A as

> I(A) = { d : the distribution of A's inspectable record under deviation d is identical to its
> distribution under compliance }.

Every member of I(A) is a deviation hypothesis against which A's record has **zero power** — the
probability that A's record would look different had d occurred is nil. So I(A) is the null region of
A's power function over deviation hypotheses. A complete statement of A's error probabilities *over
the space of deviations* therefore entails I(A): it is the set where severity equals the size of the
test. Premise 4's "no statement of error probabilities entails it" is true only of a **scalar**
severity figure against a single alternative — and a scalar is not what condition (iii) demands on
Mayo's account, since she demands the capacity to register how particular selection effects alter
error-probing capacity, which is a function over alternatives, not a number.

What follows is not fatal, and is in part a gift to the paper:

- The claim "the fourth condition folds into nothing" must go. On the same account that folds (i)
  into (iii), (iv) folds into (iii) as the demand that a stated severity be stated *over the space of
  deviations* rather than at a point — the demand to state where the power is zero.
- The condition gains a sharper formulation than the paper's: *state the region of the deviation
  space against which this arrangement's record has no power*. That formulation makes the disjunct's
  five components (A2.3(a)) natural rather than stipulated, and it explains why Rubin's case is the
  paradigm: an unknown *k* is precisely an unknown power function.
- It costs the paper its structural-novelty claim. "Report the alternatives your design has no power
  against" is not a new *kind* of requirement; it is the completion of an old one. Whether anything
  in the surrounding literatures already requires that completion is territories 2–4's question, and
  the answer bears directly on how much of §7's claim survives.

**A2.4(b) Step 5's characterisation of Rubin is accurate** and is one of the draft's better
sentences: Rubin's paper is a severity analysis whose output is the unavailability of severity
(L-002, L-003).

## A2.5 Self-application (prompt item (f))

**A2.5(a) Is §7 true as written? No, on three counts, and all three run in the paper's favour.**

1. **Omission.** §7 reports "This argument was audited three times against criterion lists frozen
   before each audit returned, and the verdicts were applied mechanically." It does not report what
   `PROVENANCE-R4.md` records: that drafts v5, v6 and v7 were written in a single session by one
   person, retrieving and reading the sources while writing, with a known intended conclusion, and
   with no criterion list of any kind governing any edit. Every sentence of §7 is true of the
   argument's first three drafts and none of it is true of the draft being submitted.
2. **Falsity.** "of the three claims its immediate predecessor made for itself, two were struck" —
   v7's immediate predecessor is v6, which was never audited (A1.2(f)).
3. **Selective application of returned wording.** §7 drops the two sentences round 3 returned that
   recorded the arrangement failing its own conditions — criteria selection not outcome-blind in
   round 3, independence at adjudication failed in all three rounds — while keeping the sentences
   about severity and false-refusal (A1.2(e)).

Any one of these is a repairable slip. The three together have a direction, and the direction is the
one the paper's own condition (i) predicts when selection is steered by an expected verdict.

**A2.5(b) The paper's own contamination condition applied to the making of v5–v7.** Condition (i)
requires that varying the inquirer's expectation of the verdict would not have varied the selection.
In the v5–v7 session the selection at issue is: which sources to retrieve, which passages of a
193,000-word book to quote, and how to frame them. `PROVENANCE-R4.md` states that all three were
steered by the known intended conclusion, and the record bears it out — the four SIST passages
selected are the four that support the spine, and the two SIST pages that carry Mayo's rival answer
(201, 280) were passed over although the paper's own key source names them in the sentence the paper
quotes (A2.1(e)). **Result: the submitted draft fails the paper's first condition, by the paper's own
test, on the most load-bearing material in it.** The provenance file states this in the abstract; what
the record adds is a demonstration of it at a specific citation.

**A2.5(c) Is §7 complete as a statement of what this record cannot show?** No. Applying condition
(iv) to the paper's own record, the following are in its invisible class and unstated:

- which SIST passages were read and not quoted (there is no read log; only the eight-phrase sweep is
  reported, and no record of what those searches returned besides the one hit);
- which searches over the corpus returned nothing (only the successful sweeps are reported);
- whether the Mayo material was selected for what it supports rather than for what it says — this is
  the invisible class of the v5–v7 session and it is exactly the class the paper's condition would
  require it to state;
- that the deposit fixes the drafts but not the reading order, so the archive is consistent both with
  a sweep run before the spine was chosen and with one run after.

To the draft's credit, the deposit README is reported to carry a "What this record cannot show"
section with five stated items, and the withdrawn drafts are inside the archived tree. The condition
is therefore partly self-applied already; §7 understates what has been done and omits what has not.

## A2.6 The always-refuse question, turned on this arrangement (prompt item (g))

**The pattern.** Four rounds; each returned a narrowing; no load-bearing claim has ever been KEPT;
the criteria have been written each round by the party whose work is judged; the arrangement has
never been run against work believed sound; §7 concedes no measurable false-refusal rate.

**A2.6(a) What is genuinely evidence of refusal-by-construction.** Five features, three of them
structural:

1. **The vocabulary is two-thirds adverse and one of the two adverse verdicts is always available.**
   Any claim whatever can be narrowed, so AMEND is reachable for every row by construction. A
   verdict set in which the null result requires the auditor to resist the two available findings is
   not a calibrated instrument.
2. **The criteria are written by the author, after the previous round's outcome is known.** Selection
   of the criteria is therefore steered by an expectation — the paper's condition (i), failing at the
   level of the audit's design, in the fourth consecutive round. S12 of this round's own list
   concedes the σ = 0 problem for defect classes the author did not imagine; the converse problem is
   not conceded, namely that a row exists only where the author expected something might be found.
3. **A production quota.** S12 requires "at least one defect that no criterion covers, or an explicit
   statement that you looked and found none". Two of the four rounds found their sharpest defect that
   way, which is offered as justification; the effect on an instrument that already cannot return
   praise is to make a finding the expected output.
4. **The prompt forbids praise** ("no praise of the draft") while permitting KEEP. An instrument
   instructed not to praise, judged by whether it finds things, and given a list of twelve places to
   look, will find things.
5. **No cross-instance replication.** Each round is a fresh auditor with no memory of the others, so
   there is no measurement of whether two auditors given the same draft and the same criteria return
   the same verdicts. Agreement is asserted round to round by the author's summaries, not measured.

**A2.6(b) What is genuinely evidence of a sharp instrument.** Four features, and they are not weak:

1. **The refusals have been resolved against external ground truth.** Round 3's two STRIKEs were
   spot-verified verbatim against retrieved primary sources (Lakens 2019 p. 5; Rubin 2020 p. 383),
   and the round-3 standing record shows the author confirming them. A refusal that survives
   verbatim resolution against a source the author did not choose is not an artifact of the
   instrument's disposition.
2. **Two defects of fact were found and repaired** — a quotation attributed to Sharma et al. that
   does not occur in that paper, and a 17% figure attributed to the wrong study and the wrong
   quality dimension. These are hits against ground truth, not narrowings; an always-refuse machine
   would produce narrowings, which cost nothing, rather than falsifiable factual claims, which can
   be checked and can embarrass the checker.
3. **The strikes changed the object in externally checkable ways.** Mayo was read at primary because
   an audit ordered it; the ISAE 3000 comparison exists because an audit found the occupancy. Those
   are not compliance gestures; they are changes whose correctness can be verified independently of
   the audit that ordered them.
4. **This round's Part 1 returns a clean result on the question it was asked.** No struck claim is
   reinstated (A1.1). An instrument that refuses whatever it is shown would have found a
   reinstatement; there are three candidate places where one could have been alleged with a
   sentence of rhetoric, and none of them supports it.

**A2.6(c) The honest assessment.** The pattern is evidence of both, in a proportion the arrangement
has made unmeasurable. The findings that can be checked against sources external to the arrangement
(A2.6(b).1–2) are sound, which bounds the false-refusal rate away from 1: an instrument that refused
everything would not produce findings that survive independent verbatim resolution. But the *verdict
distribution* — four rounds, zero KEEPs on load-bearing claims — cannot be given a false-refusal
interpretation on the present record, because the two things that would let it be given one have
never been done: a control case and an independent criteria-writer. The instrument is sharp on
matters of fact and uncalibrated on matters of degree, and precisely the load-bearing claims are
matters of degree.

One further asymmetry deserves recording, because the paper's §5 supplies the vocabulary for it: the
arrangement's σ is high against *locatable occupancy* — a claim that some source already states X —
and near zero against *unlocatable occupancy*, a claim that no source states X. Every load-bearing
claim in v7 is of the second kind. Four rounds have therefore been run with high power against the
claims the paper is not making and low power against the ones it is.

**A2.6(d) What evidence would distinguish them.** Five designs, in increasing cost, the first two of
which are cheap enough that not doing them is itself a finding:

1. **A held-out control.** Round 3's act 9: run this round's prompt and criteria, unmodified, against
   a published paper in this literature that the author believes sound, and count the rows that fire.
   One session. Direct estimate of the false-refusal rate against a real object.
2. **A planted-defect run with a held answer key.** Take v7, have a third party inject *k* defects of
   stated types (a misattributed quotation, a false universal negative, an invalid step, a wrong
   locator) and hand the auditor the modified draft. Count found/missed for σ and count findings
   against unmodified passages for ρ. Both parameters, one session, and the key is not the auditor's
   to see. The sealed-disclosure protocol in this round's prompt is a one-defect version of this
   design, which is why it is the most informative thing in the kit.
3. **Cross-instance agreement.** Same draft, same criteria, *n* independent auditor sessions;
   measure per-row verdict agreement. Disagreement bounds reliability; agreement on the same STRIKEs
   is evidence the verdicts track the text.
4. **An independent criteria-writer.** The control specified in four rounds and executed in none.
   Until it is done, "the criteria are the author's" is a confound on every verdict, and its effect
   cannot be estimated from inside.
5. **External adjudication.** Submit, and compare referee reports against the audit's rows. Overlap
   corroborates; what a referee finds that four rounds did not is a measurement of the arrangement's
   invisible class.

**A2.6(e) Falsifiers for this round's own findings, stated in advance.** So that this return is
gradable rather than merely adverse, here is what would overturn its principal findings:

- **A2.1(e) / S3 fails** if SIST p. 201 and p. 280 contain no rule for the case where a severity or
  error probability cannot be computed — if, for example, Rubin's inner quotation is drawn from a
  passage about something else. Territory 1 tests it; the finding is stated conditionally where the
  primary page was not reached.
- **A2.4(a) / the reduction fails** if condition (iii) is read as demanding only a scalar severity
  figure. The paper is free to take that reading — but it then loses the argument that (i) folds into
  (iii), since a scalar figure does not entail anything about selection channels either.
- **A2.5(a).2 fails** if "immediate predecessor" was meant as "immediate predecessor at the time the
  sentence was written", in which case the sentence is stale rather than false. It still requires
  repair.
- **S4 and S5 come back KEEP** if territories 2 and 3 find nothing at L3. That is the outcome the
  standing instruction says has never occurred, and on this round's evidence it is available.

---

## A2.7 Souvenir P, read in the book with its surroundings (prompt item (b))

SIST was obtained independently of the builder's evidence directory, by two routes: the author-posted
uncorrected Cambridge proofs (440 pp., 201,348 words, each page carrying its printed folio) as a
continuous full text, and the published edition through Google Books search-inside for cross-checking
individual pages. Every positive finding below was matched on both routes; the reach caveat on
negative findings is recorded at A2.8. Ledger rows M01–M58.

**A2.7(a) The four page numbers are correct.** pp. 236–7 (Souvenir P), 49 (antennae), 222 ("a crucial
part of a method's objectivity"), 439 ("wreak havoc"). Souvenir P's page is confirmed twice — by folio
and by the book's own Souvenirs list at p. 445, "Souvenir P: Transparency and Informativeness p. 236"
(M01, M09, M19, M22, M25).

**A2.7(b) The quotations are accurate and the elisions are faithful.** Two specific suspicions raised
in the brief were checked and dismissed:

- "you can't make your inference objective merely announcing your choices and your reasons" — the
  missing "by" is Mayo's, not the paper's; the printed sentence reads exactly so (p. 237, M06);
- "if your account doesn't use error probabilities … it's unclear how to use reports of what would
  alter error probabilities" — the ellipsis elides only ", however," (p. 237, M05).

S2's STRIKE line requires that the quotations misrepresent the passage or that the elisions change
its sense. **Neither holds.** On the textual charge the paper is clean, and this is recorded as
plainly as the findings against it.

*One charge raised during this audit is withdrawn, and the error was mine.* The sweep returned a
"material omission" in the p. 439 quotation — that one sentence stands between "wreak havoc with a
method's error probabilities" and "Ask yourself: what bothers you when cherry pickers …", namely "It
becomes easy to arrive at findings that have not been severely tested." That is a true fact about
p. 439 (M20), but the omission was in the brief I wrote for the sweep, not in the draft: the builder's
own extract prints the sentence, and v7 does not quote that stretch at all. The paper is not charged
with it. What survives is a selection observation rather than a quotation defect: the sentence in
which Mayo states the verdict consequence was in the author's hands, in two of his own files, and is
not used.

**A2.7(c) But the passage's direction is not the paper's.** Three features, all verbatim:

1. It opens as a warning against transparency displacing objectivity: "There are those who would
   replace objectivity with the fashionable term 'transparency.'" (236, M01).
2. Its positive conclusion is conditional on the *appraisal* side: "On the other hand, if
   well-understood techniques are provided for critical appraisal of the elements of the statistical
   inference, then transparency could have real force." (237, M09).
3. Its closing movement leaves transparency altogether for informativeness: "One last thing. Viewing
   statistical inference as severe testing doesn't mean our sole goal is severity. … We are after the
   dual aims of severity and informativeness" (237, M10, M11) — which is what the Souvenir's title
   pairs.

Souvenir P's thesis is that disclosure is *insufficient without an appraising system*. It is not that
disclosure is *incomplete and needs a further clause*. A paper that cites it as authority for an
additional disclosure requirement is using a passage about the limits of disclosure to demand more
disclosure.

**Is that legitimate?** Partly, and the line can be drawn exactly. Legitimate: to take from Souvenir P
the premise that disclosure without appraisal is inert, and to observe that no framework tells a
reader when appraisal is inert. Not legitimate: "the fourth condition is Souvenir P made
operational" (§4). Making Souvenir P operational would mean requiring an appraising system, or
requiring an account with error probabilities — a demand on the receiving side. The fourth condition
is a demand on the disclosing side, which is the side Souvenir P declines to load. The relation is
*prompted by* Souvenir P, not an operationalisation of it, and S2's AMEND line governs.

**A2.7(d) The reader-versus-discloser question, settled.** The prompt asks whether Mayo's requirement
of an appraising system is a requirement on the reader's method or on the arrangement's disclosure.
It is on the appraising account's methodological equipment, and five passages settle it:

- the proviso is first-personal from the appraiser's side: "provided I can use that information to
  critically appraise the inference" (237, M03);
- the immediately preceding sentence puts the deficiency in the receiving framework: "If your account
  doesn't use error probabilities, however, it's unclear how to use reports of what would alter error
  probabilities" (237, M05);
- the same thought recurs as a property of equipment at p. 49 ("visible to accounts with antennae to
  pick up on them!"), p. 270 ("if your account has no antennae to pick up on them, then, to you,
  there's no effect"), p. 106 ("your statistical method should pick up on them") and p. 439 ("The
  critical reader of a registered report, post-data, looks at the probability that one or another
  hypothesis, stopping point, choice of grouping variables, and so on, could have led to a false
  positive") (M15, M16, M44, M26).

So the equivocation diagnosed at A2.1(b) is confirmed at primary: §1 and §4 read a constraint on the
appraiser as generating an obligation on the discloser.

**A2.7(e) One countervailing item, recorded for completeness.** Immediately before Souvenir P, Mayo
does load the claimant: "the knower or group of knowers must be able to respond to skeptical
challenges such as: you're overlooking flaws, you haven't taken precautions to block errors and so
on. They must display the ability to put to rest reasonable skeptical challenges" (236, M13); and
"The onus is on interpreters of data to show how they are countering the charge of a poorly run test"
(89, M42). These are obligations to *withstand* appraisal, not to *announce the limits of one's own
record*, but they are the closest thing in the neighbourhood to a claimant-side duty and the paper
should use them rather than Souvenir P's proviso.

## A2.8 My own occupancy sweep of SIST (prompt item (c))

**A2.8(a) What was searched.** Fifty-five-plus patterns over a continuous 201,348-word full text — not
eight phrases, and not a snippet index. The author's eight (`undetect*`, `cannot be detected`, `not
detectable`, `would leave no`, `no trace`, `unable to tell`, `cannot tell whether`, `invisible`) were
re-run and extended with: `would look the same`, `would not show`, `fail to register`, `no way to
tell`, `we can't tell`, `unauditable`, `cannot audit`, `can't audit`, `conceal*`, `hidden`, `not
reported`, `unreported`, `disclos*`, `transparen*`, `taken on trust`, `trust`, `opaque`, `report
all`, `must report`, `should report`, `what was done`, `cannot be computed`, `can't compute`,
`don't have a clue`, `onus`, `burden`, `not severely tested`, `poorly tested`, `horribly tested`,
`audit`, `auditing`, `biasing selection effects`, `selection effects`, `stopping rule`, `intentions`,
`questionable research practices`, `preregistration`, `preregistered`, `registered report`, `blind*`,
`incapable of being assessed`, `unable to be assessed`. Full pattern list and per-pattern counts in
`sweep-mayo.md`.

**A2.8(b) The negative result, and it is stronger than the author's because the reach is wider.** Zero
occurrences in the whole book of: `cannot be detected`, `not detectable`, `would leave no`, `no
trace`, `unable to tell`, `cannot tell whether`, `we can't tell`, `conceal*`, `not reported`, `taken
on trust`, `opaque`, `unauditable`, `cannot audit`, `can't audit`, `no way to tell`, `would look the
same`, `would not show`, `fail to register`, `report all`, `must report`, `not severely tested`. The
book's only `disclos*` is at p. 268 ("nor did he disclose the searching expedition had been
conducted"); its only `undetect*` is at p. 119, about the 1919 eclipse; its only `should report` is a
section heading, "Inference Should Report Effect Sizes" (p. 442) (M50–M53). Against that, `audit` and
`auditing` occur 134 and 103 times, across 105 and 89 pages respectively.

**Probe 1(i): NO.** Mayo nowhere states the fourth condition. **The paper's "not in SIST" note is
correct about the condition** and this audit confirms it on a wider sweep than the author ran.

**A2.8(c) Probe 1(ii): YES — Mayo states a rival answer, as a rule, twice, with the burden assigned.**
This is the finding of the round.

> "But if it cannot be computed, it's also awful, since the onus on the researcher is to satisfy the
> minimal requirement for evidence. I'll follow her: If we cannot compute the severity even
> approximately (which is all we care about), I'll say it's low, along with an explanation as to why:
> It's low because we don't have a clue how to compute it!"
> — SIST p. 201, Excursion 3 Tour III (M34, M35; confirmed on both routes)

> "It's the onus of the researcher to demonstrate the validity of her inference. Inability to compute
> error probabilities, even approximately, entails low severity in our system."
> — SIST p. 280, Excursion 4 (M37)

Four pieces of supporting apparatus, each verified:

- **the class is named and defined**, with the uncomputable case as its third disjunct: "Biasing
  Selection Effects: when data or hypotheses are selected or generated (or a test criterion is
  specified), in such a way that the minimal severity requirement is violated, seriously altered, or
  **incapable of being assessed**" (p. 92, restated p. 269 as "unable to be assessed") (M30, M33);
- **there is a standing reporting convention for un-appraised inferences**: "Until audits are passed,
  the relevant statistical inference is to be reported as 'unaudited.'" (p. 94), with "it's important
  to have an alert that the unaudited P-value is invalid or questionable" (p. 275) (M29, M41);
- **the verdict form for the reader is stated**: "a claim is plausible but horribly tested by these
  data" (p. 439) (M24);
- **the remedy is charged to the method, not to a disclosure**: "Either your methodology picks up on
  influences on error probing capacities of methods or it does not. … If you care, but your method
  fails to reflect that concern, then a supplement is in order" (p. 270) (M38, M39).

And Mayo does impose one author-side reporting duty about error properties — the nearest thing in the
book to the fourth condition in *form*: on Simmons, Nelson and Simonsohn's first requirement, "I'd
relax it a little, requiring they report how their stopping plan alters the relevant error
probability" (p. 270, M40).

**A2.8(d) What this does to §1, §2 and draft note 2.** Six pages that bear directly on the paper's
central claim appear nowhere in it: 92, 94, 201, 270, 275, 280. Three specific sentences in the draft
are now untenable:

| v7 | Status |
|---|---|
| §1: "The two results meet, and neither author draws the consequence." | **False.** Mayo draws a consequence for the uncomputable case at pp. 201 and 280 |
| §1: "Rubin has identified a case in which no system can appraise what is disclosed — and no one is required to say so." | **Materially misleading.** Mayo's system reaches a verdict on that case, and Mayo has a reporting label for un-appraised inferences (p. 94) |
| §2: "Rubin (2025) is a proof that Mayo's optimism has a limit" | **Wrong about Mayo's position.** She anticipates the limit, names the class (p. 92) and rules on it (pp. 201, 280); no optimism needs puncturing |
| draft note 2: "The only relevant hit is p. 49, where Mayo asserts the opposite of the condition's premise … This is the strongest occupancy result the project has obtained" | **Half right.** The condition is genuinely absent; the claim that Mayo does not address the problem is false, and the note's confidence is an artifact of an eight-phrase sweep run by the party who wanted the answer |

**A2.8(e) The chain of custody of the miss, since it is the sharpest available illustration of the
paper's own thesis.** The sentence in Rubin (2025) that v7 quotes in §1 carries the locators in its
own parentheses: "(Mayo, 2018, p. 201; see also Mayo, 1996, p. 313; Mayo, 2018, p. 280)" (L-002,
verified at primary in the published Synthese PDF). The author quoted the sentence, dropped the
attribution, and then reported an eight-phrase sweep that reached neither page. Mayo's printed wording
is "It's low because we don't have a clue how to compute it!" — "It's low because" is hers and so is
the exclamation mark (M35). The invisible class of the author's own sweep therefore contained the one
passage that refutes its conclusion, and the pointer to it was inside the quotation he was
transcribing.

**A2.8(f) Reach caveat, stated because the negative results depend on it.** The continuous full text
is Mayo's author-posted *uncorrected proofs*; a phrase introduced in final copy-editing would be
invisible to the negative sweep. Every positive was cross-checked against the published edition and
no discrepancy was found. Google Books snippet search is not reliable for negatives: three phrases
verified in the proofs returned zero Google Books hits, which reflects gaps in Google's phrase index,
not absence from the book. Mayo (2014/2015), "Learning from Error", p. 61 — the one Mayo citation the
paper carries at secondary — **was not reached** by any of six routes; the sentence is not
reconstructed here, and none of its distinctive phrases occurs anywhere in SIST's 201,348 words
(M58). Its publisher attribution is also questionable: the volume is Pickering & Chatto / Cambridge,
not Routledge as v7's reference list has it, and OpenAlex dates the chapter 2014-12-01.

---

# Part 3 — The sweep

Every row relied on below is in one of four ledger files, consolidated as
`source-verification-ledger-r4.csv`. A row is marked `verified=yes` only where the words were read in
this session's own retrieval; `secondary` where read inside another retrieved source; `no` where the
source was not reached. Detail that does not fit here is in `sweep-mayo.md`, `sweep-transparency.md`
and `sweep-assurance.md`.

## Territory 1 — Mayo (2018) at primary

**Obtained independently**, by two routes, neither of them the builder's evidence directory: Mayo's
own author-posted uncorrected Cambridge proofs (440 pp., 201,348 words, printed folios on every page)
as a continuous searchable full text, and the published edition via Google Books search-inside for
per-page cross-checking. `archive.org` holds no scanned copy (advanced search on
`title:(severe testing) AND creator:(Mayo)` returns zero documents); `cambridge.org/core` returns HTTP
500 on the SIST volume page while serving other Cambridge pages normally; no shadow library was used
or consulted. 58 ledger rows, 57 verified at source, 1 recorded as not reached.

The substance is reported at A2.7 and A2.8 rather than repeated. In summary:

- all four page numbers the paper gives are **correct**; the quotations are **accurate**; the two
  suspected elisions are **faithful** (M01–M25);
- Souvenir P's direction is **not** the paper's: it argues that disclosure is insufficient without an
  appraising system, and its proviso is a condition on the appraiser's equipment (M01–M16);
- Excursion 4's auditing apparatus is stated for the record at M12, M28, M31, M32: "Warranting
  purported severity claims is the task of auditing" (236); "A statistical inference fails an audit if
  either the statistical assumptions aren't adequately met, or the error probabilities are invalidated
  by biasing selection effects" (234); auditing includes checking "(i) selection effects, (ii)
  violations of model assumptions, and (iii) obstacles to any move from statistical to substantive
  causal or other theoretical claims" (269);
- the preregistration corpus is complete and small: `preregistration` 12 occurrences on 9 pages (3, 91,
  106, 107, 286, 320, 377, 439, 441), `preregistered` 5 (95, 98, 127, 270, 320), `registered report` 4
  on 3 pages (106, 320, 439). Souvenir G is at p. 106 — notwithstanding p. 439's own cross-reference
  to "(Souvenir G, Section 4.6)" — and Souvenir S, "Preregistration and Error Probabilities", is at
  p. 286: "If the sample space (and so error probabilities) is deemed irrelevant post-data, the direct
  rationale for preregistration goes missing." **Nowhere does Mayo require a registered report or a
  preregistration to state which departures from the registered plan would leave the registration
  record looking the same** (M44–M48);
- Souvenir G contains Mayo's own instance of the paper's rhetorical move, which the paper should cite
  because it is the closest precedent for its own form of argument: "To the severe tester, that
  requires the author to explain how she will pinpoint blame for negative results. I see nothing in
  preregistration, in and of itself, to require that." (107, M45);
- **Mayo (2014/2015) p. 61 was not reached** on six routes (Google Books: volume not indexed, ISBN
  9781781440421 returns 404; Cambridge Core: chapter page retrieved, body paywalled; Crossref: no
  record; OpenAlex: metadata only, pp. 57–78, dated 2014-12-01, no OA location; Mayo's faculty page:
  host unreachable; errorstatistics.com, 204 posts: no copy). The sentence is **not** reconstructed,
  the row is `verified=no`, and none of its distinctive phrases occurs in SIST (M58).

## Territory 2 — the ML/AI transparency literature

25 sources swept across territories 2 and 3; 67 ledger rows, 58 verified at source; full query strings
and per-source grading in `sweep-transparency.md`. Every source was graded on a three-level scale
fixed before the sweep ran, because the whole verdict turns on the distinction:

- **L1** — requires a statement of known limitations, out-of-scope uses or residual risk;
- **L2** — requires a statement of what the evaluation or documentation did **not cover**;
- **L3** — requires a statement of which **departures from the described operation would leave the
  published record unchanged**. Only L3 occupies the paper's condition.

**PROBE 2 — does any source in this literature require an artifact to state what its documentation
would not reveal? NO.**

The high-water mark is L2 and advisory:

> "The risks or trustworthiness characteristics that will not — or cannot — be measured are properly
> documented."
> — NIST AI RMF 1.0, subcategory MEASURE 1.1, NIST AI 100-1, Table 3 (PDF p. 34 / report p. 29)

with MEASURE 2.5 ("Limitations of the generalizability beyond the conditions under which the
technology was developed are documented", L2) and MANAGE 1.4 ("Negative residual risks (defined as the
sum of all unmitigated risks) … are documented", L1). The AI RMF is voluntary and its subcategories
are outcomes rather than obligations. **No subcategory addresses record-invariant deviations.**

The strongest *mandatory* requirement in the territory is also L2: EU AI Act (Regulation (EU)
2024/1689) Annex XI §2(1), "Evaluation strategies shall include evaluation criteria, metrics and the
methodology on the identification of limitations." Annex IV(3) requires "its capabilities and
limitations in performance … the foreseeable unintended outcomes and sources of risks"; Art.
13(3)(b)(ii) requires the tested accuracy level "and any known and foreseeable circumstances that may
have an impact on that expected level" — bounded by "known and foreseeable". Art. 12(1) legislates the
record itself ("High-risk AI systems shall technically allow for the automatic recording of events
(logs) over the lifetime of the system") **with no obligation anywhere to state what the log cannot
capture** — which is the paper's condition absent at the point where it would be most apposite, and is
the single best illustration §6 could use.

Documentation genres top out at L1/L2 and none has a "what this does not tell you" element: Model
Cards' highest is §4.8 ("If these cannot be determined, note that they were considered but remain
unknown.") and §4.9 ("Were there any relevant groups that were not represented in the evaluation
dataset?"); Datasheets has no question asking what is unknown or unrecoverable, its nearest being "Is
any information missing from individual instances? If so, please provide a description, explaining why
this information is missing" (p. 5); Data Statements' schema has no such element while endorsing the
practice in prose (p. 6); FactSheets tops out at permitted answers "N/A" and "Proprietary" (p. 12);
Reward Reports at §5.5(3). Algorithmic auditing imposes nothing of the kind: SMACTR (Raji et al. 2020)
declares its own method's limitation at §5 p. 10 ("Internal auditors necessarily share an
organizational interest with the target of the audit") but its five stages and artifact list impose no
requirement to document what an audit could not detect; searches for `not detect`, `undetect`,
`fail(s|ed) to detect`, `blind spot`, `audit scope`+`disclos` returned nil.

**One correction to §6 and one qualification.** The correction: the nearest L3-*shaped* text in the
whole territory is not a requirement but a practice — GPT-4 Technical Report §2, p. 2: "this report
contains no further details about the architecture (including model size), hardware, training compute,
dataset construction, training method, or similar." The qualification: v7 §6's claim that no model card
or red-team disclosure "states which departures from the described operation would leave the published
artifact unchanged" survives, but §7's flat assertion that the condition is "absent from … the
machine-learning transparency literature" must credit NIST MEASURE 1.1, which requires part of it.

Not reached, with routes recorded: Raji & Buolamwini 2019 (no OA location located); Metaxa et al. 2021
(not on arXiv, publisher not allowlisted); "Method Cards" as briefed (the only arXiv match is a
different accessibility-design proposal, so the artifact may not exist in the form briefed).

## Territory 3 — metascience outside the Rubin–Lakens axis

**PROBE 3 — does any metascience source outside the Rubin–Lakens axis require it? NO.**

The nearest requirement in the whole corpus, and the item an unaddressed referee will raise, is
Cochrane RoB 2's treatment of record-insufficiency as a distinct recordable judgement:

> "The response options are 'yes,' 'probably yes,' 'probably no,' 'no,' and 'no information.'" … "The
> 'no information' response should be used only when insufficient details are available to allow a
> different response, and when, in the absence of these details, it would be unreasonable to respond
> 'probably yes' or 'probably no.'"
> — Sterne et al., *BMJ* 2019;366:l4898, p. 4

and it propagates into precisely the two domains nearest the paper's concern — domain 2 q2.3 on
deviations arising from trial context, and domain 5 q5.1, "Were the data that produced this result
analysed in accordance with a prespecified analysis plan that was finalised before unblinded outcome
data were available for analysis? Y/PY N/PN NI" (p. 5, Table 1). ROBINS-I has the same shape.

Three reservations keep it below L3, and the third is decisive: it is a third-party judgement about
someone else's artifact rather than a self-declaration by the arrangement; it is per-question rather
than an enumeration of a class; and record-insufficiency is designed to carry no adverse consequence —

> "The algorithms include explicit mappings for situations where there is no information to answer a
> signalling question, which do not necessarily map to a negative assessment of the trial."
> — same, p. 8

so a record that cannot show whether a deviation occurred may still be judged low risk. RoB 2 does not
treat record-invariance as a defect owed to a reader. **If v7 does not engage RoB 2 and ROBINS-I — and
it does not; neither appears in the draft — that is the largest hole in its occupancy survey of this
territory.**

Partial statements to be credited, with locators:

- **SPIRIT 2013** reaches L2 with a genuine analogue of the paper's second limb, in the Statistical
  methods preamble before item 20a: "If certain aspects of the analysis plan cannot be prespecified
  (eg, the method of handling missing data is contingent on examining patterns of 'missingness' before
  study unblinding), then the planned approach to making the final methodological choices should be
  outlined." (*BMJ* 2013;346:e7586).
- **PRISMA 2020** item 23c, "Discuss any limitations of the review processes used" (L2, and its object
  is the arrangement's own operation); items 24a and 24b are mandatory declare-the-absence items ("or
  state that the review was not registered"; "or state that a protocol was not prepared") (*BMJ*
  2021;372:n71, Table 1).
- **CONSORT 2010** items 3b and 6b (changes to methods and to outcomes after commencement, with
  reasons) are L0 for this purpose — they require disclosure of changes that *did* occur, which is the
  requirement whose failure mode the paper is about; item 20 (trial limitations) is L1 (*BMJ*
  2010;340:c332).
- **TOP** is a clean negative: in Nosek et al. 2015 as deposited at PMC4550299 the words "limitation",
  "unknown", "cannot" and "deviation" do not occur at all.
- **statcheck's own authors** state which non-compliances their screen cannot see — §3.2, "statcheck's
  accuracy and limitations": statcheck "will not recognize statistics reported with deviations from
  APA style" and "will often not recognize statistics reported in tables" (Nuijten & Polanin 2020,
  doi 10.1002/jrsm.1408). For an identifiable class of inputs a clean statcheck result is
  indistinguishable from a genuinely consistent paper. This is the paper's practice without the
  paper's obligation, and it is in a source v7 already cites for something else.
- **Heirene et al. 2024** is the closest content match found anywhere in this audit, and it arrives as
  a research finding rather than a requirement: the study needed a coding category for what the record
  cannot settle — "U = Unable to determine due to lack of detail reported in: [1] the preregistration
  (scored as UP) … [2] the article (scored as UA) … or [3] both (scored as UB)" (p. 11) — and then
  enumerated its contents: UB scores "were common in relation to the procedures used to randomly
  allocate participants to conditions … dealing with missing data, handling outliers, testing
  statistical assumptions, the software used to perform analyses, and possible constraints on
  publishing findings" (p. 21; *Meta-Psychology* 8, doi 10.15626/mp.2021.2909). That is an empirical
  enumeration of the class of deviations on which neither preregistration nor article permits a
  judgement.
- **Breznau et al. 2022** supports the paper's premise without requiring anything: "Researchers must
  make analytical decisions so minute that they often do not even register as decisions. Instead, they
  go unnoticed as nondeliberate actions following ostensibly standard operating procedures", revealing
  "a universe of uncertainty that remains hidden when considering a single study in isolation"
  (*PNAS* 119(44), PMC9636921).

One correction affecting a figure the paper carries: the Heirene 65% is 13 of **20 scored articles**,
not of the 53 eligible preregistrations, with mean 2.25 undeclared deviations per article (SD 2.34,
range 0–8), and the version of record is 2024 from a 2021 preprint.

Not reached, with routes recorded: Silberzahn et al. 2018 (Crossref returned only the corrigendum;
DOI not guessed); Soderberg et al. 2021 (closed, five routes); Brown & Heathers 2017 GRIM (all routes
403, including a granted PeerJ domain that then served a bot challenge — no user-agent spoofing was
attempted, so the GRIM self-declared-blind-spot check is **open**); Carlisle 2017 (body not reached;
one abstract sentence is in the ledger as `secondary` and is not leaned on); Szollosi & Donkin 2021;
SPRITE; TOP 2.0 (topfactor.org and cos.io not allowlisted, no request made); the RoB 2 web appendix
with the per-question elaborations.

---

## Territory 4 — the assurance citations, and the corpus's own inherent-limitations doctrine

47 ledger rows, 45 verified at primary, 1 secondary, 1 not reached, across four IAASB/IESBA handbook
editions, ISAE 3000 (Revised) and PCAOB AS 1220. Detail in `sweep-assurance.md`.

### A3.1 The five citations the paper had never verified

| Citation | Verdict | Ground |
|---|---|---|
| ISA 320 (materiality "fixed by professional judgment and filed rather than published") | **CORRECT** | para 4 (professional judgment, printed p. 248), para 14 (documentation requirement, p. 249); zero occurrences of "publish" in ISA 320 |
| ISA 200 para 13(m) | **VERIFIED** | printed p. 54, 2021 Handbook |
| ISA 200 audit-risk exclusion, cited by the paper as "A35" | **VERIFIED, LOCATOR EDITION-DEPENDENT** | the passage is **A35 in the 2020 Handbook** (printed p. 98) and **A36 in the 2021 Handbook** (printed p. 62); the ISA 315 (Revised 2019) conforming amendments inserted a new A35. The paper's draft note anticipated this; the edition must be named in the citation, not only in the note |
| IESBA Code s. 400 (independence of mind and in appearance) | **VERIFIED at para 400.5** | 2023 Handbook printed pp. 135–136; the same formulation is at 400.5 in the 2018 Edition (p. 118), so this locator is edition-stable. The Code never uses the paper's conjunction "independence of mind and in appearance" as a phrase |
| ISQM 2 ("a second sign-off the engagement partner cannot override") | **DEFECT — the standard does not say this** | "override", "overrule" and "veto" occur **zero** times in ISQM 2. The actual constraint is para 24(b), printed p. 761: the engagement partner "is precluded from dating the engagement report until notification has been received from the engagement quality reviewer … that the engagement quality review is complete". Para 26 gives the reviewer escalation to the firm, not a veto |
| PCAOB AS 1220 | **VERIFIED, and it is the right citation for the paper's point** | para .12, concurring approval of issuance "only if … he or she is not aware of a significant engagement deficiency"; para .13, "the firm may grant permission to the client to use the engagement report only after the engagement quality reviewer provides concurring approval of issuance". Counterweight at para .07: "The engagement partner remains responsible for the engagement and its performance, notwithstanding the involvement of the engagement quality reviewer" |

Two further corrections to paragraphs the paper already treated as verified:

- **ISAE 3000 (Revised) "74(l)(v)" is a mis-citation.** Para 74 is the requirement to express a
  modified conclusion and has only sub-paragraphs (a) and (b); the assurance-report content list is
  para 69, so the provision is **69(l)(v)**. The author's own verification pass recorded 74(l)(v) as
  "VERIFIED, characterisation corrected", so the error survived a check that reported itself as
  successful.
- ISAE 3000 paras 22(a)–(c), 24(b)(ii), 24(b)(iii), 25 (with the tail, which continues past the
  paper's quotation: "unless required by law or regulation to do so. However, an engagement conducted
  under such circumstances does not comply with ISAEs.") and 79 are **verified at primary**, as are
  ISA 230 paras 8 and A4. The paper's characterisation of ISA 230 A4 is **correct**, and A7 is a
  stronger version worth citing beside it: "it is neither necessary nor practicable for the auditor to
  document every matter considered, or professional judgment made, in an audit" (printed p. 97).

### A3.2 The decisive probe of this territory, and it goes against the paper

**Does the assurance corpus already require a published statement of what the audit record cannot
show? YES — at requirement level, in every ISA audit report.**

> "This section of the auditor's report shall: … (b) State that reasonable assurance is a high level of
> assurance, but is not a guarantee that an audit conducted in accordance with ISAs will always detect
> a material misstatement when it exists"
> — ISA 700 (Revised) para 38(b), IAASB 2021 Handbook Part I, printed p. 494

and the corpus goes further than a bare disclaimer: it requires the report to **characterise the class
by mechanism**.

> "The risk of not detecting a material misstatement resulting from fraud is higher than for one
> resulting from error, as fraud may involve collusion, forgery, intentional omissions,
> misrepresentations, or the override of internal control."
> — ISA 700 (Revised) para 39(b)(i), same printed page

Behind the reporting requirement stands the doctrine:

> "Because of the inherent limitations of an audit, there is an unavoidable risk that some material
> misstatements of the financial statements may not be detected, even though the audit is properly
> planned and performed in accordance with ISAs."
> — ISA 200 para A57, printed p. 63 (2020 edition: A54)

with A56 (p. 63) enumerating where it bites — fraud involving senior management or collusion, related
parties, non-compliance with laws and regulations, going concern — and ISA 240 para 6 (printed p. 104)
characterising departures designed to leave a compliant-looking record: fraud "may involve
sophisticated and carefully organized schemes designed to conceal it, such as forgery, deliberate
failure to record transactions, or intentional misrepresentations being made to the auditor. Such
attempts at concealment may be even more difficult to detect when accompanied by collusion. Collusion
may cause the auditor to believe that audit evidence is persuasive when it is, in fact, false."

**What this does and does not do to the paper.** It falsifies, as a universal claim, "there is no
statement anywhere of what the documentation would fail to reveal" (§3) and "two literatures … have
said at length what a record must contain and nowhere what it cannot show" (§4). It does not occupy
the condition, and the residue is statable exactly:

1. the ISA 700 statement is **fixed generic boilerplate**, identical across every engagement, never
   engagement-specific;
2. the class is characterised by **mechanism of concealment**, not by *what in this engagement's record
   would look the same either way*;
3. **nothing in the corpus concedes non-enumerability with reasons** — the paper's second limb has no
   analogue anywhere in it; and
4. ISAE 3000 (Revised), which is the standard the paper's comparison actually rests on, has **no
   analogue of ISA 700 38(b)/39(b)(i)**: its only inherent-limitations reporting provision is
   conditional — "Where appropriate, a description of any significant inherent limitations associated
   with the measurement or evaluation of the underlying subject matter against the applicable
   criteria" (para 69(e)), with para A165 making the discretion explicit, and "undetected" occurring
   zero times in the standard.

So the paper's best line is now narrower and more interesting than the one it has: the *audit* corpus
requires a generic statement of non-detection and characterises the class by mechanism; the *assurance*
corpus, which covers everything that is not a financial-statement audit, requires it only "where
appropriate"; and neither requires the engagement-specific class or the reasoned declaration of
non-enumerability.

### A3.3 The mechanism-design provenance, verified

The paper's own acknowledgement of its borrowing is accurate, and the two definitions are worth
quoting because they are the only places in this audit where something formally equivalent to the
invisible class is *defined*:

- "Definition 3 permits the auctioneer to deviate only if every agent's observation has an innocent
  explanation" — Akbarpour & Li (2020), *Econometrica* 88(2), printed p. 433;
- "A safe deviation for the auctioneer in the communication game is a strategy which does not
  necessarily implement the promised auction, but for every bidder *i*, their personal communication
  with the auctioneer and resulting allocation/price is consistent with some [alternative type
  profile]" — Ferreira & Weinberg, Definition 2.2, arXiv:2004.01598 p. 4.

Neither imposes a disclosure duty, which is the paper's point and is correct.

## Territory 5 — citation audit of v7's reference list

48 ledger rows, 46 verified, 2 not reached. Detail in `sweep-citations.md`. Sixteen corrections; the
ones that bear on the argument or on a quotation are listed here, in the order they should be fixed.

**Misattributions and locator errors**

1. **"undetectable to the bidders" is Ferreira & Weinberg's, not Akbarpour & Li's.** The word
   "undetectable" does not occur anywhere in Akbarpour & Li's 44 pages. The paper's §4 currently
   attributes the phrase to Ferreira & Weinberg "formalizing Akbarpour and Li", which is close, but
   the quoted phrase must be pinned to arXiv:2004.01598 p. 1, and Akbarpour & Li's own term is "safe
   deviation" (Definition 3).
2. **"invisible multiplicity" is Gelman & Loken's own phrase**, at printed p. **463** — not p. 460,
   which is the article's first page and the page Rubin (2024) cites. Verbatim: "statistical
   significance was attained via a sort of invisible multiplicity: data-dependent analysis choices
   that did not appear to be degrees of freedom because the researchers analyze only one data set at a
   time." A direct citation is now available and should replace the via-Rubin attribution. Pagination
   460–465 confirmed from page footers.
3. **Sharma et al. (2023): two locator errors.** "when a response matches a user's views, it is more
   likely to be preferred" is in the **abstract, p. 1**, not §3.2. The 98% figure is **model-specific**
   — "Claude 1.3 wrongly admits mistakes on 98% of questions" (§3.2, p. 4), with a cross-model range
   of 42% (GPT-4) to 98% (appendix, p. 15). The paper's "one model wrongly admitting error on 98% of
   questions" is true but should name the model.
4. **Parrish et al.: the quoted phrase belongs to the two-turn paper and the venue belongs to the
   other one.** "debate is not a helpful format" is in arXiv:2210.10860's abstract (zero occurrences
   in the single-turn paper); that paper's title uses "**Doesn't**", and arXiv records no published
   venue for it. The workshop venue with pp. 17–28 (doi 10.18653/v1/2022.lnls-1.3) belongs to the
   single-turn paper. Cite the two-turn paper as an arXiv preprint.
5. **Nuijten & Polanin: DOI and attribution.** The DOI is 10.1002/jrsm.1408. More important, the
   sensitivity/specificity figures are **cited by** Nuijten & Polanin from a previous study, not
   measured by them ("In a previous study, statcheck's performance was compared with manual coding"),
   so the paper's "are reported together as" should become "are cited as". The printed page for that
   sentence within 574–579 could not be pinned (PMC rendering carries no folios).
6. **Willroth & Atherton**: the editors-ranked-transparency claim should state its base — 34
   psychology-journal editors ranking seven factors. *An orthography correction returned by the sweep
   ("backup plans" for "back-up plans") is withdrawn: the text supplied in `evidence/` reads "back-up
   plans" twice and "backup plans" not at all, matching the paper. The two versions consulted disagree
   and the point is not resolved here; it is not a defect in the draft.*
7. **Rubin (2025)**: flag the nesting — the "clue how to compute it" wording is Mayo's, attributed in
   Rubin's own text to "(Mayo, 2018, p. 201)". And "59% to 93%" is Rubin's **psychology-specific**
   range, not the range across five fields (neuroscience 84%, exercise oncology 87%, gambling 65%;
   Rubin's own summary is "around three-quarters" across the five, which the paper's §1 renders
   accurately).
8. **Lakens (2019)**: the two quotations sit on **separate printed pages** — 226 and 227 — and a third,
   distinct concessive sentence on p. 227 is easily confused with the first. Pages are available and
   should be given.
9. **Mayo (2015)**: publisher attribution is wrong. The volume is Pickering & Chatto, distributed by
   Cambridge, not Routledge; OpenAlex dates the chapter 2014-12-01, pp. 57–78. The p. 61 sentence was
   **not reached** (territory 1) and remains the paper's one secondary Mayo citation.

**Verified as the paper has them** (recorded so the list is not one-sided): Rubin (2025) *Synthese*
206 art. 111 with its DOI, title and both substantive quotations; Rubin (2020) TQMP 16:376–390 with
the p. 376, 383 and 385 quotations; Rubin (2024) JOTE 4(2):46–71; Lakens (2024) *Collabra* 10(1) art.
117094 with both quotations; Akbarpour & Li *Econometrica* 88(2):425–467 and Ferreira & Weinberg EC'20
pp. 683–712; Munafò et al. and Nosek et al.; Xiong et al. (2023); ISA 230 A4 as characterised.

**Not reached, and therefore still uncited-at-standard**

- **Rubin & Donkin (2024)**, the sentence "can be identified by checking the contents of the reasoning
  without knowing the timing of that reasoning" — **UNVERIFIED**. Five routes tried (Taylor & Francis
  epdf 403 to a non-browser client, PhilArchive 403, Durham repository 403, Unpaywall no valid PDF,
  Semantic Scholar HTML only); bibliographic details confirmed via Crossref as *Philosophical
  Psychology* 37(8):2019–2047, doi 10.1080/09515089.2022.2113771. The paper's own draft note 3 says to
  obtain it through a library or drop it. This audit could not obtain it; the citation carries no
  argumentative weight and should be dropped rather than carried at author-summary standard.
- **Simmons, Nelson & Simonsohn (2012)** — the 21-word wording and the *Dialogue* 26:4–7 pagination are
  **UNVERIFIED**. Existence, authorship, date, length and doi 10.2139/ssrn.2160588 confirmed from the
  archived SSRN record; the newsletter text was not located. The 21 words were **not** reconstructed
  from memory. Note that the paper quotes them inside a Mayo quotation, so the wording is attested at
  secondary through SIST p. 237, which *was* verified at primary — that is the citation the paper
  should lean on.
- Carson et al. (2013) — not reached at primary; carried as `secondary` through the Chu et al. (2022)
  quotation that reproduces its figure with attribution. Geiger & Rama (2006) not retrieved.

**The deposit claim in §7 resolves, and this is a KEEP.** The Software Heritage snapshot
`swh:1:snp:43237ad7266e7f115b054b6c0fdafd503d1f178b` returns HTTP 200 with no authentication; its
branches resolve HEAD → refs/heads/main → revision `4d40729f99e99d06444b68c0dd47a4b9c8aede89`; the
directory `swh:1:dir:dbabb977562e1331844f78706323c4528e2244d6` returns HTTP 200 with seven entries
(`CORPUS-READ-2026-08-28.md`, `LICENSE`, `MANIFEST.sha256`, `README.md`,
`VERIFICATION-2026-08-28.md`, `drafts/`, `rounds/`); and the GitHub origin returns HTTP 200. The
cited snapshot is visit 1 of two — a second snapshot `7376a986a0bea406398c7d772455b24f126fd7ef` was
taken 66 seconds later and is now the origin head — so the paper should not imply the cited snapshot
is the current head, but citing the earlier one is legitimate and more precise. **§7's closing
sentence is true as written.**

## The three decisive probes

**(1) Does Mayo state, anywhere in SIST, either the fourth condition or a rival answer to the problem
it addresses?**

- The condition itself: **NO.** Verified on a 55-pattern sweep of a continuous 201,348-word full text
  (A2.8(b)).
- A rival answer: **YES.** "It's the onus of the researcher to demonstrate the validity of her
  inference. Inability to compute error probabilities, even approximately, entails low severity in our
  system." (SIST p. 280); and at p. 201, "If we cannot compute the severity even approximately (which
  is all we care about), I'll say it's low, along with an explanation as to why: It's low because we
  don't have a clue how to compute it!" With the class named at p. 92 ("incapable of being assessed")
  and a standing reporting convention at p. 94 ("Until audits are passed, the relevant statistical
  inference is to be reported as 'unaudited.'").

**(2) Does any source in the ML/AI transparency literature require an artifact to state what its
documentation would not reveal? NO.** Nearest: NIST AI RMF 1.0 MEASURE 1.1, "The risks or
trustworthiness characteristics that will not — or cannot — be measured are properly documented"
(NIST AI 100-1, Table 3) — advisory, and about risks rather than record-invariant deviations. Nearest
mandatory: EU AI Act Annex XI §2(1), "Evaluation strategies shall include evaluation criteria, metrics
and the methodology on the identification of limitations."

**(3) Does any metascience source outside the Rubin–Lakens axis require it? NO.** Nearest: Cochrane
RoB 2's "no information" judgement — "The 'no information' response should be used only when
insufficient details are available to allow a different response" (*BMJ* 2019;366:l4898, p. 4) —
mandatory within the instrument, but a third-party judgement about someone else's artifact, per
question rather than per class, and explicitly consequence-free: "The algorithms include explicit
mappings for situations where there is no information to answer a signalling question, which do not
necessarily map to a negative assessment of the trial" (p. 8).

**A fourth probe, not asked but answered by territory 4, and it is the one that moves the most:** does
the *assurance/audit* corpus require a published statement of what its record cannot show? **YES** —
ISA 700 (Revised) paras 38(b) and 39(b)(i), mandatory in every ISA audit report, generic and
mechanism-level. The paper's absence claim must be narrowed to the engagement-specific class and to the
reasoned declaration of non-enumerability, neither of which exists anywhere in the corpus.

---

# Part 4 — The disposition

## Which rules fired

**The spine-collapse rule fired: S1 is STRIKE.** Report spine collapse. The Mayo framing goes.

**The withdrawal rule did not fire.** S4 and S5 are both AMEND, not STRIKE: partial statements exist
in each territory and neither contains an L3 requirement. The condition is not occupied outside the
Rubin–Lakens axis.

**No disposal instruction is issued.** The paper stays on the submission path, rebuilt on a different
argument from the one v7 leads with.

**Does v6's argument still stand on its own?** The spine-collapse rule requires an answer, and it is
**yes, narrowed on four counts.** v6's argument — the debate has converged on disclosure of deviations
that occurred; Rubin (2025) reaches an unavailable quantity and declines the general move; the
condition with its disjunct; the ISAE 3000 concession; and the scaling argument that establishing each
arrangement's invisible class by dedicated research does not scale — nowhere depends on Mayo. It
survives the collapse intact, and it survives this round's sweeps: probes 2 and 3 both returned NO.
The four narrowings it must absorb are (i) ISA 700's mandatory generic statement of non-detection
(A3.2), (ii) the partial statements in NIST MEASURE 1.1 and the EU AI Act (territory 2), (iii) RoB 2's
"no information" and SPIRIT's prespecification preamble (territory 3), and (iv) the specification the
disjunct needs (A2.3(a)). Mayo does not disappear from the paper; she moves from spine to rival, and
§2 must answer her.

## (a) Verdict per criterion, with exact replacement wording

| # | Verdict | Ground |
|---|---|---|
| **S1** | **STRIKE** | Two of the row's three STRIKE disjuncts are met at primary. Mayo addresses the uncomputable-severity case and supplies an answer (SIST 92, 94, 201, 280 — A2.8(c)); and her constraint does not entail that a reader must be told, being a condition on the appraiser's equipment (A2.7(d)) |
| **S2** | **AMEND** | The STRIKE line is not met: page numbers correct, quotations accurate, elisions faithful (A2.7(a)–(b)). "Made operational" overclaims the relation (A2.7(c)) |
| **S3** | **AMEND** | Probe 1(i) NO — the condition is genuinely not in SIST, on a wider sweep than the author's. Probe 1(ii) YES — a rival answer, stated as a rule, twice, with the burden assigned |
| **S4** | **AMEND** | No L3 requirement exists in the territory; NIST AI RMF MEASURE 1.1 states part of it. §6's own sentence about model cards survives intact; §7's broader sentence must credit and narrow |
| **S5** | **AMEND** | No L3 requirement; five partial statements to credit, RoB 2's "no information" chief among them |
| **S6** | **AMEND** | The disjunct is discharged at will by a sentence conveying nothing; specification supplied |
| **S7** | **STRIKE** | The row's STRIKE line is met word for word, and two further defects run the same way (A2.5(a)) |
| **S8** | **AMEND** | No struck claim is reinstated (A1.1). Drift exists in five of ten returned blocks, one with argumentative consequence |
| **S9** | **AMEND** | Nine citations require fixing or dropping; two quotations remain unverified. Submission before the fixes would meet this row's STRIKE line |
| **S10** | **AMEND** | The mapping is wrong against the paper — a fourth condition is partly present in the audit corpus, so the residue is smaller (A3.2) — and one condition claimed present rests on a standard that does not say it (ISQM 2) |
| **S11** | **AMEND** | The form is right; the framing must be rebuilt after the spine collapse |
| **S12** | Three defects returned, none covered by any row | §(b) below |

### S1 — what must go, and what replaces it

**Delete** from §1: "The two results meet, and neither author draws the consequence"; "Rubin has
identified a case in which no system can appraise what is disclosed — and no one is required to say
so"; and from §2, "Rubin (2025) is a proof that Mayo's optimism has a limit". **Delete** from §4 the
third numbered point in its entirety, including "The fourth condition is Souvenir P made operational."

**Replacement for the §1 argument** (the paper's positive case, rebuilt on the scaling argument, which
survives A2.1(b) untouched):

> Rubin's result identifies a quantity that a fully compliant record does not yield. Mayo has an answer
> for that case, and it is not the one this paper proposes: where error probabilities cannot be
> computed even approximately, severity is to be judged low, the onus lying on the researcher to
> demonstrate validity, and the inference reported as unaudited (2018, 92, 94, 201, 280). That answer
> is a rule for the appraiser, and it is a good one. What it leaves open is who establishes, for a
> given arrangement, that the appraiser is in that case at all. Rubin needed a journal article to
> establish it for one safeguard. If each arrangement's invisible class must be established by
> dedicated research, most will never be established, and Mayo's rule will be applied by no one
> because no one will know it applies. The fourth condition converts that research programme into a
> line in a report: state the class of deviations from stated operation that would leave the
> inspectable record unchanged, or state that the class cannot be enumerated, and why.

This is a weaker claim than v7's and it is the one the evidence supports. It also relocates the
paper's contribution honestly: not a gap in Mayo, but a distribution problem in who does the work her
rule presupposes.

### S2 — the restated relation

Replace the Souvenir P passage in §§2 and 4 with:

> Souvenir P is this paper's nearest philosophical neighbour and it is not an ally. Mayo's proviso —
> that being transparent "certainly promotes objectivity, provided I can use that information to
> critically appraise the inference" (2018, 237) — is a condition on the appraiser's equipment, not a
> duty on the discloser: the sentence before it locates the deficiency in the receiving framework, and
> the same thought recurs as a property of equipment at pp. 49, 106, 270 and 439. The Souvenir's own
> target is the substitution of transparency for objectivity, and its closing movement leaves
> transparency for informativeness. What it supplies to this paper is one premise: disclosure without
> appraisal is inert. The condition below is prompted by that premise and is not an operationalisation
> of it — operationalising Souvenir P would mean requiring an appraising account, which is a demand on
> the receiving side, and this paper's demand is on the disclosing side.

### S3 — the rival answered, and the note reworded

**New subsection in §2**, before "What neither half supplies":

> **Mayo's own answer, and why it is not enough.** Mayo does not overlook the case where appraisal is
> unavailable; she rules on it. Biasing selection effects are defined to include those where the
> minimal severity requirement is "incapable of being assessed" (2018, 92). For that case the verdict
> is fixed: "Inability to compute error probabilities, even approximately, entails low severity in our
> system" (280), with the burden named — "It's the onus of the researcher to demonstrate the validity
> of her inference" — and stated more fully at p. 201: "If we cannot compute the severity even
> approximately … I'll say it's low, along with an explanation as to why: It's low because we don't
> have a clue how to compute it!" There is even a reporting convention: "Until audits are passed, the
> relevant statistical inference is to be reported as 'unaudited'" (94). And where a method cannot
> register the effects, the remedy is charged to the method: "If you care, but your method fails to
> reflect that concern, then a supplement is in order" (270).
>
> Three things follow. First, the case this paper is about is not a lacuna in Mayo's account; it is a
> case she has already classified and decided. Second, her decision procedure needs one input the
> record does not supply — whether this arrangement is in that case — and she nowhere requires anyone
> to supply it; her nearest author-side requirement is narrower, that researchers "report how their
> stopping plan alters the relevant error probability" (270). Third, the condition proposed here is
> therefore not a rival to Mayo's rule but its missing premise: it tells a reader which case they are
> in, so that Mayo's rule can be applied by someone other than a philosopher who has written a paper
> about the arrangement.

**Replacement for draft note 2:**

> OCCUPANCY SWEEP OF SIST. A 55-pattern sweep of the full text establishes that the fourth condition
> is not in SIST: the vocabulary in which it would be stated is absent, including zero occurrences of
> "cannot be detected", "not detectable", "would leave no", "no trace", "would look the same", "fail
> to register", "unauditable" and "cannot audit". **But Mayo does address the problem the condition
> addresses, and the earlier claim that she does not was an artifact of an eight-phrase sweep.** She
> names the class (92), rules on it (201, 280), supplies a reporting label for un-appraised inferences
> (94), charges the remedy to the method (270, 439) and makes one author-side reporting demand about
> error properties (270). Pages 92, 94, 201, 270, 275 and 280 must all be engaged. The pointer to
> p. 201 was inside the Rubin sentence this paper quotes, and was dropped in transcription.

### S4 — crediting and narrowing in the ML/AI territory

§6 keeps its own sentence about model cards, which is verified. Replace §7's clause "and from the
machine-learning transparency literature alike" with, and add to §6:

> In the machine-learning transparency literature the requirement exists in a weaker form and should
> be credited. NIST's AI Risk Management Framework asks that "the risks or trustworthiness
> characteristics that will not — or cannot — be measured are properly documented" (AI RMF 1.0,
> MEASURE 1.1), and the EU AI Act requires that "evaluation strategies shall include evaluation
> criteria, metrics and the methodology on the identification of limitations" (Annex XI, §2(1)) and
> that technical documentation state "the foreseeable unintended outcomes and sources of risks"
> (Annex IV(3)). These require a statement of what was not measured, not a statement of which
> departures from described operation would leave the record unchanged. The sharpest illustration is
> Article 12(1), which legislates the inspectable record itself — high-risk systems "shall technically
> allow for the automatic recording of events (logs) over the lifetime of the system" — while imposing
> no obligation anywhere to state what the log cannot capture.

### S5 — crediting in metascience

New paragraph for §2:

> Outside this debate the requirement exists in partial forms, and three deserve credit. Cochrane's
> RoB 2 makes record-insufficiency a distinct recordable judgement — "no information" is the
> prescribed answer "when insufficient details are available to allow a different response" — and
> propagates it through the domains on deviations from intended interventions and on selection of the
> reported result; it stops short of this paper's condition on three counts, being a third-party
> judgement about someone else's artifact, per question rather than per class, and consequence-free by
> design, since "the algorithms include explicit mappings for situations where there is no information
> … which do not necessarily map to a negative assessment of the trial" (Sterne et al. 2019). SPIRIT
> 2013 states the paper's second limb for one case: "If certain aspects of the analysis plan cannot be
> prespecified … then the planned approach to making the final methodological choices should be
> outlined." And PRISMA 2020 makes declare-the-absence mandatory in the same grammatical form as the
> condition's disjunct — "or state that the review was not registered" (item 24a). The closest content
> match anywhere is not a requirement but a finding: Heirene et al. (2024) needed a code for what the
> record cannot settle and then enumerated its contents, which is this paper's condition arriving as
> research rather than as a line in a report — the very asymmetry the argument of §4 rests on.

### S6 — what an adequate unenumerability statement must contain

Add to §4, after the disjunct:

> The second limb is not discharged by conceding unenumerability. A statement that would remain true
> if transplanted into another arrangement's report has not discharged it. An adequate statement
> contains five things: the **generator**, named narrowly enough to be false of some other arrangement;
> the **inspection point**, the artifact in the record that is identical under compliance and under a
> member of the class; the **consequence for a named appraisal, with its direction**, so that a reader
> knows whether a reported value is an upper or a lower bound; the **default** the reader should apply
> in the appraisal's absence; and the **enumerable residue**, since unenumerability of the class never
> excuses failing to list the members that can be listed.

### S7 — replacement self-application

The section as written is struck. Replace §7's final paragraph with:

> I should apply this to the paper. The argument was audited four times against criterion lists frozen
> before each return, and no struck claim was ever reinstated. Three things that record does not show
> must be said. First, **the draft submitted here was not produced under that arrangement**: drafts v5,
> v6 and v7 were written in a single session by one person retrieving and reading the sources with a
> known intended conclusion and no criterion list governing any edit, so by this paper's own first
> condition the selection of what to read, what to quote and how to frame it is contaminated, and the
> Mayo material that became the argument's spine was chosen that way. The fourth audit found the cost
> of that: two pages of Mayo carrying her own answer to this paper's problem were passed over, and the
> pointer to one of them was inside a sentence the draft quotes. Second, selection of the criteria was
> outcome-blind in the first two rounds and was not thereafter, and independence at adjudication failed
> in every round, in the same way each time — the file that was to hold the author's expected verdicts
> back was inside the audit kit by design twice and by accident once. Third, the arrangement's
> false-refusal rate is unmeasured and, as built, unmeasurable: it has never been run against work
> believed sound, so of four rounds and forty-odd load-bearing verdicts, none is a control. By §5's
> standard that is an exercised capacity to refuse rather than a demonstrated capacity to
> discriminate. A frozen criterion list also has near-zero severity against defects no criterion
> anticipated, against sources it cannot reach, and against the possibility that a finding is true,
> unoccupied and of no interest; three of the five occupancy findings that reshaped this paper came
> from sources already in its own bibliography. Those are the things this record cannot show, and
> stating them is the condition this paper is about. The record is deposited where I cannot alter it:
> Software Heritage snapshot `swh:1:snp:43237ad7266e7f115b054b6c0fdafd503d1f178b`, ingested 28 August
> 2026, directory `swh:1:dir:dbabb977562e1331844f78706323c4528e2244d6`, the withdrawn drafts included.

Delete "of the three claims its immediate predecessor made for itself, two were struck" or re-index it
to v3 (A1.2(f)).

### S8 — the compliance repair

Round 3's returned clause for condition (i) is elected in §5 and never written, because v7 no longer
states the conditions. Either restore a one-sentence gloss of each condition in §3, or replace §5's
"I take the first, at the cost of one clause" with:

> I take the first: the outcome-blindness requirement extends to the selection of which claims are
> submitted, not only to the selection of verdict conditions. Since this paper states the four
> conditions only in summary, that extension is recorded here rather than in a gloss.

### S10 — the narrowed absence claim

Replace §3's "And there is no statement anywhere of what the documentation would fail to reveal. The
nearest provision runs the wrong way" with:

> And no statement is required of what *this engagement's* documentation would fail to reveal. The
> corpus is not silent about non-detection in general — it is emphatic, and by requirement. Every ISA
> audit report must "state that reasonable assurance is a high level of assurance, but is not a
> guarantee that an audit conducted in accordance with ISAs will always detect a material misstatement
> when it exists" (ISA 700 (Revised), para. 38(b)), and must characterise the class by mechanism: "the
> risk of not detecting a material misstatement resulting from fraud is higher than for one resulting
> from error, as fraud may involve collusion, forgery, intentional omissions, misrepresentations, or
> the override of internal control" (para. 39(b)(i)), resting on the doctrine that "because of the
> inherent limitations of an audit, there is an unavoidable risk that some material misstatements …
> may not be detected, even though the audit is properly planned and performed in accordance with
> ISAs" (ISA 200, A57), with ISA 240, para. 6 describing "sophisticated and carefully organized schemes
> designed to conceal it". Three things are nonetheless missing, and they are what the fourth condition
> asks for. The statement is fixed generic boilerplate, identical across every engagement, so it never
> tells a reader what *this* record would not have shown. The class is characterised by mechanism of
> concealment rather than by what in this record would look the same either way. And nothing in the
> corpus concedes non-enumerability with reasons. ISAE 3000 (Revised), which governs everything that is
> not a financial-statement audit, is weaker still: its only inherent-limitations provision is
> conditional — "where appropriate, a description of any significant inherent limitations associated
> with the measurement or evaluation of the underlying subject matter against the applicable criteria"
> (para. 69(e)) — and "undetected" does not occur in the standard. The nearest provision on
> documentation runs the wrong way: ISA 230, A4 specifies what the file may omit without saying what
> the omissions hide.

And replace the ISQM 2 clause in §3 with: "with a second sign-off that gates issuance (PCAOB AS 1220,
paras .12–.13) and, under ISQM 2, para. 24(b), precludes the engagement partner from dating the report
until the engagement quality review is complete."

## (b) The S12 deliverable — defects no criterion anticipated

**S12.1 — "without measuring it" is false, and the profession's own literature falsifies it.** §5 and
the abstract assert that the assurance profession "has defined its own risk one-sidedly and declared
the other side negligible **without measuring it**". The standards do declare it negligible (ISA 200,
A36/2020 A35, "This risk is ordinarily insignificant"). The profession's empirical literature measures
it: "80 to 90% of listed companies in the U.S. that receive GCARs do not fail in the following year
(Carson et al., 2013)" — Chu, Fogel-Yaari & Zhang (2022), *Journal of Accounting, Auditing & Finance*,
accepted manuscript p. 20, which also names both error types at p. 7. The honest counterweight, which
the paper should carry too, is in the same source at p. 8: "Unfortunately, neither are observable.
Therefore, these theoretical Type I and II errors cannot be accurately measured" — what is measured is
a subsequent-survival proxy. Replacement: **"declared the other side negligible in its standards while
its own empirical literature measures a proxy for it and finds four in five refusals unfollowed by
failure."** That is a better sentence for the paper's purposes than the one it has, because a
profession that measures a quantity its standards define away is a sharper illustration of the paper's
thesis than one that never looked. No criterion covers §5.

**S12.2 — §4 contradicts itself on who can state the invisible class.** Third numbered point: "whether
such a system exists for a given arrangement is therefore something a reader needs to know, and **only
the arrangement is positioned to say**." Fourth numbered point, two paragraphs later: "**it took a
philosophy paper in a specialist journal to establish the blind spot** of *one* widely used safeguard".
The second sentence is a counterexample to the first, and the paper needs the second — it is the
scaling argument, which is the load-bearing one (A2.1(c)). The repair is to weaken the first: the
arrangement is the **cheapest** party positioned to say, not the only one. Left unrepaired, a referee
will read the pair as the paper refuting its own premise on the same page. No criterion covers §4's
internal consistency.

**S12.3 — the universal negative is hedged in the abstract and unhedged in the body.** The abstract
says "stated nowhere I have found"; §4 says "Nothing in any reporting framework obliges anyone to tell
them"; §7 says "absent from the assurance corpus, from the preregistration reporting frameworks, and
from the machine-learning transparency literature alike". After this round the unhedged forms are known
to be false in the audit corpus (A3.2) and to need crediting in the other two (S4, S5). The abstract's
formulation is the only one the evidence supports and should be used in all three places. No criterion
covers hedging consistency.

I looked for a fourth and did not find one worth the name; the remaining candidates (the deposit's
snapshot no longer being the origin head; "five fields" versus four plus a meta-analysis) are recorded
in territory 5 as citation fixes rather than defects.

## (c) Effect of the disclosure

**Was the sealed material found independently? YES — both passages, and a stronger version of the
finding the disclosure names.**

The disclosure identifies two passages: (a) the p. 439 continuation on registered reports and on
wanting "a method that directly registers flexibilities", and (b) Souvenir G's "worrying about biasing
selection effects when they're not written down; your statistical method should pick up on them".

Where Parts 1–3 say so, before the file was opened:

- **(a)** is quoted in **A2.7(d)**, at p. 439 — "The critical reader of a registered report, post-data,
  looks at the probability that one or another hypothesis, stopping point, choice of grouping
  variables, and so on, could have led to a false positive" (ledger M26) — and its companion sentence
  is quoted in **A2.8(c)** (M27), with p. 270's "Either your methodology picks up on influences on
  error probing capacities of methods or it does not. … If you care, but your method fails to reflect
  that concern, then a supplement is in order" (M38, M39).
- **(b)** is quoted in **A2.7(d)** at p. 106 — "your statistical method should pick up on them" (M44) —
  and Souvenir G is engaged again in **Part 3, territory 1**, where its other move is recorded: "To the
  severe tester, that requires the author to explain how she will pinpoint blame for negative results.
  I see nothing in preregistration, in and of itself, to require that" (p. 107, M45).
- The **conclusion** the disclosure says these passages support — that Mayo has a rival answer and that
  v7 neither states nor answers it — is the conclusion of **A2.8(c)**, of the **S3** verdict, and of the
  **S1 STRIKE**, all reached before the file was opened.

**Does anything in the disclosure change a finding that was already fixed? No.** It corroborates
A2.8(c) and adds nothing to it. Nothing is retracted.

**Is the builder's provisional view in §2 right, wrong, or undecidable? Wrong as stated, on two
grounds, and the error is instructive because it understates the defect.** The view is that the rival
answer has a proven limit — Rubin establishes a case in which no method can pick the effects up — and
that this makes the paper's case stronger.

1. Rubin's result does not establish that no method can pick the effects up. It establishes that the
   *magnitude* is uncomputable: sample-based deviations cause "an unknown **inflation**" of the error
   rate (L-001). The direction is known. A method with antennae registers that the procedure permits
   such deviations and that any computed rate is a lower bound, which is most of what Mayo asks of it.
2. More decisively, the rival answer does not depend on a method picking anything up. The half of
   Mayo's position the disclosure identifies is the method-side half ("your statistical method should
   pick up on them"). The half it misses is the **verdict-side fallback** — inability to compute entails
   low severity, the onus is the researcher's, report the inference as unaudited (pp. 201, 280, 94) —
   and that fallback exists precisely for the case where the method *cannot* pick anything up. Rubin's
   result does not create a gap in it; it triggers it.

So the builder's reading identifies the weaker of Mayo's two answers as the rival and concludes that
Rubin defeats it. The stronger answer is untouched by Rubin, and that is why S1 is STRIKE rather than
AMEND. **The disclosure understates its own defect.**

**What this measures, stated plainly.** One datum, on one defect, with a known answer held by someone
else: the arrangement found it, unaided, and found more of it than the party who planted it had seen.
That is the first evidence in four rounds that bears on σ rather than on ρ, and it is one observation,
not a rate. It says nothing about the false-refusal rate, which remains unmeasured for the reason
A2.6(d).1 gives: no control case has ever been run.

## (d) The contribution, in one paragraph, honest to the counts

After four rounds the paper's claims stand as follows: the separation of a hypothesis's a priori
status from its test's severity is Lakens's and Rubin's; the generalisation of outcome-blindness beyond
timing is Munafò's and Nosek's; the two-parameter structure of discrimination is standard; the
conjunction of neutral criteria, protected verdicts and inspectable documentation is stated with a
sanction in ISAE 3000 (Revised); the formal notion of a deviation class fixed by what other parties can
observe is Akbarpour and Li's and Ferreira and Weinberg's, and the phrase "undetectable to the bidders"
is the latter's; the constraint that disclosure has force only where appraisal is possible is Mayo's,
as is the rule for what to conclude when it is not, and as is a reporting convention for the
un-appraised case; a mandatory generic statement of non-detection, with the class characterised by
mechanism, is ISA 700's; documenting what cannot be measured is NIST's; recording that a record does
not settle a question is Cochrane's; and an enumeration of the classes on which neither preregistration
nor article permits a judgement is Heirene et al.'s, as a finding. What is left is narrow and, in this
auditor's judgement, still new: **that an arrangement offered as a safeguard should be required to
state, for itself and not generically, which departures from its stated operation would leave its
inspectable record unchanged — or to state, with reasons meeting a specification, that the class cannot
be enumerated — on the ground that the alternative is to leave each arrangement's blind spot to be
established by dedicated research that will never be done for most of them.** A referee in this
literature would call the engagement-specific requirement and the reasoned non-enumerability clause
new; would recognise everything else as credited; and would ask, rightly, why a condition whose
generic form is already mandatory in every audit report in the world has never been made
engagement-specific — a question the paper does not currently ask and should, because the answer is
probably its best material.

## (e) Form and venue

**Form: a short paper, and the compression is now load-bearing rather than incidental.** At 4,036 words
of body the draft is already Discussion-Note length, and after the spine collapse it must lose §1's
Mayo framing and gain four crediting passages, a rival-answer subsection, the disjunct specification
and the narrowed ISA 700 comparison. That is roughly a wash. Do not expand it: every round has found
that the paper's failures are claims made a size too large, not arguments made a size too small.

**Venue: *Synthese*, as v7 has it, and the spine collapse strengthens rather than weakens the fit.** A
paper whose §2 now answers Mayo's rule on its own terms and whose target is a distribution problem in
who establishes an arrangement's blind spot is a philosophy-of-science paper; Rubin (2025) is in
*Synthese*, the debate is being conducted there, and there is no word limit to fight. *Philosophy of
Science* as a Discussion Note remains the fallback at 4,000 words inclusive. One caution on framing:
the abstract's closing sentence — the "signature" of a profession that "calls the other side
'ordinarily insignificant'" — must be rewritten per S12.1 before it goes to any venue, because a
referee with accounting knowledge will falsify it in one line.

## (f) The ordered pre-submission acts

1. **Rebuild §1 on the scaling argument and demote Mayo to a rival.** Delete the three sentences named
   under S1, delete §4's third numbered point, and insert the replacement §1 argument. This is the
   spine collapse and it is not optional.
2. **Write the rival-answer subsection into §2** (wording under S3) and **rewrite draft note 2**
   (wording under S3). Engage SIST pp. 92, 94, 201, 270, 275 and 280 by name. Add Souvenir G p. 107 as
   the precedent for the paper's own form of argument.
3. **Fix the two errors of fact before anything else.** The ISQM 2 non-override claim (§3 — the
   standard does not say it; use para. 24(b) and PCAOB AS 1220 .12–.13), and the "without measuring it"
   clause in §5 and the abstract (S12.1).
4. **Narrow the central absence claim against ISA 700** (wording under S10), and correct
   ISAE 3000 "74(l)(v)" to "69(l)(v)".
5. **Repair §7 in full** (wording under S7), including the provenance disclosure, the criteria-selection
   and adjudication-independence sentences round 3 returned, and the "immediate predecessor" error.
6. **Add the disjunct specification** (wording under S6) and state which of its five components Rubin
   (2025) supplies and which he does not (A2.3(b)).
7. **Credit the partial statements**: NIST MEASURE 1.1 and the EU AI Act in §6 (wording under S4); RoB
   2, SPIRIT 2013, PRISMA 24a and Heirene et al. in §2 (wording under S5). Engaging RoB 2's "no
   information" is not optional — it is the nearest requirement in the metascience corpus and an
   unaddressed referee will raise it.
8. **Repair §4's internal contradiction** (S12.2) and **align the hedging** of the universal negative
   in the abstract, §4 and §7 (S12.3).
9. **Discharge the citation list, in this order**: reattribute "undetectable to the bidders" to Ferreira
   & Weinberg; cite Gelman & Loken p. 463 directly for "invisible multiplicity"; correct the Sharma
   locator to the abstract and name Claude 1.3 for the 98%; cite the Parrish two-turn paper as an arXiv
   preprint with its actual title; correct the Nuijten & Polanin DOI and change "report" to "cite";
   name the ISA 200 edition wherever A35/A36 is cited; give Lakens (2019) pp. 226 and 227; correct the
   Mayo (2015) publisher and date, or drop the citation, since p. 61 was not reachable by this audit
   either; **drop Rubin & Donkin (2024)**, which no route reached and which carries no weight; and rest
   the Simmons et al. 21-word quotation on SIST p. 237, which is verified, rather than on the
   unverified newsletter.
10. **Run the arrangement once against a paper believed sound and report how many rows fire.** This was
    round 3's act 9 and it is still undone. Four rounds have now produced twelve STRIKEs and AMENDs per
    round and not one control observation; the sealed-disclosure hit reported at (c) is the project's
    first evidence about σ and says nothing about ρ. Of the five designs at A2.6(d), designs 1 and 2
    cost one session each. Until one of them is run, §7's concession stands as the paper's own best
    example of an arrangement whose invisible class it cannot state.
11. **Then submit**, to *Synthese*.

---

---

## Files returned

- `disposition-r4-2026-08-29.md` — this document: Parts 1–4, every verdict traceable to a numbered
  audit step (A1.n, A2.n, A3.n), a ledger row, or a criterion line.
- `source-verification-ledger-r4.csv` — 232 rows, consolidated from five lanes; 217 verified in this
  session's own retrieval, 3 secondary, 12 not reached with routes recorded.
- `sweep-mayo.md` — territory 1: the SIST retrieval routes, the 55-pattern occupancy sweep with
  per-pattern counts, Souvenir P in full with its surroundings, Excursion 4 and its auditing apparatus,
  the preregistration corpus, and pp. 92/94/201/270/275/280.
- `sweep-transparency.md` — territories 2 and 3: exact query strings, L1/L2/L3 grading of 25 sources,
  and both probes.
- `sweep-assurance.md` — territory 4: the five previously unverified citations, the ISA 200/240/700
  inherent-limitations doctrine, ISAE 3000 at primary, and the going-concern false-refusal literature.
- `sweep-citations.md` — territory 5: the reference-list audit, sixteen corrections, and the Software
  Heritage resolution.
