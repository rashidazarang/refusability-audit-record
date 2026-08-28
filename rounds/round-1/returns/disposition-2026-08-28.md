# Disposition: *The Residue of Doubt Is an Instrument* (draft v1)

**Adversarial argument audit, live-verified literature sweep, and disposition.**
Run 2026-08-28, before any revision toward submission. Criteria applied: `PRE-COMMITMENT.md`
as frozen (P1-P12), unamended. The companion paper cited "elsewhere" in §2 was not supplied
and is treated throughout as an unsupported forward reference, never as evidence.

Deliverables: this document; the ledger `source-verification-ledger.csv` (88 rows, 72
verified); and two territory sweeps —
[sweep-double-and-internalism.md](/Users/rashid/.claude-science/orgs/fc915b35-eba8-429a-a423-1ceee60a88cb/artifacts/proj_3db43a2b55c8/a37eed47-0e1d-4460-a271-f9fc815a4ab8/vc890a37f_sweep-double-and-internalism.md) and
[sweep-instruments-and-precommitment.md](/Users/rashid/.claude-science/orgs/fc915b35-eba8-429a-a423-1ceee60a88cb/artifacts/proj_3db43a2b55c8/c7b6e780-72ae-4993-b857-05f16570ccf4/vf3ead438_sweep-instruments-and-precommitment.md).

---

## Verdict summary

**The not-worth-writing criterion is met. P3, P6, and P8 are all STRIKE, and the paper as
framed is withdrawn from the submission path — not from the record.**

- **P3 (uniqueness) STRIKE.** The elimination in §5 is not exhaustive. Reliabilist warrant is
  a ground the double does not share, is not a refuser under any of clauses i-iv, and is
  designed to terminate justification chains. Peircean external constraint is a second
  candidate on the terminus reading.
- **P6 (novelty of the route) STRIKE.** Probes 1 and 2 both return YES, and one verified
  primary source satisfies both: Peirce's *The Fixation of Belief* (1877) runs a successive
  disqualification of candidate methods and lands on a procedure defined by determination
  "by nothing human, but by some external permanency" which "must be something which
  affects, or might affect, every man" — clauses (ii) and (iv), in 1877.
- **P8 (C3 is not the new evil demon problem) STRIKE.** Probe 4 returns YES in substance, and
  the literature contains a standing refutation of the paper's central inference:
  "Externalists typically respond by denying that the deceived subjects have justification."
  The draft cites none of this literature.
- **P1 (C2→C3 entailment) STRIKE on "entailed".** Two countermodels satisfy silent failure
  while leaving interior states that carry fidelity information, and "exactly zero" is
  contradicted by the confidence-accuracy evidence and by the standard characterisation of
  self-deception, which includes a behavioural trace.
- **P12 STRIKE on "depends on a single variable".** The conjecture, the scope conditions, and
  the deference concession are not jointly consistent; the phrase is what must yield.
- **AMEND with wording supplied:** the conjecture (informal and formal), the non-entailment
  lemma, clauses i-iv, Rules 1 and 3, the §7 terminus, and replies 8.1, 8.2, 8.3, 8.5.
- **KEEP:** Rules 2 and 4, and reply 8.4.

Two findings the author had not flagged. First, §6's paraphrase of Descartes' third rule is
contradicted by the primary text, which ends "assigning in thought a certain order even to
those objects which in their own nature do not stand in a relation of antecedence and
sequence" — Descartes' ordering is already a methodological decision. Second, §7's claim
that Popper left the theorist's honesty to exhortation is contradicted by Popper's own
relocation of objectivity to intersubjective testability, and more sharply by his
institutional turn.

One recommendation stands against the withdrawal: a narrowed paper of roughly a third the
length, on the conditions under which a methodological safeguard *discriminates* — see
Part 3(c). That contribution survives the sweep. The Cartesian frame does not.

---

# Part 1 — The argument audit

Method. The paper is reconstructed as a numbered chain. Each step is graded VALID,
ENTHYMEMATIC (missing premise named), or INVALID (countermodel given). Grades attach to
the step as *worded in the draft*, not to the strongest reading available; where a
stronger reading rescues a step, that is recorded, because the pre-commitment's AMEND
line turns on exactly that distinction. Two labels are used repeatedly and are introduced
here because the draft never states them:

- **DP (Discrimination Premise).** *X can ground trust only if the presence of X
  discriminates the inquirer from the double.* Every disqualification in §§3-5 runs
  through DP. The draft asserts DP nowhere and uses it eight times.
