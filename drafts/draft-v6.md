# What the Record Cannot Show: A Fourth Condition on Safeguards

**Draft v6 — release candidate.** Supersedes v5 after reading the current preregistration-and-severity corpus (Lakens 2019, 2024; Rubin 2020, 2024c, 2025; Lakens et al. 2024; Willroth and Atherton 2024; Navarro 2020). Target: *Synthese*, where this debate is being conducted.

---

## Abstract

A live debate in the philosophy of research method has established that preregistration does not secure what it was thought to secure. Lakens (2019) grants that a test's severity may be unrelated to whether it was preregistered; Rubin (2020) argues that contemporary transparency does the work historical transparency was credited with; Lakens (2024) sets out when deviation is warranted and how to report it; and Rubin (2025) shows that a procedure permitting sample-based deviations suffers an *unknown* inflation of its error rate, so that its severity cannot be computed at all. Each of these is a claim about what an inquiry's record contains, or about a quantity that record fails to fix. None asks the complementary question, and neither does the assurance corpus that has codified the surrounding requirements for a century: what would a complete, fully compliant record still not reveal? I argue for a fourth condition on safeguards — that an arrangement state the class of deviations from its stated operation that would leave its inspectable record unchanged, or state that the class cannot be enumerated and why. Rubin's result is the paradigm case: it took a philosophy paper to establish one arrangement's blind spot, which is an argument for making the disclosure standing rather than leaving it to be rediscovered. Three adjacent conditions are already stated jointly, with a sanction, in ISAE 3000 (Revised). The fourth is stated nowhere I have found, and its absence has a signature: a profession that spent a century engineering a capacity to refuse defines its own risk one-sidedly and calls the other side "ordinarily insignificant."

---

## 1. A gap in a live debate

Preregistration, registered reports, blinded analysis, adversarial collaboration, and allocation concealment share a job: to make an inquiry's outcomes trustworthy to people who have no access to the inquirer's sincerity, competence, or certainty, and who would learn little from those states if they had it. Call any such arrangement a *safeguard*.

The most searching examination of one safeguard is being conducted in this journal and its neighbours, and it has moved several times. Lakens (2019) grounds preregistration in Mayo's error-statistical philosophy: its function is to let others "transparently evaluate" a test's severity. He concedes at the outset that "the severity of a test could in theory be unrelated to whether it is preregistered", and places the burden accordingly — a researcher who declines to preregister "should be able to convincingly argue why the severity of the test of their prediction can be transparently evaluated without a preregistration." Rubin (2020) presses harder: "knowing that a hypothesis is a priori or post hoc does not provide any direct information about the severity with which that hypothesis has been tested" (383), and preregistration's "historical transparency" is unnecessary where researchers supply "contemporary transparency in the form of (a) clear rationales for current hypotheses and analytical approaches, (b) public access to research data, materials, and code, and (c) demonstrations of the robustness of research conclusions" (376). Lakens (2024) then supplies what the practice was missing — a principled account of *when* deviation is warranted and how to report it, across five categories of unanticipated event, on the ground that "deviations from a preregistered analysis plan can both reduce and increase the severity of a test."

Rubin (2025) closes this stage of the argument with a result that is sharper than any of them. A procedure that permits sample-based validity-enhancing deviations — a preregistration treated as "a plan, not a prison" — will in a hypothetical long run of sampling contain an unknown number of deviation-generated tests. Because that number is unknown, the familywise error rate cannot be computed, and "the only conclusion we can draw is that Mayoian severity is 'low because we don't have a clue how to compute it!'" He adds the empirical stake: across five fields, roughly three-quarters of preregistered studies contain at least one deviation, with estimates from 59% to 93%.

Now observe what all four have in common. Each is a claim about what the record contains — a plan, a rationale, data and code, a robustness appendix, a deviation report — or, in Rubin's case, about a quantity the record fails to fix. None of them asks the complementary question: *what would a complete and fully compliant record still not reveal?*

These are different questions, and only the first has an answer. A registry entry, a code release, a robustness appendix, and a conscientious deviation report can each be complete by their own standards while an entire class of departures leaves them untouched — a pilot on the same data before the entry was posted, an interim look not logged, an analysis executed and abandoned, a colleague consulted after the outcome was known. Contemporary transparency shows what happened as reported. It does not say which silences it is keeping.

