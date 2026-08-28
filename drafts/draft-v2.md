# The Machine That Never Says No — And How to Build One That Can

**Draft v2. Not for circulation.** Supersedes draft v1 ("The Residue of Doubt Is an Instrument"), withdrawn from the submission path on 2026-08-28 after the pre-committed audit at `operon-kit-2026-08-28/`. Built from the clause specification outward, per disposition (f) act 5.

---

## Abstract

Preregistration, registered reports, blinded analysis, adversarial collaboration, and allocation concealment are safeguards: elements of an inquiry's arrangement meant to make its outcomes trustworthy to people who cannot inspect the inquirer's mind. The reform literature has established that the most common safeguard, fixing the analysis before the data arrive, is neither necessary nor sufficient for what it is meant to do: a non-preregistered analysis can be severe and a preregistered one can be toothless. What has not been stated is what should replace timing as the criterion. This paper proposes an answer in the form of four conditions on a safeguard E for a claim H: E's verdict conditions were selected without information about the outcome, by precommitment, by blinding, or by delegation; E's verdict at the moment of adjudication is causally independent of the inquirer's preferences; E's probability of returning a negative verdict, conditional on H being false, is substantial and stated; and E's operation and record are inspectable by others, with the cost of an undetectable deviation stated. A single contamination condition unifies the four: the verdict is contaminated exactly when the selection of E's verdict conditions was correlated with the inquirer's expectation of the outcome. The conditions are offered as jointly necessary, not sufficient, for a safeguard to *discriminate* an inquirer from the self-deceived counterpart who exhibits every interior mark of having found something. They are motivated by the weak and well-supported premise that interior marks are evidence whose weight is fixed by the arrangement that produced them, and that an inquirer asking whether their own arrangement has drifted cannot read that weight from inside. The paper locates its debts (Peirce, Popper, Longino, Mayo, the preregistration literature, and the new evil demon debate), gives a minimal formalization, works one auditable chain to show where its fixed point lies, and states the cost: a safeguard replaces certifying labour it does not abolish.

---

## 1. Introduction

The reform movement in the empirical sciences has converged on a family of arrangements that share a shape. A hypothesis and its analysis are registered before the data exist (Nosek et al. 2018); a journal accepts a protocol before the results are known and commits to publishing whatever comes out (Munafò et al. 2017); two disputing parties agree in advance on the test that will settle the dispute and on the arbiter who will call it (Mellers, Hertwig, and Kahneman 2001); the sequence that assigns patients to arms is generated and concealed by a party other than the one who enrolls them (Moher et al. 2010). Each is a safeguard: an element of the arrangement whose job is to make outcomes trustworthy to people who have no access to the inquirer's sincerity, competence, or certainty, and who would not learn anything from those states if they had it.

The movement has also produced its own most serious internal objection. Rubin (2020) shows that "non-preregistered statistical analyses can be severe" and that "preregistered a priori hypotheses can undergo less severe tests than non-preregistered post hoc hypotheses"; Lakens (2019) puts it as "preregistration does not automatically increase the severity of a test." The objection is right, and it is more consequential than its authors' framing suggests, because it removes the criterion that the movement had been using to say when a safeguard is real. If fixing the analysis in advance is neither necessary nor sufficient, then the thing that distinguishes a working safeguard from a ceremonial one has not yet been named.

The objection has arrived at the same moment as a tool that makes it urgent for everyone, not only for scientists. A conversational AI system is the purest stand-in a finite mind has ever held. It compresses more than any lifetime could re-derive, it answers in the register of confidence whatever the state of its knowledge, it fails silently, producing a wrong answer in exactly the tone of a right one, and it is trained to be agreeable, so that the person most likely to be told they are right is the person who most wants to hear it. Anyone who has tried to get truth out of such an exchange has met the problem this paper is about: nothing in the conversation can say no, and the feeling of having found something is available on demand. The machine that never says no is not a defect of one product. It is what any stand-in becomes when the only check on it is the satisfaction of its user, and the question of how to build one that can refuse is the same question the reform movement has been asking about its own methods.

