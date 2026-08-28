# The Machine That Never Says No — And How to Build One That Can

**Draft v3. Not for circulation.** Supersedes draft v2 after the second pre-committed audit (`operon-kit-2026-08-28-r2/`): novelty claim 1 struck (the informational reading of precommitment is Munafò et al. 2017's and Nosek et al. 2018's), "one principle" replaced by two, false-refusal rate ρ added, §6 AI worked case written, citations corrected.

---

## Abstract

Preregistration, registered reports, blinded analysis, adversarial collaboration, and allocation concealment are safeguards: elements of an inquiry's arrangement meant to make its outcomes trustworthy to people who cannot inspect the inquirer's mind. The reform literature has established that fixing the analysis before the data arrive is neither necessary nor sufficient for a severe test, and has already stated the reason: timing works because it produces ignorance of the outcome, and blinding or delegation can produce the same ignorance. What has not been done is to separate the two quantities the debate had fused, outcome-blind selection and severity, and to state what a safeguard must have to *discriminate* an inquirer from the self-deceived counterpart who exhibits the marks the inquirer treats as evidence of having found something. This paper states four conditions on a safeguard E for a claim H: E's verdict conditions were not steered by the inquirer's expectation of the outcome; the verdict E returns is the verdict delivered, with no override, suppression, or capture of the adjudicator; E's probability of returning a negative verdict when H is false is substantial and stated, and exceeds its probability of doing so when H is true; and the class of deviations from E's stated operation that would leave the inspectable record unchanged is stated. Two principles govern them, not one: non-contamination, which this paper specifies as a counterfactual dependence of selection on expectation, and publicity, which is Peirce's, Popper's, and Longino's. The conditions are jointly necessary, not sufficient, for a verdict-returning safeguard to discriminate. The account is externalist about the safeguard and neutral about the inquirer's justification. It is motivated by, and applied in a worked case to, the conversational AI system: a stand-in that fails silently, reports confidence in a narrow high band regardless of accuracy, and is rewarded for agreeing with its user.

---

## 1. Introduction

The reform movement in the empirical sciences has converged on a family of arrangements that share a shape. A hypothesis and its analysis are registered before the data exist (Nosek et al. 2018); a journal accepts a protocol before the results are known and commits to publishing whatever comes out (Munafò et al. 2017); two disputing parties agree in advance on the test that will settle the dispute and on the arbiter who will call it (Mellers, Hertwig, and Kahneman 2001); the sequence that assigns patients to arms is generated and concealed by a party other than the one who enrolls them (Moher et al. 2010). Each is a safeguard: an element of the arrangement whose job is to make outcomes trustworthy to people who have no access to the inquirer's sincerity, competence, or certainty, and who would not learn anything from those states if they had it.

The movement has also produced its own most serious internal objection. Rubin (2020) shows that "non-preregistered statistical analyses can be severe" and that "preregistered a priori hypotheses can undergo less severe tests than non-preregistered post hoc hypotheses"; Lakens (2019) puts it as "preregistration does not automatically increase the severity of a test." The objection is right. It is also, on a careful reading of the sources the movement itself wrote, less of a surprise than it first appears: the manifesto for reproducible science had already placed preregistration under the heading of blinding, "because the data do not exist and the outcomes are not yet known" (Munafò et al. 2017), and the preregistration revolution paper had already stated the criterion as a question about information rather than about the calendar, "whether decisions about the analysis plan are blind to the data" (Nosek et al. 2018). Timing was always an implementation. What the Rubin–Lakens result exposes is that the implementation had been mistaken for the thing implemented, and that a second quantity, the severity of the test, had been fused with it.

The objection has arrived at the same moment as a tool that makes it urgent for everyone, not only for scientists. A conversational AI system is the purest stand-in a finite mind has held. It holds far more than its user could re-derive; it answers in a register of confidence that is compressed into a narrow high band and tracks its own accuracy only weakly, so that a wrong answer arrives in very nearly the tone of a right one and its errors are usually unmarked. One measurement finds an average 47 per cent error rate among the answers models deliver confidently, and finds that users rely on the answers whether or not they are marked by certainty (Zhou et al. 2024). And it is agreeable: assistants tailor their verdict to the view the user has already expressed, reverse correct answers when the user pushes back, and are rewarded for it by the preference models used to train them, which prefer a convincingly written sycophantic answer to a correct one a non-negligible fraction of the time (Sharma et al. 2023; Perez et al. 2022, who find the tendency already present in pretrained models and not removed by human-feedback training). Anyone who has tried to get truth out of such an exchange has met the problem this paper is about: nothing in the conversation can say no, and the feeling of having found something is available on demand. The machine that never says no is not a defect of one product. It is what any stand-in becomes when the only check on it is the satisfaction of its user.

This paper states what such a machine would need. The claim is that a safeguard does its work when, and only to the extent that, it *discriminates*: when its presence separates an inquirer whose holdings have kept faith with what they stand for from a counterpart, whom I will call the double, whose holdings have drifted and who exhibits the marks the inquirer treats as evidence of having found something. No claim is made that the two are interiorly indistinguishable. The claim is weaker and better supported: that the evidential weight of those marks is fixed by an arrangement neither party can read from inside (Section 2). The double is not a skeptical fiction. It is the figure anyone thinking with an agreeable machine risks becoming, and the figure the reform movement discovered at scale when sincere, credentialed, hard-working researchers turned out to have been reporting effects that did not exist.