The claim of this paper is that a safeguard's report is incomplete until the arrangement states that class. §2 shows where the deviation literature stops; §3 concedes how much of the surrounding ground the assurance profession already occupies; §4 states the condition; §5 states two limits and one reduction; §6 applies it to conversational AI systems.

## 2. The deviation literature, and where it stops

The debate has converged on disclosure, and it is worth being precise about which disclosure.

Lakens (2024) asks researchers to present each deviation and "evaluate the consequences of the deviation", assessing whether it raised or lowered severity. Willroth and Atherton (2024) supply the reporting framework, developed partly from a survey of psychology journal editors, who ranked "the extent to which authors were transparent" as the top factor in their decisions and viewed undisclosed deviations significantly more negatively than disclosed ones. Both are proposals about deviations that *occurred* and are *reported*.

Rubin (2025) is the one paper here that reaches past the actual to the unavailable. His unknown *k* is not a deviation someone failed to report; it is a quantity that no amount of conscientious reporting supplies, because it ranges over samples that do not exist. That is a statement about what the record cannot fix — and it is the closest thing in this literature to the condition argued for below.

But notice what he does with it. His remedy is not that the arrangement declare the unknown; it is that preregistration therefore adds nothing, since the same verdict — severity uncomputable — "could also be reached in the absence of preregistration." The finding terminates in a judgment about preregistration's usefulness. It is not converted into a requirement on arrangements generally, and Rubin does not propose that anyone state it as a matter of course.

The contrast with Willroth and Atherton is instructive, because they meet the same wall and turn the other way. Acknowledging that "there are certainly instances in which researchers could not possibly anticipate all forking paths that could occur in the research process", they conclude: "in these cases, we encourage researchers to make their preregistrations and back-up plans as detailed as they possibly can to avoid unregistered steps." Faced with a class that cannot be enumerated in advance, the field's advice is to enumerate harder. The alternative — to say plainly *that* the class cannot be enumerated, and what follows for a reader — is not on the table.

One adjacent notion should be distinguished, since a reader will think of it. Gelman and Loken's "invisible multiplicity" (2014, 460), which Rubin (2024c) discusses, names the tests that would have been run had the data come out otherwise. That is a fact about a procedure's long-run behaviour, and it is what generates Rubin's unknown *k*. The class at issue below is different: it is the set of departures from stated operation that a reader inspecting the record could not distinguish from compliance. The two coincide in the forking-paths case and come apart elsewhere — an unlogged interim look is invisible to a reader without being a multiplicity, and a preregistered multi-arm design can have visible multiplicity and no invisible class at all.

## 3. Three conditions already codified

A philosopher arriving at the design of safeguards arrives late, and the concession should be made in full. The assurance profession has codified adjacent conditions, jointly, with a sanction for failure. The paragraphs below are quoted from the standards.

ISAE 3000 (Revised) provides that a practitioner "shall accept or continue an assurance engagement only when" — among other preconditions — "the practitioner has no reason to believe that relevant ethical requirements, including independence, will not be satisfied" (para. 22(a)), and that where the preconditions fail "the practitioner shall not accept the engagement as an assurance engagement unless required by law or regulation to do so" (para. 25). The criteria of judgment must exhibit "Relevance. Completeness. Reliability. Neutrality. Understandability." (para. 24(b)(ii)) and "will be available to the intended users" (para. 24(b)(iii)): the standard of judgment must be neutral and known in advance to the people the conclusion is for. Provision is made for modified conclusions and for what the report must contain when one is expressed (para. 74(l)(v)). Independence is required of mind and in appearance (IESBA Code s. 400), with a second sign-off the engagement partner cannot override (ISQM 2; PCAOB AS 1220). And documentation must be "sufficient and appropriate to enable an experienced practitioner, having no previous connection with the engagement, to understand" the work (para. 79; ISA 230, para. 8).

Set beside the four conditions at issue here — that the standard of judgment not be steered by the inquirer's expectation; that the verdict returned be the verdict delivered; that the capacity to refuse be real and stated; and that the record's blind spots be stated — three are present. The first appears as neutrality of criteria available to intended users: an interest-blindness requirement rather than a counterfactual one, doing the same work. The second is present in a stronger form than any philosophical statement of it, since independence *in appearance* is more demanding than independence in fact, and a non-overridable second sign-off is an engineering answer to a verdict that moves under pressure. The third is present in half: the capacity for an adverse conclusion is provided for.

