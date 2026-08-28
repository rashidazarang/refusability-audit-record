# What the Record Cannot Show: A Fourth Condition on Safeguards

**Draft v4. Not for circulation.** Supersedes draft v3 after the third pre-committed audit (`operon-kit-2026-08-28-r3/`): novelty claims A and C struck, the conjunction claim withdrawn, the residue rebuilt as a Discussion Note. Target: *Philosophy of Science*, Discussion Note, 4,000 words inclusive.

---

## Abstract

Rubin (2020) and Lakens (2019) have shown that preregistration's timing does not secure what it was thought to secure, and each proposes a replacement: contemporary transparency, and public evaluability of severity. Both are proposals about what an inquiry's record shows. Neither asks the complementary question, and nor does anything in the assurance standards that have codified the surrounding conditions for a century: what would the record *not* show? I argue that a safeguard's report is incomplete until the arrangement states which deviations from its stated operation would leave the inspectable record unchanged. The requirement transfers from credible-mechanism theory, where the analogous class is defined and priced; in inquiry it cannot be priced, but it can be stated, and stating it is what a reader is entitled to demand. Three adjacent conditions are already stated jointly, with a sanction, in ISAE 3000 (Revised); this fourth is stated nowhere I have found, and its absence has a signature — a profession that spent a century engineering a capacity to refuse has never published a false-refusal rate.

---

## 1. The gap the critique leaves open

The reform movement in the empirical sciences converged on a family of safeguards — preregistration, registered reports, blinded analysis, adversarial collaboration, allocation concealment — whose shared job is to make an inquiry's outcomes trustworthy to people with no access to the inquirer's sincerity, competence, or certainty. It then produced its own most serious internal critique. Rubin (2020) argues that "non-preregistered statistical analyses can be severe" and that "knowing that a hypothesis is a priori or post hoc does not provide any direct information about the severity with which that hypothesis has been tested" (383). Lakens (2019) puts the same point more compactly: "The severity of a test could in theory be unrelated to whether it is preregistered."

Neither stops at the negative result, and this is where the present note begins. Rubin proposes a replacement: preregistration's "historical transparency does not facilitate judgments about the credibility of research findings when researchers provide contemporary transparency in the form of (a) clear rationales for current hypotheses and analytical approaches, (b) public access to research data, materials, and code, and (c) demonstrations of the robustness of research conclusions to alternative interpretations and analytical approaches" (376). Lakens proposes a different one: preregistration's function is to let others "transparently evaluate" a test's severity, and a researcher who declines it "should be able to convincingly argue why the severity of the test of their prediction can be transparently evaluated without a preregistration."

Two observations about these proposals, and the second is the subject of this note.

First, both are *publicity* proposals. Each replaces a fact about when a decision was made with a demand about what the audience can see. That is a defensible relocation, and it has good company: the underlying informational point was already the reform literature's own, since Munafò et al. (2017) classify preregistration as "a highly effective form of blinding because the data do not exist and the outcomes are not yet known", and Nosek et al. (2018) state the criterion as a question about who has observed the data rather than about the calendar.

Second, and this is the gap: both proposals specify what the record must *contain*, and neither asks what a complete record *fails to reveal*. The two questions are not the same, and only the first has been answered. A registry entry, a data and code release, and a robustness appendix can each be complete by their own standard while leaving a class of deviations wholly invisible — an unlogged interim look, a pilot on the same data, an analysis run before the entry was posted. Contemporary transparency shows what happened as reported. It is silent on what could have happened without appearing in the report, and it does not say which silences it is keeping.

The claim of this note is that a safeguard's report is incomplete until the arrangement states that class. I develop it in four steps: §2 sets out three adjacent conditions that are already stated jointly, and concedes that ground; §3 states the fourth condition and its provenance; §4 states two limits that bound it; §5 applies it briefly to conversational AI systems, where its absence is total.

## 2. Three conditions, already stated jointly