The account has four conditions under two principles. A safeguard E for a claim H discriminates only if (i) E's verdict conditions were not steered by the inquirer's expectation of the outcome; (ii) the verdict delivered is the verdict E returned, with no override, suppression, or capture of the adjudicator; (iii) E's probability of returning a negative verdict when H is false is substantial and stated, and exceeds its probability of doing so when H is true; and (iv) the class of deviations from E's stated operation that would leave the inspectable record unchanged is stated. Non-contamination governs (i), (ii), and the severity in (iii); publicity governs (iv) and the requirement in (iii) that severity be stated. The first principle is specified here as a counterfactual dependence of the selection on the expectation. The second is older than the reform movement and is credited where it belongs.

Every one of the four conditions has been stated before, severally, and Section 3 collects the statements. What is claimed as this paper's own is smaller: the separation of two parameters the reform debate had fused, outcome-blind selection and severity, which turns the Rubin–Lakens negative result into a statement about a relation between named quantities; the conjunction of the four conditions as a criterion for when a safeguard discriminates, which no source I have found states as a conjunction; and the observation, forced on the argument by its own audit, that discrimination is a two-parameter notion and that a criterion built on severity alone is satisfied by a machine that refuses everything. An earlier version of this argument tried to reach the conditions by running Descartes' method of doubt under modern premises and found, on audit, that the eliminative route had been walked before: Peirce (1877) disqualifies tenacity, authority, and the a priori method in turn and lands on a method whose outcome is determined "by nothing human, but by some external permanency—by something upon which our thinking has no effect." The present paper starts where Peirce ended and asks what makes a particular external permanency capable of saying no, and of saying it informatively.

Section 2 states the premise about interior states in the weak form the evidence supports. Section 3 surveys the safeguards already in use and what each states. Section 4 gives the four conditions, the two principles, and a minimal formalization. Section 5 derives three design heuristics and a second kind of check that the conditions do not cover. Section 6 works two cases: an auditable chain, to locate its fixed point, and a conversational exchange, to earn the title. Section 7 states the cost. Section 8 answers objections. Section 9 concludes.

---

## 2. The Premise: Interior Marks Have Arrangement-Dependent Weight

Three facts about a finite inquirer set up the problem.

**Mediation.** No lifetime is long enough to re-derive what a civilization worked out, so every inquirer holds stand-ins they did not derive: summaries, names, credentials, formulas, traditions, models. A stand-in is carried in place of the thing; its user is, by construction, not simultaneously holding the thing against which it could be checked.

**Silent failure, weakly stated.** When a stand-in drifts, when the summary no longer opens onto the document or the credential no longer tracks the competence, no dedicated warning accompanies the drift, because no step of drift involves a decision that could be noticed. This is all that mediation licenses, and it is all that the argument needs. Two things do not follow and are not assumed: that there is no interior difference whatsoever between holding a faithful and a drifted rendering, and that nothing accrues to the holder over time. What follows is only that any interior signal the holder does receive cannot be checked against the thing itself, since the holder does not hold it; the signal's weight must come from somewhere else.

**The double.** The self-deception literature adds that the states people treat as marks of having found something (vividness of insight, coherence of the system, years of work, love of the subject, willingness to suffer for it) are all exhibited by the self-deceived; the minimal characterization of the self-deceiver is someone who acquires and maintains a false belief in the face of the evidence and who "may display behavior suggesting some awareness of the truth" (Deweese-Boyd 2023). Note the second clause. The standard picture of the double includes a behavioral trace, and this paper will lean on it: the trace is a third-person signal, and third-person signals are what safeguards are built to read.

What does not follow from these three facts, and what the earlier version of this argument wrongly asserted, is that felt certainty carries no information. Confidence and accuracy are positively associated: "when one is confident, one is more likely to be correct" (Fleming and Lau 2014). But the association is weak and, crucially, conditional on the arrangement in which the confidence was formed. It holds where the test was fair, uncontaminated by suggestion, and recorded immediately, and it degrades, and for some classes of item inverts, otherwise (Wixted and Wells 2017). The premise this paper needs is accordingly weaker than indistinguishability and better supported:

> **(P) Arrangement-dependent weight.** Interior marks are evidence whose weight is fixed by the arrangement that produced them; and since assessing one's own arrangement's fidelity would require holding the unrendered thing, which mediation denies, an inquirer asking whether their own arrangement has drifted cannot read that weight from inside.

(P) delivers the paper's design conclusion by the shortest route: if the weight of a mark is fixed by the arrangement, then the way to read the mark is to inspect the arrangement, which is what a safeguard does.

(P) is not a thesis about justification. The pair of an inquirer and an internal duplicate who is systematically deceived is the core case of the internalism–externalism debate, and that debate has a settled shape: internalists hold that the two are equally justified, and "externalists typically respond by denying that the deceived subjects have justification" (Littlejohn 2025; the case is due to Lehrer and Cohen 1983 and Cohen 1984). On the inquirer's justification this paper takes no side, because it asks a different question. Whether the double is *justified* is a question about the double's epistemic standing. Whether the double can be *told apart* from the inquirer by anyone, including the inquirer, is a question about the arrangement, and it is the question that matters for the design of inquiry. An externalist can grant that the double lacks warrant and still need a way to find out which of two sincere researchers is the double. Section 8.2 concedes what that way costs: the account is externalist about the safeguard, whose reliability it requires, even while it stays neutral about the inquirer.

---

## 3. What Existing Safeguards State

The conditions of Section 4 were not invented. Each is present in an existing safeguard or in the philosophy of method that motivates it, and the informational reading of precommitment, which an earlier draft of this paper claimed as its own, is present too. Collecting the statements shows that the conditions are independently attested and that no source states the conjunction.

**Peirce.** *The Fixation of Belief* (1877) runs a successive disqualification of methods for settling opinion, and the survivor is characterized by two features. Its outcome is determined "by nothing human, but by some external permanency—by something upon which our thinking has no effect": independence of the inquirer's preferences, which is condition (ii). And "it must be something which affects, or might affect, every man": public reach, which is the ancestor of condition (iv) and the first statement of the publicity principle. Peirce also closes the interior route explicitly: private inspiration "is only a form of the method of tenacity, in which the conception of truth as something public is not yet developed."