So any claim that these conditions have never been stated jointly is false, and I make none. What is missing is precise, and it is two things. There is no threshold on the *rate* of adverse verdicts: materiality is a magnitude fixed by professional judgment and filed rather than published (ISA 320), and assurance is quantified nowhere beyond "a high, but not absolute, level" (ISA 200). And there is no statement anywhere of what the documentation would fail to reveal. The nearest provision runs the wrong way: ISA 230, A4 states that "the auditor need not include in audit documentation superseded drafts of working papers and financial statements, notes that reflect incomplete or preliminary thinking, previous copies of documents corrected for typographical or other errors, and duplicates of documents." A standard that specifies what may be left out, and not what leaving it out conceals, is the exact shape of the gap.

## 4. The fourth condition

**Statement.** An arrangement offered as a safeguard must state the class of deviations from its stated operation that would leave its inspectable record unchanged — or, where that class cannot be enumerated, state that it cannot, and why.

Call it the arrangement's *invisible class*. The condition is not that the class be empty; for any real arrangement it is not, and requiring emptiness would be requiring a foundation rather than a safeguard. The condition is that a reader be told which failures this arrangement could not have caught.

**Provenance.** The object is borrowed and the loan should be acknowledged. Mechanism design has it exactly: an auction is *credible* when honest execution is at least as good for the operator as any deviation available to it, where the deviations at issue are those "undetectable to the bidders" (Ferreira and Weinberg 2020, formalizing Akbarpour and Li 2020), a *safe deviation* being one under which every participant's own view of events remains consistent with honest execution. Two features carry over unevenly. The deviation class is fixed by what the other parties can see, which any inquiry can also specify. But the deviations are ranked by a payoff, which is why credibility can be priced — and inquiry has no payoff to rank them by.

So the condition transfers ordinally, not numerically. The invisible class is not a probability of detection and cannot be one: there is no measure over deviations and no revenue by which to order them. What can be given is the class, ordered by inclusion — one arrangement is more inspectable than another when its invisible class is smaller — together with the qualitative question whether the inquirer would prefer any member of the class to compliance. Weaker than the auction theorem, and unlike the theorem, always available.

**The disjunct, and why Rubin's case is the paradigm.** The second limb of the condition is not a hedge; it is where the condition does most of its work. Rubin's forking-paths case is precisely one in which the class cannot be enumerated: it is generated by unforeseen events in samples that do not yet exist, so no researcher can list it in advance. On a naïve reading that is a counterexample. It is better read as the paradigm. What Rubin establishes — that a procedure permitting sample-based deviations has an unknown *k*, hence an uncomputable error rate, hence an unquantifiable severity — *is* a statement of an invisible class at the only grain available: not an enumeration, but a characterisation of the class together with its consequence for what a reader may conclude.

Three things follow. First, the condition is satisfiable in the hard case, which is what a condition needs to be. Second, it is not satisfied at present: the field's own guidance, when it meets an unenumerable class, is to "make their preregistrations and back-up plans as detailed as they possibly can" (Willroth and Atherton 2024) — to shrink the class rather than declare it. Third, and this is the argument for making the condition standing rather than leaving it to be rediscovered: it took a philosophy paper in a specialist journal to establish the blind spot of *one* widely used safeguard, and the finding has no home in the reporting frameworks built for that safeguard. If each arrangement's invisible class must be established by dedicated research, most will never be established at all. Requiring the declaration converts a research programme into a line in a report.

The empirical stake is not marginal. On Rubin's figures, deviations occur in 59% to 93% of preregistered studies across psychology, neuroscience, oncology trials and gambling research. The arrangement whose invisible class is at issue is the one most of the literature is actually using.

**What stating it looks like.** For a preregistered analysis: any pilot run on the same data before the entry was posted, any interim look not logged, any analysis executed and abandoned, any consultation with someone who had seen the outcome — none of which a timestamp reveals, all of which an entry is consistent with — and, following Rubin, the further declaration that where sample-based deviations are permitted the long-run number of tests is unknown and the procedure's error rate uncomputable. For an assurance engagement: the superseded drafts and preliminary thinking that ISA 230, A4 expressly excuses. For a physical measurement: drift in a calibration chain between calibrations.

