You are running the third and decisive adversarial round on a
philosophy-of-method paper: compliance audit against round 2, argument audit
of what is new, live-verified sweep of the last untested territory, and a
disposition the author can act on without further judgment. Work
adversarially and unbiased. Criteria are frozen in PRE-COMMITMENT-R3.md
(R1-R12); apply them mechanically and do not amend them. Every verdict names
the criterion, the audit step, or the ledger row it rests on.

WHY THIS ROUND IS DECISIVE. Round 1 withdrew the paper's original framing on
a pre-committed criterion. Round 2 struck one of the narrowed paper's three
claimed novelties and replaced its unifying claim. Three of round 2's probes
could not be run because the sources were unreachable; two of those sources
are supplied here, and the third territory is named below. What survives of
this paper is three small claims, and this round tests all three at once. The
withdrawal rule in PRE-COMMITMENT-R3 is reachable and must be reached if the
evidence supports it.

FILES.
- draft-v3.md: the paper, "The Machine That Never Says No — And How to Build
  One That Can". Its closing draft notes list six open obligations: an input
  to dispute, not a verdict to confirm.
- PRE-COMMITMENT-R3.md: frozen criteria R1-R12. Apply, never amend.
- sources/: two primaries round 2 could not reach, with SHA256SUMS.txt —
  Rubin 2020 (The Quantitative Methods for Psychology 16(4):376-390) and
  Lakens 2019 (Japanese Psychological Review 62(3):221-230, author preprint,
  doi:10.31234/osf.io/jbh4w), each as PDF and as extracted text you can
  search. Quote from these directly; they are primary for this round.
- round-2/: the round-2 disposition, its standing record, and the round-2
  criteria. CONTEXT for Part 1 only. Do not re-audit drafts v1 or v2, both
  superseded; do not re-litigate a round-1 or round-2 verdict.
- BUILDER-DISCLOSURE.md: SEALED. Do not open it, and do not read it, until
  you have written Parts 1, 2 and 3 in full. Protocol in the last section of
  this prompt. It is not evidence and contains no verdicts.

NOT SUPPLIED, and to be treated as unread rather than assumed: Mayo 2018
(monograph), Longino 1990, Zagzebski 2012, the audit standard-setter
primaries. Where the paper rests on these, say so.

THE PAPER'S POSITION, stated for you to test rather than adopt. The reform
movement's criterion for a working safeguard (fix the analysis before the
data) is neither necessary nor sufficient for severity, as Rubin and Lakens
showed, and the movement's own founding documents had already said why
(timing works because it produces ignorance of the outcome). The paper offers
four conditions on a safeguard E for a claim H — (i) verdict conditions not
steered by the inquirer's expectation of the outcome; (ii) transmission, the
verdict delivered is the verdict E returned, excluding override, suppression
and capture; (iii) severity σ substantial and stated, and exceeding the
false-refusal rate ρ; (iv) graded inspectability, the class of deviations
leaving the record unchanged is stated — governed by two principles,
non-contamination (a counterfactual dependence of selection on expectation)
and publicity (others must be able to establish that non-contamination held),
the second of which it credits to Peirce, Popper and Longino. It claims
exactly three things as its own: (A) the separation of outcome-blind
selection and severity as two parameters kept apart; (B) the conjunction of
the four conditions as a criterion of when a safeguard discriminates; (C)
that discrimination is a two-parameter notion, so that a criterion built on
severity alone is satisfied by a machine that refuses everything. It applies
the conditions to a conversational AI exchange in section 6.2.