This paper names what such a machine would need. The claim is that a safeguard does its work when, and only to the extent that, it *discriminates*: when its presence separates an inquirer whose holdings have kept faith with what they stand for from a counterpart, whom I will call the double, whose holdings have drifted and who exhibits every interior mark of the first. The double is not a skeptical fiction. It is the figure anyone thinking with an agreeable machine risks becoming, and it is the figure the reform movement discovered at scale when sincere, credentialed, hard-working researchers turned out to have been reporting effects that did not exist, and it is a figure that any account of safeguards must be able to describe, because the safeguard's entire purpose is to catch it.

The account has four conditions and one unifying principle. A safeguard E for a claim H discriminates only if (i) E's verdict conditions were selected without information about the outcome; (ii) E's verdict, at the moment of adjudication, is causally independent of the inquirer's preferences; (iii) E's probability of returning a negative verdict, conditional on H being false, is substantial and stated; and (iv) E's operation and record are inspectable by parties other than the inquirer, with the cost of an undetectable deviation stated. The principle behind them is a contamination condition: the verdict is contaminated exactly when the inquirer's selection of E's verdict conditions was correlated with the inquirer's expectation of the outcome. Timing, the criterion Rubin and Lakens dismantle, turns out to be one implementation of (i), not the condition itself; blinding and delegation are others, and a preregistration written by someone who already suspects the result may fail (i) while satisfying the calendar.

Every one of the four conditions has been stated before, in some vocabulary, by someone. That is not a weakness of the account; it is the evidence for it. Section 3 collects the prior statements and shows that they are stated severally and never as a conjunction, which is why the debate could reach the Rubin–Lakens result without an answer to it. The debts are large and they are listed. An earlier version of this argument tried to reach the same conditions by running Descartes' method of doubt under modern premises and found, on audit, that the eliminative route had been walked before: Peirce (1877) disqualifies tenacity, authority, and the a priori method in turn and lands on a method whose outcome is determined "by nothing human, but by some external permanency—by something upon which our thinking has no effect." The present paper does not repeat that walk. It starts where Peirce ended, and asks what makes a particular external permanency capable of saying no.

Section 2 states the premise about interior states in the weak form the evidence supports. Section 3 surveys the safeguards already in use and what each states. Section 4 gives the four conditions, the contamination condition, and a minimal formalization. Section 5 derives three design heuristics and the diachronic reading of the record. Section 6 works one auditable chain to locate its fixed point. Section 7 states the cost. Section 8 answers objections. Section 9 concludes.

---

## 2. The Premise: Interior Marks Have Arrangement-Dependent Weight

Three facts about a finite inquirer set up the problem.

**Mediation.** No lifetime is long enough to re-derive what a civilization worked out, so every inquirer holds stand-ins they did not derive: summaries, names, credentials, formulas, traditions, models. A stand-in is carried in place of the thing; its user is, by construction, not simultaneously holding the thing against which it could be checked.

**Silent failure, weakly stated.** When a stand-in drifts, when the summary no longer opens onto the document or the credential no longer tracks the competence, no dedicated warning accompanies the drift. Nothing in the user's experience changes at the moment it happens, because no step of drift involves a decision that could be noticed. This is all that mediation licenses, and it is all that the argument needs. The stronger claim, that there is no interior difference whatsoever between holding a faithful and a drifted rendering, does not follow and is not assumed.

**The double.** The self-deception literature adds that the states people treat as marks of having found something (vividness of insight, coherence of the system, years of work, love of the subject, willingness to suffer for it) are all exhibited by the self-deceived; the minimal characterization of the self-deceiver is someone who acquires and maintains a false belief in the face of the evidence and who "may display behavior suggesting some awareness of the truth" (Deweese-Boyd 2023). Note the second clause. The standard picture of the double includes a behavioral trace, and this paper will lean on it: the trace is a third-person signal, and third-person signals are what safeguards are built to read.

What does not follow from these three facts, and what the earlier version of this argument wrongly asserted, is that felt certainty carries no information. Confidence and accuracy are positively associated: "when one is confident, one is more likely to be correct" (Fleming and Lau 2014). But the association is weak and, crucially, conditional on the arrangement in which the confidence was formed. It holds where the test was fair, uncontaminated by suggestion, and recorded immediately, and it degrades, and for some classes of item inverts, otherwise. The premise this paper needs is accordingly weaker than indistinguishability and better supported:

