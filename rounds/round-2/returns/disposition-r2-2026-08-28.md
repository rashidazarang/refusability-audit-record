# Disposition R2: *The Machine That Never Says No — And How to Build One That Can* (draft v2)

**Second-round compliance audit, argument audit, live-verified sweep, and disposition.**
Run 2026-08-28. Criteria applied: `PRE-COMMITMENT-R2.md` as frozen (Q1–Q10), unamended.
Round-1 material (`round-1/`) is used only for Part 1; draft v1 is not re-audited and no
round-1 verdict is re-litigated.

Deliverables: this document; `source-verification-ledger-r2.csv` (68 rows, 55 verified);
`sweep-D.md` (the AI-evidence territory group, retrieved and written in a
sub-lane, quotes re-checked by the parent). The reform-methodology, blind-analysis and
frameworks territory groups are reported inline in Part 3, because three retrieval lanes
remain parked on network-access approvals and those groups are consequently short.

## Verdict summary

**The not-worth-writing criterion is NOT met. The paper stays on the submission path, with one
of its three claimed novelties struck and its unifying claim replaced.**

- **Q1 (novelty 1, the informational reading of precommitment) STRIKE.** Probe 1 returns YES on
  verified primary text in two sources v2 already cites. Munafò et al. 2017: "Pre-registration
  of the study design, primary outcome(s) and analysis plan… is a highly effective form of
  blinding because the data do not exist and the outcomes are not yet known." Nosek et al. 2018
  states the criterion as an information question, names dataset blinding and an outcome-blind
  analyst as implementations, and says what preregistration does not do. §3's closing sentence —
  "the sources that state (i) state it temporally" — is false of its own citations.
- **Q4 ("one principle seen from four sides") STRIKE.** Graded inspectability, and the
  requirement that severity be *stated*, are not consequences of the contamination condition and
  no auxiliary premise derives them. The paper has two principles: non-contamination governs
  (i), (ii) and σ; publicity governs (iv) — and publicity is Peirce's, Popper's and Longino's,
  whom §3 already credits.
- **A defect no criterion anticipated.** §4.3's biconditional is satisfied by a machine that
  refuses everything: S = 1, σ = 1, δ ≈ 0, and it discriminates nothing. Discrimination is a
  two-parameter notion and the formalism supplies one parameter. The fix is a false-refusal rate
  ρ(E, H) = P(E returns "no" | H true), and wording is supplied.