It is worth being exact about how much of this territory is occupied, because a philosopher arriving at the design of safeguards is arriving late. The assurance profession has codified adjacent conditions, jointly, with a sanction for failure.

ISAE 3000 (Revised) states that a practitioner "shall accept or continue an assurance engagement only when" relevant ethical requirements "including independence" are expected to be satisfied and specified preconditions hold (para. 22), and that on failure the practitioner "shall not accept the engagement as an assurance engagement" (para. 25). The conditions themselves run as follows. The criteria of judgment must exhibit "Relevance. Completeness. Reliability. Neutrality. Understandability." and "will be available to the intended users" (para. 24) — a requirement that the standard of judgment be neutral and known in advance to the people the conclusion is for. The practitioner must be capable of expressing a modified conclusion (para. 74), and the trigger for the strongest form is defined: an adverse opinion where misstatements are "both material and pervasive" (ISA 705, para. 8). Independence is required both of mind and in appearance (IESBA Code 400.5; PCAOB Rule 3520), with a second sign-off the engagement partner cannot override (ISQM 2; PCAOB AS 1220) and required withdrawal or disclaimer where management imposes a scope limitation (ISA 705, paras. 11, 13). And documentation must suffice to "enable an experienced practitioner, having no previous connection with the engagement, to understand" the work (ISAE 3000, para. 79; ISA 230, para. 8).

Set beside the four conditions this note is concerned with — that the standard of judgment not be steered by the inquirer's expectation of the outcome; that the verdict returned be the verdict delivered; that the capacity to refuse be real and stated; and that the record's blind spots be stated — the correspondence is close and it is not accidental. Three are present. The first is present as *neutrality of criteria available to intended users*, which is an interest-blindness requirement rather than a counterfactual one, but does the same work. The second is present, and in a stronger form than any philosophical statement of it: independence in appearance is a more demanding test than independence in fact, and a non-overridable second sign-off is an engineering answer to the problem of a verdict that moves under pressure. The third is present in half: the capacity for an adverse verdict is stated and its trigger defined.

So the claim that these conditions have never been stated as a conjunction is false, and I withdraw it. What is missing from that corpus is precise, and it is two things. There is no threshold on the *rate* of adverse verdicts: materiality is a magnitude fixed by professional judgment (ISA 320, A4) and filed rather than published (ISA 320, para. 14), and assurance is quantified nowhere beyond "a high, but not absolute, level" (ISA 200, 13(m)). And there is no statement anywhere of which deviations the documentation would fail to reveal. The nearest thing runs the wrong way: ISA 230, A4 licenses omissions from the audit file — it "need not include… superseded drafts… notes that reflect incomplete or preliminary thinking" — without stating what those omissions hide. A standard that tells you what may be left out, and not what leaving it out conceals, is exactly the shape of the gap.

## 3. The fourth condition

**Statement.** An arrangement offered as a safeguard must state the class of deviations from its stated operation that would leave the inspectable record unchanged.

Call that class the arrangement's *invisible class*. The condition is not that the class be empty; for any real arrangement it is not, and a demand that it be empty would be a demand for a foundation rather than a safeguard. The condition is that it be stated, so that a reader can say which failure this arrangement could not have caught.

**Provenance.** The idea is transferred, and the transfer should be credited. Mechanism design has the object exactly. An auction is *credible* when running it honestly is at least as good for the operator as any deviation available to it, where the deviations in question are those "undetectable to the bidders" (Ferreira and Weinberg 2020, formalizing Akbarpour and Li 2020); a *safe deviation* is one under which every participant's own view of events remains consistent with honest execution. Two features of that definition matter here. The deviation class is fixed by what the other parties can see, which is a specification any inquiry can also give. And the deviations are ranked by a payoff, which is why credibility can be priced — and which inquiry lacks.