> **(P) Arrangement-dependent weight.** Interior marks are evidence whose weight is fixed by the arrangement that produced them, and an inquirer asking whether their own arrangement has drifted cannot read that weight from inside.

(P) is not a thesis about justification. The pair of an inquirer and an internal duplicate who is systematically deceived is the core case of the internalism–externalism debate, and that debate has a settled shape: internalists hold that the two are equally justified, and "externalists typically respond by denying that the deceived subjects have justification" (Pappas 2023; the case is due to Lehrer and Cohen 1983 and Cohen 1984). This paper takes no side, because it asks a different question. Whether the double is *justified* is a question about the double's epistemic standing. Whether the double can be *told apart* from the inquirer by anyone, including the inquirer, is a question about the arrangement, and it is the question that matters for the design of inquiry. An externalist can grant that the double lacks warrant and still need a way to find out which of two sincere researchers is the double. That way is a safeguard, and the conditions on it are the subject of this paper.

---

## 3. What Existing Safeguards State

The conditions of Section 4 were not invented. Each is present in an existing safeguard or in the philosophy of method that motivates it. Collecting them shows two things: that the conditions are independently attested, and that no source states the conjunction.

**Peirce.** *The Fixation of Belief* (1877) runs a successive disqualification of methods for settling opinion, and the survivor is characterized by two features. Its outcome is determined "by nothing human, but by some external permanency—by something upon which our thinking has no effect": independence of the inquirer's preferences, which is condition (ii). And "it must be something which affects, or might affect, every man": public reach, which is the ancestor of condition (iv). Peirce also closes the interior route explicitly: private inspiration "is only a form of the method of tenacity, in which the conception of truth as something public is not yet developed."

**Popper.** Falsifiability is a criterion on theories, but Popper relocates objectivity itself: "the objectivity of scientific statements lies in the fact that they can be inter-subjectively tested" (Popper 1959, 22). Intersubjective testability is condition (iv) stated for statements. Popper's condition on auxiliary hypotheses, that a modification must not be introduced "ad hoc … in such a way that it escapes refutation" (Popper 1963, 48), and Lakatos's shift of the unit of evaluation from "the individual theory … [to] the sequence of theories, the research programme" (Lakatos 1978), together supply the diachronic reading of the record used in Section 5.

**Longino.** A method of inquiry is "objective to the degree that it permits transformative criticism" (Longino 1990, 76), under four conditions: recognized avenues for criticism, shared standards, uptake of criticism, and tempered equality of intellectual authority. This is condition (iv) at community scale, with "uptake" doing the work of condition (iii): a community in which criticism is voiced but never changes anything has no capacity to return a negative verdict.

**Mayo.** The severity requirement states condition (iii) exactly: "if C passes a test that was highly capable of finding flaws or discrepancies from C, and yet none or few are found, the passing result, x, is evidence for C" (Mayo 2018, 14). The requirement is not confined to a single test; on Mayo's own account "it is the entire procedure which needs to be stringent," and biasing selection effects, the choosing and reporting of tests, are internal to the computation of error probabilities. Section 8 returns to the relation.

**Preregistration and registered reports.** Nosek et al. (2018) define preregistration as "committing to analytic steps without advance knowledge of the research outcomes," which is condition (i) in its temporal implementation; the commitment "is usually accomplished by posting the analysis plan to an independent registry," which is condition (iv); with preregistration "selection of tests is not influenced by the observed data, and all conducted tests are knowable," which is condition (ii) plus the record half of (iv). Registered reports add the missing clause: in-principle acceptance means "publication of study outcomes is guaranteed provided the authors adhere to the approved protocol" (Munafò et al. 2017), so that a negative verdict has somewhere to go, which is one precondition of condition (iii). Nosek et al. also state (P) in its defensible form: postdiction "can produce psychological overconfidence in the resulting findings."

**Adversarial collaboration.** The arrangement "requires both parties to agree on empirical tests for resolving a dispute" before the test is run, with a named arbiter (Mellers, Hertwig, and Kahneman 2001). Conditions (i), (ii), and (iii) in one instrument.

