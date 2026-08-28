# Pre-commitment R3: what would defeat each claim of draft v3

**Frozen 2026-08-28, before the third Claude Science return.** Criteria are
applied by the auditor and are never reinterpreted by the author after the
return. Post-return changes are dated corrections, not silent edits.
Criterion letters continue the series: P1-P12 were round 1, Q1-Q10 round 2,
R1-R12 are this round.

Vocabulary: **KEEP** (no criterion line met), **AMEND** (a line is met but the
claim survives narrowed or reworded; the auditor supplies the wording),
**STRIKE** (a line is met and no narrowing preserves the claim's role in the
argument).

**Two structural notes, both consequences of earlier rounds.**

1. *The author's expectations are not in this file.* In round 2 they were,
   the file was uploaded whole, and the auditor read them before adjudicating
   — a transmission failure by the paper's own condition (ii), disclosed by
   that auditor and recorded in the paper's §8.5. They now live in
   `EXPECTATION-R3.md`, which is not uploaded; its SHA-256 is printed in
   `README.md` before the session runs, so that it can be shown afterwards to
   have been fixed in advance and unaltered.
2. *The builder's exposure is disclosed, not concealed.* Two primaries were
   retrieved and partly read while this kit was assembled, so these criteria
   were written with some knowledge of their contents. What was seen is in
   `BUILDER-DISCLOSURE.md`, sealed until the auditor's independent findings
   are fixed. The criteria below are written to bind whichever way that
   evidence falls, and several can fire in either direction; where a
   criterion has a reverse branch it is marked.

---

## The criteria