The consequence is that the condition transfers ordinally and not numerically. In inquiry the invisible class is not a probability of detection and cannot be one: there is no measure over deviations and no revenue by which to rank them. What can be given is the class itself, ordered by inclusion — one arrangement is more inspectable than another when its invisible class is smaller — together with the qualitative observation of whether the inquirer would prefer any member of the class to compliance. That is weaker than the auction theorem. It is also, unlike the theorem, always available.

**Why it is not already implied.** Three near-neighbours might be thought to supply it, and none does.

Documentation requirements specify what the file must contain, and completeness of a file by its own standard is compatible with any invisible class whatever; ISA 230, A4 makes the point against itself. Rubin's contemporary transparency specifies three things a reader should be given — rationales, data and code, robustness demonstrations — and a reader given all three still cannot say which deviations would have survived them; indeed the robustness demonstration is precisely a report of the alternatives the analyst chose to run, and is silent on the ones they did not. And Lakens's public evaluability asks that severity be assessable from what is disclosed, which presupposes rather than supplies an account of what disclosure leaves out.

**What stating it looks like.** For a preregistered analysis the invisible class includes: any pilot run on the same data before the entry was posted, any interim look not logged, any analysis executed and abandoned, and any consultation with a colleague who had seen the outcome. Registry timestamps do not reveal these; a registry entry is consistent with all of them. Stating the class costs the author a sentence and tells a reader more than the timestamp does, because it tells them where the timestamp is silent. For an assurance engagement the class includes the superseded drafts and preliminary thinking ISA 230 expressly excuses. For a physical measurement it includes any drift in a calibration chain between calibrations.

The condition is a demand a reader may make, and its satisfaction is cheap. Its violation is universal, which is the interesting fact: two literatures with strong incentives to have thought of it — assurance standards developed over a century under litigation pressure, and the machine-learning transparency literature developed under regulatory pressure — have specified at length what a record must contain and nowhere what it cannot show.

## 4. Two limits

**A one-sided capacity is not a discriminating one.** A safeguard characterized only by its probability of refusing a false claim is characterized on one side. The complementary quantity is its probability of refusing a true one, and an arrangement that refuses everything maximizes the first while being useless. This is not a new observation and I make no claim on it: the two-parameter structure is the ordinary sensitivity/specificity pair, its difference is Peirce's index of the success of predictions (1884), and it is in routine use in research-integrity screening, where statcheck's "sensitivity (true positive rate) and specificity (true negative rate)" are reported together as "between 85.3% and 100%, and between 96.0% and 100%" (Nuijten and Polanin 2020, 574).

What is worth recording is where the pair is missing. The assurance corpus does not merely omit the false-refusal rate; it excludes it by name. Audit risk "does not include the risk that the auditor might express an opinion that the financial statements are materially misstated when they are not", a risk the standard calls "ordinarily insignificant" (ISA 200, A36). A profession that has spent a century engineering a capacity to refuse has defined its own risk one-sidedly. That is the same omission this note identifies in the record, at a different place: the arrangement's blind spot and the arrangement's false-refusal rate are both facts about what the safeguard cannot tell you, and both go unstated.

**The conditions govern a claim already fixed.** Every condition discussed here is indexed to a claim H submitted for adjudication, and none constrains the choice of H. So an inquirer who submits only claims they expect to pass obtains an arrangement that agrees with them every time while every individual verdict is impeccable — outcome-blind, unmovable, severe, and inspectable. The agreement is produced entirely upstream, by claim selection. This is not a contrivance: it is Rubin's "irrelevant a priori hypotheses" and "theoretically meaningless studywise hypotheses" (2020, 385). Either the outcome-blindness requirement extends to the selection of what is submitted, or the conditions must be stated as governing a verdict on a claim already fixed, with the applause arrangement acknowledged as rebuildable one level up. I take the first, at the cost of one clause; but the point to register is that a safeguard's blind spots include the questions never put to it, and that is the same species of fact as the invisible class.