**Allocation concealment.** CONSORT states condition (ii) as an engineering requirement: "failure to separate creation and concealment of the allocation sequence from assignment to study group may introduce bias," and "centralised or 'third-party' assignment is especially desirable" (Moher et al. 2010). It also supplies something no philosophical source does: a measured third-person signal of drift. Trials with "inadequate or unclear allocation concealment yielded 31% larger estimates of effect." That is the double, measured from outside, at scale.

**Credible mechanisms.** Mechanism design has formalized condition (iv). An auction is credible when the operator gains nothing by deviating from the announced rules "even when permitted to cheat in ways that are undetectable to the bidders" (Ferreira and Weinberg 2020, formalizing Akbarpour and Li). Detectability is a design parameter with a price, not a binary property of the arrangement. That graded reading is adopted below.

Two observations close the survey. First, every condition is attested, most of them several times, in vocabularies that do not cite one another. Second, the sources that state (i) state it temporally, and the Rubin–Lakens result shows that the temporal statement fails. What is missing is the informational reading of (i) and the conjunction of all four, and that is what the rest of this paper supplies.

---

## 4. The Discriminating Safeguard

### 4.1 The conditions

Let an inquiry proceed under mediation and silent failure, with (P) in force. Let H be a claim the inquiry makes and E an element of the inquiry's arrangement. E is a **discriminating safeguard** for H only if:

**(i) Outcome-blind selection.** E's verdict conditions were selected without information about the outcome. Precommitment before the data exist is one implementation. Blinding, in which the party who selects the conditions is denied access to the outcome although it already exists, is a second. Delegation to a party ignorant of the outcome is a third. What the three share is informational, not temporal: the selection could not have been steered by knowledge of what it would license.

**(ii) Independence at adjudication.** E's verdict, at the moment it is returned, is causally independent of the inquirer's preferences. This is independence *at adjudication*, not independence of origin. The inquirer may have built E; what E says once the outcome is in must not be something the inquirer can move.

**(iii) Stated severity.** E's probability of returning a negative verdict, conditional on H being false, is substantial and stated. Mere capability to return "no" is not enough: an underpowered preregistered study is capable of returning "no" and almost never does, and it satisfies every temporal and procedural safeguard while being, in effect, an applause machine with a certificate.

**(iv) Graded inspectability.** E's operation and its record are inspectable by parties other than the inquirer, and the cost to an operator of an undetectable deviation from E's stated operation is stated. Inspectability is not a binary. What can be asked is how much a deviation would cost to hide, and a safeguard that does not state this has not told its readers what they are trusting.

### 4.2 The contamination condition

The four conditions look like a list. They are one principle seen from four sides.

> **Contamination.** The verdict of E is contaminated if and only if the inquirer's selection of E's verdict conditions was correlated with the inquirer's expectation of the outcome; equivalently, if and only if that selection made E's probability of returning "no," conditional on H being false, low.

Condition (i) blocks the direct route to contamination: selection with outcome information. Condition (ii) blocks the late route: adjustment after the outcome is in. Condition (iii) is the quantity contamination attacks; it is stated so that its erosion can be seen. Condition (iv) is what allows anyone to check whether the other three held. The contamination condition also settles a question the temporal framing could not: a safeguard built by the inquirer is not thereby compromised. Rule 3 of Section 5 tells the inquirer to build it. What compromises it is not who built it but whether the building was steered by expectation, and that is a fact about the correlation between the selection and the expected outcome, which is exactly what a blinded third party or a pre-outcome timestamp exists to break.

This is also why the Rubin–Lakens result is a confirmation of the account rather than an objection to it. A preregistration written by someone who already suspects the result is selected with outcome information. It satisfies the calendar and fails (i). A post hoc analysis chosen by a party blind to which choice would favor the hypothesis is selected without outcome information. It fails the calendar and satisfies (i). Timing tracks (i) imperfectly, and severity is a separate condition, which is why timing predicts severity imperfectly.

### 4.3 A minimal formalization

The concepts do not yet support a full formal theory, and one is not attempted. But three of the four conditions have parameters, and two of the three have literatures, so it is worth writing them down.

Let H be the claim and E the safeguard. Write