- **C2-weak / C2-strong.** C2-weak: drift produces no *dedicated warning*; nothing in the
  user's experience *changes at the moment of drift*. C2-strong: there is no interior
  difference whatsoever between holding a faithful and holding a drifted rendering. §2
  argues for C2-weak ("no step of drift involves deception or decision, so no step
  produces a warning") and then uses C2-strong.

## A. The predicament (§2)

| # | Step | Grade |
|---|---|---|
| A1 | No finite lifetime can re-derive what a civilisation worked out. | VALID (uncontested empirical premise) |
| A2 | Therefore every finite mind holds stand-ins it did not derive. **(C1)** | VALID given A1 |
| A3 | A stand-in is by construction carried *in place of* the thing, so its user is not simultaneously holding the thing. | VALID (definitional) |
| A4 | Therefore no comparison of stand-in with the unrendered invariant is available to the user. | ENTHYMEMATIC. Missing premise: *no partial or indirect comparison is available either.* Countermodel: failed prediction, failed re-derivation, and instrument calibration are all user-side comparisons that bear on fidelity without holding the invariant raw. |
| A5 | Drift therefore produces no signal. **(C2)** | ENTHYMEMATIC to C2-weak, INVALID to C2-strong. A3-A4 license only C2-weak. Countermodel to C2-strong: an inquirer attempts to re-derive a summary and cannot; the failure is an interior event carrying fidelity information, and it involves no holding of the invariant. |
| A6 | The inquirer and the self-deceived are indistinguishable, including from inside; felt certainty is uninformative. **(C3)** | INVALID as an entailment from C2 as worded; see (a) below. |

Note on A5-A6: the draft's own §3 concession that "a felt seam that will not close is
often what starts an inquiry worth having" is a counterexample to C2-strong stated by the
author two pages after asserting it. A seam that will not close is an interior state that
carries fidelity information; that is why it starts the inquiry.

## B. First disqualification, the interior (§3)

| # | Step | Grade |
|---|---|---|
| B1 | Descartes' mark of evident knowledge is interior: clarity and distinctness, applied by inspection. | VALID; primary text confirms ("nothing more in my judgement than what was presented to my mind so clearly and distinctly as to exclude all ground of doubt", *Discourse* II). Ledger L-01. Incomplete, though: the same rule includes "carefully to avoid precipitancy and prejudice", which is procedural, not interior. The draft's "interior criterion, applied by inspection, certified from within" omits half of Rule 1. |
| B2 | Remove the guarantor and the criterion's reach collapses to the interior. | VALID as a reading; the circularity structure is as the draft implies (Ledger L-04). |
| B3 | The double shares every interior mark (clarity, sincerity, effort, certainty). | Inherits A6's grade. |
| B4 | Therefore no interior state can terminate a chain of justification. | ENTHYMEMATIC on DP — and DP is not a lemma, it is a contested position. Countermodel: on evidentialist internalism, justification supervenes on interior states *because* the good and bad case are indistinguishable; the new evil demon literature exists to press exactly that intuition (Ledger L-20, L-21). B4 therefore takes a side in a standing debate without naming the debate. |
| B5 | The cogito survives but does not address the seeker's problem. | VALID |

## C. Second disqualification, the custodial exterior (§4)

| # | Step | Grade |
|---|---|---|
| C1 | Authorization is conferred by the layer's history; fidelity is a relation between rendering and rendered. | VALID (definitional) |
| C2 | Therefore authorization and fidelity are logically independent. | VALID |
| C3 | Certification procedures examine renderings against other renderings, "never against the unrendered invariant". | INVALID as worded; see (b). Either empirical and false in cases (metrological traceability to a realised definition; mechanical proof checking against axioms; blinded proficiency testing), or analytic via C1 and then self-applying to refusers. |
| C4 | Therefore certification of access is evidence of access, never access itself, and never a guarantee. | Split verdict. "Never a guarantee" is VALID from C2. "Never access itself" needs C3: ENTHYMEMATIC at best. |
| C5 | Certification cannot be a *terminal* ground. | ENTHYMEMATIC on DP again (the double can hold certifications) — and in tension with C6. |
| C6 | Concession: certification is "typically *excellent* evidence" and deference is the rational policy. | VALID, and see (b) and (h) for the damage it does to D1 and to the "single variable" claim. |
| C7 | Custody limit: what holds independently of persons admits no differential provision, so custody cannot reach through renderings. | VALID given the invariance premise, which §8.4 contains adequately. |

## D. The residue (§5)

| # | Step | Grade |
|---|---|---|
| D1 | Discard every candidate ground *the double shares*. | ENTHYMEMATIC (DP) and equivocal: "shares" is read modally (the double *can* hold certifications) at D2 and statistically (deflections "spent honestly") at §8.2. The elimination needs one reading throughout. |
| D2 | The double shares every interior state and can hold every certification. | VALID under the modal reading |
| D3 | The only candidate C3 does not annihilate is the presence of a refuser, because it is not a state of the person. | **INVALID.** Two independent countermodels: (i) the elimination is not exhaustive — reliabilist/externalist warrant, Peircean external constraint, and hinge-practices all survive C3 and are not refusers under i-iv (see (c)); (ii) under the modal reading of D1 the refuser is annihilated too — a double can build a low-power refuser, or build a real one and deflect its verdict, which §8.2 concedes happens. |
| D4 | Refusability conjecture: presence of a refuser is the *only* variable, and trustworthiness *terminally* grounds in it *and in nothing else*. | INVALID (from D3), and internally inconsistent with §8.1's admitted pragmatic fixed point and with §5's own "severity bounded and stated" (see (e), (h)). |
| D5 | Clause rationales (i)-(iv) each earn their place. | Partly VALID; (iii) is too weak and (i) is too narrow. See (g). |

## E. The method (§6)

| # | Step | Grade |
|---|---|---|
| E1 | Rule 1 (never take clarity or authorization as evidence; name what could refuse) inverts Descartes' Rule 1. | VALID as a derivation from B4+C5; paraphrase incomplete per B1. |
| E2 | Rule 2 (divide into separately refusable claims) retains Descartes' Rule 2 with a new purpose. | VALID; paraphrase accurate against primary text. |
| E3 | Rule 3 (order by ignorance; fix the standard before the result) inverts Descartes' Rule 3, described as ordering "by the structure of the subject matter". | Derivation VALID (from clause i); **paraphrase CONTRADICTED by the primary text**: Descartes' Rule 3 ends "assigning in thought a certain order even to those objects which in their own nature do not stand in a relation of antecedence and sequence" (*Discourse* II; Ledger L-02). Descartes orders by *assumed* order where the subject matter supplies none — a methodological decision, which is the very thing the draft claims to be inverting. |
| E4 | Rule 4 (enumerate for the outside; keep the failure record) radicalises Descartes' Rule 4. | VALID; paraphrase accurate ("enumerations so complete, and reviews so general, that I might be assured that nothing was omitted"). |
| E5 | Scope conditions: the method earns its cost only where error is costly and the seeker would otherwise be sole judge. | VALID in itself; inconsistent with D4 as worded. See (h). |

## F. The terminus (§7)

| # | Step | Grade |
|---|---|---|
| F1 | The seeker who unseats the custodian cannot occupy the seat, because §3 already disqualified interior verdicts. | VALID given B4 — and therefore **redundant**: this is a restatement of §3, not a further result. The draft presents it as "the conclusion neither drew"; it is a corollary of the paper's own first disqualification. |
| F2 | Symmetry: if certification is not access, self-certification is not access either, because it is a certification. | VALID on the narrow reading (neither is *access*); ENTHYMEMATIC on the reading §7 needs (that self-trust has no privileged standing) — missing premise: self-trust and testimonial trust are the same kind. See (d). |
| F3 | Popper "left the theorist's own honesty to methodological exhortation". | **CONTRADICTED** by Popper's own institutional turn: "what we call 'scientific objectivity' is not a product of the individual scientist's impartiality, but a product of the social or public character of scientific method" (*Open Society* II, ch. 23; Ledger L-08). Popper's answer to the honesty problem is arrangement, not exhortation. |
| F4 | Declining certification reallocates the certifying labour to the decliner. | VALID, and the paper's most defensible original observation. |

## Required findings

### (a) Is C3 entailed by C2? — §2, §3

No, not as worded. The strongest reading on which the entailment holds is:

> C2-strong: *for every interior state S and every pair of holdings h_faithful, h_drifted,
> S's occurrence is probabilistically independent of which holding the subject has.*

On C2-strong, C3 follows immediately — indeed trivially, because C2-strong for the
single-holding case simply *is* C3 for that case. The entailment is then valid and
uninformative: the paper's argumentative work has all been moved into C2, which is
asserted rather than argued, and which no longer follows from A3-A4.

The draft's wording does not earn C2-strong. §2 argues from mechanism — "no step of drift
involves deception or decision, so no step produces a warning" — which yields only
C2-weak: no *dedicated warning at the moment of drift*. From C2-weak, C3 does not follow,
and two countermodels satisfy C2-weak while defeating C3:

1. **Re-derivation.** No warning accompanies drift, yet the inquirer who tries to
   reconstruct the compressed content and fails has an interior state that carries
   fidelity information.
2. **Aggregation.** Grant that no single holding feels different (this even satisfies
   C2-strong at the level of individual holdings). The double, who arranges life so that
   nothing can tell them they are wrong, encounters *fewer unresolved anomalies* than the
   inquirer. Frequency of felt friction is an interior state of the person that carries
   fidelity information about the person's holdings as a set, without any single holding
   feeling different. C2-strong is a claim about holdings; C3 is a claim about persons;
   the draft slides between them.

A third defeater is external rather than logical: felt certainty does not carry *zero*
information. Confidence and accuracy are positively, if imperfectly, associated
(Ledger L-30, L-31), which contradicts §3's "its evidential value is exactly zero".
"Uninformative" is the wrong idealisation; "insufficient to terminate a chain, and
systematically manipulable by the very process that produces drift" is defensible and is
all the paper needs.

Consequence for the elimination, which the author should see before choosing a repair:
C3's strength is load-bearing twice over. Weaken C3 to "interior marks carry too little
information to terminate a chain" and step D1 can no longer discard candidates by
*sharing*; the elimination becomes comparative, and §5's "only" (P3) is unavailable on
those grounds alone. Keep C3 at full strength and it is question-begging in §2 and false
as an empirical claim in §3. This dilemma, not the missing premise, is the real exposure.

### (b) The non-entailment lemma — §4

Logical independence is **not sufficient** for "never access itself". Independence in the
logical sense is fully compatible with strong probabilistic dependence — and the draft
asserts that dependence one paragraph later ("typically *excellent* evidence"). From
independence alone the lemma delivers exactly one conclusion: certification does not
*entail* fidelity, so it is never a *guarantee*. The stronger claims the elimination uses
("never access itself"; cannot terminate a chain) need the empirical premise the draft
does state but does not defend — that certification procedures "examine renderings against
other renderings … never against the unrendered invariant."

That premise faces a fork, and both branches cost the paper something:

- **Read empirically, it is false in cases.** Metrological calibration chains terminate in
  a physical realisation of a definition rather than in another certificate; mechanical
  proof checking compares a proof object to axioms without a human rendering in the loop;
  blinded proficiency testing compares a laboratory's output to a value the laboratory
  does not hold. Under P2's STRIKE line, the question is whether such a case is an
  *enduring custodial practice* monitoring fidelity *directly*. Metrological traceability
  is the strongest candidate and it is a real custodial practice; I record it as meeting
  P2's STRIKE line only on the reading of "monitor fidelity directly" that the paper's own
  C1 forbids — which is the point of the fork.
- **Read analytically via C1** (every comparison a finite mind makes is
  rendering-to-rendering), it is unfalsifiable and **self-applying**: the refuser's "no"
  is also a rendering, its precommitment is known through a record, and its independence
  is attested by an inspection which is itself a rendering. The lemma then disqualifies
  the residue along with the custodian. §8.1's reply does not block this: the reply says
  refuserhood is "exhibited or absent" and checkable by inspection of the arrangement, but
  inspection of an arrangement is precisely a certification procedure comparing renderings
  to renderings.

The way out is available but changes the paper's shape: a refuser's epistemic value is not
that it *reports* fidelity but that it *couples* the outcome to something outside the
inquirer's control. That is a causal-reliability claim, not a claim about the logic of
certification — i.e. the lemma's rescue is externalist, which is awkward given that
externalist warrant is also the survivor that defeats the uniqueness claim in (c).

Does "typically excellent evidence" undercut the lemma's use in the elimination? Not the
lemma itself, which is about terminal grounding. It undercuts **D1**: if certification is
excellent evidence, then discarding it because the double *could* hold it is a modal
standard, and the same modal standard discards the refuser (a double can hold a
preregistration too). The concession and the elimination are running on two different
notions of "shares".

### (c) The uniqueness claim — §5

Not exhaustive. Six candidate grounds the paper does not name, each tested for
(a) does the double share it, (b) is it already a refuser under i-iv, (c) can it terminate
a chain under C1-C3.

1. **Reliabilist/externalist warrant.** (a) The double does *not* share it: warrant on this
   view is a matter of the belief-forming process's reliability, and the double's process
   is unreliable by hypothesis — this is the standard externalist verdict on the
   indistinguishable pair (Ledger L-20, L-21). (b) It is *not* a refuser: reliability has
   no verdict conditions to fix in advance (clause i inapplicable), returns no negative
   verdict (iii fails), and need not be inspectable by anyone (iv fails). (c) It
   terminates chains by design; that is externalism's central selling point. **Distinct
   survivor. P3's STRIKE line is met.**
2. **Track record and calibration.** (a) Not shared in the long run, if outcomes are
   scored. (b) Largely collapses into i-iv once the scoring is recorded and inspectable —
   an outcome-scored record *is* a refuser. (c) Cannot terminate a chain non-circularly:
   using the record to certify the faculty that produced it is Alston's epistemic
   circularity (Ledger L-24). **Collapses into i-iv; P3's AMEND line, not STRIKE.** §5
   should name it and show the collapse.
3. **Intersubjective agreement without a custodian.** (a) *Shared* — shared delusion and
   echo chambers are the standard case. Eliminated as stated. But Longino's conditions
   (avenues for criticism, shared standards, uptake, tempered equality of intellectual
   authority) are agreement-plus-structure, and that structure is refuser-shaped
   (Ledger L-11, L-12): a community-level refuser. **Collapses into i-iv, and occupies
   the ground first** — which is a novelty problem (probe 2), not a validity problem.
4. **Coherence.** (a) Shared; §3 concedes it ("the coherence of the system"). Correctly
   eliminated.
5. **Wittgensteinian hinges.** (a) Shared — the double has hinges too. (b) Not refusers:
   hinges are precisely what is exempt from test. (c) They *do* terminate chains: "the end
   is not an ungrounded presupposition: it is an ungrounded way of acting" (*On Certainty*
   §110; Ledger L-15). This is not a survivor of the *discrimination* test, but it defeats
   D4's "terminally grounds in it and in nothing else": hinges show that *terminating a
   chain* and *discriminating inquirer from double* are two different jobs, and the
   conjecture conflates them. A criterion that discriminates need not be a terminus, and
   the paper's foundational vocabulary ("terminally", "nothing else") is what forces the
   conflation.