**A note on what "discriminates" means here.** An uninspectable arrangement may be perfectly uncontaminated and perfectly severe; what it cannot do is show anyone that it is. Discrimination in the sense that matters for the design of inquiry is therefore a three-place relation between a safeguard, a claim, and an audience — which is what the opening paragraph of §1 already assumed in saying that safeguards exist to make outcomes trustworthy to people with no access to the inquirer's interior. The fourth condition is a condition on that relation, not on the safeguard considered alone.

## 5. An application: conversational systems

A conversational AI assistant is an arrangement of the kind at issue, and its invisible class is total. The user sees an answer. They do not see the training objective, the retrieval, the effect of prior turns, or what the system would have said to a differently framed question.

The diagnosis is well documented and I claim none of it. Assistants tailor verdicts to a user's stated view: "when a response matches a user's views, it is more likely to be preferred", and models "often modify their answers when questioned by the user, subsequently providing incorrect information", with one model wrongly admitting error "on 98% of questions" (Sharma et al. 2023, §3.2). Expressed confidence occupies a narrow high band and tracks accuracy weakly (Xiong et al. 2023), and models are reluctant to mark uncertainty even when wrong (Zhou et al. 2024).

The remedies are also largely documented, and are not mine to propose. Prover–verifier training, debate and consultancy protocols — including a published null result, that "debate is not a helpful format" (Parrish et al. 2022) — LLM-as-judge arrangements with their known biases, conformal prediction and calibration reporting, model cards, and red-team disclosure all address parts of the problem, and any prescription that ignores their measured results is worthless. It should also be said that the obstacle runs deeper than deployment: post-training degrades the calibration these arrangements would report.

What none of them supplies is the fourth condition. A model card states what was evaluated. A red-team disclosure states what was probed. Neither states which deviations from the described operation would leave the published artifact unchanged — which fine-tunings, which retrieval changes, which system-prompt edits, which preference-model updates are consistent with everything the card says. The invisible class of a model card is, on present practice, everything not mentioned in it, and that is not a class anyone has been asked to state.

## 6. What this note claims

Very little, and it is worth saying exactly what, because earlier versions of this argument claimed more. The separation of a hypothesis's a priori status from its test's severity is Rubin's and Lakens's, quoted above, and the generalization of the first parameter from timing to outcome-blindness is Munafò et al.'s and Nosek et al.'s. The two-parameter structure of discrimination is standard and old. The conjunction of neutral criteria, protected verdicts, and inspectable documentation is stated with a sanction in ISAE 3000 (Revised). None of that is mine.

The claim is the fourth condition: that an arrangement offered as a safeguard state which deviations from its stated operation would leave its record unchanged; that this is absent from the assurance corpus and from the transparency literature alike; and that the two proposals now on the table for replacing preregistration's timing criterion both leave it unaddressed, because both specify what a record contains and neither what it conceals.

I should apply it here. The argument in this note was audited three times against criterion lists frozen before each audit returned, and the verdicts were applied mechanically; two earlier versions were withdrawn on them and two of this version's three predecessor claims were struck. That record states what the arrangement found. It does not state what it could not find, so: a frozen criterion list has near-zero severity against defects no criterion anticipated, against claims already made in sources it cannot reach, and against the possibility that a finding is true, unoccupied, and of no interest. It has also never been run against work believed sound, so its false-refusal rate is not merely unstated but, as designed, unmeasurable — no control condition, no held-out case. By the standard of §4, an arrangement whose false-refusal rate is unmeasurable exhibits an exercised capacity to refuse rather than a demonstrated capacity to discriminate. That is the honest report, and stating it is the condition this note is about.

---

## References

Akbarpour, M., and Li, S. (2020). Credible auctions: A trilemma. *Econometrica* 88: 425–467.

Ferreira, M. V. X., and Weinberg, S. M. (2020). Credible, truthful, and two-round (optimal) auctions via cryptographic commitments. *Proceedings of the 21st ACM Conference on Economics and Computation*: 683–712.