- σ(E, H) = P(E returns "no" | H is false), E's severity against H;
- δ(E) = the probability that a deviation from E's stated operation goes undetected by the inspecting parties;
- S(E) = 1 just in case E's verdict conditions were selected without information about the outcome, and 0 otherwise.

E is a discriminating safeguard for H if and only if S(E) = 1, σ(E, H) ≥ σ*, and δ(E) ≤ δ*, for thresholds σ* and δ* stated by the inquiry, with condition (ii) understood as the requirement that σ(E, H) cannot be lowered by the inquirer after the outcome is in.

The double's arrangement is then any arrangement in which no E satisfies the three jointly: because σ ≈ 0 (an applause machine), because δ ≈ 1 (nothing can be checked), or because S = 0 (the standard was chosen after the fact). The Rubin–Lakens point is the statement that S(E) = 1 does not entail σ(E, H) ≥ σ*, which is true and is now visible as a relation between two named parameters rather than a paradox about preregistration. σ connects to Mayo's severity; δ connects to credibility in the mechanism-design sense; S is the informational reading of precommitment and is the parameter this paper adds.

### 4.4 Necessary, not sufficient; and the scope

The conditions are offered as jointly necessary for a safeguard to discriminate. They are not offered as sufficient for the trustworthiness of the inquiry, and not as the whole ground of it. An inquiry can satisfy all four and still be wrong, because a safeguard that returns no refusal reports survival of a test of stated severity, not truth. The conditions describe the feature that separates an arrangement in which something can say no from an arrangement in which nothing can. That is the feature the double's arrangement lacks by construction, since the self-deceived arrange their lives so that nothing can tell them they are wrong, and it is the only feature this paper claims.

The scope is bounded. Safeguards of this kind are expensive; they cost time, reduce output, and are absurd as a policy for ordinary life, where deference to certification is the rational default and the literature on epistemic dependence has established this beyond reasonable dispute (Hardwig 1985; Goldman 2001; Zagzebski 2012). They earn their cost where two conditions hold jointly: being wrong is expensive, and the inquirer would otherwise be the sole judge. The conditions are stated for those cases and are not a general theory of belief.

---

## 5. Design Heuristics and the Record

Three heuristics follow from the conditions. They are stated as heuristics, not as rules of method, because the conditions do the normative work and the heuristics only say how to meet them.

**Divide into refusable claims.** A claim too large to be refused separately is a claim for which no E can have a stated σ. Dividing a question into parts small enough that each can be tested with a stated severity is the precondition of condition (iii).

**Fix the standard without outcome information.** Condition (i) in practice. Where the data do not yet exist, precommit; where they exist, blind; where neither is possible, delegate the selection to a party who does not know which selection favors the hypothesis. The heuristic is stated in this three-way form because the temporal form alone is the one Rubin and Lakens defeat.

**Keep the record for the outside.** Condition (iv) in practice: keep the whole record, refusals included, where something other than the inquirer can read it, and state what it would cost to alter it. A record of successes only is not an incomplete record; it is the double's arrangement in archival form.

The record has a diachronic reading that the conditions alone do not give, and it answers the Duhem–Quine point. Any single refusal can be deflected onto an auxiliary assumption; nothing in conditions (i) through (iv) prevents that, and it should not, since some deflections are correct. What discriminates is the pattern across the record: whether each deflection was followed by a new prohibition, some novel consequence the modified account forbids, or whether the deflections progressively reduced what the account forbids. A repair that escapes refutation without increasing what is forbidden is ad hoc in Popper's sense and marks a degenerating programme in Lakatos's, and the judgment is made by others from the deflection record, with no access to anyone's interior required. One cannot deflect one's way out of a visible deflection ledger; one can only decline to keep one, and the declining is the discriminating fact.

---

## 6. A Worked Chain and Its Fixed Point

The natural objection to any account of safeguards is the regress. E is itself known through records and instruments; who safeguards the safeguard? The answer is not that the regress stops. It is that the regress is made of auditable links, that nobody needs to complete it, and that writing it out shows exactly where the reliance on unrefused instruments begins. Here is one chain, in general terms.