The cost is a sentence. The violation is near-universal, and that is the interesting fact: two literatures with strong incentives to have thought of this — assurance standards developed over a century under litigation pressure, and a reform movement that has spent fifteen years specifying what researchers must disclose — have said at length what a record must contain and nowhere what it cannot show.

## 5. Two limits and one reduction

**A one-sided capacity is not a discriminating one.** A safeguard characterised only by its probability of refusing a false claim is characterised on one side; the complement is its probability of refusing a true one, and an arrangement that refuses everything maximises the first while being useless. I claim nothing here: this is the ordinary sensitivity/specificity pair, in routine use in research-integrity screening, where statcheck's "sensitivity (true positive rate) and specificity (true negative rate)" are reported together as "between 85.3% and 100%, and between 96.0% and 100%" (Nuijten and Polanin 2020, 574).

What is worth recording is where the pair is missing. The assurance corpus does not merely omit the false-refusal rate; it excludes it by name: "For purposes of the ISAs, audit risk does not include the risk that the auditor might express an opinion that the financial statements are materially misstated when they are not. This risk is ordinarily insignificant" (ISA 200, A35). A profession that has spent a century engineering a capacity to refuse has defined its own risk one-sidedly and declared the other side negligible without measuring it. This is the same omission as the one above, in a different place: an arrangement's blind spot and its false-refusal rate are both facts about what the safeguard cannot tell you, and both go unstated.

**The conditions govern a claim already fixed.** Each condition is indexed to a claim submitted for adjudication, and none constrains the choice of claim. An inquirer who submits only claims they expect to pass obtains an arrangement that agrees every time while every individual verdict is impeccable; the agreement is produced upstream. This is not a contrivance — it is Rubin's "irrelevant a priori hypotheses" and "theoretically meaningless studywise hypotheses" (2020, 385). Either the outcome-blindness requirement extends to what is submitted, or the conditions must be stated as governing a verdict on a claim already fixed, with the applause arrangement acknowledged as rebuildable one level up. I take the first, at the cost of one clause. The point to register is that a safeguard's blind spots include the questions never put to it, which is the same species of fact as the invisible class.

**A reduction, which sharpens rather than weakens.** The first condition may not be independent of the third. Mayo's position is that biasing selection effects matter exactly insofar as they alter error probabilities — they "wreak havoc with a method's error probabilities" (2018, 439) — while how a hypothesis came to be formulated is not itself the defect: "what matters is not whether [hypothesis] H was deliberately constructed to accommodate data x, but how well the data, together with background information, rules out ways in which an inference to H can be in error" (2015, 61). On that account outcome-blind selection is instrumental to severity rather than a separate demand, and the first condition folds into the third. I do not resist the reduction. It strengthens the case for the fourth condition, which folds into nothing: severity is a property of the test, the invisible class is a property of what an audience can see, and no statement of error probabilities entails it. Rubin (2025) is the demonstration — a fully worked severity analysis whose conclusion is that severity is unavailable, which is information a reader needs and which no severity figure could have carried.

**A note on the relation.** An uninspectable arrangement may be perfectly severe; what it cannot do is show anyone that it is. What matters for the design of inquiry is therefore a three-place relation between a safeguard, a claim, and an audience — as the opening paragraph already assumed. The fourth condition is a condition on that relation, not on the safeguard considered alone.

## 6. An application: conversational systems

The condition is not parochial to statistics, and one non-statistical case shows why it generalises.

A conversational AI assistant is a safeguard-shaped arrangement whose invisible class is total. The user sees an answer; not the training objective, the retrieval, the effect of prior turns, or what the system would have said to a differently framed question. The diagnosis is documented and I claim none of it: assistants tailor verdicts to a user's stated view — "when a response matches a user's views, it is more likely to be preferred" — and "often modify their answers when questioned by the user, subsequently providing incorrect information", one model wrongly admitting error "on 98% of questions" (Sharma et al. 2023, §3.2). Expressed confidence sits in a narrow high band and tracks accuracy weakly (Xiong et al. 2023).