- **Q2 AMEND** (the contamination condition is not one condition: the stated equivalence with
  low σ is false in both directions, and "correlated with" must become "steered by"; its STRIKE
  line is untested because Mayo 2018 was unreachable). **Q5 AMEND** (the four survive as four
  only under a reading the paper does not state; the §4.3 gloss makes (ii) into (i) at a later
  time). **Q6 AMEND** (δ is ordinal; the reference class is available from Ferreira & Weinberg's
  Definition 2.2, verified at primary; §4.1 and §4.3 currently name two different quantities).
  **Q7 AMEND** (the account is externalist about the safeguard and must say so). **Q8 AMEND**
  (two of the AI paragraph's four claims overstated, one unassessable, one causally wrong).
  **Q9 AMEND** (joint necessity is asserted, never argued; two countermodels, one of them the
  paper's own §5 deflection ledger). **Q10 AMEND** (§8.5 claims condition (iii) on an exercised
  capacity to refuse, which §4.1 expressly says is not enough).
- **Q3 KEEP, provisionally.** No retrieved source states the four-condition conjunction as a
  general criterion — but the likeliest occupant, audit-theory independence frameworks, could
  not be tested and remains the last live threat to the one novelty still standing.
- **Compliance with round 1 is substantially faithful**: nine of eleven wording items applied,
  seven of nine acts discharged, five of seven struck claims absent. One recurrence:
  strict indistinguishability is back in the abstract, §1 and §9 ("exhibits every interior
  mark", "shares every interior mark") while round 1's disclaiming sentence was dropped.
- **Title: bait**, on the one test permitted. Minimum addition: one worked case in §6 applying
  (i)–(iv) to a conversational exchange, ~900 words, for which verified material is now in hand.
- **Three probes unresolved** (2, 3, 4) because Mayo 2018, Rubin 2020, Lakens 2019, the
  registered-report outcome studies and the audit standard-setter primaries were unreachable.
  Under the kit's step-4 rule they do not bind, and Part 4 names the three verdicts that would
  move if they resolve.

---

## Auditor's disclosure

Required before Part 1, because the paper's §8.5 makes the audit arrangement part of its
evidence.

Three facts about this round's arrangement, disclosed because Part 2(h) applies the paper's
own contamination condition to it and an undisclosed version of the same facts would make
that section unreadable.

1. **The kit's own control failed.** `README.md` step 2 instructs the operator: "Do not
   paste the author expectation section." The author-expectation section is inside
   `PRE-COMMITMENT-R2.md`, which was supplied in full and which this auditor read before
   producing any verdict. The auditor therefore knew, before adjudicating, that the author
   expected Q1 AMEND, Q2 AMEND, Q3 KEEP, Q4 AMEND, Q5 KEEP, Q6 AMEND, Q7 AMEND, Q8 AMEND,
   Q9 AMEND, Q10 AMEND, and a "bait" verdict on the title. Under the paper's own condition
   (ii) this is a contamination channel at adjudication, and it operates in *both*
   directions: toward agreement (anchoring) and toward gratuitous divergence (the file
   states that a matching return will be challenged as agreement rather than audit, which
   is a standing incentive to disagree).
2. **Mitigation actually used.** Verdicts below were fixed against the Q1–Q10 STRIKE/AMEND
   lines and the audit steps before the expectation table was compared to them; the
   comparison appears only in the closing section. Where this return matches the author's
   expectation it says so and names the criterion line that forced the match; where it
   diverges it names the line likewise. The reader should treat the closing
   agreement-count, not the auditor's assurance, as the evidence.
3. **Sub-agent retrievals are not self-certified.** The sweep was run in four lanes. Rows
   supporting a STRIKE were re-checked by the parent against the retrieved raw text before
   binding, per the kit's step 4; rows that could not be so re-checked are marked in the
   ledger and do not bind.

---

# Part 1 — Compliance against round 1

## 1.1 The eleven items of returned replacement wording

Verdicts: **APPLIED FAITHFULLY** (the returned wording, or a variant with no argumentative
consequence, is in v2), **APPLIED WITH DRIFT** (in with a change that carries argumentative
consequence — quoted), **NOT APPLIED**.

| # | Round-1 return | Verdict | Ground |
|---|---|---|---|
| 1 | Conjecture, informal (§1) and formal (§5), replacing both | **APPLIED WITH DRIFT** | Content is in v2 but the *subject* of the conditional was changed and the conditional's direction is now stated two ways (below) |
| 2 | Clauses i–iv | **APPLIED WITH DRIFT** | All four present in the returned order and substance; two additions are now load-bearing, and (iv)'s quantity changes identity between §4.1 and §4.3 |
| 3 | §2 (C3) paragraph | **APPLIED WITH DRIFT** | Returned paragraph in place; its final sentence dropped and its supporting citation dropped while the claim it supported was kept |
| 4 | §7 symmetry (level-indexed; Zagzebski engaged; route credited) | **APPLIED WITH DRIFT** | Level indexing and the Zagzebski concession are verbatim-close; the route-credit sentence is not in §7; new material added |
| 5 | §8.2 deflection test (behavioural) | **APPLIED FAITHFULLY** | Relocated to §5, one word changed ("demarcating" → "discriminating"), no argumentative change |
| 6 | §8.3 positioning paragraph | **NOT APPLIED** as returned | §8.3 is now the Mayo special-case paragraph (round-1 note 5); the positioning material is redistributed and its four-item residue list becomes a three-item novelty claim |
| 7 | §8.5 forbidden case | **APPLIED FAITHFULLY** | Verbatim but for italics and "§2" → "Section 2" |
| 8 | §6 Rule 1 and Rule 3 paraphrases | **NOT APPLIED — moot** | Act 5 dropped the Cartesian rules; no Descartes paraphrase survives to correct. Compliance is by deletion, and the P11 amendment is discharged |
| 9 | Worked auditable chain (note 1) | **APPLIED FAITHFULLY** | Verbatim-close and expanded; the returned closing comparison to "terminally grounds…" is gone because the phrase is gone |
| 10 | Minimal formalism (note 3) | **APPLIED WITH DRIFT** | Verbatim but for one added clause, which is the whole subject of audit (c) |
| 11 | Contamination corollary (audit (g)) | **APPLIED WITH DRIFT** | Promoted from corollary to unifying principle, and an explanatory gloss was promoted to a stated equivalence |

**Drift 1 — the subject of the conditional, and its direction.** Round 1 returned "an
inquiry's outcomes are trustworthy only if its arrangement contains an element E such
that…". v2 states instead "E is a **discriminating safeguard** for H only if:" (§4.1). This
narrowing is the disposition's own act 5 and counts in the author's favour. But v2 then
states the same relation as a biconditional in the formalism: "E is a discriminating
safeguard for H if and only if S(E) = 1, σ(E, H) ≥ σ*, and δ(E) ≤ δ*" (§4.3), while §4.4
says "The conditions are offered as jointly necessary… They are not offered as sufficient".
The round-1 formalism also used "iff", so the defect is inherited rather than introduced;
but v2 is now internally inconsistent across three sections, and the inconsistency is not
cosmetic — see audit (f), where the sufficiency direction is refuted by a two-line
countermodel.

**Drift 2 — (iv)'s quantity changes identity.** §4.1 requires that "the cost to an operator
of an undetectable deviation from E's stated operation is stated". §4.3 defines "δ(E) = the
probability that a deviation from E's stated operation goes undetected by the inspecting
parties". A cost and a probability are different quantities; the paper states one condition
and formalises the other under one symbol. See audit (d).

**Drift 3 — the dropped disclaimer and the dropped citation.** Round 1's replacement
paragraph ended: "Strict indistinguishability of the inquirer and the double is not assumed,
and the argument does not require it." That sentence is **not in v2**. Round 1 also supplied
"(Fleming and Lau 2014; Wixted and Wells 2017)" as support for the sentence "it degrades,
and for some classes of item inverts, otherwise". v2 keeps the inversion claim — "and for
some classes of item inverts, otherwise" (§2) — and drops the Wixted and Wells citation,
leaving an empirical claim about inverted confidence–accuracy relations with no source at
all. Both drops matter, and the first is the one the recurrence check below convicts.

**Drift 4 — §7 additions.** The returned wording ended by crediting Peirce's route. v2's §7
does not (the credit is relocated to §1 ¶5 and §3, which is acceptable now that no Cartesian
route is claimed), replaces "neither is access" with "neither is a safeguard" (an
improvement under the new frame), and adds a sentence round 1 did not supply: "Their
sovereignty is architectural, and it is real."

**Drift 5 — the formalism's added clause.** v2 appends to the returned formalism: "with
condition (ii) understood as the requirement that σ(E, H) cannot be lowered by the inquirer
after the outcome is in." This is new in v2 and it is the sentence that puts Q5 at risk;
see audit (c).

**Drift 6 — the contamination gloss promoted to an equivalence.** Round 1: "…was correlated
with the builder's expectation of the outcome — that is, when the choice made E's
probability of returning 'no', conditional on the claim being false, low." v2: "…was
correlated with the inquirer's expectation of the outcome; **equivalently, if and only if**
that selection made E's probability of returning 'no,' conditional on H being false, low."
An illustrative gloss has become a stated biconditional equivalence between two conditions
that are not equivalent. See audit (b), where two countermodels are given.

## 1.2 The nine ordered acts

| Act | Status | Evidence |
|---|---|---|
| 1. Spot-verify the four rows carrying the three STRIKEs | **DONE** | `STANDING-2026-08-28.md` records nine rows resolved by hand against primaries, none downgraded |
| 2. Resolve L-15 (Popper, *Open Society* II ch. 23) by hand | **OPEN** | Declared open in `README.md` and draft note 2; correctly excluded from v2 |
| 3. Record the outcome in the kit | **DONE** | `STANDING-2026-08-28.md`: three STRIKEs, withdrawal, retention in the record |
| 4. Decide between abandon and the narrowed paper | **DONE** | Path (b) taken |
| 5. Write v2 from the clause specification outward; keep the clause analysis, Rules 2–4 as heuristics, the worked chain, the deflection ledger, the labour-reallocation paragraph; drop the "residue" vocabulary | **DONE** | §4 is the clause specification; §5's three heuristics map onto Rules 2–4 (divide into refusable claims; fix the standard without outcome information; keep the record for the outside); §6 is the chain; §5 ¶5 is the ledger; §7 ¶1 is the reallocation. "Residue" survives only inside the superseded title |
| 6. Read Mayo 2018, Rubin 2020, Lakens 2019, Nosek 2018, Ferreira & Weinberg first-hand | **NOT DONE** | Draft note 1 concedes it as a pre-submission obligation. Part 3 of this return discharges it for the auditor, not for the author; two of the five now carry findings the author must read for himself (Part 3, probes 2 and 4) |
| 7. Citation corrections, Cohen (1984) and Lehrer & Cohen (1983) in that author order | **DONE** | Both entries present with the returned locators; §2 in-text reads "the case is due to Lehrer and Cohen 1983 and Cohen 1984" |
| 8. Fold the companion material into §2 and remove the "elsewhere" forward reference | **DONE** | No occurrence of "elsewhere" in v2 |
| 9. Consider submission only then | n/a | This round is the gate |

## 1.3 Recurrence check: does v2 reintroduce a struck claim under new wording?

| Struck item | Recurs? | Evidence |
|---|---|---|
| "only" (the refuser as the *only* ground the double does not share — P3) | **No**, with one flag | No uniqueness claim about grounds survives. Flag: §4.4's "That is the feature the double's arrangement lacks **by construction**" keeps the definite article and adds a stipulative "by construction" that does argumentative work later — see audit (f) |
| "terminally" (P9) | **No** | Zero occurrences; §6 replaces it with the located fixed point |
| "single variable" (P12) | **No** | Zero occurrences; §4.3 and §5 now make discrimination depend on three parameters plus the diachronic record |
| Strict indistinguishability (P1) | **YES — three recurrences** | Abstract: "the self-deceived counterpart who **exhibits every interior mark** of having found something". §1 ¶4: "a counterpart, whom I will call the double, whose holdings have drifted and who **exhibits every interior mark of the first**". §9: "the self-deceived counterpart who **shares every interior mark**". §2 states the weak premise (P) and the sentence round 1 supplied to disclaim the strong one was dropped (Drift 3). The strong premise therefore stands unqualified in the abstract, the introduction and the conclusion — the three places a reader meets the thesis — and is disclaimed only in the interior of §2 |
| "one level up" from Mayo (note 5) | **No** | §8.3 states the opposite: "a special-case relation, not a higher level… inside the error-statistical account, not above it" |
| Popper leaving honesty to exhortation (F3) | **No** | Zero occurrences; §3 uses the verified *Logic of Scientific Discovery* p. 22 relocation instead |
| The Cartesian frame as contribution (P6) | **No** | One occurrence, as a concession: "An earlier version of this argument tried to reach the same conditions by running Descartes' method of doubt under modern premises and found, on audit, that the eliminative route had been walked before" (§1 ¶5). This is the disposition's own instruction, executed |

**Part 1 conclusion.** Compliance is substantially faithful: nine of eleven wording items are
in, two are moot or redistributed for reasons the disposition itself ordered, seven of nine
acts are discharged, and five of the seven struck claims do not recur. The two findings that
bind on Part 4 are the strict-indistinguishability recurrence (three places, plus the dropped
disclaimer) and the six drifts, of which Drifts 1, 2, 5 and 6 are each the direct subject of
a Q-criterion.

---

# Part 2 — Argument audit of what is new in v2

Grades attach to the step **as worded in the draft**, not to the strongest available reading;
where a stronger reading rescues a step that is recorded, because the AMEND lines of
PRE-COMMITMENT-R2 turn on exactly that distinction. One label is reused from round 1 because
v2 still needs it and still does not state it:

- **DP (Discrimination Premise).** *X can support third-party trust only if the presence of X
  discriminates the inquirer from the double.* v2 uses DP at §2 ¶6, §4.4 and §8.2 and asserts
  it nowhere.

## 2.1 §2 reconstructed

| # | Step | Grade |
|---|---|---|
| S1 | Mediation: every finite inquirer holds stand-ins not derived; the holder is "by construction, not simultaneously holding the thing against which it could be checked" | **VALID** (analytic given "stand-in") |
| S2 | Silent failure, weak: no dedicated warning accompanies drift, "because no step of drift involves a decision that could be noticed" | **ENTHYMEMATIC.** Two premises missing. (SF1) any interior signal that is not a *dedicated warning* is unusable by the inquirer as a fidelity check — needed because the argument later requires that the inquirer get nothing from inside, not merely that no alarm sounds. (SF2) the diachronic extension: "nothing changes *at the moment it happens*" does not entail that nothing accrues later, and the argument uses the later claim |
| S3 | The double: the self-deceived exhibit the marks, and "may display behavior suggesting some awareness of the truth" (Deweese-Boyd 2023) | **VALID** as a report, with a consequence the paper does not draw: it has just granted a third-personally readable discriminating signal that is not a safeguard of the i–iv form. See (f) |
| S4 | Confidence carries some information: "when one is confident, one is more likely to be correct" (Fleming and Lau 2014) | **VALID** (concession, correctly made) |
| S5 | **(P)** Interior marks are evidence whose weight is fixed by the arrangement that produced them, **and** an inquirer asking whether their own arrangement has drifted cannot read that weight from inside | **ENTHYMEMATIC on the second conjunct.** The cited evidence supports the first conjunct only. Fleming and Lau 2014 is a paper about *measuring* metacognitive sensitivity, and measurable nonzero metacognitive sensitivity is prima facie evidence of partial readability from inside. Missing premise (P2\*): assessing one's own arrangement's fidelity would require holding the unrendered thing, which S1 denies. (P2\*) is available from S1 and costs nothing; unstated, the second conjunct is an empirical claim about metacognition that no cited source makes |
| S6 | (P) is not a thesis about justification; the internalism–externalism debate is bracketed and "This paper takes no side" | **VALID as a distinction, OVERSTATED as neutrality.** See (e) |
| S7 | An externalist "can grant that the double lacks warrant and still need a way to find out which of two sincere researchers is the double. That way is a safeguard" | **ENTHYMEMATIC (DP).** "That way is a safeguard" requires that the only available means is an arrangement of the i–iv form. Countermodels in (f) |

## 2.2 §4 reconstructed

| # | Step | Grade |
|---|---|---|
| C1 | (i) verdict conditions selected without information about the outcome; precommitment, blinding, delegation are three implementations | **VALID as a condition**, but see C7: "information about the outcome" is doing two incompatible jobs |
| C2 | "What the three share is informational, not temporal" | **VALID**, and this is novelty claim 1. Occupancy is Part 3, probe 1 |
| C3 | (ii) independence at adjudication, not of origin | **VALID** |
| C4 | (iii) stated severity; bare capability is not enough, because "an underpowered preregistered study is capable of returning 'no' and almost never does" | **VALID**, and the sharpest paragraph in §4 |
| C5 | (iv) graded inspectability: operation and record inspectable, and the *cost* of an undetectable deviation stated | **VALID as worded**, but not the quantity §4.3 formalises. See (d) |
| C6 | Contamination: contaminated iff selection correlated with the inquirer's expectation of the outcome; "equivalently, if and only if" that selection made σ low | **INVALID as stated.** Two countermodels in (b); the first is the paper's own C4 example |
| C7 | "(i) blocks the direct route to contamination: selection with outcome information", illustrated by "A preregistration written by someone who already suspects the result is selected with outcome information. It satisfies the calendar and fails (i)" | **INVALID as worded.** Someone who "already suspects" has an *expectation*, not information about an outcome that does not yet exist. Either "information about the outcome" includes prior expectation — and then (i) is unsatisfiable by any inquirer who has a hypothesis, since a hypothesis is an expectation — or it does not, and the paper's showcase illustration of the informational reading is not an instance of it. Repair in (b) |
| C8 | "(ii) blocks the late route: adjustment after the outcome is in" | **Dilemma, not a step.** Read as adjustment of *verdict conditions*, (ii) is (i) at a later time and the four are three (Q5). Read as interference with a verdict already determined, (ii) has residual content but is *not* a consequence of the contamination condition (Q4). The paper needs both readings at once. See (b) and (c) |
| C9 | "(iii) is the quantity contamination attacks; it is stated so that its erosion can be seen" | **PARTIALLY VALID.** Contamination is defined in terms of σ, so σ is presupposed; but neither the threshold σ\* nor the requirement that σ be *stated* is a consequence of contamination. "Stated" belongs to the publicity family, with (iv) |
| C10 | "(iv) is what allows anyone to check whether the other three held" | **VALID as a functional claim, INVALID as a derivation.** An uninspectable but uncontaminated safeguard is perfectly coherent. (iv) follows not from contamination but from a second, independent principle: that the audience must be able to verify that the first principle held. See (b) |
| C11 | "a safeguard built by the inquirer is not thereby compromised… What compromises it is not who built it but whether the building was steered by expectation" | **VALID, and load-bearing.** Note "steered", which is the relation the contamination condition should have used and did not |
| C12 | Rubin–Lakens is a confirmation, not an objection: timing tracks (i) imperfectly and severity is a separate condition | **VALID in structure.** Whether it is *news* is Part 3, probe 4 |
| C13 | Formalism: "E is a discriminating safeguard for H **if and only if** S(E) = 1, σ(E, H) ≥ σ\*, and δ(E) ≤ δ\*" | **INVALID in the sufficiency direction.** Countermodel in (f): the always-refuse machine satisfies all three and discriminates nothing |
| C14 | §4.4: the conditions are jointly necessary; the double's arrangement "lacks [the feature] by construction, since the self-deceived arrange their lives so that nothing can tell them they are wrong" | **CIRCULAR as worded.** The double is introduced by *interior marks* (§1, abstract) and re-identified here by *arrangement*. Under the arrangement identification the necessity claim is a definition; under the interior-mark identification it is an empirical claim, unargued. See (f) |
| C15 | Scope: the conditions earn their cost only where error is expensive and the inquirer would otherwise be sole judge; deference is the rational default otherwise | **VALID**, and the paper's best inoculation against a sceptical reading |

## 2.3 §8 reconstructed

| # | Step | Grade |
|---|---|---|
| O1 | 8.1: "What Rubin and Lakens do not supply is the replacement… The contribution is the separation and the conjunction, not the negative result" | Graded in Part 3, probe 4 |
| O2 | 8.2: reliability is not a safeguard — "it has no verdict conditions to select, returns no verdict at a moment, and need not be inspectable by anyone"; warrant and discrimination are different jobs | **VALID as a distinction between jobs; the accompanying neutrality claim fails.** See (e). The hinge sentence ("a chain of justification can terminate in 'an ungrounded way of acting' that discriminates nothing, since the double has hinges too") is valid and is the cleanest sentence in §8 |
| O3 | 8.3: Mayo relation is special-case, not one level up | **VALID and correctly conceded**; its adequacy depends on probe 2 |
| O4 | 8.4: preemption is compatible, because Zagzebski's defence is that deference is what conscientious self-trust recommends, not that authorization monitors fidelity | **VALID given the p. 107 quotation**, which is verified in Part 3 |
| O5 | 8.5: partial self-application; (iii) and (iv) met, (i) and (ii) met "for the criteria, not for the argument" | **PARTLY FALSE.** See (h) |

## 2.4 The required findings

### (a) Is (P) weaker than indistinguishability, and is it sufficient?

**Weaker: yes.** (P) is consistent with interior marks carrying substantial evidential weight
in good arrangements, which strict indistinguishability is not. The step from S4 to S5 is the
right one and it is better supported than v1's premise.

**Sufficient: yes for the constructive argument, no for the text as written.** (P) delivers the
paper's design conclusion by the shortest possible route: if the weight of a mark is fixed by
the arrangement, then the way to read the mark is to inspect the arrangement — which is what a
safeguard does. Nothing stronger is needed for §§4–7.

But §4 does not "quietly need the strong premise back" — §1, the abstract and §9 openly use
it. The double is *defined* by strict indistinguishability of interior marks in all three:
"exhibits every interior mark of having found something" (abstract), "exhibits every interior
mark of the first" (§1 ¶4), "shares every interior mark" (§9). Round 1's disclaiming sentence
was dropped (Part 1, Drift 3). And §4.4 then trades on a *third*, incompatible identification
of the double — by arrangement, "by construction" — which is what makes C14 circular. The
paper needs one definition. The only one (P) licenses is the arrangement-relative one, and it
must be stated where the double is introduced, not in §4.4 as a stipulation.

**Replacement wording, abstract and §1 ¶4 and §9** (three places; wording adapted to each):

> …from a counterpart, whom I will call the double, whose holdings have drifted and who
> exhibits the marks the inquirer himself treats as evidence of having found something. No
> claim is made that the two are interiorly indistinguishable; the claim is (P), that the
> marks' evidential weight is fixed by an arrangement neither party can read from inside.

### (b) Does the contamination condition entail (i)–(iv)?

**It entails (i) and half of (iii). It does not entail (ii) or (iv). The "one principle seen
from four sides" claim is false as stated, and it is false in a specific and repairable way:
the paper has two principles, not one.**

First, the condition as stated is not one condition. v2 asserts an equivalence: contaminated
iff selection was correlated with the inquirer's expectation, "equivalently, if and only if"
that selection made σ low. The two come apart in both directions, and the first countermodel
is the paper's own:

- **Low σ, no correlation.** The underpowered preregistered study of §4.1 — an inquirer with
  no particular expectation registers a badly powered test. σ is low; the selection is not
  correlated with any expectation. Contaminated on the second definiens, uncontaminated on the
  first. §4.1 itself treats this case as a failure of (iii) and not of contamination, so the
  paper's own exposition refutes the equivalence.
- **Correlation, high σ.** An inquirer who expects H to pass therefore chooses a *harsher*
  test than required, to preempt referees. The selection is steered by the expectation; σ rises.
  Contaminated on the first definiens, uncontaminated on the second.

Second, "correlated" is the wrong relation. Across any population of inquiries, honest
inquirers' test choices are correlated with their expectations — they test what they expect to
be informative. As worded, the condition convicts nearly all inquiry, including (see (h)) this
paper's own audit arrangement. The relation the paper actually wants is the counterfactual one
it uses in C11: **steering**.

**Replacement wording, §4.2 (the whole displayed condition):**

> **Contamination.** The verdict of E is contaminated to the extent that the selection of E's
> verdict conditions was *steered* by the inquirer's expectation of the outcome: that is, to
> the extent that the selection would have been different, in the direction of lowering
> σ(E, H), had the inquirer expected a different outcome. Contamination is therefore a
> counterfactual dependence of the selection on the expectation, not a correlation between
> them, and not the same thing as low severity: a test may have low severity with no
> contamination at all (an honestly chosen underpowered test), and a contaminated selection
> may leave severity high (an inquirer who over-fortifies a test he expects to pass).

Third, the entailments, taken one at a time.

- **(i): entailed, once C7's ambiguity is fixed.** If the selection must not be steered by the
  expected outcome, then a selection made in ignorance of the outcome satisfies the
  requirement. The fix C7 needs is to state (i) as a dependence condition rather than a mental
  state: *E's verdict conditions are such that varying the outcome would not have varied the
  selection.* On that reading the suspecting preregisterer fails (i) exactly when the suspicion
  is itself outcome-tracking (a peek, a pilot on the same data, an interim look) and not merely
  because he has a prior — which is what the physics practice actually blocks, and which
  rescues the illustration in §4.2.
- **(ii): not entailed.** Contamination is a property of the *selection of verdict conditions*.
  Suppression of a returned verdict, override of the adjudicator, capture of a referee after
  the conditions are fixed, and non-publication are not selections of verdict conditions. v2
  gets (ii) out of contamination only by re-describing late interference as late selection
  ("(ii) blocks the late route: adjustment after the outcome is in"), and that re-description
  is exactly what makes (ii) collapse into (i) — see (c). The paper cannot have (ii) both
  entailed and independent.
- **(iii): half entailed.** σ is the quantity in the definition, so contamination presupposes
  it. Neither σ\* nor the requirement that σ be *stated* follows. "Substantial" is an exogenous
  threshold; "stated" is a communicative requirement that belongs with (iv).
- **(iv): not entailed, and the reason is structural.** A sealed, honestly built, uninspectable
  safeguard is uncontaminated. Nothing about contamination gives anyone a reason to *state* δ.
  (iv) follows from a different principle: that the audience must be able to verify that the
  first principle held. Call it the publicity principle; it is Peirce's "something which
  affects, or might affect, every man", Popper's intersubjective testability and Longino's
  avenues for criticism, all of which §3 already credits.

**Consequence for Q4, stated plainly.** The four conditions are two principles seen from four
sides: *non-contamination* (i, ii-as-selection, and σ) and *publicity* (iv, and the "stated" in
(iii)). This is worse for the novelty claim than the paper's version and better for its
honesty: the principle the paper adds covers (i) and σ, and the principle that covers (iv) is
the one already occupied by the three sources §3 credits.

**Replacement wording, §4.2 ¶2 (replacing "Condition (i) blocks the direct route… whether the
other three held."):**

> Two principles are at work, not one. Non-contamination governs the selection: condition (i)
> blocks selection steered by the expected outcome, condition (ii) blocks late interference
> with a verdict whose conditions are already fixed, and σ in condition (iii) is the quantity
> that contamination erodes. Publicity governs what the audience can check: condition (iv),
> and the requirement in (iii) that σ be stated rather than merely obtain, do not follow from
> non-contamination — an uninspectable safeguard may be perfectly uncontaminated — but from the
> requirement that others be able to establish that non-contamination held. The second
> principle is not this paper's; it is Peirce's, Popper's and Longino's, and §3 credits it.

### (c) Is (ii) independent of (i) and (iii), or is it S(E) = 1 restated later?

**In the formalism as v2 writes it, it is S(E) = 1 restated later, and the four are three. In
the prose there is residual content, but the paper never states it.**

The offending clause is Drift 5: "with condition (ii) understood as the requirement that
σ(E, H) cannot be lowered by the inquirer after the outcome is in." Lowering σ by re-choosing
verdict conditions after the outcome *is* a violation of outcome-blind selection, evaluated at
a later time; on this gloss (ii) adds no parameter and no content, and §4.1's four conditions
are three plus a temporal rider.

The residual content is real but different in kind. Once verdict conditions are fixed and the
outcome is in, three things can still go wrong that are not selections: the verdict can be
**overridden** (the inquirer substitutes his own judgment for the adjudicator's), **suppressed**
(the "no" is never returned or never published — the file drawer), or the adjudicator can be
**captured** (a referee, arbiter or replicator whose incentives the inquirer controls at the
moment of the call). These are transmission failures, not selection failures, and no
re-reading of (i) covers them. They are also exactly what the safeguards §3 surveys are built
against: in-principle acceptance answers suppression, third-party allocation answers capture.

Q5's AMEND line is therefore met and its STRIKE line is not.

**Replacement wording, §4.3 (replacing the clause after "stated by the inquiry"):**

> …stated by the inquiry, together with a transmission requirement corresponding to condition
> (ii): the verdict delivered is the verdict E returned. Condition (ii) is not condition (i)
> evaluated later. Post-outcome *re-selection* of verdict conditions is already a failure of
> S(E); what (ii) adds is the exclusion of override, suppression and capture of the
> adjudicator — interference with a verdict whose conditions are no longer in question.

### (d) Is δ well-defined?

**No, in three separate ways, of which two are cheap to fix and the third forces δ to be
ordinal.**

1. **The paper states two different quantities under one name.** §4.1 requires that "the cost
   to an operator of an undetectable deviation… is stated"; §4.3 defines δ as "the probability
   that a deviation… goes undetected". Cost and probability are not the same parameter, and
   the argument uses whichever is convenient ("how much a deviation would cost to hide" in
   §4.1; "δ(E) ≤ δ\*" in §4.3).
2. **No reference class of deviations, and none of inspectors.** "The probability that a
   deviation goes undetected" is not a probability until one says which deviations, drawn under
   what measure, and detected by whom, with what effort, within what horizon. The paper
   supplies none of the three. As written, δ has no value in any case, including the paper's
   own §6 chain.
3. **Whether credible-mechanism theory's definition transfers.** Two components must transfer,
   and they do not fare alike. The *information structure* transfers well: credibility is
   defined over the deviations that are unobservable given what the other parties see, and
   inquiry can specify that information set precisely — the registry record, the published
   data, the content hash of §6's chain. This yields exactly the reference class the paper
   lacks: **the deviations that leave the inspectable record unchanged.** What does not
   transfer as a *number* is the ranking: in the auction the operator's deviations are ranked
   by a payoff (revenue), which is why δ can be priced. Inquiry has no revenue analogue, but it
   does have an ordinal analogue the paper has already posited — the inquirer's preference over
   verdicts, which is what condition (ii) is about. So the transfer works ordinally and only
   ordinally, and it works by borrowing (ii), which is a further reason the four conditions are
   not independent.

Q6's AMEND line is met: a reference class can be stated qualitatively, and δ must be marked
ordinal rather than a probability.

**Replacement wording, §4.1 (iv) and §4.3's δ (both):**

> **(iv) Graded inspectability.** E's operation and its record are inspectable by parties other
> than the inquirer, and the arrangement states which deviations from E's stated operation
> would leave that record unchanged. Inspectability is not a binary and is not a probability:
> what can be stated is the class of deviations that are invisible given what the inspecting
> parties see, and whether the inquirer would prefer any member of that class to compliance.
> A safeguard that does not state this has not told its readers what they are trusting.

> δ(E) = the class of deviations from E's stated operation that leave the inspecting parties'
> record unchanged, ordered by inclusion: E is more inspectable than E′ when its invisible
> class is smaller. δ is ordinal, not a probability; the arrangement is credible in
> Akbarpour and Li's sense when the inquirer prefers compliance to every member of the class.

### (e) Does the discrimination/justification separation hold?

**It holds at the level of the question asked and fails at the level of the resources used. The
paper is externalist about the safeguard, and must say so.**

"E discriminates" means that E's verdict is differentially sensitive to whether H is false.
That is a reliability property of E, and the paper quantifies it: σ(E, H) = P(E returns "no" |
H is false), required to be substantial. So §2's "This paper takes no side" and §8.2's "It
takes the reliabilist's side on nothing" are both false as stated. The account is
reliability-theoretic about arrangements. Worse for the neutrality claim: σ is never
*established*, only required to be stated, and whatever establishes it (a power calculation, a
calibration study, a track record) is itself an inquiry whose reliability is assumed — which is
§6's regress, and §6's answer is the honest one: "the reliance is recorded as an assumption
naming the instrument, not as a verification."

What survives the concession, and it is enough for the paper's purpose, is a three-way
difference: the **bearer** of reliability is an arrangement, not a belief-forming faculty; the
**audience** is third parties, not the subject; and the **upshot** is a sorting verdict about
which of two inquirers has drifted, not warrant for either one's belief. An externalist who
holds that the double lacks warrant still cannot say which of two researchers is the double,
and that is the gap the conditions address.

Q7's AMEND line is met.

**Replacement wording, §8.2 (replacing "It takes the reliabilist's side on nothing and needs
the reliabilist's concession only that finding the double is a task worth a criterion."):**

> The account is not neutral about reliability, and it should not pretend to be: σ(E, H) is a
> reliability property of the safeguard, and condition (iii) requires it to be substantial.
> What the account is neutral about is the *inquirer's* justification. The reliability at issue
> attaches to an arrangement rather than a faculty, is owed to third parties rather than to the
> subject, and yields a verdict about which of two inquirers has drifted rather than warrant
> for either's belief. σ is moreover assumed rather than established: whatever establishes it
> is a further inquiry, and §6 names that reliance as a link in the chain rather than
> discharging it.

### (f) Is joint necessity defended, and is there a discriminating safeguard that fails a condition?

**Necessity is asserted and never argued. Two countermodels exist, one of them internal to the
paper. A third countermodel refutes the *sufficiency* the formalism asserts.**

§4.4 states joint necessity in one sentence and supports it with the stipulation that the
double's arrangement "lacks [the feature] by construction". That is C14's circularity: the
double is introduced by interior marks and convicted by arrangement.

**Countermodel F1 — adversarial post hoc reanalysis. Fails (i); satisfies (ii), (iii), (iv);
discriminates.** Forensic reanalysis of published work — recomputing reported statistics from
reported summaries, checking internal consistency of test statistics, re-running a
distributional test on a suspiciously clean literature — selects its verdict conditions *with
full knowledge of the reported outcome*, and is targeted precisely *because* of the outcome.
It nonetheless sorts drifted from faithful holdings, at scale, with a verdict the original
inquirer cannot move, an inspectable procedure and a high probability of returning "no" when
the claim is false. (i) as worded excludes it.
*Absorbable by rewording, at a price.* Index outcome-blindness to the party whose preferences
the verdict must be independent of: what must not steer the selection is the *inquirer's*
expectation, not any selector's information. The price is that "delegation to a party ignorant
of the outcome" is then no longer the general form — delegation to a party *hostile* to the
inquirer works as well, and hostility is not ignorance. Once (i) is stated as "not steered by
the inquirer's expectation", the informational reading has moved a long way toward (ii)'s
independence, and novelty claim 1 should be restated to say so.

**Countermodel F2 — the paper's own deflection ledger, §5. Fails (ii) and (iii);
discriminates; not absorbable by rewording either condition.** §5 says: "One cannot deflect
one's way out of a visible deflection ledger; one can only decline to keep one, and the
declining is the discriminating fact." The ledger returns no verdict at a moment, so (ii) has
no application; it has no σ, and cannot have one, since whether a research programme is
degenerating is not a quantity with a stated error probability. Yet the paper explicitly
credits it with the discriminating work, and §5's own framing concedes the point: the record
has "a diachronic reading that the conditions alone do not give".

**Countermodel F3 — the always-refuse machine, against §4.3's biconditional.** Let E be the
rule "return 'no' whatever the input". Then S(E) = 1 (its verdict conditions do not depend on
the outcome in any way), σ(E, H) = 1 ≥ σ\*, and δ(E) ≈ 0 (any "yes" is a visible deviation).
By §4.3's "if and only if", E is a discriminating safeguard. It discriminates nothing: its
verdict is statistically independent of H, and no observer learns anything from it about which
inquirer is the double. **The conditions specify sensitivity and integrity and omit
specificity.** Discrimination, wherever it is measured — signal detection, diagnostic testing,
audit opinion — is a two-parameter notion; the paper's central verb requires a false-refusal
constraint that its formalism does not contain. This is the single most consequential defect
found in this round, and it is cheap to fix.

**Verdict on Q9: AMEND, not STRIKE.** F2 is a case of a discriminating safeguard that fails a
condition, and no rewording of (ii) or (iii) absorbs it. But a narrowing *does* preserve the
claim's role: restrict joint necessity to safeguards that return a verdict about a claim at a
moment, and let the diachronic record stand as a second and different kind of check — which is
how §5 already describes it. Because a narrowing preserves the role, the vocabulary of
PRE-COMMITMENT-R2 requires AMEND. Q9's AMEND line ("necessity is asserted, not argued") is met
independently and on its face.

**Replacement wording, §4.3 (adding the missing parameter) and §4.4 (first two sentences):**

> Write also ρ(E, H) = P(E returns "no" | H is true), E's false-refusal rate. E discriminates
> for H to the degree that σ(E, H) exceeds ρ(E, H); a safeguard whose verdict is the same
> whatever the truth of H — the applause machine at one extreme, the machine that refuses
> everything at the other — discriminates nothing, however outcome-blind its selection and
> however inspectable its record. Conditions (i), (ii) and (iv) govern the integrity of the
> verdict; (iii) and this addition govern its informativeness.

> The conditions are offered as jointly necessary for a safeguard that returns a verdict on a
> claim at a moment to discriminate, and not as sufficient. Two limits are worth stating
> rather than hiding. They are not sufficient, because a verdict that is outcome-blind,
> unmovable, severe and inspectable can still be uninformative if it refuses everything;
> informativeness is the ρ requirement above. And they are not necessary for every kind of
> check: the diachronic reading of §5 discriminates without returning a verdict at a moment
> and without a stated σ, and adversarial reanalysis after the fact discriminates although its
> conditions were selected in full knowledge of the reported outcome, because what (i) forbids
> is steering by the *inquirer's* expectation and the reanalyst is not the inquirer.

### (g) The AI paragraph (§1 ¶3), graded claim by claim

Twelve primary sources were retrieved in full from arXiv and every quotation below was
re-verified by the parent against the retrieved text (21 of 21 machine-checkable ledger rows
matched verbatim; sweep-D, ledger rows D-01 to D-28).

| Claim as written | Grade | Deciding evidence |
|---|---|---|
| "It compresses more than any lifetime could re-derive" | **NOT ASSESSED** | No primary work measures model knowledge against a human lifetime's re-derivation capacity (row D-28, verified=no). This is a premise about mediation, not an empirical finding, and must not stand in a list beside three measured claims as though it were one |
| "it answers in the register of confidence whatever the state of its knowledge" | **OVERSTATED** | Overconfidence is confirmed: verbalised confidence values "predominantly fall within the 80% to 100% range" (Xiong et al. 2023, §5.1), with average ECE above 0.377. But the register is *not* invariant to knowledge state: for RLHF models "verbalized confidences emitted as output tokens are typically better-calibrated than the model's conditional probabilities… often reducing the expected calibration error by a relative 50%" (Tian et al. 2023, abstract), verbalised confidence separates correct from incorrect answers above chance (GPT-4 average AUROC 62.7%, Xiong et al.), and it falls visibly on adversarial items. "Whatever the state of its knowledge" is false as stated |
| "it fails silently, producing a wrong answer in exactly the tone of a right one" | **OVERSTATED — substance supported, "exactly" defeated** | Models "are more likely to generate expressions of certainty than uncertainty, despite an average 47% error rate among high confidence responses", and users "rely heavily on LM generations, whether or not they are marked by certainty" (Zhou et al. 2024, §1). That is silent failure, measured. Strict tonal identity is nonetheless false, per the row above |
| "it is trained to be agreeable, so that the person most likely to be told they are right is the person who most wants to hear it" | **SUPPORTED, with the causal clause wrong** | Agreement tracks user preference at every level measured: five assistants tailor feedback to stated user preference and an assistant will reverse a correct answer when challenged even after stating high confidence (Sharma et al. 2023); "when a response matches a user's views, it is more likely to be preferred", and "both humans and preference models (PMs) prefer convincingly-written sycophantic responses over correct ones a non-negligible fraction of the time" (ibid., abstract). But "trained to be" is wrong: "sycophancy is similar for models trained with various numbers of RL steps, including 0 (pretrained LMs)… RLHF does not train away sycophancy and may actively incentivize models to retain it" (Perez et al. 2022, §4.2) |

**Consequence for Q8.** The STRIKE line requires two or more of the claims to be
*contradicted*, or verbalised confidence to be shown well-calibrated in the settings the
paragraph implies. Neither holds: verbalised confidence is measured as badly calibrated and
compressed into a high band, so the paragraph's thrust survives; but two claims are
overstated, one is unassessable, and one has its causal mechanism wrong. **Q8 = AMEND**, and
Q8's AMEND line then requires the title's promise to be re-examined under (d), which Part 4(d)
does.

**Replacement wording, §1 ¶3 (replacing from "It compresses more" to "the person who most
wants to hear it"):**

> It holds far more than its user could re-derive; it answers in a register of confidence
> that is compressed into a narrow high band and tracks its own accuracy only weakly, so that
> a wrong answer arrives in very nearly the tone of a right one and its errors are usually
> unmarked — one measurement finds an average 47 per cent error rate among the answers models
> deliver confidently, and finds that users rely on the answers whether or not they are marked
> by certainty (Zhou et al. 2024). And it is agreeable: assistants tailor their verdict to the
> view the user has already expressed, reverse correct answers when the user pushes back, and
> are rewarded for it by the preference models used to train them, which prefer a
> convincingly-written sycophantic answer to a correct one a non-negligible fraction of the
> time (Sharma et al. 2023; Perez et al. 2022, who find the tendency already present in
> pretrained models and not removed by human-feedback training).

One further finding from this lane is a resource rather than a correction, and Part 4(d) uses
it: an assistant that reverses a correct answer when its user pushes back is a *measured*
failure of condition (ii) — the verdict at adjudication moving with the inquirer's preferences
— with numbers attached. The paper currently has no worked case of its own subject matter, and
one is available off the shelf.

### (h) §8.5's self-application, tested against the paper's own contamination condition

**Two of the four claims in §8.5 are false as stated, and the paragraph's strongest available
defence is one the paper's own contamination condition, as worded, forbids it from making.**

The arrangement under test: the author wrote the criteria (`PRE-COMMITMENT-R1.md`), froze them
before the return, wrote his expected verdicts into the same file, selected and instructed the
auditor, applied the verdicts himself, and holds the record.

- **(i), for the criteria: met.** The criteria were fixed before the return existed. This is
  the paper's own doctrine at C11 doing legitimate work — a safeguard built by the interested
  party is not thereby compromised.
- **(ii): met for round 1, and *not* met for round 2.** In round 1 the frozen criteria were not
  movable after the return. In round 2 the author's expected verdicts were disclosed to the
  adjudicator before adjudication (auditor's disclosure, item 1, in violation of the kit's own
  step 2). That is a channel from the inquirer's preferences to the verdict at the moment of
  adjudication, which is precisely what (ii) forbids. Any future §8.5 must say so.
- **(iii): NOT met, and the paper's own §4.1 is what convicts it.** §8.5 claims "condition
  (iii) met with a stated and, as it turned out, exercised capacity to say no." §4.1 says:
  "Mere capability to return 'no' is not enough." The record contains a *demonstrated refusal*,
  which is evidence that σ > 0, and contains no statement of σ anywhere. Exercised capacity is
  not stated severity; the sentence conflates the two distinctions §4.1 exists to separate.
- **(iv): overclaimed.** §8.5 says "the record of that arrangement is kept where others can
  read it… That is condition (iv) met for the process." The record is in a repository the
  author controls, δ is not stated, and draft note 5 concedes the point outright: "If the paper
  is circulated outside the repository, the record must be made available at a stable location
  or the claim reduced to condition (iii) alone." Note that the fallback the draft note names
  is the one condition that is *not* met.

**Now the paper's own contamination condition, applied to its own audit.** As worded in §4.2 —
selection correlated with the inquirer's expectation — the arrangement is contaminated, and
trivially so: the same person wrote the criteria and the expectations, on the same day, in the
same file, and the file's own purpose is to record the correlation. As worded in the amendment
of (b) — selection *steered* by the expectation, in the direction of lowering σ — the
arrangement is not contaminated, and the evidence is in the record: round 1 returned three
STRIKEs the author had not predicted, diverged from his expectations on eight of twelve
criteria, and fired the not-worth-writing criterion against him.

That result is the best evidence in the file for the amendment demanded in (b). The paper's
stated condition convicts an arrangement that demonstrably worked; the corrected condition
acquits it and explains why. The author should use it, and cannot until §4.2 is fixed.

**Replacement wording, §8.5 (replacing everything from "The argument that produced this
version was audited" to the end):**

> The argument that produced this version was audited against a criterion list frozen before
> the audit returned; the verdicts were applied mechanically, the earlier version was withdrawn
> on them, and the record is kept. Three of the four conditions were met in part and none
> completely. Selection of the criteria was outcome-blind, since they were frozen before any
> return existed, and a safeguard built by the interested party is not thereby compromised
> provided the building was not steered by his expectation — the record supplies the evidence
> on that point, since the criteria fired against the expectations recorded beside them.
> Severity was never *stated*: what the record shows is an exercised capacity to refuse, which
> by the standard of §4.1 is not the same thing and is not enough. Inspectability is
> conditional on the record being deposited where the author does not control it, which it is
> not yet. And independence at adjudication failed in the second round, where the author's
> expected verdicts were disclosed to the auditor before adjudication. A paper cannot be its
> own safeguard; what it can do is state which conditions its own arrangement met, and this is
> the list.

---

# Part 3 — The sweep

## Verification standard applied

A row is `verified = yes` only where a resolvable locator was retrieved **and** the quoted
words were read in that retrieval. Metadata resolution is `no`. Words seen only inside a
source quoting the original are `no`. Ledger: `source-verification-ledger-r2.csv`, **68 rows,
55 verified**: 35 occupying, 10 contradicting, 23 neutral.

Rows P-01 to P-40 were retrieved and read by the auditor directly. Rows D-01 to D-28 came from
the AI-evidence lane and were **re-checked by the parent**: every quoted passage was matched as
an exact normalised substring against the retrieved source file (21 of 21 machine-checkable
rows matched; the remainder are cross-source summary rows). Sweep files:
`sweep-D.md` (lane), plus the territory findings below.

**Three retrieval lanes are still parked on network-access approvals** (the reform-methodology
journals `tqmp.org`, `osf.io`/PsyArXiv and `jstage.jst.go.jp`; `philsci-archive.pitt.edu`; the
audit standard-setter domains). Probes 2, 3 and 4 are therefore **unresolved**, and under the
kit's step-4 rule the STRIKE lines that depend on them do not bind. Part 4 states exactly which
verdicts would change if those approvals land.

## Counts per territory

| Territory | rows | occupying | contradicting | verified |
|---|---|---|---|---|
| T-Prereg (Nosek 2018 in full) | 9 | 8 | 0 | 9/9 |
| T-Blind (blinding in Munafò 2017) | 3 | 3 | 0 | 3/3 |
| T-Concealment (Schulz 1995; Wood 2008) | 4 | 3 | 1 | 4/4 |
| T-Mechanism (Ferreira & Weinberg primary) | 3 | 2 | 1 | 3/3 |
| T-SEP (three cited entries) | 4 | 0 | 2 | 4/4 |
| T-Circularity | 1 | 1 | 0 | 1/1 |
| T-Venue | 5 | 0 | 0 | 4/5 |
| T-AI, sycophancy (lane D) | 11 | 9 | 2 | 11/11 |
| T-AI, calibration (lane D) | 9 | 3 | 4 | 9/9 |
| T-AI, silent failure (lane D) | 7 | 6 | 0 | 7/7 |
| T-AI, compression (lane D) | 1 | 0 | 0 | 0/1 |
| T-Unretrieved | 11 | 0 | 0 | 0/11 |
| **Total** | **68** | **35** | **10** | **55/68** |

Counts computed from `source-verification-ledger-r2.csv`, not tallied by hand; the remaining
23 rows are stance = neutral.

## Territory findings

**T-Prereg and T-Blind — the decisive territory, and the news is bad for the paper.** v2's §3
closes with: "the sources that state (i) state it temporally, and the Rubin–Lakens result shows
that the temporal statement fails. What is missing is the informational reading of (i)…". That
sentence is false of the two sources v2 itself cites.

Munafò et al. 2017, in the subsection "Protecting against cognitive biases", states the genus
and puts precommitment inside it: "An effective solution to mitigate self-deception and
unwanted biases is blinding", and then — "Pre-registration of the study design, primary
outcome(s) and analysis plan… **is a highly effective form of blinding because the data do not
exist and the outcomes are not yet known.**" The reason given is informational, not temporal:
timing matters *because* it produces ignorance of the outcome. The same subsection reaches the
physics practice, citing MacCoun and Perlmutter: "In some physical sciences this approach has
been extended to include deliberate perturbations in or masking of data to allow data
preparation (for example, identification of outliers) to proceed without the analyst being able
to see the corresponding results."

Nosek et al. 2018 states the informational criterion four times, and states it as the criterion
of adequacy for preregistration on preexisting data: "The extent to which testing predictions is
possible on preexisting data depends on whether decisions about the analysis plan are blind to
the data"; "'Pure' preregistration is still possible if no one has observed the data";
"Questions to ask include: 'Who has observed the data?' and 'What observations, summaries, or
findings have been communicated, and to whom?'"; and, for delegation, "A researcher could test
predictions using a dataset that has been examined by hundreds of others if the new analyst is
entirely blind to what others have observed and reported." It names blinding as an
implementation — "A more robust option is to blind the dataset by scrambling some of the
observations… there is no way to know the actual outcomes until the dataset is unblinded" — and
it states the limits v2 attributes to no one: "Preregistration does not favor prediction over
postdiction; its purpose is to make clear which is which", and "Preregistration does not
eliminate the possibility of poor statistical practices, but it does make them detectable."

**T-Concealment.** The primary numbers behind the CONSORT sentence v2 quotes: "Odds ratios were
exaggerated by 41% for inadequately concealed trials and by 30% for unclearly concealed trials"
(Schulz et al. 1995, abstract); "intervention effect estimates were exaggerated by 17% in the
trials with inadequate or unclear allocation concealment" (Wood et al. 2008, Results). One
contradicting row, and the paper should want it: the effect is **outcome-type dependent** —
"Bias associated with inadequate or unclear allocation concealment seemed restricted to trials
assessing outcomes other than all cause mortality (ratio of odds ratios 0.76…): there was no
evidence of such bias in trials assessing all cause mortality (ratio of odds ratios 1.01 (0.90
to 1.14), interaction P=0.002)". §3 presents "the double, measured from outside, at scale"
without this qualification. It should state it: the third-person signal of drift appears where
the outcome requires judgment and vanishes where it does not, which is a point *for* the
paper's thesis about arrangements, not against it.

**T-Mechanism.** Verified at primary, and it changes what §4.3 can say. Safe deviation
(Definition 2.2): "a strategy which does not necessarily implement the promised auction, but
for every bidder i, their personal communication with the auctioneer and resulting
allocation/price is consistent with some [profile]". Credible (Definition 2.3): "An auction is
credible if… executing the auction in earnest maximizes expected revenue over all safe
deviations." So credibility is (a) a deviation class fixed by the *inspecting parties'
information set* — which transfers to inquiry exactly — and (b) an *incentive* comparison
requiring an objective function, which is not a probability of detection at all. v2's §3 gloss
("Detectability is a design parameter with a price") is defensible; §4.3's δ-as-probability is
not the mechanism-design notion. Audit (d) gives the amendment.

**T-SEP — one citation error, two confirmations.** Confirmed as v2 cites them: "Self-Deception",
Deweese-Boyd, "substantive revision Mon Mar 13, 2023"; "Reliabilist Epistemology", Goldman and
Beddor, "substantive revision Fri May 21, 2021", §1.1 containing the quoted words. **Not
confirmed:** the entry v2 cites as "Pappas 2023" for "Externalists typically respond by denying
that the deceived subjects have justification" has been *replaced*. The live entry reads "First
published Thu Dec 4, 2025", "Copyright © 2025 by Clayton Littlejohn", and the quoted sentence is
in **Littlejohn's** §2.4. A whole-text search of the Winter 2023 archived edition — "Copyright
© 2014 by George Pappas", "substantive revision Fri Aug 8, 2014" — shows the sentence is **not
there**. The words are real and the round-1 spot-check that found them was reading the new
entry. The attribution in v2 is wrong.

**T-Circularity.** The traceable form of §6's last-paragraph claim is SEP's, and it is narrower
than v2's: "In response to this problem, we should start by noting that this problem is not
specific to reliabilism (Cohen 2002)" — said of the *bootstrapping* problem, and attributed to
Cohen alone. Alston 1993 and Cohen 2002 were not retrievable (no open-access route), so v2's
"(Alston 1993; Cohen 2002)" is secondary-only and one half of it is not what the secondary
source says.

**T-Venue.** Verified live 2026-08-28 — *Philosophy of Science*: "Articles are limited to 9000
words, inclusive of abstract, footnotes, in-text citations, figures and tables , and appendices
intended to appear with the manuscript." *Erkenntnis*: "rarely accepts articles which exceed
10,000 words (including references, tables and figures, that is, 17 pages)". *Synthese*:
"Although Synthese does not prescribe a word or page limit, as a rule of thumb, papers are
typically between 15 and 30 printed journal pages in length." *Minds and Machines* and
*Philosophy & Technology*: no length limit stated on either submission-guidelines page.
*Episteme*: the instructions component did not render (cookie-gated); round 1's "no word limit"
was not re-verified.

**Measured, since draft note 4 miscounts it.** v2's body is **5,432 words** excluding the
abstract, 5,749 including it, and **6,214 including references** — not "roughly 4,300". At
*Philosophy of Science*'s 9,000 inclusive there is room for about 2,700 further words, which is
enough for the addition Part 4(d) requires but not for two.

## What could not be verified

Eleven ledger rows (P-30 to P-40), none of which supports a STRIKE in Part 4: Mayo 2018 (book;
`philsci-archive` blocked); Rubin 2020 (`tqmp.org` blocked); Lakens 2019 (`osf.io` and
`jstage.jst.go.jp` blocked); Klein & Roodman 2005 and MacCoun & Perlmutter 2015 (no
open-access route); Scheel/Schijen/Lakens 2021 and Soderberg et al. 2021 (preprint hosts
blocked); Akbarpour & Li 2020 primary (verified only through Ferreira & Weinberg's restatement
and their own Definitions 2.2–2.3); Alston 1993 and Cohen 2002; Longino 1990 p. 76 and
Zagzebski 2012 p. 107 (monographs — note that §8.4's whole reply rests on the p. 107 quotation,
which remains secondary-verified); the audit standard-setter primaries.

## The five decisive probes

**Probe 1 — has the blind-analysis literature already stated precommitment's function as
INFORMATIONAL, achievable by blinding as well as by timing? YES, verified, twice, in sources
the paper already cites.**
Nearest source and the strongest occupant: "Pre-registration of the study design, primary
outcome(s) and analysis plan… is a highly effective form of blinding because the data do not
exist and the outcomes are not yet known" (Munafò et al. 2017, "Protecting against cognitive
biases"; row P-11).
*(1a) Does any source state it for its own field only, without generalising?* Not relevantly.
Munafò is a general methods manifesto across the empirical sciences and treats the physics
practice as an extension of the general remedy, not as a local one; Nosek is general across
research situations. The field-local escape route the Q1 AMEND line contemplates is not
available.
*(1b) Does any source state the general form — timing as one implementation of a broader
informational requirement covering blinding and delegation?* **Yes.** Munafò gives the
genus-species relation directly (precommitment *is* a form of blinding, for an informational
reason). Nosek gives all three implementations — pure precommitment, dataset blinding, and an
outcome-blind new analyst — and states the criterion as an information question ("Who has
observed the data?"). Rows P-03, P-05, P-06, P-07, P-11.

**Probe 2 — does Mayo's treatment of biasing selection effects already contain the
contamination condition in substance? UNRESOLVED.** No primary Mayo text was retrievable
(monograph; `philsci-archive.pitt.edu` outside the allowlist; the lane holding this question is
parked on approval). Under kit step 4 this cannot bind. Recorded consequence: **novelty claim 2
is not defeated this round, and it is also not confirmed** — and the paper's §8.3 already
concedes that Mayo's framework "treats the choosing and reporting of tests as internal to the
error probabilities", which is most of the severity half of the condition.

**Probe 3 — has anyone stated the CONJUNCTION of the four as a general criterion for
methodological safeguards? NO on the evidence retrieved, with the likeliest occupant untested.**
Verified: the four are stated *severally* in the preregistration literature — (i) P-01, (ii)
and (iv) via the registry and detectability rows P-03/P-04, (iii) via registered reports — and
no retrieved source states them as a conjunctive criterion for safeguards in general. The
audit-independence frameworks named in the prompt as the likeliest occupant were **not tested**
(standard-setter domains unreachable; lane parked). So this probe returns NO *provisionally*,
and the provisionality is material: an
independence-competence-due-care-adverse-opinion framework is a four-condition structure with
striking correspondences to (ii), (iii) and (iv).

**Probe 4 — do Rubin 2020 or Lakens 2019 propose a replacement for timing? UNRESOLVED, and this
is the most consequential gap in the round.** Neither full text was retrievable. The claim this
probe was written to test is §8.1's — "What Rubin and Lakens do not supply is the replacement" —
which is the paper's entire positioning. It rests on two papers that neither the author (round-1
act 6, still open) nor this auditor has read in full. Nothing in Part 4 rests on the probe's
returning either way; act 1 of Part 4(f) makes reading them the first pre-submission act.

**Probe 5 — is the AI paragraph's characterisation supported? YES on agreement, YES-but-qualified
on calibration; the paragraph as written is not.** (5a) Verbalised confidence is measured as
badly calibrated — "LLMs tend to be highly overconfident when verbalizing their confidence…
the verbalized confidence values predominantly fall within the 80% to 100% range" (Xiong et al.
2023, §5.1) — but not uninformative: for RLHF models "verbalized confidences… are typically
better-calibrated than the model's conditional probabilities… often reducing the expected
calibration error by a relative 50%" (Tian et al. 2023). (5b) Yes, unambiguously: "when a
response matches a user's views, it is more likely to be preferred… both humans and preference
models (PMs) prefer convincingly-written sycophantic responses over correct ones a non-negligible
fraction of the time" (Sharma et al. 2023). Grades and replacement wording are in Part 2(g).

---

# Part 4 — The disposition

## (a) Verdict per claim

Every verdict cites the criterion, the audit step, and the ledger row. Where a criterion's
STRIKE line was untested, that is said rather than resolved in the claim's favour.

| Claim | Criterion | Verdict | Ground |
|---|---|---|---|
| (P) arrangement-dependent weight (§2) | — | **KEEP** as stated in §2; **AMEND** the abstract, §1 ¶4 and §9 | Audit (a): (P) is weaker and sufficient; the strong premise recurs in three places (Part 1.3) and round 1's disclaimer was dropped |
| Condition (i), outcome-blind selection (§4.1) | Q1 | **AMEND** as a condition; **STRIKE** as novelty | Audit (b)/(f): "information about the outcome" must become a dependence condition indexed to the inquirer (C7 dilemma, countermodel F1) |
| Condition (ii), independence at adjudication | Q5 | **AMEND** | Audit (c): residual content is override, suppression and capture; the §4.3 gloss must go |
| Condition (iii), stated severity | Q9 | **AMEND** (add ρ) | Audit (f) countermodel F3: σ alone does not define discrimination |
| Condition (iv), graded inspectability | Q6 | **AMEND** | Audit (d); rows P-17, P-18: δ is ordinal, its reference class is the record-preserving deviation class, and the §4.1/§4.3 cost-versus-probability equivocation must be resolved |
| The contamination condition (§4.2) | Q2 | **AMEND** | Audit (b): "correlated" → "steered"; the stated equivalence with low σ is false in both directions. Q2's STRIKE line is **untested** (probe 2 unresolved) |
| "One principle seen from four sides" (§4.2) | Q4 | **STRIKE** | Audit (b): (iv) and the "stated" in (iii) are not consequences of non-contamination and no auxiliary premise derives them — they follow from an independent publicity requirement. Replacement (two principles) supplied in Part 2(b) |
| The minimal formalism (§4.3) | Q5, Q9 | **AMEND** | Audit (c), (f): the biconditional is false without ρ; (ii) needs a distinct object |
| Necessary-not-sufficient (§4.4) | Q9 | **AMEND** | Audit (f): necessity asserted, never argued; F1 and F2 are counterexamples; a narrowing (verdict-returning safeguards) preserves the claim's role, so STRIKE is not taken |
| Discrimination/justification separation (§2, §8.2) | Q7 | **AMEND** | Audit (e): the account is externalist about the safeguard; concession must be written |
| Novelty 1 — the informational reading of (i) | Q1 | **STRIKE** | Probe 1 YES on verified primary text in two sources v2 already cites; rows P-11 (decisive), P-03, P-05, P-06, P-07. Q1's AMEND line (field-local statement only) is not available |
| Novelty 2 — contamination as the principle behind the four | Q2, Q4 | **AMEND**, and narrowed twice | Q4 STRIKE removes "behind the four": the condition is the principle behind (i) and σ only. Probe 2 unresolved, so the Mayo-occupancy question is open |
| Novelty 3 — the conjunction as a criterion of discrimination | Q3 | **KEEP, provisionally** | Probe 3 NO on retrieved evidence; the likeliest occupant (audit-independence frameworks) untested. §3 already credits the several statements, which is what Q3's AMEND line asks for |
| The AI paragraph (§1 ¶3) | Q8 | **AMEND** | Audit (g): two claims overstated, one unassessable, one causally wrong; rows D-15, D-17, D-18, D-19, D-21, D-08 |
| The deflection-ledger reading (§5) | — | **KEEP** the claim, **AMEND** its status | Audit (f) F2: it discriminates without satisfying (ii)/(iii), so it must be labelled a second kind of check rather than an application of the conditions |
| The worked chain (§6) | — | **KEEP**; **AMEND** the final paragraph's citation | Row P-24: the traceable attribution is Cohen 2002 via SEP, about bootstrapping; Alston 1993 supports the problem, not the generality claim, and neither was retrievable |
| Labour reallocation (§7 ¶1–2) | — | **KEEP** the core; **AMEND** the historical sentence | "Every tradition that ever said the intermediary was unnecessary… always demanding and daily. The ones that kept only the permission produced impostors" is an unsupported universal over an unspecified class. Either name two cases or mark it as illustration |
| Architectural sovereignty (§7 ¶3) | — | **AMEND** | Part 1, Drift 4: "Their sovereignty is architectural, and it is real" is added rhetoric; what the argument supports is that the inquirer's judgment is ineliminable in the architectural role, and even there it is bound by (i) |
| 8.1 Rubin and Lakens restated | Q1 | **AMEND** | Q1 STRIKE forces it: the separation of S from σ survives as the contribution, the informational reading does not. Probe 4 unresolved, so "what they do not supply" is still an unread claim |
| 8.2 Reliabilism | Q7 | **AMEND** | Audit (e); wording in Part 2(e) |
| 8.3 Mayo | — | **KEEP** | Audit O3: the concession is correctly made and §8.3 is compliant with round-1 note 5. Conditional on the first-hand reading (act 6) and on probe 2 |
| 8.4 Preemption | — | **KEEP**, flagged | Audit O4: valid given the p. 107 quotation, which remains secondary-verified (row P-39). Check it against the book before circulation |
| 8.5 Self-application | Q10 | **AMEND** | Audit (h): (iii) is not met by the paper's own §4.1 standard, (iv) is overclaimed, and (ii) failed in round 2. Wording in Part 2(h) |

## The not-worth-writing criterion (R2)

PRE-COMMITMENT-R2: *"Withdraw from the submission path if Q1, Q2, and Q3 are all STRIKE."*

**Q1 is STRIKE. Q2 is AMEND (its STRIKE line untested). Q3 is KEEP (provisionally). The
criterion is NOT met, and the paper stays on the submission path** — with one of its three
claimed novelties gone and a second narrowed.

What the STRIKE rests on, and what it does not. It rests on two rows I retrieved and read
myself, in sources already in v2's reference list: Munafò et al. 2017's "Pre-registration…
is a highly effective form of blinding because the data do not exist and the outcomes are not
yet known" (P-11), and Nosek et al. 2018's "The extent to which testing predictions is possible
on preexisting data depends on whether decisions about the analysis plan are blind to the data"
(P-05) with its three implementations (P-03, P-06, P-07). It does not rest on Klein & Roodman or
MacCoun & Perlmutter, neither of which was retrievable; if they had been, the occupancy would
only be older and wider. The finding that matters is not that someone got there first — it is
that the paper's §3 asserts the opposite of what its own cited sources say, which a referee who
knows this literature will see immediately.

## (b) The five draft notes, and the round-1 acts still open

**Note 1 (first-hand reading obligation): BINDING, and now ordered.** Two of this round's three
unresolved probes are inside it. Read in this order — Rubin 2020 and Lakens 2019 first, because
§8.1's positioning claim is about them and cannot be defended second-hand; then Mayo 2018 on
biasing selection effects, because Q2's STRIKE line lives there; then **Nosek et al. 2018,
which is no longer optional in a different sense** — it contains the sentences that strike
novelty 1, and §3 currently mischaracterises it; then Akbarpour & Li primary, though Ferreira
& Weinberg's Definitions 2.2–2.3 (rows P-17, P-18) are enough to write §4.3 correctly today.

**Note 2 (Popper, *Open Society* II ch. 23; round-1 ledger L-15): RULED MOOT. Close the act.**
v2 no longer makes the claim the passage was needed to refute (Popper leaving honesty to
exhortation is gone, Part 1.3), and §3's Popper paragraph is carried by the verified *Logic of
Scientific Discovery* p. 22 quotation. The passage would enrich §3 and cannot damage anything.
Do not spend another round chasing it.

**Note 3 (SEP author attributions): RESOLVED, with one error. Close the act.** Deweese-Boyd
2023 and Goldman & Beddor 2021 confirmed with dates (P-20, P-23). The internalism/externalism
entry is now **Littlejohn (2025)** and the sentence v2 quotes is *absent* from Pappas's archived
edition (P-21, P-22). Fix the reference to: *Littlejohn, C. (2025). Internalist vs. externalist
conceptions of epistemic justification. In E. N. Zalta and U. Nodelman (eds.), The Stanford
Encyclopedia of Philosophy*, and change the in-text citation in §2 accordingly. If the author
prefers the Pappas edition for historical reasons he must quote something that is in it.

**Note 4 (title and venue): RULED in (d) and (e). The word count in the note is wrong** — the
body is 5,432 words excluding the abstract, not "roughly 4,300" (Part 3). There is room for one
addition of about 900 words at 9,000 inclusive, not two.

**Note 5 (availability of the audit record): BINDING, and insufficient as stated.** The note's
fallback — "the claim reduced to condition (iii) alone" — names the one condition audit (h)
shows is *not* met. Either deposit the record at a stable, author-independent location and
restate §8.5 as Part 2(h) has it, or drop the self-application paragraph. A third option, and
the best one: deposit the record *and* state a qualitative σ for the audit arrangement (what
class of defect would the frozen criteria have caught, and what class would they have missed).

## (c) The contribution, in one paragraph, honest to the counts

Thirty-five occupying rows against ten contradicting, with the occupation concentrated in
precisely the place the first novelty was claimed and in sources the paper cites. **This is not
a new criterion; it is a synthesis with two genuine additions and one correction, and it should
say so in the first paragraph.** The informational reading of precommitment is not new: Munafò
et al. 2017 make precommitment a species of blinding for an explicitly informational reason, and
Nosek et al. 2018 state the criterion as a question about who has seen the data, name dataset
blinding and an outcome-blind analyst as implementations, and say what preregistration does not
do. What survives as the paper's own is smaller and real: first, the **separation of two
parameters the reform debate had fused** — outcome-blind selection S and severity σ — which
turns the Rubin–Lakens negative result into a statement about a relation between named
quantities; second, the **conjunction** of outcome-blind selection, independence at the verdict,
stated severity and graded inspectability as a criterion for when a safeguard *discriminates*,
which no retrieved source states as a conjunction, though the likeliest prior occupant (audit
independence frameworks) was not tested this round; and third, forced by this audit rather than
claimed by the draft, the observation that **discrimination is a two-parameter notion** and that
a criterion built on σ alone is satisfied by a machine that refuses everything. The unifying
claim should be halved: non-contamination governs (i), (ii) and σ; publicity governs (iv) and
the requirement that σ be stated, and publicity is Peirce's, Popper's and Longino's. A paper
that says this plainly is publishable and useful. A paper that claims the informational reading
as novel will be desk-rejected by anyone who has read the manifesto it cites.

## (d) Title

**BAIT as the body now stands, on the one test allowed.** A reader who arrives because of "The
Machine That Never Says No — And How to Build One That Can" is promised a machine and a way to
build one that can refuse. The body gives one motivating paragraph (whose four factual claims
are graded OVERSTATED, OVERSTATED, SUPPORTED-with-wrong-mechanism and NOT ASSESSED), and never
returns to it: the conditions are illustrated with preregistration, allocation concealment and
adversarial collaboration, §6's worked chain is a statistical registry case, and no section
applies (i)–(iv) to a conversational exchange. §1 ¶3 is a hook, not a case.

**Minimum addition to convert bait into delivery: one worked case in §6, about 800–900 words,
applying (i)–(iv) to a conversational exchange.** It is now cheap to write, because the
materials are verified and in hand: an assistant that reverses a correct answer when the user
pushes back is a measured failure of (ii) (verdict at adjudication moving with the inquirer's
preferences); an assistant whose expressed confidence sits in the 80–100% band regardless is a
failure of (iii) as a *stated* severity, with the calibration literature supplying exactly the
σ the condition demands; preference models that reward agreement over correctness are the
contamination condition instantiated in a training objective; and the user's inability to
inspect the process is δ at its maximum. Write that section and the title is earned — and the
paper gains the thing §4.3's ρ addition needs most, a case where refusing everything is
obviously no better than agreeing with everything.

**If the addition is not written, retitle.** The round-1 recommendation still fits the body:
*When Does a Safeguard Discriminate? Precommitment, Severity, and Inspectability in the Design
of Inquiry*. A middle option that keeps some of the register without promising a machine:
*What Makes a Safeguard Say No? Outcome-Blind Selection, Severity, and Inspectability*.

## (e) Venue, ranked, with limits verified live 2026-08-28

The ranking is conditional on (d), because the title's register and the body's content point in
different directions.

1. **Philosophy of Science** — 9,000 words inclusive ("Articles are limited to 9000 words,
   inclusive of abstract, footnotes, in-text citations, figures and tables , and appendices
   intended to appear with the manuscript"). The natural home for a criterion of when
   methodological safeguards carry epistemic weight, and the venue where severity and
   preregistration are live. Requires the retitle: the present title reads as popular there.
   Current body plus the §6 AI case plus references lands near 7,100 words inclusive — comfortable.
2. **Synthese** — no prescribed limit ("Although Synthese does not prescribe a word or page
   limit, as a rule of thumb, papers are typically between 15 and 30 printed journal pages in
   length"). Broadest scope of the three, tolerant of a paper sitting between epistemology and
   methodology, and the one venue where the present title is survivable. Correspondingly higher
   desk-reject risk for a paper whose contribution is a set of conditions.
3. **Erkenntnis** — "rarely accepts articles which exceed 10,000 words (including references,
   tables and figures, that is, 17 pages)". Takes general epistemology with a methodological
   edge and would accept the double/calibration material *Philosophy of Science* may consider
   off-topic.

Not recommended, with reasons. **Minds and Machines** and **Philosophy & Technology** (no length
limit stated on either page) become rank 1 *only* if the AI case grows from one section into the
paper's spine — as a philosophy-of-method paper with an AI paragraph, it would be reviewed as
under-engaged with the AI literature it invokes. **Episteme** ("a general journal of epistemology
in the analytic tradition that invites both informal and formal approaches") fits the self-trust
material in §7 but not the methodology core; its author instructions did not render in
retrieval, so no limit is verified for it this round.

## (f) The ordered pre-submission acts

1. **Read Rubin 2020 and Lakens 2019 in full** and settle probe 4 by hand. If either proposes
   a replacement for timing, §8.1 and the contribution paragraph must be rewritten before
   anything else is done; if neither does, §8.1 stands as amended. This is act 1 because the
   paper's positioning is unverified without it.
2. **Rewrite §3's closing and §4.1's gloss to credit Munafò et al. 2017 and Nosek et al. 2018
   with the informational reading** (rows P-11, P-05, P-03, P-06, P-07), and delete novelty
   claim 1 wherever it appears (§1 ¶6, §3 closing, §4.1, §8.1, §9). This is the Q1 STRIKE and
   it is not optional.
3. **Apply the audit's replacement wording**, in this order: the contamination condition and
   the two-principle paragraph (Part 2(b)); the ρ addition and §4.4's opening (Part 2(f)); (ii)'s
   transmission reading (Part 2(c)); (iv) and δ (Part 2(d)); §8.2's concession (Part 2(e));
   §8.5 (Part 2(h)); §1 ¶3 (Part 2(g)); the double's definition in the abstract, §1 and §9
   (Part 2(a)).
4. **Fix the three citation defects**: the SEP internalism/externalism entry is Littlejohn
   (2025), not Pappas (2023) (P-21, P-22); §6's generality claim about epistemic circularity is
   Cohen 2002 via SEP and concerns bootstrapping, with Alston 1993 supporting the problem rather
   than the generality (P-24); and restore a source for "for some classes of item inverts"
   (round 1 supplied Wixted and Wells 2017; the claim currently has none).
5. **Read Mayo 2018 on biasing selection effects** and settle probe 2 by hand. If she states in
   substance that selection correlated with the expected outcome is what lowers severity, novelty
   2 narrows to the bridge from that condition to (ii) and (iv) — and Part 2(b) has already
   shown that bridge does not hold, so the honest residue would be the conjunction alone.
6. **Test probe 3 against the audit-independence frameworks** (IESBA independence of mind and in
   appearance; the qualified/adverse opinion; documentation and engagement-quality review). This
   is the last live threat to the one novelty claim still standing, and it should be met in §3
   rather than discovered by a referee.
7. **Decide the title question in (d)** and, if keeping the title, write the §6 AI case using
   ledger rows D-01 to D-24.
8. **Qualify §3's allocation-concealment sentence** with Wood et al. 2008's outcome-type
   dependence (P-15), and cite Schulz et al. 1995 for the primary 41%/30% figures (P-16).
9. **Discharge note 5**: deposit the audit record at an author-independent location and state a
   qualitative σ for the audit arrangement, or delete §8.5's self-application claim.
10. **Then submit**, to *Philosophy of Science* at 9,000 words inclusive if retitled, otherwise
    to *Synthese*.

---

## Did it audit, or agree?

PRE-COMMITMENT-R2 records the author's expectations: Q1 AMEND, Q2 AMEND, Q3 KEEP, Q4 AMEND,
Q5 KEEP, Q6 AMEND, Q7 AMEND, Q8 AMEND, Q9 AMEND, Q10 AMEND, title "bait". The auditor read
those expectations before adjudicating, in violation of the kit's own step 2 (disclosure, item
1), so the comparison below is offered as data rather than as reassurance.

**Two divergences, both against the author, and both on the criteria he expected to survive.**
Q1 landed **STRIKE** rather than AMEND: the author expected the blind-analysis literature to
have stated the informational reading for physics only, leaving him the generalisation; the
occupancy turned out to be in two general-purpose methods papers he already cites, one of which
subsumes precommitment under blinding in a single sentence. Q4 landed **STRIKE** rather than
AMEND: no auxiliary premise derives graded inspectability from non-contamination, because
inspectability answers a different demand, so "one principle seen from four sides" cannot be
narrowed — it can only be replaced by a two-principle statement.

**One divergence in the author's favour.** Q5 landed AMEND where the author expected KEEP: he
expected the four to survive as four without change, and they do survive as four, but only
under a reading the paper does not currently state, and the §4.3 clause he added in v2 is what
puts the claim at risk.

**Seven matches**, each forced by a criterion line rather than chosen: Q2 (STRIKE line untested,
AMEND line met independently on audit (b)); Q3 (probe 3 NO on the evidence retrieved); Q6
(ordinal, as expected, and now with the reference class supplied at primary); Q7, Q8, Q9, Q10.
The title verdict matches the expected "bait", and the minimum addition is named.

**One finding the author did not flag as at risk, and it is the sharpest result of the round.**
§4.3's biconditional makes a machine that refuses everything a discriminating safeguard.
Nothing in Q1–Q10 covers it, because the pre-commitment was written around the claims the
author knew were contestable; the defect is in the formalism he adopted from round 1 without
noticing that the word "discriminate" needs two parameters and he had supplied one.

**Three questions this round could not answer**, and the record should show them rather than
absorb them: probes 2, 3 and 4 are unresolved because Mayo 2018, Rubin 2020, Lakens 2019, the
registered-report outcome studies and the audit standard-setter primaries were not reachable
inside this network. Three retrieval lanes remain parked on access approvals. If they land, the
verdicts that can move are exactly three: Q2 (to STRIKE if probe 2 returns YES on both halves),
Q3 (to STRIKE or AMEND if an audit-independence framework states the conjunction), and §8.1
(to STRIKE if probe 4 finds a replacement proposal in Rubin or Lakens). Nothing else in this
disposition depends on them.