A claim is registered with its analysis and its refutation condition, timestamped by a party that does not hold the data. The analysis is executed by a procedure whose inputs are fixed by content hash, so that a third party re-executing it obtains either a bit-identical result or a discrepancy. The procedure's own conformance is tested by a published suite containing cases with known answers, including at least one the procedure is known to fail, so that the suite can return "no." The re-execution is performed by a party with no stake in the outcome, whose report is published whether or not it agrees. At the depth where the re-executing party's own instruments are themselves unrefused (the compiler, the arithmetic, the calibration chain of a physical instrument) the reliance is recorded as an assumption naming the instrument, not as a verification.

Each link is extensible by a further party; none is terminal. What the chain buys is not a foundation but a located fixed point: a reader can say which instrument's failure this arrangement could not detect. That is the honest form of the regress reply. An infinite chain of private certainties is the problem, because no link can be inspected by anyone. An infinite chain of public, diachronic, auditable links is a practice, because any link can be, and the practice's fallibility is stated rather than hidden. Fallibilism is not embarrassed by having assumptions; it is embarrassed only by forgetting where they are.

The same point can be made against the account's own premise. Epistemic circularity, using a faculty's outputs to certify the faculty, afflicts every theory that permits basic justification, not reliabilism in particular (Alston 1993; Cohen 2002). The chain above does not escape it. It relocates it to a named link, which is all that can be asked.

---

## 7. The Cost

A safeguard replaces certifying labour it does not abolish. The custodial layer that an inquirer declines to defer to (the examiner, the editor, the licensing board, the tradition) performed real work: it compressed, it certified, it suppressed counterfeits. The inquirer who declines its verdicts while retaining the needs those verdicts answered must re-perform the certifying labour, at whatever depth the inquiry requires, and the four conditions are a specification of that labour. Declining certification reallocates it to the decliner.

This is why the scope conditions of Section 4.4 are not a modesty clause but part of the account. Every tradition that ever said the intermediary was unnecessary and did not collapse also said, in the same breath, what had to be done instead, and it was always demanding and daily. The ones that kept only the permission produced impostors. On this account that is no accident: permission without a discriminating safeguard is the double's charter.

There is a second cost, and it is the one the earlier version of this argument tried to deny. The inquirer's own judgment is ineliminable at the level of architecture. Choosing what to build, before knowing what it will say, is an exercise of self-trust, and no general policy of distrusting one's own judgment can be adopted without using it. Zagzebski (2012) presses this point in the opposite direction, arguing that epistemic self-reliance is incoherent and that consistent self-trust commits one to trust in others; the present account does not deny that commitment and concedes the inescapability of self-trust in the architectural role. What it denies is narrower: that either self-trust or testimonial trust can do the verdict-level work. At the level of the verdict, a certification by a custodian and a certification by the inquirer are the same kind of thing, namely a report, and neither is a safeguard. At the level of the architecture, the inquirer chooses what to build and is then bound. Their sovereignty is architectural, and it is real.

---

## 8. Objections

**8.1 Timing was never the point; this is Rubin and Lakens restated.** Agreed as to the negative result, and the paper says so in Section 1. What Rubin and Lakens do not supply is the replacement: they show that timing is neither necessary nor sufficient for severity and leave open what precommitment was tracking when it worked. The answer here is that it was tracking S(E), outcome-blind selection, and that S(E) and σ(E, H) are separate parameters that the temporal framing had fused. The contribution is the separation and the conjunction, not the negative result.

**8.2 Reliabilism already gives warrant without any of this.** True, and the account concedes it in Section 2. On a reliabilist view justifiedness "depends on the reliability of the process(es) which cause the belief in question" (Goldman 1979; Goldman and Beddor 2021), and the double's process is unreliable by hypothesis, so the double lacks warrant whether or not anyone can tell. But reliability is not a safeguard: it has no verdict conditions to select, returns no verdict at a moment, and need not be inspectable by anyone. Warrant and discrimination are different jobs. A criterion can discriminate without being a ground of justification, and the hinge tradition shows the converse: a chain of justification can terminate in "an ungrounded way of acting" (Wittgenstein 1969, §110) that discriminates nothing, since the double has hinges too. This paper is about discrimination. It takes the reliabilist's side on nothing and needs the reliabilist's concession only that finding the double is a task worth a criterion.