| # | Claim (v3 section) | STRIKE if | AMEND if |
|---|---|---|---|
| **R1** | **Novelty A**: the separation of outcome-blind selection (S) and severity (σ) as two parameters, kept apart, is the paper's own (§1 ¶6, §4.2, §8.1, §9) | A verified source states in substance that whether a hypothesis was fixed in advance and how severe its test is are independent dimensions, and uses that separation to draw a conclusion about credibility | A source states the independence without putting it to criterial use; then the paper credits the source and claims only the criterial use, and §8.1 is rewritten to say so |
| **R2** | **Novelty B**: the conjunction of (i)-(iv) as a criterion of when a safeguard discriminates (§1 ¶6, §3 closing, §4.1) | A verified framework states jointly, as the condition for a check to carry evidential weight, requirements materially equivalent to interest-blind selection of criteria, protection of the verdict from the audited party, a stated threshold and capacity for an adverse verdict, and inspectable documentation | Three of the four are stated jointly; then §3 names the framework and the paper claims only the fourth and the conjunction |
| **R3** | **Novelty C**: that discrimination is two-parameter, so a severity-only criterion admits the always-refuse machine (§4.3, §4.4, §9) | The two-parameter structure is standard (sensitivity/specificity, ROC, likelihood ratios, signal detection) **and** has been applied to methodological safeguards or research-integrity checks by a verified source | The structure is standard but the application to safeguards is not; then the paper must credit the standard apparatus explicitly and claim only the application. Note: v3 cites no source for ρ at all, which is a citation defect on either verdict |
| **R4** | **§8.1's positioning**: "what the literature does not do … is name outcome-blind selection and severity as two parameters, keep them apart, and state the conjunction" | Rubin 2020 or Lakens 2019 proposes a positive replacement for the timing criterion that covers the ground the four conditions cover, such that the paper's account is a restatement of it in other vocabulary | Either proposes a positive replacement that does **not** cover that ground; then §3 and §8.1 must engage it by name as a rival account, and the paper must say what its own account adds. Silence about a rival proposal is not an option on either branch |
| **R5** | **The two-principle split**: non-contamination governs (i), (ii), σ; publicity governs (iv) and the "stated" in (iii) (§4.2) | The split is unstable in either direction: publicity alone suffices for everything the paper wants of a safeguard, leaving non-contamination idle; **or** a third principle is needed that neither covers, and no reassignment repairs it | The boundary is misdrawn — a condition sits under the wrong principle, or "σ substantial" (as distinct from "σ stated") follows from neither and needs its own ground; then the assignment is corrected |
| **R6** | **Non-contamination as a counterfactual dependence** (§4.2 displayed condition) | The counterfactual is incoherent or degenerate — vacuously satisfied because an inquirer with a different expectation would have pursued a different inquiry, or vacuously violated because competent test choice always tracks expectation — and no restriction stated in the auditor's wording repairs it | A restriction is required and available (holding the claim and the inquiry fixed; restricting to the σ-lowering direction; naming the reference class of alternative expectations); then it is written into §4.2 |
| **R7** | **The originality and the survival of condition (i)**, i.e. that selection steered by expectation is a distinct defect from low severity (§4.1, §4.2) | Mayo, or another verified source, states in substance that selection steered by the expected outcome is precisely what lowers severity, so that (i) is not independent of (iii) and the non-contamination principle is hers | **Reverse branch**: the source states the opposite — that how a hypothesis came to be selected does not matter, only how well the data rule out error — in which case condition (i) is under direct attack as an independent condition and the paper must either defend it against that view in a named subsection or fold (i) into (iii). Either branch is AMEND at minimum; the STRIKE line is the first |
| **R8** | **The transmission trichotomy**: override, suppression, capture (§4.1 (ii), §4.3) | A transmission failure exists that condition (ii) must exclude and that none of the three names, and no rewording of the three absorbs it | The trichotomy is illustrative rather than exhaustive; then the paper says so and stops implying a closed list |
| **R9** | **§4.4's necessity argument** (the "four routes" paragraph) | The routes are non-exhaustive — a fifth route to an arrangement that agrees with its builder exists — or one named route is not in fact closed by the condition assigned to it | The argument is a sketch requiring a premise it does not state; then the premise is written in |
| **R10** | **(P) as restated** (§2), including "assessing one's own arrangement's fidelity would require holding the unrendered thing, which mediation denies" | The clause is false: a verified route exists by which an inquirer assesses their own arrangement's fidelity from inside without holding the unrendered thing (scoring rules and calibration training, forecasting track records, out-of-sample prediction, failed re-derivation), and the paper's argument needs the clause as stated | The clause needs restriction to what the argument actually requires (that such routes are themselves arrangements, inspectable and defeasible, rather than interior readings); then the restriction is written |
| **R11** | **§6.2, the AI case, and its four prescriptions** | Two or more of its factual claims are contradicted by verified sources; **or** the prescriptions are shown to be existing practice whose measured result is failure, so that the case demonstrates the conditions insufficient rather than illustrating them | A prescription is occupied by existing work, or one factual claim is overstated; then the work is credited and the claim amended. A prescription that has been tried and failed must be reported as a finding either way |
| **R12** | **Compliance and self-application**: v3 applied round 2 faithfully; §8.5 states the record truthfully; this kit's own arrangement repairs the transmission failure it names | v3 reinstates a struck claim under new wording, **or** §8.5 states as met a condition the record does not support | §8.5 is incomplete — in particular if a qualitative σ for the audit arrangement can be stated and is not; then the auditor supplies it |

---

## The withdrawal rule

**Withdraw from the submission path if R1, R2 and R3 are all STRIKE.** Those
are the paper's only three remaining claims to novelty; if all three are
occupied there is nothing left that a referee would regard as new, and the
paper is a synthesis whose components are all better stated elsewhere. Any
subset narrows rather than withdraws.

## The restructure rule

Separately, and independently of the withdrawal rule: **if R4 STRIKES §8.1's
positioning and R5 STRIKES the two-principle split, report "restructure, do
not revise."** In that case a claim may survive but the paper's architecture
does not, and a v4 built by editing v3 would carry the failure forward. The
auditor should then say what the surviving claim's natural home is — a
comment, a short note, a section of someone else's debate — rather than
prescribe a fourth draft.

## Standing instruction

Report the negative outcome as readily as the positive one. Three rounds of
narrowing is not an argument for finding something this time. If the honest
result is that the paper should not be written, this file is the instrument
that says so, and the author has agreed in advance to be bound by it.