International Auditing and Assurance Standards Board (2025). *Handbook of International Quality Management, Auditing, Review, Other Assurance, and Related Services Pronouncements.* [ISAE 3000 (Revised); ISA 200; ISA 230; ISA 320; ISA 705; ISQM 2.]

International Ethics Standards Board for Accountants (2025). *International Code of Ethics for Professional Accountants.*

Lakens, D. (2019). The value of preregistration for psychological science: A conceptual analysis. *Japanese Psychological Review* 62: 221–230.

Munafò, M. R., et al. (2017). A manifesto for reproducible science. *Nature Human Behaviour* 1: 0021.

Nosek, B. A., Ebersole, C. R., DeHaven, A. C., and Mellor, D. T. (2018). The preregistration revolution. *PNAS* 115: 2600–2606.

Nuijten, M. B., and Polanin, J. R. (2020). "statcheck": Automatically detect statistical reporting inconsistencies to increase reproducibility of meta-analyses. *Research Synthesis Methods* 11: 574–579.

Parrish, A., et al. (2022). Two-turn debate does not help humans answer hard reading comprehension questions. *Proceedings of the Second Workshop on Novel Evaluation Approaches for Text Classification Systems.*

Peirce, C. S. (1884). The numerical measure of the success of predictions. *Science* ns-4: 453–454.

Public Company Accounting Oversight Board. AS 1220; Rule 3520.

Rubin, M. (2020). Does preregistration improve the credibility of research findings? *The Quantitative Methods for Psychology* 16: 376–390.

Sharma, M., et al. (2023). Towards understanding sycophancy in language models. arXiv:2310.13548.

Xiong, M., et al. (2023). Can LLMs express their uncertainty? An empirical evaluation of confidence elicitation in LLMs. arXiv:2306.13063.

Zhou, K., Hwang, J. D., Ren, X., and Sap, M. (2024). Relying on the unreliable: The impact of language models' reluctance to express uncertainty. arXiv:2401.06730.

---

*Draft notes, for the author, not part of the paper:*

*1. BINDING before submission — the assurance paragraph numbers in §2 (ISAE 3000 paras. 22, 24, 25, 74, 79; ISA 705 para. 8 and paras. 11, 13; ISA 320 A4 and para. 14; ISA 200 13(m) and A36; ISA 230 para. 8 and A4; IESBA 400.5; ISQM 2; PCAOB AS 1220, Rule 3520) are auditor-verified only. They are load-bearing in the section that concedes the paper's conjunction claim and in §4's ISA 200 A36 finding. Confirm every one against the 2025 IAASB/IESBA handbooks before submission.*

*2. Mayo 2018 pp. 222, 281, 439 remain unread at primary. If p. 439 says what it is transcribed as saying — that how a hypothesis was selected does not matter, only how well the data rule out error — then the outcome-blindness condition needs a defence against her, and §1's framing of the critique should acknowledge that Mayo is a third party to it. This is the one open act that could still move a verdict.*

*3. Peirce 1884 is cited from the auditor's retrieval; the publisher blocked verification here. Either confirm it or cite the sensitivity/specificity pair generically and drop the historical attribution — nothing depends on it.*

*4. Dropped deliberately, and not to be restored without checking: the Wood et al. 2008 17 per cent figure and the all-cause-mortality claim (the figure appears to be Schulz et al. 1995's and to concern lack of double-blinding), and the "for some classes of item inverts" clause about confidence–accuracy, which the cited source does not support.*

*5. The Sharma et al. quotation is now the paper's own §3.2 wording. The previous version quoted a sentence that does not occur in that paper — check every remaining quotation mark in the AI section against the source PDF, not against notes.*

*6. Word count target 4,000 inclusive of abstract and in-text citations for a Philosophy of Science Discussion Note; the reference list is assumed separate. Verify that assumption against the journal's current instructions before submitting, and trim §5 first if it is not.*

*7. §6's self-application is the strongest thing in the note and the most fragile. It is honest only while the audit records are deposited where the author does not control them; do that before circulating, or cut §6's last paragraph.*