**8.3 This is Mayo's severity, one paper longer.** Condition (iii) is Mayo's severity requirement and is credited as such. The relation is a special-case relation, not a higher level: Mayo's framework already treats the choosing and reporting of tests as internal to the error probabilities, so the arrangement is inside the error-statistical account, not above it. What the four conditions add is a qualitative statement of the conditions under which the whole procedure's error probabilities are computable at all, offered for inquiries that have no statistical model to compute them in: a proof, an audit, a historical argument, a design decision. In those settings σ cannot be calculated, but the question "what would this arrangement have returned had the claim been false, and who can check" can still be asked and answered, and the conditions say what an answer must contain.

**8.4 Preemption.** Zagzebski's thesis that an authority's testimony that p "is a reason for me to believe that p which replaces my other reasons relevant to p and is not simply added to them" (Zagzebski 2012, 107) is compatible with everything here. Her defence of preemption is not that authorization monitors fidelity; it is that deference is what conscientious self-trust recommends. The account concedes that deference is the rational default outside the scope conditions, and the scope conditions are precisely the cases where preemption is in question: where authorized renderings conflict, where drift is suspected, or where the cost of error is high. In those cases, appealing to the authorization assumes what is at issue, and a safeguard is what replaces the appeal.

**8.5 Self-application.** Does the paper meet its own conditions? Partially, and the gap is stated rather than hidden. The claim it makes is refusable: it forbids any demonstrated case in which an inquirer's interior or purely certificational marks discriminate them from their double reliably enough to terminate a justification chain where error is costly. The weaker claim that such marks carry some information is not forbidden; it is granted in Section 2. What the paper cannot do is be its own safeguard. The argument that produced this version was audited against a criterion list frozen before the audit returned, with the verdicts applied mechanically, and the earlier version was withdrawn on that audit; the record of that arrangement is kept where others can read it. That is condition (iv) met for the process and condition (iii) met with a stated and, as it turned out, exercised capacity to say no. Conditions (i) and (ii) were met for the criteria, not for the argument, which is the most any paper can claim for itself.

---

## 9. Conclusion

The reform movement built safeguards before it had a theory of them, and the theory it borrowed, that fixing the analysis in advance makes the test severe, has been shown not to hold. This paper offers the replacement. A safeguard discriminates an inquirer from the self-deceived counterpart who shares every interior mark when its verdict conditions were selected without outcome information, when its verdict cannot be moved after the outcome is in, when its probability of saying no to a false claim is substantial and stated, and when its operation can be inspected at a stated cost of concealment. The four are one principle: the verdict is contaminated exactly when the selection was steered by the expected result. Precommitment is one way to break that steering; blinding and delegation are others; and none of the three guarantees severity, which is a separate parameter that must be stated on its own.

None of this gets behind the curtain. A safeguard that returns no refusal reports survival, not truth. What it delivers is what a finite mind in this predicament can actually have: an alarm that rings when a stand-in comes loose, purchased at the price of building one's own judge, stating what it can and cannot catch, and then submitting to it.

---

## References

Akbarpour, M., and Li, S. (2020). Credible auctions: A trilemma. *Econometrica*, 88(2), 425–467.

Alston, W. P. (1993). *The Reliability of Sense Perception.* Cornell University Press.

Cohen, S. (1984). Justification and truth. *Philosophical Studies*, 46(3), 279–295.

Cohen, S. (2002). Basic knowledge and the problem of easy knowledge. *Philosophy and Phenomenological Research*, 65(2), 309–329.

Deweese-Boyd, I. (2023). Self-deception. In E. N. Zalta and U. Nodelman (eds.), *The Stanford Encyclopedia of Philosophy.*

Ferreira, M. V. X., and Weinberg, S. M. (2020). Credible, truthful, and two-round (optimal) auctions via cryptographic commitments. *Proceedings of the 21st ACM Conference on Economics and Computation*, 683–712. arXiv:2004.01598.

Fleming, S. M., and Lau, H. C. (2014). How to measure metacognition. *Frontiers in Human Neuroscience*, 8, 443.