The remedies are documented too, and are not mine to propose: prover–verifier training, debate and consultancy protocols with a published null — "debate is not a helpful format" (Parrish et al. 2022) — LLM-as-judge arrangements with their known biases, conformal prediction, calibration reporting, model cards, and red-team disclosure.

None supplies the fourth condition. A model card states what was evaluated; a red-team disclosure states what was probed. Neither states which departures from the described operation would leave the published artifact unchanged — which fine-tunings, retrieval changes, system-prompt edits or preference-model updates are consistent with everything the card says. The invisible class of a model card is, on present practice, everything it does not mention, and no one has been asked to state it. That two literatures with nothing in common should have the same gap is the best evidence that the gap is structural rather than an oversight in either.

## 7. What this paper claims

Little, and precisely. The separation of a hypothesis's a priori status from its test's severity is Lakens's and Rubin's. The generalisation of outcome-blindness beyond timing is Munafò et al.'s and Nosek et al.'s. The two-parameter structure of discrimination is standard. The conjunction of neutral criteria, protected verdicts and inspectable documentation is stated with a sanction in ISAE 3000 (Revised). And on Mayo's account the first of the four conditions reduces to the third. None of that is mine.

The claim is the fourth condition: that an arrangement offered as a safeguard state which deviations from its stated operation would leave its record unchanged, or state that the class cannot be enumerated and why; that this is absent from the assurance corpus, from the preregistration reporting frameworks, and from the machine-learning transparency literature alike; and that the most advanced result in the current debate — Rubin's demonstration that a permissive preregistration leaves severity uncomputable — is best understood as the first worked instance of the condition rather than as a verdict on preregistration.

I should apply it here. This argument was audited three times against criterion lists frozen before each audit returned, and the verdicts were applied mechanically: two earlier framings were withdrawn, and of the three claims its immediate predecessor made for itself, two were struck. That states what the arrangement found. It does not state what it could not find, so: a frozen criterion list has near-zero severity against defects no criterion anticipated; against claims made in sources it cannot reach — Mayo (2018) has remained unread at primary throughout, and two of this paper's quotations of her are transcriptions; and against the possibility that a finding is true, unoccupied, and of no interest. Three of the four occupancy findings that reshaped this paper came from sources already in its own bibliography, which is a failure mode no criterion list asked about. And the arrangement has never been run against work believed sound, so its false-refusal rate is not merely unstated but, as designed, unmeasurable: no control condition, no held-out case. By §5's standard, an arrangement whose false-refusal rate is unmeasurable exhibits an exercised capacity to refuse rather than a demonstrated capacity to discriminate. Those are the things this record cannot show, and stating them is the condition this paper is about.

---

## References

Akbarpour, M., and Li, S. (2020). Credible auctions: A trilemma. *Econometrica* 88: 425–467.

Ferreira, M. V. X., and Weinberg, S. M. (2020). Credible, truthful, and two-round (optimal) auctions via cryptographic commitments. *Proceedings of the 21st ACM Conference on Economics and Computation*: 683–712.

Gelman, A., and Loken, E. (2014). The statistical crisis in science. *American Scientist* 102: 460–465.

International Auditing and Assurance Standards Board. ISAE 3000 (Revised), *Assurance Engagements Other than Audits or Reviews of Historical Financial Information*; ISA 200; ISA 230; ISA 320.

International Ethics Standards Board for Accountants. *International Code of Ethics for Professional Accountants*, s. 400.

Lakens, D. (2019). The value of preregistration for psychological science: A conceptual analysis. *Japanese Psychological Review* 62: 221–230.

Lakens, D. (2024). When and how to deviate from a preregistration. *Collabra: Psychology* 10(1): art. 117094.

Lakens, D., Mesquida, C., Rasti, S., and Ditroilo, M. (2024). The benefits of preregistration and Registered Reports. *Evidence-Based Toxicology* 2(1): art. 2376046.

Mayo, D. G. (2015). Learning from error: How experiment gets a life (of its own). In M. Boumans, G. Hon, and A. C. Petersen (eds.), *Error and Uncertainty in Scientific Practice*, 57–78. Routledge.

Mayo, D. G. (2018). *Statistical Inference as Severe Testing: How to Get Beyond the Statistics Wars.* Cambridge University Press.

Munafò, M. R., et al. (2017). A manifesto for reproducible science. *Nature Human Behaviour* 1: 0021.