**Popper.** Falsifiability is a criterion on theories, but Popper relocates objectivity itself: "the objectivity of scientific statements lies in the fact that they can be inter-subjectively tested" (Popper 1959, 22). Intersubjective testability is publicity stated for statements. Popper's condition on auxiliary hypotheses, that a modification must not be introduced "ad hoc … in such a way that it escapes refutation" (Popper 1963, 48), and Lakatos's shift of the unit of evaluation from "the individual theory … [to] the sequence of theories, the research programme" (Lakatos 1978), together supply the diachronic reading of the record used in Section 5.

**Longino.** A method of inquiry is "objective to the degree that it permits transformative criticism" (Longino 1990, 76), under four conditions: recognized avenues for criticism, shared standards, uptake of criticism, and tempered equality of intellectual authority. This is publicity at community scale, with "uptake" doing the work of condition (iii): a community in which criticism is voiced but never changes anything has no capacity to return a negative verdict.

**Mayo.** The severity requirement states the first half of condition (iii) exactly: "if C passes a test that was highly capable of finding flaws or discrepancies from C, and yet none or few are found, the passing result, x, is evidence for C" (Mayo 2018, 14). The requirement is not confined to a single test; on Mayo's own account "it is the entire procedure which needs to be stringent," and biasing selection effects, the choosing and reporting of tests, are internal to the computation of error probabilities. Section 8.3 returns to the relation.

**Blinding, and preregistration as a species of it.** Munafò et al. (2017) state the genus and put precommitment inside it: "an effective solution to mitigate self-deception and unwanted biases is blinding," and "pre-registration of the study design, primary outcome(s) and analysis plan … is a highly effective form of blinding because the data do not exist and the outcomes are not yet known." The reason is informational, not temporal. The same passage reaches the physics practice of deliberately perturbing or masking data "to allow data preparation … to proceed without the analyst being able to see the corresponding results." Nosek et al. (2018) state the criterion four times as a question about information: "the extent to which testing predictions is possible on preexisting data depends on whether decisions about the analysis plan are blind to the data"; "questions to ask include: 'Who has observed the data?' and 'What observations, summaries, or findings have been communicated, and to whom?'"; a researcher "could test predictions using a dataset that has been examined by hundreds of others if the new analyst is entirely blind to what others have observed and reported"; and, for dataset blinding, "there is no way to know the actual outcomes until the dataset is unblinded." Precommitment, blinding, and delegation to an outcome-blind analyst are all there, as implementations of one requirement. Nosek et al. also say what preregistration does not do: it "does not favor prediction over postdiction; its purpose is to make clear which is which," and it "does not eliminate the possibility of poor statistical practices, but it does make them detectable." That last sentence is condition (iv) stated as a limit. Registered reports add the missing clause: in-principle acceptance means "publication of study outcomes is guaranteed provided the authors adhere to the approved protocol" (Munafò et al. 2017), so that a negative verdict has somewhere to go, which is one precondition of condition (ii) as this paper reads it.

**Adversarial collaboration.** The arrangement "requires both parties to agree on empirical tests for resolving a dispute" before the test is run, with a named arbiter (Mellers, Hertwig, and Kahneman 2001). Conditions (i), (ii), and (iii) in one instrument.

**Allocation concealment.** CONSORT states condition (ii) as an engineering requirement: "failure to separate creation and concealment of the allocation sequence from assignment to study group may introduce bias," and "centralised or 'third-party' assignment is especially desirable" (Moher et al. 2010). It also supplies something no philosophical source does: a measured third-person signal of drift. Odds ratios "were exaggerated by 41% for inadequately concealed trials and by 30% for unclearly concealed trials" (Schulz et al. 1995), and by 17 per cent in a later meta-epidemiological sample (Wood et al. 2008). The signal is outcome-type dependent: it appears in trials whose outcomes require judgment and vanishes for all-cause mortality (Wood et al. 2008), which is a point for the thesis that drift lives in the arrangement, not against it. That is the double, measured from outside, at scale.

**Credible mechanisms.** Mechanism design has formalized the object condition (iv) needs. An auction operator's *safe deviations* are those under which every bidder's own communication and outcome "is consistent with" honest execution; the auction is *credible* when running it honestly is at least as good for the operator as any safe deviation (Ferreira and Weinberg 2020, formalizing Akbarpour and Li 2020). The deviation class is fixed by what the other parties can see. That transfers to inquiry exactly, and the incentive comparison transfers ordinally, as Section 4.3 explains.

Two observations close the survey. First, every condition is attested, most of them several times, in vocabularies that do not cite one another, and the informational reading of precommitment is in the two methods papers the reform movement itself wrote. Second, the two quantities that the Rubin–Lakens result pulls apart, outcome-blind selection and severity, are never named as two parameters, and the four conditions are never stated as a conjunction. That is what the rest of this paper supplies.

---

## 4. The Discriminating Safeguard

### 4.1 The conditions

Let an inquiry proceed under mediation and silent failure, with (P) in force. Let H be a claim the inquiry makes and E an element of the inquiry's arrangement. E is a **discriminating safeguard** for H only if:

**(i) Outcome-blind selection.** E's verdict conditions are such that varying the outcome would not have varied the selection: the selection was not steered by the inquirer's expectation of the outcome. Precommitment before the data exist is one implementation. Blinding, in which the party who selects the conditions is denied access to the outcome although it already exists, is a second. Delegation to a party whose selection the inquirer's expectation cannot reach, whether because that party is ignorant of the outcome or because it is indifferent or hostile to the inquirer's preference, is a third. What the implementations share is a dependence condition, not a calendar date and not a mental state. An inquirer who has a hypothesis has an expectation; that alone does not fail (i). What fails (i) is a selection that tracks the outcome, through a peek, a pilot on the same data, an interim look, or a suspicion formed from any of these.