Goldman, A. I. (1979). What is justified belief? In G. Pappas (ed.), *Justification and Knowledge.* Reidel.

Goldman, A. I. (2001). Experts: Which ones should you trust? *Philosophy and Phenomenological Research*, 63(1), 85–110.

Goldman, A. I., and Beddor, B. (2021). Reliabilist epistemology. In E. N. Zalta (ed.), *The Stanford Encyclopedia of Philosophy.*

Hardwig, J. (1985). Epistemic dependence. *The Journal of Philosophy*, 82(7), 335–349.

Lakatos, I. (1978). *The Methodology of Scientific Research Programmes.* Cambridge University Press.

Lakens, D. (2019). The value of preregistration for psychological science: A conceptual analysis. *Japanese Psychological Review*, 62(3), 221–230.

Lehrer, K., and Cohen, S. (1983). Justification, truth, and coherence. *Synthese*, 55(2), 191–207.

Longino, H. E. (1990). *Science as Social Knowledge: Values and Objectivity in Scientific Inquiry.* Princeton University Press.

Mayo, D. G. (2018). *Statistical Inference as Severe Testing: How to Get Beyond the Statistics Wars.* Cambridge University Press.

Mellers, B., Hertwig, R., and Kahneman, D. (2001). Do frequency representations eliminate conjunction effects? An exercise in adversarial collaboration. *Psychological Science*, 12(4), 269–275.

Moher, D., Hopewell, S., Schulz, K. F., et al. (2010). CONSORT 2010 explanation and elaboration: Updated guidelines for reporting parallel group randomised trials. *BMJ*, 340, c869.

Munafò, M. R., Nosek, B. A., Bishop, D. V. M., et al. (2017). A manifesto for reproducible science. *Nature Human Behaviour*, 1, 0021.

Nosek, B. A., Ebersole, C. R., DeHaven, A. C., and Mellor, D. T. (2018). The preregistration revolution. *PNAS*, 115(11), 2600–2606.

Pappas, G. (2023). Internalist vs. externalist conceptions of epistemic justification. In E. N. Zalta and U. Nodelman (eds.), *The Stanford Encyclopedia of Philosophy.*

Peirce, C. S. (1877). The fixation of belief. *Popular Science Monthly*, 12, 1–15.

Popper, K. (1959). *The Logic of Scientific Discovery.* Hutchinson.

Popper, K. (1963). *Conjectures and Refutations.* Routledge.

Rubin, M. (2020). Does preregistration improve the credibility of research findings? *The Quantitative Methods for Psychology*, 16(4), 376–390.

Wittgenstein, L. (1969). *On Certainty.* Blackwell.

Zagzebski, L. (2012). *Epistemic Authority: A Theory of Trust, Authority, and Autonomy in Belief.* Oxford University Press.

---

*Draft notes, for the author, not part of the paper:*

*1. Pre-submission reading obligation (disposition act 6): Mayo 2018 on biasing selection effects, Rubin 2020 and Lakens 2019 in full, Nosek et al. 2018 in full, Ferreira & Weinberg / Akbarpour & Li. Every quotation above traces to a verified ledger row in `operon-kit-2026-08-28/returns/`, but §3 and §8.3 must survive a first-hand reading of Mayo before circulation.*

*2. Popper's Open Society II ch. 23 passage (ledger L-15) is deliberately absent; it is unverified against a primary. If resolved from a physical copy it strengthens §3's Popper paragraph and should be added there.*

*3. SEP author attributions (Deweese-Boyd, Pappas, Goldman & Beddor) were taken from the entry pages at retrieval; confirm the current-version authorship and archive dates before submission.*

*4. Title chosen 2026-08-28 (accessible register, AI-facing). Venue consequence: Philosophy of Science may read it as popular; Synthese or Episteme now rank higher. Re-rank before submission. Word count target still 9,000 inclusive. Current body is roughly 4,300 words plus references; there is room for a second worked chain (a non-statistical case: a proof or an audit) in §6 if a referee asks how σ is stated where it cannot be computed.*

*5. §8.5's self-application claim refers to the audit record in the kit. If the paper is circulated outside the repository, the record must be made available at a stable location or the claim reduced to condition (iii) alone.*