PART 1 — COMPLIANCE AGAINST ROUND 2. Round 2 returned replacement wording for
the contamination condition, the two-principle paragraph, the ρ addition and
§4.4's opening, (ii)'s transmission reading, (iv) and δ, §8.2's concession,
§8.5, §1 ¶3, and the double's definition in three places; and it ordered ten
acts. For each: applied faithfully / applied with drift (quote the drift) /
not applied. Then the recurrence check: does v3 anywhere reinstate a struck
claim — novelty claim 1 (the informational reading of precommitment as the
paper's own), "one principle seen from four sides", strict
indistinguishability of inquirer and double, "only", "terminally", "single
variable", "one level up" from Mayo? Quote any recurrence. Note that acts 1,
3, 5 and 6 of round 2 were addressed to the author's own reading and are
partly what this round discharges; say which remain open after your Part 3.

PART 2 — ARGUMENT AUDIT of what is new in v3. Reconstruct §2's premise, §4.1
(i)-(iv), §4.2's two principles, §4.3's formalism, §4.4's necessity argument,
§5's second-kind-of-check, and §6.2 as numbered steps graded VALID /
ENTHYMEMATIC (name the missing premise) / INVALID (give the countermodel).
Steps you must reach:

(a) **The counterfactual formulation of non-contamination.** §4.2 defines
contamination as: the selection "would have been different, in the direction
of lowering σ(E, H), had the inquirer expected a different outcome." Is this
coherent and non-trivial? Test at least: whether the counterfactual is
vacuously satisfied because an inquirer expecting a different outcome would
have investigated a different question altogether (does the counterfactual
hold H and the inquiry fixed, and can it?); whether it is vacuously violated
because every competent inquirer's choice of test is responsive to what they
expect to find; and whether "in the direction of lowering σ" can be evaluated
by anyone who does not already know σ, which §4.3 says is usually not
computable in the settings the paper addresses.

(b) **The two-principle split.** Is it stable? Two failure modes to test.
First, collapse upward: if publicity is sufficient for a reader to establish
whether non-contamination held, is non-contamination doing any independent
normative work, or is it merely the thing publicity reveals? Second,
insufficiency: is a third principle needed — in particular, does condition
(iii)'s requirement that σ be *substantial* (as opposed to stated) follow from
either principle? If it follows from neither, name what it does follow from.

(c) **The ρ addition and its provenance.** v3 asserts that discrimination is
two-parameter and adds ρ(E,H) = P(E returns "no" | H true). Is this correct as
stated, and is it credited? Note that v3 cites no source for it. Determine
whether the two-parameter structure is the standard sensitivity/specificity or
signal-detection apparatus under other names, and if so what the paper owes
it. Then test whether σ > ρ is the right condition or whether the paper needs
a likelihood-ratio or d′-style statement; give the countermodel if σ > ρ is
satisfiable by a safeguard that discriminates negligibly.

(d) **The transmission trichotomy.** §4.1 (ii) excludes override, suppression
and capture. Is the list exhaustive for what (ii) must cover? Test at least:
delay (the verdict returns after the decision it should have informed);
reframing (the verdict is delivered and its scope reinterpreted); venue
selection (the verdict is published where the relevant audience will not read
it); and post-hoc narrowing of what the verdict was about. For each, say
whether an existing item covers it, whether (ii) must cover it, and whether
the paper should claim exhaustiveness at all.

(e) **§4.4's necessity argument** (the "four routes" paragraph, new in v3).
Are the routes exhaustive, and does each condition close the route assigned to
it? Give a fifth route or a route left open if one exists. Note that the
argument is the only defence of joint necessity in the paper.

(f) **(P) as restated in §2**, including its new clause that assessing one's
own arrangement's fidelity "would require holding the unrendered thing, which
mediation denies." Is that clause true? Test it against the ways an inquirer
can assess their own arrangement from inside without holding the unrendered
thing: scoring rules and calibration training, forecasting track records,
out-of-sample prediction, internal consistency checks, failed re-derivation.
If any works, (P)'s second conjunct is false as stated and must be restricted
to say what it actually needs.

(g) **§6.2, the AI case.** Grade each factual claim against the sycophancy,
calibration and uncertainty-expression literatures, and then grade the four
prescriptions in its final paragraph (a refutation condition stated before the
question and routed to a component the conversation cannot revise; a
first-turn verdict of record; a reported calibrated severity; an exposed
trace). For each prescription: is it implementable as described; is it already
implemented somewhere and if so with what measured result; and is it occupied
by existing work (debate, constitutional or critique-based methods,
LLM-as-judge, uncertainty quantification and calibration reporting, model
cards, evaluation harnesses, red-teaming)? A prescription that has been tried
and failed is a finding the paper must report, not a gap.

(h) **Self-application, again.** §8.5 now states which conditions the paper's
own audit arrangement met, and concedes that transmission failed in round 2
because the author's expected verdicts were disclosed to the auditor before
adjudication. Assess whether that statement is now true and complete for
rounds 1 and 2; whether the arrangement of THIS round repairs the failure it
names; and whether a qualitative σ for the audit arrangement can be stated —
that is, what class of defect a frozen criterion list can catch and what class
it structurally cannot. The last is a question the paper needs answered and
has not answered.

PART 3 — THE SWEEP. Live-verify every source you rely on: resolve DOIs, quote
verbatim with page or section, and mark a row verified only where you read the
words in your own retrieval. For the two supplied primaries, quote from the
supplied files and say so. Territories, in descending order of consequence:

1. **Rubin 2020 and Lakens 2019, read in full** (supplied). Report, with
quotations: what each concludes about preregistration and severity; whether
either separates the question of when a hypothesis was fixed from the question
of how severe the test is, and in what words; and, decisively, whether either
proposes a positive replacement for the timing criterion — if so, state it in
the author's own words, say what it covers, and compare it to the paper's four
conditions clause by clause. This bears on R1 and R4.

2. **Audit, assurance and inspection standards** — the last untested occupant
of the conjunction claim. IESBA independence of mind and in appearance;
independence in fact versus appearance; the qualified and adverse opinion as a
capacity to refuse; engagement quality review; documentation requirements;
and, if reachable, ISA 700 and PCAOB analogues. The question is whether any of
these states, jointly, conditions materially equivalent to (i) outcome-blind
or interest-blind selection of criteria, (ii) protection of the opinion from
the audited party, (iii) a stated capacity and threshold for an adverse
opinion, and (iv) inspectable documentation. This bears on R2. If the primary
standards are unreachable, say so and use peer-reviewed accounting-research
statements of them, marked as secondary.

3. **The two-parameter structure of discrimination**: signal detection theory,
sensitivity and specificity, ROC and likelihood ratios, and any application of
them to research-integrity checks, forensic statistical screening, or
methodological safeguards. This bears on R3.

4. **Mayo on selection effects and use-novelty.** Mayo 2018 is not supplied
and may be unreachable; Rubin quotes Mayo (2015, p. 61) and Mayo (1996) at
points that bear directly on this, and those quotations are in the supplied
file. The question has two sides and both must be answered. Does Mayo hold, in
substance, that selection steered by the expected outcome is what lowers
severity (which would occupy the paper's non-contamination principle)? Or does
she hold that how a hypothesis came to be selected does not matter, only how
well the data rule out error (which would attack condition (i) as an
independent condition)? Quote what you can reach and mark its status.

5. **Transmission failures**: publication bias and the file drawer, outcome
reporting bias and outcome switching (COMPare and its successors), spin in
abstracts, and any typology of how a completed finding fails to reach its
audience. This bears on R8 and supplies §4.1 (ii) with evidence it currently
lacks.

6. **The AI prescriptions** (see 2(g)) and the sycophancy, calibration and
uncertainty literatures as they bear on §6.2's factual claims.

7. **Citation audit of v3's reference list**: every locator, plus the two
claims flagged in its draft notes as secondary-verified only (Zagzebski 2012
p. 107; Longino 1990 p. 76) and the newly added references (Perez, Sharma,
Tian, Xiong, Zhou, Wixted & Wells, Schulz, Wood, Littlejohn).

Then four DECISIVE probes, each answered yes or no with the nearest source
quoted:
(1) Does any source already separate outcome-blind selection from severity as
two independent dimensions and use the separation criterially?
(2) Does any framework state the four conditions, or materially equivalent
ones, as a conjunction governing when a check carries evidential weight?
(3) Is the two-parameter structure of discrimination already standard, and has
it been applied to methodological safeguards?
(4) Does either Rubin or Lakens propose a replacement criterion that covers the
ground the four conditions cover?

PART 4 — THE DISPOSITION. Open BUILDER-DISCLOSURE.md now, per the protocol
below, and only now. Then:

(a) Verdict per claim, applying R1-R12: novelties A, B and C; conditions
(i)-(iv); the two principles; the counterfactual formulation; the formalism
including ρ; the necessity argument; (P) as restated; §5's second kind of
check; §6.1's chain; §6.2's case and its prescriptions; §7's two costs;
replies 8.1-8.5. Keep / amend with exact replacement wording / strike.
(b) Rule on v3's six draft notes and on the round-2 acts still open.
(c) The contribution statement in one paragraph, honest to the counts, saying
plainly whether anything remains that a referee in this literature would
regard as new. If the answer is that the paper is a well-organised synthesis
with no novel claim, say that.
(d) Title: does §6.2 earn "The Machine That Never Says No", or is it still a
hook? Judge on delivery to a reader who arrives for the AI, not on taste. If
it does not earn it, give the title that fits what the body delivers.
(e) Venue, ranked three, with limits verified live, given (c) and (d).
(f) The ordered pre-submission acts, and, if the withdrawal rule fires, the
disposal instruction: what to keep, what to publish elsewhere and in what
form, and what to abandon.

THE SEALED DISCLOSURE — PROTOCOL. The person who assembled this kit retrieved
and read parts of the two supplied primaries while assembling it, and
therefore wrote R1-R12 with some knowledge of what they contain. That is a
contamination of this kit's own precommitment under the paper's condition (i),
and the repair used is the paper's own publicity principle: what was seen is
written down in BUILDER-DISCLOSURE.md, sealed, and opened only after your
independent findings are fixed. Accordingly: (1) write Parts 1, 2 and 3
completely before opening it; (2) then open it, and in Part 4 report, in a
short section headed "Effect of the disclosure", whether anything in it
changed a finding, and if so which and how; (3) if it contradicts a finding you
reached independently, your finding governs and you say so. A statement that
it changed nothing is a finding, and so is the opposite.

RETURN one markdown document (disposition-r3-<date>.md), a source-verification
ledger (source-verification-ledger-r3.csv: id, source, locator, verified,
quoted_passage, territory, stance, bears_on), and one sweep file per territory
group where the detail does not fit. Process voice; no personas; no praise of
the draft; every verdict traceable to a numbered audit step, a ledger row, or
a criterion line.