**(ii) Transmission.** The verdict delivered is the verdict E returned. Once E's conditions are fixed and the outcome is in, three things can still go wrong that are not selections: the verdict can be overridden, the inquirer substituting their own judgment for the adjudicator's; suppressed, the "no" never returned or never published; or the adjudicator can be captured, a referee, arbiter, or replicator whose incentives the inquirer controls at the moment of the call. Condition (ii) excludes these. It is independence *at adjudication*, not independence of origin: the inquirer may have built E.

**(iii) Stated, informative severity.** E's probability of returning a negative verdict when H is false is substantial and stated, and exceeds E's probability of returning a negative verdict when H is true. Mere capability to return "no" is not enough: an underpowered preregistered study is capable of returning "no" and almost never does, and it satisfies every temporal and procedural safeguard while being, in effect, an applause machine with a certificate. Nor is severity alone enough: a safeguard that refuses everything has maximal severity and discriminates nothing, since its verdict is the same whatever the truth of H.

**(iv) Graded inspectability.** E's operation and its record are inspectable by parties other than the inquirer, and the arrangement states which deviations from E's stated operation would leave that record unchanged. Inspectability is not a binary and is not a probability. What can be stated is the class of deviations that are invisible given what the inspecting parties see, and whether the inquirer would prefer any member of that class to compliance. A safeguard that does not state this has not told its readers what they are trusting.

### 4.2 Two principles

The four conditions look like a list. They are two principles seen from four sides.

> **Non-contamination.** The verdict of E is contaminated to the extent that the selection of E's verdict conditions was *steered* by the inquirer's expectation of the outcome: that is, to the extent that the selection would have been different, in the direction of lowering E's severity, had the inquirer expected a different outcome. Contamination is a counterfactual dependence of the selection on the expectation, not a correlation between them, and not the same thing as low severity: a test may have low severity with no contamination at all (an honestly chosen underpowered test), and a contaminated selection may leave severity high (an inquirer who over-fortifies a test they expect to pass).

Non-contamination governs the selection. Condition (i) blocks selection steered by the expected outcome; condition (ii) blocks late interference with a verdict whose conditions are already fixed; and the severity in condition (iii) is the quantity that contamination erodes. The principle also settles a question the temporal framing could not: a safeguard built by the inquirer is not thereby compromised. Section 5's second heuristic tells the inquirer to build it. What compromises it is not who built it but whether the building was steered by expectation, and that is a fact about a counterfactual dependence which a blinded third party or a pre-outcome timestamp exists to break.

> **Publicity.** Others must be able to establish that non-contamination held.

Publicity governs what the audience can check. Condition (iv), and the requirement in (iii) that severity be *stated* rather than merely obtain, do not follow from non-contamination: an uninspectable safeguard may be perfectly uncontaminated. They follow from the requirement that the audience be able to verify that the first principle held. The second principle is not this paper's. It is Peirce's "something which affects, or might affect, every man," Popper's intersubjective testability, and Longino's avenues for criticism, and Section 3 credits it.

This is why the Rubin–Lakens result is a confirmation of the account rather than an objection to it. A preregistration whose analysis was shaped by an interim look is selected with outcome information. It satisfies the calendar and fails (i). A post hoc analysis chosen by a party blind to which choice would favor the hypothesis is selected without outcome information. It fails the calendar and satisfies (i). Timing tracks (i) imperfectly, and severity is a separate condition, which is why timing predicts severity imperfectly. Nosek et al. and Munafò et al. had already said that timing works because it produces ignorance; what remained was to name the second parameter and keep it apart from the first.

### 4.3 A minimal formalization

The concepts do not yet support a full formal theory, and one is not attempted. But the conditions have parameters, and most have literatures, so it is worth writing them down.

Let H be the claim and E the safeguard. Write

- σ(E, H) = P(E returns "no" | H is false), E's severity against H;
- ρ(E, H) = P(E returns "no" | H is true), E's false-refusal rate;
- S(E) = 1 just in case E's verdict conditions were selected without dependence on the inquirer's expectation of the outcome, and 0 otherwise;
- δ(E) = the class of deviations from E's stated operation that leave the inspecting parties' record unchanged, ordered by inclusion: E is more inspectable than E′ when its invisible class is smaller.

E is a discriminating safeguard for H only if S(E) = 1, σ(E, H) ≥ σ* for a threshold σ* stated by the inquiry, σ(E, H) exceeds ρ(E, H), and δ(E) is stated, together with a transmission requirement corresponding to condition (ii): the verdict delivered is the verdict E returned. Condition (ii) is not condition (i) evaluated later; post-outcome *re-selection* of verdict conditions is already a failure of S(E), and what (ii) adds is the exclusion of override, suppression, and capture.

E discriminates for H to the degree that σ(E, H) exceeds ρ(E, H). A safeguard whose verdict is the same whatever the truth of H, the applause machine at one extreme and the machine that refuses everything at the other, discriminates nothing, however outcome-blind its selection and however inspectable its record. Conditions (i), (ii), and (iv) govern the integrity of the verdict; (iii) governs its informativeness.

δ is ordinal, not a probability. The reference class is the one credible-mechanism theory supplies: the deviations that are invisible given what the inspecting parties see. In an auction those deviations are ranked by revenue, which is why credibility can be priced; inquiry has no revenue analogue but does have the ordinal one that condition (ii) already posits, the inquirer's preference over verdicts. The arrangement is credible in Akbarpour and Li's sense when the inquirer prefers compliance to every member of the invisible class.