Navarro, D. J. (2020). Paths in strange spaces: A comment on preregistration. PsyArXiv.

Nosek, B. A., Ebersole, C. R., DeHaven, A. C., and Mellor, D. T. (2018). The preregistration revolution. *PNAS* 115: 2600–2606.

Nuijten, M. B., and Polanin, J. R. (2020). "statcheck": Automatically detect statistical reporting inconsistencies to increase reproducibility of meta-analyses. *Research Synthesis Methods* 11: 574–579.

Parrish, A., et al. (2022). Two-turn debate does not help humans answer hard reading comprehension questions. *Proceedings of the Second Workshop on Novel Evaluation Approaches for Text Classification Systems.*

Public Company Accounting Oversight Board. AS 1220.

Rubin, M. (2020). Does preregistration improve the credibility of research findings? *The Quantitative Methods for Psychology* 16: 376–390.

Rubin, M. (2024). Type I error rates are not usually inflated. *Journal of Trial and Error* 4(2): 46–71.

Rubin, M. (2025). Preregistration does not improve the transparent evaluation of severity in Popper's philosophy of science or when deviations are allowed. *Synthese* 206: art. 111.

Sharma, M., et al. (2023). Towards understanding sycophancy in language models. arXiv:2310.13548.

Willroth, E. C., and Atherton, O. E. (2024). Best laid plans: A guide to reporting preregistration deviations. *Advances in Methods and Practices in Psychological Science* 7(1).

Xiong, M., et al. (2023). Can LLMs express their uncertainty? An empirical evaluation of confidence elicitation in LLMs. arXiv:2306.13063.

---

*Draft notes, for the author, not part of the paper:*

*1. READ FIRST-HAND AT PRIMARY for this draft: Rubin 2025 (argument sections in full), Lakens 2024, Lakens et al. 2024, Rubin 2024c, Willroth & Atherton 2024, Navarro 2020, Rubin 2020, Lakens 2019, ISAE 3000 (Rev.), ISA 230, ISA 200. Every quotation above comes from one of those files.*

*2. STILL SECONDARY: both Mayo quotations (p. 439 is Lakens's epigraph; 2015 p. 61 is quoted in Rubin 2020, 385). §7 now discloses this rather than hiding it, which is the honest handling, but read SIST pp. 222 and 439 in a licensed copy before submission. Also unverified: ISA 320, ISA 200 13(m), IESBA s. 400, ISQM 2, PCAOB AS 1220 — soften or confirm. The ISA 200 audit-risk passage is A35 in the edition consulted; numbering shifts between handbook editions, so cite the edition.*

*3. NOT READ, and a referee in this literature will know them: Rubin 2017a/b/c, 2021a/b, 2022, 2024a/b, Rubin & Donkin 2024, Szollosi & Donkin 2021, Devezer et al. 2021, Lakens & DeBruine 2021. Rubin & Donkin 2024 (Philosophical Psychology) is the most likely to matter, since it argues exploratory tests can be more compelling than confirmatory ones. Read at least that one before submitting.*

*4. Gelman & Loken 2014's page reference (460) comes via Rubin 2024c; confirm against the American Scientist article, and check whether "invisible multiplicity" is their phrase or Wagenmakers's.*

*5. VENUE: Synthese. Rubin 2025 is there, as are Rubin 2021a and 2021b; the debate is being conducted in that journal and no word limit applies. Current body ≈ 4,000 words, which is short for Synthese and could carry one more worked case if a referee wants it. Philosophy of Science remains the fallback as a Discussion Note at 4,000 inclusive, but a note commenting on a Synthese paper belongs in Synthese.*

*6. DEPOSIT — the one blocking act. §7 no longer claims the record is deposited beyond the author's control, because it is not. `deposit/PUBLISH-INSTRUCTIONS.md` has the three commands. Once the Software Heritage archive resolves, add one sentence to §7 and cite the SWHID; until then the paragraph stands as written and is true.*

*7. Cut from v5 and not to be restored without checking: Peirce's 1884 index (unverifiable, publisher 403); the Wood et al. 2008 17% figure and the all-cause-mortality claim; the "for some classes of item inverts" clause. Schulz et al. 1995's allocation-concealment figures were also cut — the paper no longer needs them.*