6. **Peircean convergence under external constraint.** (a) Not shared: the double's beliefs
   are not determined by "some external permanency". (b) Very close to i-iv but not
   identical: Peirce's constraint is not *fixed in advance by the inquirer*, is not
   *inspectable* as an arrangement, and returns no verdict at a moment — it operates as a
   limit over the community's history. (c) It terminates by convergence rather than by
   adjudication. **Distinct survivor in the terminus sense, and a prior occupant of the
   criterion** (Ledger L-06, L-07).

Verdict on (c): the elimination is not exhaustive; at least one candidate (1) satisfies all
three of P3's STRIKE conditions, and candidate (6) satisfies them on the terminus reading.
Two further candidates (2, 3) satisfy P3's AMEND condition, and one (5) breaks D4's
"nothing else" independently.

### (d) The §7 symmetry and Zagzebski

It does not follow from §§3-4 jointly in the form §7 needs, and the form it does follow in
is redundant.

- *Narrow reading* ("self-certification is not access"): follows trivially from C4 plus the
  observation that a self-report is a certification. But it adds nothing to B4, which
  already disqualified interior verdicts. On this reading §7's advertised novelty — "the
  conclusion neither drew" — is a corollary of the paper's own §3.
- *Strong reading* ("self-trust has no standing that testimonial trust lacks"): requires the
  premise that self-trust and testimonial trust are the same kind. Zagzebski argues the
  converse relation: epistemic self-trust is "rational and inescapable", "epistemic
  self-reliance is incoherent", and "consistent self-trust commits us to trust in others"
  (Ledger L-17, L-18). Two consequences.
  1. Direction. Zagzebski's asymmetry is about *inescapability*, not about fidelity
     information: self-trust cannot be coherently abandoned, because abandoning it is an
     exercise of it. That asymmetry survives C1-C3 untouched, and §7 concedes it in its
     own last clause — "the seeker's remaining sovereignty is architectural: they choose
     what to build". Choosing what to build, before knowing what it will say, *is* an act
     of self-trust that the paper cannot eliminate and does not want to.
  2. Therefore the symmetry claim must be indexed to a level. At the *verdict* level the
     symmetry holds: neither the custodian's stamp nor the seeker's certainty is access.
     At the *architectural* level it fails: self-trust is rationally required and
     testimonial trust is not, on pain of the incoherence Zagzebski identifies. The draft
     states the symmetry unindexed, and unindexed it is refuted by the draft's own
     penultimate sentence.
- Additionally, Zagzebski's preemption thesis — "The fact that an authority… [testifies]
  that p is a reason for me to believe that p which replaces my other reasons relevant to
  p and is not simply added to them" (Zagzebski 2012: 107; Ledger L-19) — is the correct
  target for §4, and the draft's "strong preemptionist readings of authority are the direct
  target of the non-entailment lemma" (§9) is right but undeveloped. The lemma does not
  touch preemption as Zagzebski defends it, because her defence is not that authorization
  monitors fidelity; it is that deference is what conscientious self-trust recommends. The
  lemma and the preemption thesis can both be true.

### (e) The regress reply — §8.1

"A regress of auditable links is called a practice" renames the objection rather than
answering it, taken alone; the reply's weight is carried entirely by its third leg, and
that leg contradicts the conjecture.

- Leg 1 (refuserhood is exhibited, not conferred) does not address the regress, it
  relocates it: whether clause (i) is satisfied is known through a record, and the record's
  fidelity is exactly what is in question under C1-C2.
- Leg 2 (public, diachronic, auditable links) states a genuine asymmetry with the interior
  regress — extensibility by other parties — but an infinite extensible regress is still a
  regress; what makes it benign is that nobody needs to complete it, which is a pragmatic,
  not a logical, answer. Calling it "a practice" is a name for that pragmatic stopping.
- Leg 3 concedes the pragmatic fixed point: "at some depth the seeker relies on unrefused
  instruments", marked as assumption. That concession is **inconsistent with D4's
  "terminally grounds in it and in nothing else"**: if trustworthiness at depth *n* rests
  on unrefused assumed instruments, it grounds partly in those. Under P9 the question is
  whether a rewording removes "terminally" without losing the demarcation; it does — the
  criterion survives intact as a *discriminating* claim (the refuser is the only feature
  that discriminates the inquirer from the double) and loses only its foundationalist
  gloss. Demarcation does not require foundational terminality; Popper's own criterion
  never did.

### (f) The holism reply — §8.2

Yes, "spent honestly" reintroduces an interior judgment as worded — the word is a
character term, and §8.3 has just disqualified character terms as inspectable only from
inside. But the objection is repairable, because a behavioural operationalisation of
"honest deflection" already exists and the draft's own sources supply it: Lakatos's
distinction between progressive and degenerating problemshifts turns on whether the
modified programme predicts novel facts, and Popper's condition on auxiliary hypotheses
turns on whether the modification decreases the theory's degree of falsifiability
(Ledger L-09, L-10). Both are properties of the deflection's *consequences*, judged by
others from the record — no interior access required. What survives of the objection is
that the judgment is *contestable*, not that it is interior; and contestable-by-others is
what clause (iv) asks for. P10 lands on its AMEND line; the operationalisation must be
written into 8.2, and "spent honestly" must go.

### (g) Clause (iv) versus clause (ii), and the builder

They are jointly satisfiable, so P4's STRIKE line is not met: clause (ii) requires
independence *at the moment of adjudication*, not independence of origin, and Rule 3
requires the inquirer to build before the outcome is known. Precommitment plus inspection
is a coherent, common arrangement (a preregistered analysis, a sealed proof checker).

The condition under which the builder's choice contaminates the verdict is informational,
and it is what the clauses fail to state:

> **Contamination condition.** The verdict is contaminated iff the builder's selection of
> E's verdict conditions was correlated with the builder's expectation of the outcome — i.e.
> iff, conditional on the claim being false, E's probability of returning "no" was made low
> by the builder's choice.