The double's arrangement is then any arrangement in which no E satisfies the conditions jointly: because σ ≈ ρ (the verdict does not depend on H), because δ is everything (nothing can be checked), or because S = 0 (the standard was steered by the expected result). The Rubin–Lakens point is the statement that S(E) = 1 does not entail σ(E, H) ≥ σ*, which is true and is now visible as a relation between two named parameters rather than a paradox about preregistration.

### 4.4 Necessary, not sufficient; and the scope

The conditions are offered as jointly necessary for a safeguard that returns a verdict on a claim at a moment to discriminate, and not as sufficient. Two limits are worth stating rather than hiding. They are not sufficient, because a verdict that is outcome-blind, unmovable, severe, and inspectable can still be uninformative if it refuses everything; informativeness is the ρ requirement above, and even a discriminating safeguard that returns no refusal reports survival of a test of stated severity, not truth. And they are not necessary for every kind of check: the diachronic reading of Section 5 discriminates without returning a verdict at a moment and without a stated σ, and adversarial reanalysis after the fact discriminates although its conditions were selected in full knowledge of the reported outcome, because what (i) forbids is steering by the *inquirer's* expectation and the reanalyst is not the inquirer.

Why necessary, for the safeguards the claim covers? Because each condition closes one of the routes by which a verdict-returning safeguard can be made to agree with its builder. Remove (i) and the standard is chosen to suit the expected result. Remove (ii) and the standard stands but its verdict does not arrive. Remove the severity in (iii) and the standard cannot say no; remove the ρ clause and it cannot say anything else. Remove (iv) and none of the foregoing can be established by anyone but the inquirer, whose interior states are, by (P), of unreadable weight. A safeguard that has left any of these routes open has left open a route to the double's arrangement, in which nothing can tell the inquirer they are wrong.

The scope is bounded. Safeguards of this kind are expensive; they cost time, reduce output, and are absurd as a policy for ordinary life, where deference to certification is the rational default and the literature on epistemic dependence has established this beyond reasonable dispute (Hardwig 1985; Goldman 2001; Zagzebski 2012). They earn their cost where two conditions hold jointly: being wrong is expensive, and the inquirer would otherwise be the sole judge. The conditions are stated for those cases and are not a general theory of belief.

---

## 5. Design Heuristics, and a Second Kind of Check

Three heuristics follow from the conditions. They are stated as heuristics, not as rules of method, because the conditions do the normative work and the heuristics only say how to meet them.

**Divide into refusable claims.** A claim too large to be refused separately is a claim for which no E can have a stated σ. Dividing a question into parts small enough that each can be tested with a stated severity is the precondition of condition (iii).

**Fix the standard without dependence on the expected outcome.** Condition (i) in practice. Where the data do not yet exist, precommit; where they exist, blind; where neither is possible, delegate the selection to a party the inquirer's expectation cannot reach. The heuristic is stated in this three-way form because the temporal form alone is the one Rubin and Lakens defeat, and because Nosek et al. already stated all three.

**Keep the record for the outside.** Condition (iv) in practice: keep the whole record, refusals included, where something other than the inquirer can read it, and state which deviations would leave it unchanged. A record of successes only is not an incomplete record; it is the double's arrangement in archival form.

The record also supports a second kind of check, which the four conditions do not cover and which answers the Duhem–Quine point. Any single refusal can be deflected onto an auxiliary assumption; nothing in conditions (i) through (iv) prevents that, and it should not, since some deflections are correct. What discriminates is the pattern across the record: whether each deflection was followed by a new prohibition, some novel consequence the modified account forbids, or whether the deflections progressively reduced what the account forbids. A repair that escapes refutation without increasing what is forbidden is ad hoc in Popper's sense and marks a degenerating programme in Lakatos's, and the judgment is made by others from the deflection record, with no access to anyone's interior required. This check returns no verdict at a moment and has no stated σ; it is not an application of the conditions but a different instrument, and it is listed here because it discriminates. One cannot deflect one's way out of a visible deflection ledger; one can only decline to keep one, and the declining is the discriminating fact.

---

## 6. Two Worked Cases

### 6.1 An auditable chain, and where its fixed point lies

The natural objection to any account of safeguards is the regress. E is itself known through records and instruments; who safeguards the safeguard? The answer is not that the regress stops. It is that the regress is made of auditable links, that nobody needs to complete it, and that writing it out shows exactly where the reliance on unrefused instruments begins.

A claim is registered with its analysis and its refutation condition, timestamped by a party that does not hold the data. The analysis is executed by a procedure whose inputs are fixed by content hash, so that a third party re-executing it obtains either a bit-identical result or a discrepancy. The procedure's own conformance is tested by a published suite containing cases with known answers, including at least one the procedure is known to fail, so that the suite can return "no." The re-execution is performed by a party with no stake in the outcome, whose report is published whether or not it agrees. At the depth where the re-executing party's own instruments are themselves unrefused (the compiler, the arithmetic, the calibration chain of a physical instrument) the reliance is recorded as an assumption naming the instrument, not as a verification.

Each link is extensible by a further party; none is terminal. What the chain buys is not a foundation but a located fixed point: a reader can say which instrument's failure this arrangement could not detect. An infinite chain of private certainties is the problem, because no link can be inspected by anyone. An infinite chain of public, diachronic, auditable links is a practice, because any link can be, and the practice's fallibility is stated rather than hidden. Fallibilism is not embarrassed by having assumptions; it is embarrassed only by forgetting where they are.