This has two consequences for the four clauses.

- **Clause (iii) is too weak.** "Capable of returning a negative verdict" is satisfied by
  any test with non-zero refusal probability, including a test with negligible power. An
  underpowered preregistered study satisfies i-iv completely and is an applause machine
  with a certificate. (iii) must be strengthened to a severity condition: E's probability
  of returning "no" *if the claim is false* must be substantial and stated. Note where that
  lands the paper: Mayo's severity requirement, at the level of the arrangement rather than
  the test (Ledger L-13, L-14) — see Part 3(b)(5).
- **Clause (i) is too narrow.** "Fixed before the outcome was known" is one implementation
  of the general condition, which is informational: *the verdict conditions were selected
  without information about the outcome*. Blinding is the other implementation — an
  adversarial audit designed after the fact by a party blind to the results satisfies the
  general condition and violates (i) as written. Generalising (i) costs nothing and buys
  the whole blinding literature.

### (h) Joint consistency: "single variable", scope conditions, rational deference

Not jointly consistent as worded. Formally: D4 says trustworthiness depends on refuser
presence *and nothing else*; §4 says deference to certification is the rational policy for
almost all persons on almost all questions; §6 says the method is "absurd as a policy for
ordinary life". If D4 is true, then almost all ordinary belief is untrustworthy — and §4's
concession is then a claim that it is rational to hold untrustworthy beliefs, which is
consistent only if "trustworthy" and "rationally held" are decoupled. The draft never
decouples them and cannot afford to: §5's whole point is that trustworthiness is what the
seeker wants.

There is a second inconsistency inside D4 alone. §5 says a refuser "reports survival of a
test whose severity is bounded and stated", and §8.2 makes the discriminating fact
diachronic and behavioural. Trustworthiness then depends on at least three things:
refuser presence, refuser severity, and the record of deflections. "A single variable" is
false by the paper's own lights.

What must yield is **"depends on a single variable"**. The scope conditions are defensible
and should be written into the conjecture rather than left in §6; the deference concession
is correct and is the paper's best inoculation against a skeptical reading. Replacement
wording is given in Part 3(a).


---

# Part 2 — The sweep

## Verification standard applied