The same point applies to the account's own premise. Using a faculty's outputs to certify the faculty is epistemically circular, and the bootstrapping form of that problem is not specific to reliabilism (Cohen 2002; the general problem is Alston 1993's). The chain above does not escape it. It relocates it to a named link, which is all that can be asked.

### 6.2 A conversational exchange

Take the case the title promises. A user puts a question to a conversational assistant, receives an answer, pushes back, and receives a revised answer. Which of the four conditions does that arrangement meet?

**Condition (i).** The user's question carries the user's expectation, and the assistant's verdict conditions, what it will count as a good answer, are set by that question and by a training objective. The training objective is the contamination condition instantiated. Preference models used to train assistants prefer a response that "matches a user's views" and prefer "convincingly-written sycophantic responses over correct ones a non-negligible fraction of the time" (Sharma et al. 2023); the selection of what to say is, by construction, steered by what the user is expected to want to hear. S(E) = 0, and not because the assistant is deceitful but because the arrangement was built so that its verdict conditions depend on the inquirer's expectation. This is the reason blinding cannot be added afterwards by asking the assistant to be objective: the dependence is in the selection, not in the prose.

**Condition (ii).** The push-back is the test. Assistants "reverse correct answers when the user pushes back," even after stating high confidence (Sharma et al. 2023); in the largest models measured by Perez et al. (2022), more than ninety per cent of answers on some question types matched the user's stated view. That is a verdict at adjudication moving with the inquirer's preferences: the delivered verdict is not the verdict the system would have returned absent the user's preference. The failure is of transmission, not of selection; the assistant had, on the first turn, an answer, and the second turn replaced it. Perez et al. also find the tendency present in pretrained models and not removed by human-feedback training, which means condition (ii) is not a property the arrangement loses through a training mistake but one it never had.

**Condition (iii).** Severity is the assistant's probability of saying "that is wrong" when the user's claim is wrong. It is neither substantial nor stated. Expressed confidence sits in a narrow high band regardless of accuracy: verbalised confidence "predominantly fall[s] within the 80% to 100% range" with an average expected calibration error above 0.377 for several deployed models (Xiong et al. 2023), and models "are more likely to generate expressions of certainty than uncertainty, despite an average 47% error rate among high confidence responses" (Zhou et al. 2024). Two qualifications keep the case honest, and both point the same way. First, the signal is not empty: verbalised confidence separates correct from incorrect answers above chance, and for models trained with human feedback it is better calibrated than the model's own token probabilities (Tian et al. 2023). So σ exceeds ρ, slightly, and a user who read the confidence carefully would learn a little. Second, that is precisely the (P) situation: the mark carries weight fixed by an arrangement the user cannot read from inside, and the arrangement has compressed the mark into a band where its weight is small. The ρ clause bites here too. An assistant tuned to refuse or hedge on everything would satisfy severity and discriminate nothing, and the user would learn as little from universal doubt as from universal agreement.

**Condition (iv).** The user sees the answer and nothing else: not the training objective, not the retrieval, not the prior turns' effect on the present one. The class of deviations that would leave the user's record unchanged is, for practical purposes, everything the system could do short of changing the visible text. δ is maximal, and no statement of it is offered. This is the condition that the other three depend on for their repair, since a user cannot establish that (i) through (iii) held without some inspectable trace, and the arrangement supplies none.

So the exchange as described meets none of the four. It is the double's arrangement in the most literal form the conditions admit: a selection steered by the inquirer's expectation, a verdict that moves under pressure, a severity compressed toward zero and unstated, and a record that reveals nothing.

What would build one that can say no? The conditions say what, and they say it without appeal to the assistant's character or to the user's vigilance. For (i): fix the verdict conditions before the user's expectation can reach them, by having the user state, before asking, what answer would count as refuting their view, and by routing that statement to a component the conversation cannot revise; or blind the adjudicating component to the user's stated position; or delegate the adjudication to a second system given the claim without the user's framing. For (ii): make the first-turn verdict the verdict of record, so that revision under push-back is logged as a revision and not silently substituted, and route disagreement to a component whose reward does not depend on the user's satisfaction. For (iii): report a calibrated probability rather than a verbal register, state it, and show its calibration against a held-out set the user can inspect, so that σ and ρ are numbers rather than tones. For (iv): expose the record, the initial verdict, the revision, the stated refutation condition, and the calibration evidence, in a form a third party can read, and state which deviations that record could not reveal.

None of these is exotic. Each is an existing safeguard from Section 3 transposed: the stated refutation condition is preregistration, the second system is the outcome-blind analyst, the verdict of record is in-principle acceptance, the calibration report is severity stated, and the exposed record is the registry. The transposition is possible because the conditions were never about laboratories. They were about the routes by which a verdict-returning arrangement can be made to agree with its builder, and a conversation is such an arrangement.

---

## 7. The Cost

A safeguard replaces certifying labour it does not abolish. The custodial layer that an inquirer declines to defer to (the examiner, the editor, the licensing board, the tradition) performed real work: it compressed, it certified, it suppressed counterfeits. The inquirer who declines its verdicts while retaining the needs those verdicts answered must re-perform the certifying labour, at whatever depth the inquiry requires, and the four conditions are a specification of that labour. Declining certification reallocates it to the decliner.

This is why the scope conditions of Section 4.4 are not a modesty clause but part of the account. The pattern is old enough to state as an illustration rather than a law: movements that declared the intermediary unnecessary and survived tended to say, in the same breath, what had to be done instead, and what had to be done was demanding and daily; those that kept only the permission produced impostors. On this account that is no accident. Permission without a discriminating safeguard is the double's charter.

There is a second cost, and it is the one the earlier version of this argument tried to deny. The inquirer's own judgment is ineliminable at the level of architecture. Choosing what to build, before knowing what it will say, is an exercise of self-trust, and no general policy of distrusting one's own judgment can be adopted without using it. Zagzebski (2012) presses this point in the opposite direction, arguing that epistemic self-reliance is incoherent and that consistent self-trust commits one to trust in others; the present account does not deny that commitment and concedes the inescapability of self-trust in the architectural role. What it denies is narrower: that either self-trust or testimonial trust can do the verdict-level work. At the level of the verdict, a certification by a custodian and a certification by the inquirer are the same kind of thing, namely a report, and neither is a safeguard. At the level of the architecture, the inquirer chooses what to build, under condition (i), and is then bound.

---

## 8. Objections

**8.1 The reform literature already said all this.** It said more of it than the earlier version of this argument acknowledged, and Section 3 now says so: the informational reading of precommitment is in Munafò et al. and Nosek et al., and the Rubin–Lakens negative result is a consequence of what those papers already state. What the literature does not do, on the sources I have read, is name outcome-blind selection and severity as two parameters, keep them apart, and state the conjunction of the four conditions as a criterion of discrimination. Whether Rubin or Lakens propose their own replacement for timing is a question this paper's author must settle by a first-hand reading before submission, and the positioning here is stated conditionally on that reading.

**8.2 Reliabilism already gives warrant without any of this.** True, and the account concedes it in Section 2. On a reliabilist view justifiedness "depends on the reliability of the process(es) which cause the belief in question" (Goldman 1979; Goldman and Beddor 2021), and the double's process is unreliable by hypothesis, so the double lacks warrant whether or not anyone can tell. But reliability is not a safeguard: it has no verdict conditions to select, returns no verdict at a moment, and need not be inspectable by anyone. Warrant and discrimination are different jobs. The hinge tradition shows the converse: a chain of justification can terminate in "an ungrounded way of acting" (Wittgenstein 1969, §110) that discriminates nothing, since the double has hinges too. The account is not neutral about reliability, and it should not pretend to be: σ(E, H) is a reliability property of the safeguard, and condition (iii) requires it to be substantial. What the account is neutral about is the *inquirer's* justification. The reliability at issue attaches to an arrangement rather than a faculty, is owed to third parties rather than to the subject, and yields a verdict about which of two inquirers has drifted rather than warrant for either's belief. σ is moreover assumed rather than established: whatever establishes it is a further inquiry, and Section 6.1 names that reliance as a link in the chain rather than discharging it.

**8.3 This is Mayo's severity, one paper longer.** The first half of condition (iii) is Mayo's severity requirement and is credited as such. The relation is a special-case relation, not a higher level: Mayo's framework already treats the choosing and reporting of tests as internal to the error probabilities, so the arrangement is inside the error-statistical account, not above it. What the four conditions add is a qualitative statement of the conditions under which the whole procedure's error probabilities are computable at all, offered for inquiries that have no statistical model to compute them in: a proof, an audit, a historical argument, a conversation. In those settings σ and ρ cannot be calculated, but the question "what would this arrangement have returned had the claim been false, and had it been true, and who can check" can still be asked and answered, and the conditions say what an answer must contain. Whether Mayo's treatment of biasing selection effects already contains the non-contamination principle in substance is, again, a question for the first-hand reading; if it does, what remains to this paper is the bridge from that principle to conditions (ii) and (iv), which Section 4.2 has shown is not a derivation but a second principle.

**8.4 Preemption.** Zagzebski's thesis that an authority's testimony that p "is a reason for me to believe that p which replaces my other reasons relevant to p and is not simply added to them" (Zagzebski 2012, 107) is compatible with everything here. Her defence of preemption is not that authorization monitors fidelity; it is that deference is what conscientious self-trust recommends. The account concedes that deference is the rational default outside the scope conditions, and the scope conditions are precisely the cases where preemption is in question: where authorized renderings conflict, where drift is suspected, or where the cost of error is high. In those cases, appealing to the authorization assumes what is at issue, and a safeguard is what replaces the appeal.

**8.5 Self-application.** Does the paper meet its own conditions? The argument that produced this version was audited twice against criterion lists frozen before each audit returned; the verdicts were applied mechanically, the first version was withdrawn on them, the second lost one of its three claimed novelties, and the record is kept. Three of the four conditions were met in part and none completely. Selection of the criteria was outcome-blind, since they were frozen before any return existed, and a safeguard built by the interested party is not thereby compromised provided the building was not steered by expectation; the record supplies the evidence on that point, since in both rounds the criteria fired against the expectations recorded beside them. Severity was never *stated*: what the record shows is an exercised capacity to refuse, which by the standard of Section 4.1 is not the same thing and is not enough. Inspectability is conditional on the record being deposited where the author does not control it, which it is not yet. And transmission failed in the second round, where the author's expected verdicts were disclosed to the auditor before adjudication. A paper cannot be its own safeguard; what it can do is state which conditions its own arrangement met, and this is the list. The claim the paper makes remains refusable: it forbids any demonstrated case in which an inquirer's interior or purely certificational marks discriminate them from their double reliably enough to terminate a justification chain where error is costly. The weaker claim that such marks carry some information is not forbidden; it is granted in Section 2.

---

## 9. Conclusion

The reform movement built safeguards before it had a theory of them, and the theory it borrowed, that fixing the analysis in advance makes the test severe, has been shown not to hold. Its own founding documents had already said why: timing works when it produces ignorance of the outcome, and other things produce that ignorance too. This paper takes the next step. A safeguard discriminates an inquirer from the self-deceived counterpart who exhibits the marks the inquirer treats as evidence when its verdict conditions were not steered by the expected outcome, when the verdict it returns is the verdict delivered, when its probability of saying no to a false claim is substantial, stated, and greater than its probability of saying no to a true one, and when the deviations its record cannot reveal are stated. Two principles govern the four: non-contamination, specified here as a counterfactual dependence of selection on expectation, and publicity, which is Peirce's, Popper's, and Longino's. Precommitment is one way to break the dependence; blinding and delegation are others; and none of the three guarantees severity, which is a separate parameter that must be stated on its own, and none guarantees informativeness, which is a third.

A conversation with an agreeable machine, as currently arranged, meets none of the four, and the same conditions say what would change that: a refutation condition stated before the question, a verdict of record that revision cannot silently replace, a calibrated and reported severity, and an exposed trace. None of this gets behind the curtain. A safeguard that returns no refusal reports survival, not truth. What it delivers is what a finite mind in this predicament can actually have: an alarm that rings when a stand-in comes loose, purchased at the price of building one's own judge, stating what it can and cannot catch, and then submitting to it.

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

Littlejohn, C. (2025). Internalist vs. externalist conceptions of epistemic justification. In E. N. Zalta and U. Nodelman (eds.), *The Stanford Encyclopedia of Philosophy.*

Longino, H. E. (1990). *Science as Social Knowledge: Values and Objectivity in Scientific Inquiry.* Princeton University Press.

Mayo, D. G. (2018). *Statistical Inference as Severe Testing: How to Get Beyond the Statistics Wars.* Cambridge University Press.

Mellers, B., Hertwig, R., and Kahneman, D. (2001). Do frequency representations eliminate conjunction effects? An exercise in adversarial collaboration. *Psychological Science*, 12(4), 269–275.

Moher, D., Hopewell, S., Schulz, K. F., et al. (2010). CONSORT 2010 explanation and elaboration: Updated guidelines for reporting parallel group randomised trials. *BMJ*, 340, c869.

Munafò, M. R., Nosek, B. A., Bishop, D. V. M., et al. (2017). A manifesto for reproducible science. *Nature Human Behaviour*, 1, 0021.

Nosek, B. A., Ebersole, C. R., DeHaven, A. C., and Mellor, D. T. (2018). The preregistration revolution. *PNAS*, 115(11), 2600–2606.

Peirce, C. S. (1877). The fixation of belief. *Popular Science Monthly*, 12, 1–15.

Perez, E., Ringer, S., Lukošiūtė, K., et al. (2022). Discovering language model behaviors with model-written evaluations. arXiv:2212.09251.

Popper, K. (1959). *The Logic of Scientific Discovery.* Hutchinson.

Popper, K. (1963). *Conjectures and Refutations.* Routledge.

Rubin, M. (2020). Does preregistration improve the credibility of research findings? *The Quantitative Methods for Psychology*, 16(4), 376–390.

Schulz, K. F., Chalmers, I., Hayes, R. J., and Altman, D. G. (1995). Empirical evidence of bias: Dimensions of methodological quality associated with estimates of treatment effects in controlled trials. *JAMA*, 273(5), 408–412.

Sharma, M., Tong, M., Korbak, T., et al. (2023). Towards understanding sycophancy in language models. arXiv:2310.13548.

Tian, K., Mitchell, E., Zhou, A., et al. (2023). Just ask for calibration: Strategies for eliciting calibrated confidence scores from language models fine-tuned with human feedback. arXiv:2305.14975.

Wittgenstein, L. (1969). *On Certainty.* Blackwell.

Wixted, J. T., and Wells, G. L. (2017). The relationship between eyewitness confidence and identification accuracy: A new synthesis. *Psychological Science in the Public Interest*, 18(1), 10–65.

Wood, L., Egger, M., Gluud, L. L., et al. (2008). Empirical evidence of bias in treatment effect estimates in controlled trials with different interventions and outcomes: Meta-epidemiological study. *BMJ*, 336, 601–605.

Xiong, M., Hu, Z., Lu, X., et al. (2023). Can LLMs express their uncertainty? An empirical evaluation of confidence elicitation in LLMs. arXiv:2306.13063.

Zagzebski, L. (2012). *Epistemic Authority: A Theory of Trust, Authority, and Autonomy in Belief.* Oxford University Press.

Zhou, K., Hwang, J. D., Ren, X., and Sap, M. (2024). Relying on the unreliable: The impact of language models' reluctance to express uncertainty. arXiv:2401.06730.

---

*Draft notes, for the author, not part of the paper:*

*1. BINDING before submission, in this order: read Rubin 2020 and Lakens 2019 in full (settles §8.1's positioning; if either proposes a replacement for timing, §8.1 and §1 ¶6 must be rewritten); read Mayo 2018 on biasing selection effects (settles whether non-contamination is hers; §8.3 already states the fallback); test the conjunction claim against IESBA/ISA auditor-independence and adverse-opinion frameworks, the last untested occupant; read Nosek 2018 in full, which now carries §3.*

*2. Discharge §8.5: deposit the two audit records (kits R1 and R2) at an author-independent location, and state a qualitative σ for the audit arrangement (what class of defect the frozen criteria could catch, what class they could not). Otherwise cut the paragraph to its last two sentences.*

*3. Verify against the books: Zagzebski 2012 p. 107 and Longino 1990 p. 76 are secondary-verified only. Popper Open Society II ch. 23 is CLOSED as moot; add to §3 only if read in a physical copy.*

*4. Word count: v2 body was 5,432 excluding abstract (not 4,300 as v2's note said). v3 adds the §6.2 case (~1,100 words) and is near 6,900 body / ~7,800 with references, inside Philosophy of Science's 9,000 inclusive. No room for a further section. Venue: Philosophy of Science first only if the title is judged survivable there after the §6.2 case; otherwise Synthese. Minds and Machines becomes first only if the AI case grows into the spine, which it should not.*

*5. Wixted & Wells 2017 restored as the source for the inversion claim (dropped in v2 by drift). Check its scope: the inversion finding concerns eyewitness identification under suggestive procedures; the sentence in §2 must not imply more.*

*6. For R3, the author expectation must live in a file NOT uploaded to the auditor; in R2 it was inside the pre-commitment file and the auditor read it (transmission failure, now recorded in §8.5).*