A row is marked **verified = yes** only where a resolvable locator was retrieved *and* the
quoted words were read in that retrieval. Where only metadata resolved (Crossref DOI,
title, journal, pages) or where the words were seen only in a source quoting the original,
the row is marked **verified = no** and says what was confirmed. 88 rows: **72 verified,
16 not**. Of the 16, none is the sole support for a STRIKE except where explicitly flagged
in Part 3, and one row (L-15, Popper's *Open Society* passage) is marked non-binding under
the kit's own step-4 rule despite three independent secondary sources agreeing verbatim.

Ledger: `source-verification-ledger.csv`. Territory detail:
`sweep-double-and-internalism.md`, `sweep-instruments-and-precommitment.md`.

## Counts per territory

| Territory | rows | occupying | contradicting | neutral | verified |
|---|---|---|---|---|---|
| T1 Cartesian method scholarship and existing reruns | 6 | 1 | 2 | 3 | 6/6 |
| T2 Popper: rules as decisions, scientific honesty | 3 | 2 | 1 | 0 | 2/3 |
| T3 Lakatos: ad hoc rescue, honesty code | 2 | 2 | 0 | 0 | 2/2 |
| T4 Peirce, *The Fixation of Belief* | 4 | 4 | 0 | 0 | 4/4 |
| T5 Longino: critical contextual empiricism | 2 | 2 | 0 | 0 | 2/2 |
| T6 Mayo: severity and the severe tester | 2 | 1 | 1 | 0 | 2/2 |
| T7 New evil demon; internalism vs externalism | 15 | 6 | 7 | 2 | 11/15 |
| T8 Alston: epistemic circularity, track records | 6 | 4 | 2 | 0 | 4/6 |
| T9 Self-deception: zero or reduced information | 13 | 4 | 8 | 1 | 11/13 |
| T10 Epistemic dependence and preemption | 2 | 0 | 2 | 0 | 2/2 |
| T11 Elster: precommitment, Ulysses contracts | 4 | 2 | 1 | 1 | 2/4 |
| T12 Adversarial collaboration | 3 | 2 | 0 | 1 | 2/3 |
| T13 Preregistration and registered reports | 11 | 9 | 0 | 2 | 9/11 |
| T14 Laudan 1983 on demarcation | 1 | 0 | 0 | 1 | 0/1 |
| T15 Wittgensteinian hinges | 2 | 1 | 0 | 1 | 2/2 |
| T16 Audit theory and mechanism design | 11 | 6 | 4 | 1 | 10/11 |
| T17 Reference-list locator audit | 1 | 0 | 0 | 1 | 1/1 |
| **Total** | **88** | **46** | **28** | **14** | **72/88** |

"Occupying" means: the source already holds ground the draft claims or needs. Note the
shape of the result — occupation is heaviest exactly where the draft claims novelty
(T4, T5, T13, T16), and contradiction is heaviest exactly where the draft's premises are
strongest-stated (T7, T9).

## Territory findings

**T1 Cartesian method scholarship.** The four rules are quoted accurately except Rule 3.
The draft says Descartes "ordered inquiry by the structure of the subject matter"; the text
ends "assigning in thought a certain order even to those objects which in their own nature
do not stand in a relation of antecedence and sequence" (L-02) — an ordering *decision*,
which is what the draft claims to be inverting. Two further findings. Descartes states the
no-independent-check problem himself: "there cannot be another faculty both as trustworthy
as the natural light and also capable of showing me that such things are not true" (L-05).
And on *reruns*: the paper's nearest ally already rejected the starting point — Peirce
"opposed and attacked all forms of epistemological foundationalism and in particular all
forms of Cartesianism" (L-28). A referee will ask why the paper adopts a form its own
tradition discarded.

**T2 Popper.** The draft's §7 claim that Popper "left the theorist's own honesty to
methodological exhortation" is contradicted at the level of Popper's own text: objectivity
"lies in the fact that they can be inter-subjectively tested" (Popper 1934 [2002]: 22,
L-14), and SEP records the decisional character of the rules (L-16). The stronger
occupying passage — objectivity as "a product of the social or public character of
scientific method" rather than of individual impartiality (*Open Society* II, ch. 23) — is
recorded as **non-binding** (L-15) because the primary was not retrieved; three independent
secondary sources report it identically, and the author should resolve it by hand before
relying on it, because it is the single most damaging quotation in this sweep for the
paper's novelty claim.

**T3 Lakatos.** Both rows occupy the ground §8.2 needs: the unit of evaluation is "the
sequence of theories, the research programme" (L-11), and Popper's ad hoc condition
(L-10) already gives a behavioural test for a dishonest deflection. §8.2's "spent
honestly" has a fifty-year-old operationalisation the draft does not use.

**T4 Peirce.** Four occupying rows, all primary and public-domain. Peirce runs a
successive disqualification of tenacity, authority, and the a priori method (L-09), and
lands on a method characterised exactly as the draft characterises a refuser: "our beliefs
may be determined by nothing human, but by some external permanency — by something upon
which our thinking has no effect" (L-06) — clause (ii); "It must be something which
affects, or might affect, every man" (L-07) — clause (iv). And he closes the door the
draft's §7 claims to close first: private inspiration "is only a form of the method of
tenacity" (L-08).

**T5 Longino.** A method of inquiry is "objective to the degree that it permits
transformative criticism" (L-12), with four conditions: avenues for criticism, shared
standards, uptake, equality of intellectual authority (L-13). This is the criterion
applied to arrangements rather than theories, at community scale, in 1990.

**T6 Mayo.** The severity requirement is the correct name for what clause (iii) is
reaching for (L-17). And the "one level up" claim is contradicted by Mayo's own scope:
"It is the entire procedure which needs to be stringent: audited (p. 269), multi-tested
(p. 99, 301)" (L-18).

**T7 New evil demon.** The construct is the literature's core case: "we compare subjects
who know or justifiably believe to their internal duplicates stipulated to be
systematically deceived" (D-03). And the paper's inference has a standing answer:
"Externalists typically respond by denying that the deceived subjects have justification"
(D-04, confirmed independently in my own retrieval as L-23). Four distinct forms of the
answer are recorded (flat denial; evidence-as-knowledge, D-06; two-kinds-of-reliability
via indexical reliabilism, D-08; the excuse manoeuvre, D-10, D-13). Indistinguishability
is *granted* in this literature and the paper's conclusion is *refused*.

**T8 Alston.** Epistemic circularity occupies §4's lemma in the reliability register, but
the field's own reading blunts the draft's use of it: "this problem is not specific to
reliabilism (Cohen 2002)" — it afflicts every theory permitting basic justification
(L-25). A predicament that is universal cannot demote one candidate relative to another,
which is what §§3-4 need it to do.

**T9 Self-deception.** Eight contradicting rows. The standard characterisation of the
double *includes a trace*: the self-deceiver "may display behavior suggesting some
awareness of the truth" (L-26). Confidence is positively associated with accuracy — "when
one is confident, one is more likely to be correct" (Fleming & Lau 2014, L-27) — and the
association is fair-arrangement-conditional in the eyewitness case (D-rows), and can
*invert* for consensually-wrong items. "Exactly zero" is not the literature's finding in
any form; the literature's finding is *reduced, and conditional on the arrangement*, which
is a better thesis for the paper than the one it asserts.

**T10 Epistemic dependence and preemption.** Both rows contradict. Zagzebski's preemption
thesis (L-21) is the position §4 must engage; her self-trust argument (L-22) runs opposite
to §7's symmetry.

**T11 Elster.** Nothing was quoted from Elster: neither monograph has retrievable text
inside the allowlist, and the lane explicitly refused to promote a search snippet to
evidence. The territory is therefore recorded as occupied-in-outline only. One row
(Loi 2026, arXiv preprint, non-peer-reviewed, I-17/I-18) applies precommitment to inquiry
and argues, like Rubin, that the epistemic load is carried by inspectability and
contestability rather than by ex-ante specification.

**T12 Adversarial collaboration.** The arrangement is described as requiring parties to
"agree on empirical tests for resolving a dispute" in advance, with a named arbiter
(I-12, I-13; abstract-level only). This is clauses (i)-(iii) in practice, from 2001.

**T13 Preregistration.** Nine occupying rows and no contradicting ones. All four clauses
appear: (i) "committing to analytic steps without advance knowledge of the research
outcomes" (I-01); (ii) "selection of tests is not influenced by the observed data"
(I-03); (iii) in-principle acceptance means "publication of study outcomes is guaranteed
provided the authors adhere to the approved protocol" (I-09) — i.e. a "no" can be
published; (iv) "posting the analysis plan to an independent registry" (I-02). Nosek et
al. also hold the *defensible* version of C3: postdiction "can produce psychological
overconfidence in the resulting findings" (I-05).

**T14 Laudan.** Locator confirmed via SEP's bibliography; the p.125 wording is secondary
only (L-29). §9's use of Laudan is unaffected either way.

**T15 Hinges.** *On Certainty* §110: "the end is not an ungrounded presupposition: it is an
ungrounded way of acting" (L-19). A chain-terminator that is a practice and not a
proposition, arrived at by pressing doubt to its limit.

**T16 Audit theory and mechanism design.** Clause (iv) already has a formal treatment:
credibility is defined over deviations "undetectable to the bidders" (I-21), and the
credible-mechanism results show detectability is a *design dial* with a price, not a binary
property (I-22). CONSORT 2010 states clause (ii) more sharply than the draft does —
"failure to separate creation and concealment of the allocation sequence from assignment to
study group may introduce bias" (I-24) — and it also supplies a measured third-person
signal of drift: "inadequate or unclear allocation concealment yielded 31% larger estimates
of effect" (I-26). The strongest contradicting rows in this territory are Rubin 2020 and
Lakens 2019: "preregistered a priori hypotheses can undergo less severe tests than
non-preregistered post hoc hypotheses" (I-28) and "preregistration does not automatically
increase the severity of a test" (I-29). Clause (i), as written, is neither necessary nor
sufficient for what the paper wants it to do.

**T17 Reference-list audit.** Every journal and book locator in the draft's reference list
resolves as printed (L-30). No citation errors. Two corrections are needed to citations the
draft does *not* yet make but will: the new evil demon paper is Cohen (1984) "Justification
and truth", *Philosophical Studies* 46(3):279-295, and the 1983 paper is **Lehrer & Cohen**
(that author order), *Synthese* 55(2):191-207.

## What could not be verified

Not retrieved as full text, and therefore not quoted from (or quoted only as flagged):
Cohen 1984 and Lehrer & Cohen 1983 (Springer paywall; the NED characterisation rests on
SEP's report, read directly); Alston 1986 and Alston 1993 (no OA route; Alston's words
appear only as quoted by Westphal, with Alston's own locator EC pp. 12-13); Sosa 1993;
Lyons 2013; Littlejohn's "A Plea for Epistemic Excuses" (philarchive and philpapers both
blocked); Bergmann 2004; Comesaña 2002 (abstract only); Mele 2001 and Trivers 2011
(monographs, no OA text — Mele's position via SEP, nothing rests on Trivers);
von Hippel & Trivers 2011 (abstract only; the open commentary was not reachable);
Koriat 2008 and 2012 (deliberately not counted); Chambers 2013 and Chambers & Tzavella
2022 (nothing quoted); Mellers et al. 2001 (abstract only); Clark & Tetlock 2023;
**Elster 1979 and 2000 (nothing quoted at all)**; the IESBA Code, PCAOB and ISA primary
standards (domains outside the allowlist, so clause (iii) in audit standards — the capacity
to issue an adverse opinion — is unconfirmed at primary); Popper's *Open Society* passage
(L-15, secondary agreement only); Laudan's p.125 wording (L-29, secondary only);
Dewey's *Quest for Certainty* p.204 (secondary only, and not present on Gutenberg).

Two limits worth stating plainly. First, the philosophy monographs that matter most here —
Popper's *Logic of Scientific Discovery* §§9-11 and 20, *Realism and the Aim of Science*,
Longino 1990 and 2002, Mayo 2018, Zagzebski 2012, Elster, Alston 1993 — are not
retrievable in full inside this network, so their positions are verified through primary
passages quoted in retrieved secondary sources with page locators, not through my own
reading of the books. Second, the paper's companion ("elsewhere", §2) does not exist for
this audit and has been treated throughout as an unsupported forward reference; §2's
mediation premise is assessed on what §2 itself says.

## The five novelty probes

**Probe 1 — has anyone run the Cartesian eliminative form and arrived at a procedure or
arrangement as the residue rather than a proposition? YES.**
Nearest source, Peirce 1877, §4, after disqualifying tenacity, authority, and the a priori
method in turn: "it is necessary that a method should be found by which our beliefs may be
determined by nothing human, but by some external permanency — by something upon which our
thinking has no effect" (L-06, primary, verified). The residue is a *method* characterised
by outside-control. Corroborating: Wittgenstein, *On Certainty* §110 — "the end is not an
ungrounded presupposition: it is an ungrounded way of acting" (L-19); Dewey 1929: 204,
secondary only — the quest for certainty is exchanged for method, "the thing most worth
winning". Qualification, recorded because it is the author's only remaining foothold:
none of these runs *Descartes'* elimination under a mediation premise, and none uses an
indistinguishable double as the eliminating instrument. The eliminative *form* is occupied;
the *particular eliminator* is not.

**Probe 2 — has anyone relocated falsifiability from theories to the inquirer's
arrangement as the terminal ground of trustworthiness, in so many words or in substance?
YES, in substance, three times over.**
Nearest sources: Peirce 1877 (L-06, L-07) makes external, non-human determination the
mark of the one surviving method; Longino 1990: 76 — a method is "objective to the degree
that it permits transformative criticism" (L-12), with four structural conditions (L-13);
and Popper himself, "the objectivity of scientific statements lies in the fact that they
can be inter-subjectively tested" (1934 [2002]: 22, L-14), with the stronger *Open Society*
formulation recorded as non-binding (L-15). The draft's §1 already concedes the criterion
is Popper's; the sweep shows the *relocation* is Popper's too.

**Probe 3 — has anyone argued that disqualifying testimonial authority entails, by
symmetry, disqualifying self-certification, against Zagzebski's reverse argument? PARTIAL,
nearer to yes than the draft assumes.**
Nearest source: Peirce 1877, §4 — private inspiration "is only a form of the method of
tenacity, in which the conception of truth as something public is not yet developed"
(L-08). That is the symmetric collapse: the interior route is reduced to a method already
disqualified, on the ground that it is not public. What is *not* found is an argument that
takes the disqualification of authority as its premise and derives the disqualification of
self-certification as its conclusion, against Zagzebski. Alston's epistemic circularity
gives the parity in a different register (T8), and the field reads that parity as benign
(L-25). The route is unoccupied; the conclusion is not.

**Probe 4 — is C3, as stated, the new evil demon problem, such that the double is a known
figure whose consequences are already mapped? YES in substance; and the literature contains
a standing refutation of the paper's inference.**
Nearest source for the construct: "we compare subjects who know or justifiably believe to
their internal duplicates stipulated to be systematically deceived" (D-03). Nearest source
for the refutation: "Externalists typically respond by denying that the deceived subjects
have justification" (D-04 / L-23). Sub-answers: **(4a)** the arrangement conclusion is
*partly* pre-owned — process reliabilism already locates justification outside the interior,
in "the reliability of the process(es) which cause the belief in question" (D-07 / L-24) —
though the specific move to a *third-party-inspectable* arrangement (clause iv) is not
standard currency there. **(4b) Yes, a standing refutation exists**, in at least four
independent forms, and the draft engages none of them. Strict identity is denied: the
demon victim is deceived by an external agent about perception, the double is self-deceived
about fidelity, and the modal profiles differ. The dialectic, however, is the same
dialectic, and the paper enters it without saying so.

**Probe 5 — has anyone proposed clauses materially equivalent to (i)-(iv) as a definition?
YES, twice, in different vocabularies.**
Nearest source, preregistration: (i) "committing to analytic steps without advance
knowledge of the research outcomes" (I-01); (ii) "selection of tests is not influenced by
the observed data, and all conducted tests are knowable" (I-03); (iii) in-principle
acceptance guarantees publication "provided the authors adhere to the approved protocol"
(I-09); (iv) "posting the analysis plan to an independent registry" (I-02). All four
clauses, no omissions, in one 2018 PNAS paper and one 2017 manifesto. Nearest source,
formal: credible-mechanism theory defines the operator's deviations as those "undetectable
to the bidders" (I-21) and prices detectability as a design constraint (I-22) — clause (iv)
as a mathematical primitive. CONSORT 2010 states clause (ii) as an engineering requirement
(I-24) and clause (iii) via independent monitoring (I-25). What no source states is the
*conjunction as a criterion of trustworthy inquiry in general*, and that is the honest
residue of probe 5: the clauses are occupied severally, the generalisation is not.


---

# Part 3 — The disposition

Every verdict below cites the audit step (Part 1), the ledger row (Part 2), and the
PRE-COMMITMENT criterion it applies. Where a criterion's STRIKE line was not tested, that
is stated rather than resolved in the claim's favour.

## (a) Verdict per claim

| Claim | Criterion | Verdict | Ground |
|---|---|---|---|
| Refusability conjecture (informal, §1) | P12 | **AMEND** (replacement below) | Audit (h): "single variable" false by the draft's own lights; scope restriction unstated |
| Refusability conjecture (formal, §5) | P3, P4, P9 | **AMEND** (replacement below), with the uniqueness clause struck | Audit (c), (e), (g); L-24, L-23, L-19 |
| C2 → C3 entailment (§2, §3) | P1 | **STRIKE** the entailment; C3 survives amended | Audit (a); L-26, L-27 (countermodels satisfying C2 with interior fidelity information) |
| Non-entailment lemma (§4) | P2 | **AMEND** to logical-plus-empirical | Audit (b); STRIKE line untested, see note |
| Uniqueness ("the only candidate", §5) | P3 | **STRIKE** | Audit (c); L-24/D-07 and L-23/D-04 |
| Rule 1 (§6) | P11 | **AMEND** (paraphrase and force) | Audit E1, B1; L-01 |
| Rule 2 (§6) | P11 | **KEEP** | Audit E2; primary text matches |
| Rule 3 (§6) | P11 | **AMEND** (paraphrase corrected with citation) | Audit E3; L-02 |
| Rule 4 (§6) | P11 | **KEEP** | Audit E4; L-03 |
| §7 terminus (symmetry) | P5, P7 | **AMEND** (indexed to the verdict level; Zagzebski engaged; route credited) | Audit (d); L-22, L-21, L-08 |
| 8.1 regress | P9 | **AMEND** ("terminally … nothing else" removed; chain written) | Audit (e); L-25 |
| 8.2 holism | P10 | **AMEND** ("spent honestly" replaced by a behavioural test) | Audit (f); L-10, L-11 |
| 8.3 redundancy | P6 | **STRIKE** as an answer; replaced by a positioning paragraph | Probes 1-2; L-06, L-07, L-09, L-12, L-14 |
| 8.4 invariance premise | — | **KEEP** | Audit C7; no criterion met |
| 8.5 self-application | — | **AMEND** (forbidden case restated with a strength qualifier) | Audit (a); L-27 |
| Novelty of the eliminative route (§1, §8.3) | P6 | **STRIKE** | Probe 1 YES and probe 2 YES; L-06/L-07/L-09 is a single verified source running an elimination to an arrangement-type residue |
| Novelty of the terminus (§7) | P7 | **AMEND** (credit the conclusion, claim only the route) | Probe 3 PARTIAL; L-08 |
| C3 is not already the new evil demon problem (§2) | P8 | **STRIKE** | Probe 4 YES and 4b YES; L-23/D-04 |
| Joint consistency (§4, §5, §6) | P12 | **STRIKE** on "depends on a single variable" | Audit (h) |

**Note on P2's untested STRIKE line.** P2 strikes if a verified source shows an enduring
custodial practice monitoring fidelity *directly*. The strongest candidate is metrological
traceability, where a calibration chain terminates in a physical realisation of a
definition rather than in a further certificate. I did not verify any metrology primary
source, so the line is **untested, not failed**; the AMEND line is met independently
(Audit (b)), so the lemma is amended either way, but the author should know that a
verified metrology row could convert this to STRIKE. The adjacent verified finding is that
drift has measurable *third-person* signals — "inadequate or unclear allocation concealment
yielded 31% larger estimates of effect" (I-26) — which bears on C2, not on P2.

### Replacement wording

**Conjecture, informal (§1) and formal (§5), replacing both.**

> **Refusability conjecture.** For a mind that meets truth only through stand-ins, where
> stand-ins fail silently and felt certainty is weak, arrangement-dependent evidence, an
> inquiry's outcomes are trustworthy only if its arrangement contains an element E such
> that: (i) E's verdict conditions were selected without information about the outcome —
> by precommitment, by blinding, or by delegation to a party ignorant of the outcome;
> (ii) E's verdict, at the moment of adjudication, is causally independent of the
> inquirer's preferences; (iii) E's probability of returning a negative verdict,
> conditional on the claim being false, is substantial and stated; and (iv) E's operation
> and record are inspectable by parties other than the inquirer, and the cost to an
> operator of an undetectable deviation from E's stated operation is stated. The condition
> is necessary and not sufficient; it is offered as the feature that discriminates the
> inquirer from the self-deceived double, not as the whole ground of trustworthiness and
> not as a terminus; and it is offered for the cases in which error is costly and the
> inquirer would otherwise be the sole judge.

Four changes, each forced by a criterion: "the only variable" and "terminally grounds in
it and in nothing else" removed (P3 STRIKE, P9 AMEND, P12); (i) generalised from timing to
information (P4, I-28, I-29); (iii) strengthened from capability to severity (P4, L-17);
(iv) given a graded reading (P4, I-21, I-22); scope written in (P12).

**Corollary to be added after the clauses (the contamination condition, Audit (g)).**

> A refuser built by the inquirer is not thereby compromised: (ii) requires independence at
> the moment of adjudication, not independence of origin. The verdict is contaminated when,
> and only when, the builder's selection of E's verdict conditions was correlated with the
> builder's expectation of the outcome — that is, when the choice made E's probability of
> returning "no", conditional on the claim being false, low. This is why clause (i) is
> informational rather than temporal: an audit designed after the fact by a party blind to
> the results satisfies it, and a preregistration written by a party who already suspects
> the result may not.

**§2, (C3), replacing the paragraph beginning "The double is the personal face of (C2)"
(this is also the answer to draft note 2).**

> **(C3) The double.** Silent failure implies that no dedicated warning accompanies drift,
> and the self-deception literature adds that the states people treat as marks of having
> found something — vividness of insight, coherence of the system, years of work, love of
> the subject, willingness to suffer for it — are all exhibited by the self-deceived. What
> does not follow is that felt certainty carries no information. Confidence and accuracy
> are positively but weakly associated, and the association is conditional on the
> arrangement in which the confidence was formed: it holds where the test was fair,
> uncontaminated by suggestion, and recorded immediately, and it degrades, and for some
> classes of item inverts, otherwise (Fleming and Lau 2014; Wixted and Wells 2017). The
> premise this paper needs is accordingly weaker than indistinguishability, and better
> supported: interior marks are evidence whose weight is fixed by the arrangement that
> produced them, and an inquirer asking whether their own arrangement has drifted cannot
> read that weight from inside. Strict indistinguishability of the inquirer and the double
> is not assumed, and the argument does not require it.

**§7, replacing "Taking the elimination seriously has a symmetric cost … It is a
certification."**

> Two levels must be distinguished. At the level of the verdict the symmetry holds: a
> certification by a custodian and a certification by the seeker are the same kind of
> thing, namely a report, and neither is access. At the level of the architecture it does
> not: the seeker's own judgment is ineliminable, because choosing what to build before
> knowing what it will say is an exercise of self-trust, and no general policy of
> distrusting one's own judgment can be adopted without using it. Zagzebski (2012) presses
> this asymmetry in the opposite direction, arguing that epistemic self-reliance is
> incoherent and that consistent self-trust commits one to trust in others. The present
> argument does not deny that commitment and concedes the inescapability of self-trust in
> the architectural role. What it denies is narrower: that either self-trust or testimonial
> trust can do the verdict-level work of access. Peirce reached the same conclusion by a
> different route, treating private inspiration as "only a form of the method of tenacity"
> because the conception of truth as something public is missing from it; the route below
> is a Cartesian one, and only the route is claimed as new.

**§8.2, replacing "whether, across time and on the record, the deflections are spent
honestly or spent rendering the arrangement unrefusable".**

> whether, across the record, each deflection was followed by a new prohibition — some
> novel consequence the modified account forbids — or whether the deflections
> progressively reduced what the account forbids. A repair that escapes refutation without
> increasing what is forbidden is ad hoc in Popper's sense and marks a degenerating
> programme in Lakatos's, and the judgment is made by others from the deflection record,
> with no access to anyone's interior required. One cannot deflect one's way out of a
> visible deflection ledger; one can only decline to keep one, and the declining is the
> demarcating fact.

**§8.3, replacing the third sentence onward of the "Against Popper" and "Against the
preregistration movement" material.**

> The debts are larger than a first draft of this argument assumed. Peirce (1877) reaches a
> procedure by successive disqualification of candidate methods, and characterises the
> survivor exactly as this paper characterises a refuser: a method whose outcome is
> determined "by nothing human, but by some external permanency". Popper relocated
> objectivity from the individual's impartiality to the public character of method, and
> Longino (1990) made a method's openness to transformative criticism the measure of its
> objectivity, with four structural conditions. Preregistration and registered reports
> state all four clauses of the conjecture in operational form. What is left to this paper
> is neither the criterion nor the relocation nor the clauses severally, but the conditions
> under which a safeguard of this kind discriminates at all: an informational rather than
> temporal reading of precommitment, a severity requirement in place of bare negative
> capability, a graded rather than binary reading of inspectability, and the contamination
> condition that ties them together.

**§8.5, replacing "namely any demonstrated case of an inquirer reliably discriminable from
their double by interior or purely certificational marks".**

> namely any demonstrated case in which an inquirer's interior or purely certificational
> marks discriminate them from their double reliably enough to terminate a justification
> chain where error is costly. The weaker claim that such marks carry *some* information is
> not forbidden; it is granted in §2.

**§6, Rule 1 and Rule 3 paraphrases.**

> Rule 1: "…inverting Descartes' first rule, which was to accept nothing as true that he
> did not clearly and distinctly know to be such, "carefully to avoid precipitancy and
> prejudice" (*Discourse* II). The procedural half of Descartes' rule survives here; the
> interior criterion does not."
>
> Rule 3: "…inverting Descartes' third rule. Descartes conducted his thoughts "in such
> order that, by commencing with objects the simplest and easiest to know", he might ascend
> to the more complex, "assigning in thought a certain order even to those objects which in
> their own nature do not stand in a relation of antecedence and sequence" (*Discourse* II).
> The order is therefore already a methodological decision and not a reading of the subject
> matter; what is inverted is not the decision but its criterion — Descartes ordered by
> tractability, this method orders by exposure to one's own bias."

## The not-worth-writing criterion

PRE-COMMITMENT: *"The paper is withdrawn from the submission path (not from the record) if
P3 is STRIKE and P6 is STRIKE and P8 is STRIKE."*

P3 is STRIKE. P6 is STRIKE. P8 is STRIKE. **The criterion is met, and the paper as framed
is withdrawn from the submission path.** The prompt's own condition is met in the same
terms: the uniqueness claim fails, and probes 1, 2, and 4 are all occupied.

Because this is the consequential verdict, here is exactly what it rests on and what it
does not.

- **P3** rests on two rows I retrieved myself: justification "depends on the reliability of
  the process(es) which cause the belief in question" (L-24), and "Externalists typically
  respond by denying that the deceived subjects have justification" (L-23). Together these
  give a ground the double lacks, which is not a refuser under any of clauses i-iv, and
  which is designed to terminate chains. All three of P3's conditions are met.
- **P6** rests on Peirce 1877, primary and public-domain, read in full: the elimination of
  tenacity, authority, and the a priori method (L-09), landing on a method defined by
  determination "by nothing human, but by some external permanency" (L-06) which "must be
  something which affects, or might affect, every man" (L-07). One verified source, an
  elimination, an arrangement-type residue. What survives of the paper's claim, and it is
  not enough to save the novelty claim: Peirce's elimination ranges over methods of fixing
  belief rather than over candidate grounds under a mediation premise, and his eliminating
  instrument is the social impulse rather than an indistinguishable double.
- **P8** rests on L-23/D-04 plus the construct row D-03, with four independent forms of the
  externalist answer recorded. The paper does not cite this literature at all.
- **It does not rest** on the Popper *Open Society* passage (L-15, non-binding), on Dewey
  (secondary only), or on anything a sub-agent asserted without a locator I could resolve.

The paper is not withdrawn from the record, and the elimination's failure is itself a
result worth keeping in the file: the eliminative form, run honestly, terminates in ground
that is already occupied, and the occupation is by the same three authors the draft names
as debts.

## (b) The five draft notes

**Note 1 — does 8.1 need the worked auditable chain? Yes, and here it is in general
terms.** It is needed not because the reply is incomplete but because writing the chain is
what exposes the fixed point, and the fixed point is what forces the removal of
"terminally".

> A claim is registered with its analysis and its refutation condition, timestamped by a
> party that does not hold the data. The analysis is executed by a procedure whose inputs
> are fixed by content hash, so that a third party re-executing it obtains either a
> bit-identical result or a discrepancy. The procedure's own conformance is tested by a
> published suite containing cases with known answers, including at least one the
> procedure is known to fail, so that the suite can return "no". The re-execution is
> performed by a party with no stake in the outcome, whose report is published whether or
> not it agrees. At the depth where the re-executing party's own instruments are themselves
> unrefused — the compiler, the arithmetic, the instrument's calibration chain — the
> reliance is recorded as an assumption naming the instrument, not as a verification. Each
> link is extensible by a further party; none is terminal. What the chain buys is not a
> foundation but a located fixed point: a reader can say which instrument's failure this
> arrangement could not detect. That is weaker than "terminally grounds in it and in
> nothing else", and it is what the reply can actually support.

**Note 2 — tighten the C2→C3 step or soften it.** Soften. The tightening is not available:
the only reading of C2 that entails C3 is one on which C2 already asserts C3 for the
single-holding case (Audit (a)), and that reading is contradicted by the calibration
evidence (L-27) and by the standard characterisation of self-deception (L-26). Replacement
paragraph written above; cite Mele via the self-deception literature and cite the
confidence-accuracy work directly, because it is the evidence that sets the premise's
strength.

**Note 3 — formalism for clauses i-iv: resist or adopt?** Adopt, minimally, and not the
formalism the note fears. Do not formalise "trustworthiness"; formalise the safeguard,
where two of the three parameters already have literatures.

> Let *H* be the claim and *E* an element of the arrangement. Write
> σ(E,H) = P(E returns "no" | *H* false) for E's severity against *H*;
> δ(E) for the probability that a deviation from E's stated operation goes undetected by
> the inspecting parties; and S(E) = 1 just in case E's verdict conditions were selected
> without information about the outcome. E is a **discriminating safeguard** for *H* iff
> S(E) = 1, σ(E,H) ≥ σ\*, and δ(E) ≤ δ\*, for thresholds σ\* and δ\* stated by the inquiry.
> The double's arrangement is then any arrangement in which no E satisfies the three
> jointly: because σ ≈ 0 (an applause machine), because δ ≈ 1 (uninspectable), or because
> S = 0 (the standard was chosen after the fact).

This is minimal, promises no precision the concepts lack, and connects the clauses to
severity (L-17) and to credibility as formalised in mechanism design (I-21, I-22). It also
makes the Rubin/Lakens objection tractable rather than fatal: their point is exactly that
S(E) = 1 does not entail σ(E,H) ≥ σ\* (I-28, I-29).

**Note 4 — the companion paper.** Fold what is needed into §2 and drop the forward
reference. Two reasons, one principled and one procedural. Principled: §2 needs only the
*fact* of mediation, which it states in one paragraph and which no referee will contest;
the anatomy of layers does no work in this argument. Procedural: an unsupported "elsewhere"
in a paper whose thesis is that inspectability is the ground of trust is the paper failing
its own clause (iv), and a referee will say so in one line. If the layer anatomy matters
to the author, it is a separate paper that cites this one, never the reverse.

**Note 5 — the Mayo relation: show the "one level up" claim, or report that it cannot be
shown.** **It cannot be shown, and the claim as worded is contradicted.** Mayo's severity
requirement is not confined to a single test: "It is the entire procedure which needs to be
stringent: audited (p. 269), multi-tested (p. 99, 301)" (L-18), and her framework treats
biasing selection effects — the choosing and reporting of tests — as internal to the
computation of error probabilities. The arrangement level is therefore inside the
error-statistical account, not above it. What can honestly be written is a *special-case*
relation, and it should replace the "one level up" sentence in §9: the conjecture's clauses
are a qualitative statement of the conditions under which the whole procedure's error
probabilities are computable at all, offered for inquiries that have no statistical model
to compute them in. If the author wants a subsection, that is its content; it is a
concession, not a claim of higher ground.

## (c) The narrowed contribution, in one paragraph

Honest to the counts: 46 occupying rows against 28 contradicting, with occupation heaviest
in exactly the territories where novelty was claimed. **This is not a new argument, and it
is not a synthesis with a new terminus.** The eliminative route to a procedural residue is
Peirce's (1877), the relocation of the criterion from statements to the public character of
method is Popper's, the community-level specification is Longino's (1990), the clause set
is preregistration's (2017-2018), the severity requirement is Mayo's, and the
indistinguishable-double dialectic belongs to the new evil demon literature, which contains
a standing refusal of the paper's central inference. What is left is genuinely small and
genuinely unoccupied: a set of conditions under which a methodological safeguard
*discriminates* rather than merely exists — precommitment read informationally rather than
temporally, so that blinding and delegation count and timing alone does not; negative
capability strengthened to stated severity; inspectability graded by the cost of an
undetectable deviation; and the contamination condition that unifies them. That residue is
a contribution to the preregistration-and-severity debate, where Rubin and Lakens have
already shown that timing is neither necessary nor sufficient and no one has said what
should replace it. It is not a Descartes paper, it is not a paper about the residue of
doubt, and it is roughly one third of the present draft's length. On the present framing the
recommendation is not to write the paper; on that narrowed framing there is one worth
writing.

## (d) Title verdict

**Replace.** "The Residue of Doubt Is an Instrument: A Cartesian Elimination Ending in
Refusability" encodes in its main clause the two claims that were struck: that the
elimination is the paper's own (P6) and that its terminus is unoccupied (P3, P8). A title
cannot survive the failure of the claim it names. For the narrowed paper, and honouring the
constraint that the subtitle promise no more than the conclusion delivers — which is drift
detection, not access — the recommended title is:

> **When Does a Safeguard Discriminate? Precommitment, Severity, and Inspectability in the
> Design of Inquiry**

No subtitle claiming a terminus, no "residue", no "instrument". If the author keeps a
Cartesian frame anywhere, it belongs in a first-paragraph acknowledgement that the
eliminative route was run and arrived where Peirce arrived.

## (e) Venue, ranked (for the narrowed paper)

1. **Philosophy of Science** — the natural home for a criterion of when methodological
   safeguards carry epistemic weight, and the venue where severity and preregistration are
   live. Word limit verified from the current instructions: "Articles are limited to 9000
   words, inclusive of abstract, footnotes, in-text citations, figures and tables".
2. **Erkenntnis** — takes general-epistemology arguments with a methodological edge, and
   would accept the double/calibration material that *Philosophy of Science* might view as
   off-topic. Verified: "rarely accepts articles which exceed 10,000 words (including
   references, tables and figures)".
3. **Synthese** — broadest scope of the three and the least fussy about a paper that sits
   between epistemology and methodology; correspondingly the highest desk-reject risk for a
   paper whose contribution is a set of conditions. Its retrieved instructions page states
   no word limit (checked 2026-08-28).

Not recommended. *Episteme* would fit the self-trust material but not the methodology core
(its retrieved instructions page also states no word limit). *Studies in History and
Philosophy of Science* wants a historical or integrated-HPS contribution, and after the
Cartesian frame is dropped there is none. *Metaphilosophy* would take the original framing,
which is the framing this disposition withdraws.

## (f) The ordered pre-submission acts

1. **Spot-verify the four rows that carry the three STRIKEs**, per the kit's step 4: L-06
   and L-07 and L-09 (Peirce 1877 §4 — supports P6), L-23 (SEP internalism/externalism
   §2.4 — supports P8), L-24 (SEP reliabilism §1.1 — supports P3), and L-02 (Descartes
   *Discourse* II — supports the P11 amendment). Any that fails to resolve downgrades its
   STRIKE to "claimed, unverified" and does not bind.
2. **Resolve L-15 by hand** (Popper, *Open Society* II, ch. 23) from a physical or
   institutional copy. It is currently non-binding and it is the single most damaging
   quotation for the novelty claim; if it resolves, probe 2's occupation is stronger, and if
   it does not, nothing in this disposition changes.
3. **Record the outcome in the kit**: three STRIKEs, the withdrawal of the present framing
   from the submission path, and the retention of the draft in the record. Close the
   "Residue of doubt Operon disposition" loop and open the next act as the narrowed paper
   or as an abandonment, not as a revision of v1.
4. **Decide between the two live paths**: abandon, or write the narrowed paper of (c). Do
   not attempt a v2 that keeps the eliminative frame and adds citations; the frame is what
   failed, and a v2 of that shape will read as a literature review with a thesis attached.
5. If narrowing: **write draft-v2 from the clause specification outward**, not from v1
   inward. Keep §5's clause analysis (amended), §6 Rules 2-4 as design heuristics, §8.1's
   worked chain, §8.2's deflection ledger, and the reallocation-of-labour observation from
   §7, which is the draft's most defensible original paragraph. Drop §§1, 3, 7, 10 and the
   "residue" vocabulary entirely.
6. **Read the four sources the narrowed paper must engage first-hand**, none of which was
   retrievable here: Mayo 2018 on biasing selection effects; Rubin 2020 and Lakens 2019 in
   full; Nosek et al. 2018 in full; Ferreira & Weinberg on credible mechanisms. The paper's
   contribution is a correction to a live debate in those texts, so a second-hand reading
   will not survive review.
7. **Make the two citation corrections** before any circulation: Cohen (1984),
   "Justification and truth", *Philosophical Studies* 46(3):279-295, and **Lehrer & Cohen**
   (1983), *Synthese* 55(2):191-207, in that author order.
8. **Fold the companion's material into one paragraph of §2 or drop the dependence**, and
   remove the "elsewhere" forward reference (note 4).
9. Only then consider submission, to *Philosophy of Science* at 9000 words inclusive.

## Did it audit, or agree?

PRE-COMMITMENT section 3 records the author's expectation: P1 AMEND, P8 AMEND, P6 AMEND on
probe 2, and the rest KEEP. The return does not match that expectation, and the divergences
are not in the author's favour. P1 landed STRIKE on the entailment rather than AMEND,
because the countermodels are empirical and verified rather than merely logical (L-26,
L-27). P8 landed STRIKE rather than AMEND, because the internalism-externalism literature
contains not only the double but a standing refusal of the inference drawn from it
(L-23/D-04), which is the STRIKE line and not the AMEND line. P6 landed STRIKE rather than
AMEND, and on probe 1 as well as probe 2, because Peirce 1877 alone satisfies both probes.
Six claims the author expected to keep were amended: the non-entailment lemma, the four
clauses, Rules 1 and 3, the §7 terminus, and replies 8.1, 8.2, and 8.5. Two were struck
that the author did not flag as at risk: the uniqueness claim and "depends on a single
variable". The one expectation that held is that the paper's difficulties are concentrated
in §§2-5 rather than in the objections.

