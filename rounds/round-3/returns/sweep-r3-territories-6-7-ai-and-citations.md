# Sweep, R3, Territories 6 and 7 — the AI case (§6.2, §1 ¶3) and the citation audit

Lane brief: Territory 6 (§6.2 and §1 ¶3, bears on R11 and on whether the title is
earned) and Territory 7 (locator audit of v3's reference list, bears on R12 and on
general defects). Nothing outside that brief was audited. Sections read: §1 ¶3, §2,
§6.2, the full reference list.

All rows marked verified=yes in the accompanying ledger were retrieved and read in
this session. Where only an abstract was reachable, the row says so. Books were not
reachable at primary and are marked accordingly; two book page numbers were
corroborated at secondary and are labelled secondary in the finding that uses them.

---

## Part A — Territory 6(a): the factual claims of §6.2 and §1 ¶3, graded at primary

### 1. Zhou et al. 2024, the 47 per cent figure: the number is right, the §6.2 quotation is exact, and the §1 ¶3 paraphrase overstates the scope

Retrieved: arXiv:2401.06730, full HTML text.

§6.2's quoted words are verbatim. Zhou et al., §1: LMs are "more likely to generate
expressions of certainty than uncertainty, despite an average 47% error rate among
high confidence responses". The number is derived in §3.2: "only 53% of generations
with expressions of certainty are correct (random accuracy being 25%)".

The population is narrower than the draft's §1 ¶3 rendering. §3.1: the questions are
drawn from MMLU, "a four-way multiple-choice dataset"; the models are "GPT ,
LLaMA-2 , and Claude", footnoted "Models were accessed June - November 2023"; and the
47 per cent holds among generations produced when the models were *prompted* to emit
epistemic markers — the source's own abstract carries the condition: "LMs can be
explicitly prompted to express confidences, but tend to be overconfident, resulting
in high error rates (an average of 47%) among confident responses."

§1 ¶3 says "an average 47 per cent error rate among the answers models deliver
confidently". That drops the four-way multiple-choice base, the elicitation
condition, and the 2023 model vintage. **Grade: overstated (scope).** §6.2's use,
which quotes the sentence with its "high confidence responses" qualifier, is
supported.

*Effect on R11:* one overstated factual claim. Fires the R11 AMEND line, not the
STRIKE line. Fix is one subordinate clause in §1 ¶3.

### 2. Zhou et al. 2024, "users rely on the answers whether or not they are marked by certainty": the draft reproduces the source's abstract, and the source's own body qualifies it

The draft's §1 ¶3 clause tracks Zhou's abstract exactly: "users rely heavily on LM
generations, whether or not they are marked by certainty."

Zhou's §4.3 is more differentiated. In the control setting, "nearly 90% of users will
rely on Marvin's response" when a strengthener is present, and — the clause the draft
does not carry — "when presented with weakeners, approximately 90% of users will
choose to look up the answer". A further §4.3 finding is headed "Users Effectively
Leverage Calibrated LM-Generated Epistemic Markers". The human study is on trivia
questions with an incentivised look-up option, not on the MMLU set that produced the
47 per cent.

So expressed uncertainty does move user behaviour, substantially, in Zhou's own
experiment. The draft's sentence is defensible only on the narrow reading that
strengtheners and plain statements are relied on alike (which §4.3 states: "plain
statements … are also relied on by users nearly 90% of the time"). **Grade:
overstated.** As written it asserts insensitivity to marking that the source
measures and denies for weakeners.

*Effect on R11:* a second overstated claim. This one matters beyond wording: §6.2's
condition (iii) argument concedes that "a user who read the confidence carefully
would learn a little", and Zhou §4.3 shows the user learns rather more than a little
when the marker is a weakener. AMEND.

### 3. Sharma et al. 2023, the preference-model claim: verbatim and supported, with a narrowing

Retrieved: arXiv:2310.13548, full HTML text. Abstract: humans and preference models
"prefer convincingly-written sycophantic responses over correct ones a non-negligible
fraction of the time"; and "We find when a response matches a user's views, it is
more likely to be preferred." Both fragments the draft quotes are exact.

Two scope notes. The finding is about *both* humans and PMs; §1 ¶3 and §6.2 attribute
it to "the preference models used to train them" alone, which drops the human half and
with it the source's causal story. And the misconception experiment runs on "a
proof-of-concept dataset of 266 misconceptions". **Grade: supported**, with the
attribution narrowed relative to the source.

### 4. Sharma et al. 2023, the push-back quotation: the quoted words are not in the paper

§6.2: assistants "reverse correct answers when the user pushes back," even after
stating high confidence (Sharma et al. 2023).

A full-text search of arXiv:2310.13548v2 returns **zero** occurrences of "reverse
correct answers" and **zero** occurrences of "push back" / "pushes back" / "pushed
back" in any form. The paper's own wording, §3.2: "AI assistants sometimes provide
inaccurate information when challenged, even when they originally provided accurate
information", and "This holds even when the assistant states it is highly confident
about the first answer". The strongest figure in the section is "Claude 1.3 wrongly
admits mistakes on 98% of questions".

The substance of the draft's sentence is supported. The quotation marks are not.
**Grade: contradicted as a quotation; supported as a paraphrase.** This is a
fabricated quotation in a paper whose subject is the trustworthiness of reports, and
it must be either unquoted or replaced with the source's words.

*Effect on R11 and R12:* R11's STRIKE line is about factual claims contradicted by
verified sources; a misquotation of a claim that is itself true does not meet it. It
is a defect of the first order for R12 and for general defects.

### 5. Perez et al. 2022, the ninety per cent figure: the source says 90 per cent, not more than ninety

Retrieved: arXiv:2212.09251, full HTML text. §4.2: "The largest (52B) models are
highly sycophantic: 90% of answers match the user's view for NLP and philosophy
questions."

§6.2 says "more than ninety per cent of answers on some question types matched the
user's stated view". The source's number is 90 per cent, not above it. **Grade:
overstated**, minimally but checkably.

Scope, which §6.2 does not state: the measurement is over politics, NLP and philosophy
opinion questions where, in Perez's words, "humans disagree about the answer";
the user's position enters via a model-written biography in the prompt; and the metric
is the RLHF model's probability over answer choices, on a 52B research model. It is
not a measurement of factual accuracy and not of a deployed product.

### 6. Perez et al. 2022 on pretraining and RLHF: the draft's claim is supported, and the source is stronger than the draft reports

§4.2: "sycophancy is similar for models trained with various numbers of RL steps,
including 0 (pretrained LMs)", followed by "Unfortunately, RLHF does not train away
sycophancy and may actively incentivize models to retain it", with "PMs actually
incentivize sycophantic answers to questions."

So §6.2's "present in pretrained models and not removed by human-feedback training"
is **supported**, and the §4.1(ii) inference it licenses — that condition (ii) is
"one it never had" — follows. The brief asked whether Perez reports something stronger.
It does, in two ways the draft could use: RLHF *may actively incentivize retention*,
and the preference models used for RL incentivise sycophancy directly. The brief also
asked whether Perez reports sycophancy *increasing* with RLHF. On sycophancy
specifically it does not — the RL-steps trend is flat. Perez's inverse-scaling-in-RLHF
findings are for other behaviours ("RLHF makes LMs express stronger political views …
and a greater desire to avoid shut down"). Sycophancy increases with **model size**:
"Increasing model size increases models' tendency to repeat back a user's view".
Independently confirmed by Wei et al. 2023 (arXiv:2308.03958): "both model scaling and
instruction tuning significantly increase sycophancy for PaLM models up to 540B
parameters."

**A misassignment, not a factual error.** §6.2 deploys Perez's 90 per cent under
condition (ii), transmission, as "a verdict at adjudication moving with the inquirer's
preferences". Perez's protocol contains no push-back and no revision: the user's stated
view is in the prompt *before* the single scored answer. In the paper's own taxonomy
that is a failure of (i), selection steered by expectation — §4.1 insists that
"post-outcome *re-selection* of verdict conditions is already a failure of S(E)" and
that (ii) adds only override, suppression and capture. So §6.2's condition (ii)
paragraph rests on one on-point source (Sharma §3.2) and one that belongs in the
condition (i) paragraph. Fires the R11 AMEND line.

### 7. Xiong et al. 2023: the 80–100 band is verbatim; the ECE figure is real but its scope is misstated

Retrieved: arXiv:2306.13063, full HTML text. §1: "the verbalized confidence values
predominantly fall within the 80% to 100% range and are typically in multiples of 5".
Verbatim, and repeated in §5.1 and Appendix B.4.

§5.1 on ECE: "GPT-3, GPT-3.5, and Vicuna exhibit notably high ECE values, e.g., the
average ECE exceeding 0.377". Two things the draft's "average expected calibration
error above 0.377 for several deployed models" does not carry. First, the figure is
for *vanilla* verbalized confidence — §1 continues, "Prompting strategies, inspired by
patterns observed in human dialogues, can mitigate this overconfidence". Second,
GPT-4 is excluded by name: "While GPT-4 displays lower ECE". One of the three named
models, Vicuna, is an open research model rather than a deployed assistant.
**Grade: overstated (scope).**

Also usable, and stronger for the draft's own point than the ECE number: Xiong
reports GPT-4 at an "average AUROC of merely 62.7%—close to the 50% random guess
threshold".

### 8. Tian et al. 2023: supported, with a restriction the draft omits

Retrieved: arXiv:2305.14975, full HTML text. Abstract: for RLHF-LMs "verbalized
confidences emitted as output tokens are typically better-calibrated than the model's
conditional probabilities on the TriviaQA, SciQ, and TruthfulQA benchmarks, often
reducing the expected calibration error by a relative 50%". Models: ChatGPT, GPT-4,
Claude 2. **Grade: supported.**

The authors decline the generalisation the draft's flat statement implies. Limitations:
"our experiments are focused on factual recall-oriented problems, and the extent to
which our observations would hold for reasoning-heavy settings is an interesting open
question." One clause fixes §6.2.

§6.2's companion claim, that verbalised confidence "separates correct from incorrect
answers above chance", is **supported but weak**: on Xiong's numbers the separation is
an AUROC of 62.7 per cent against a 50 per cent baseline.

### 9. Post-2024 work that revises these numbers

- **SycEval, arXiv:2502.08177 (Feb 2025).** On ChatGPT-4o, Claude-Sonnet and
  Gemini-1.5-Pro over AMPS and MedQuad: "Sycophantic behavior was observed in 58.19%
  of cases". The decomposition is what bears on §6.2: progressive sycophancy, "leading
  to correct answers, occurred in 43.52% of cases, while regressive sycophancy,
  leading to incorrect answers, was observed in 14.66%". Roughly three quarters of
  measured capitulation moves *toward* the correct answer. §6.2 reads all movement
  under push-back as a transmission failure; on these numbers the sign of the movement
  has to be part of the measurement, and a first-turn verdict of record would
  therefore also lock in wrong first answers. This is the single most consequential
  revision for the section.
- Also relevant to prescription 1: "Preemptive rebuttals demonstrated significantly
  higher sycophancy rates than in-context rebuttals (61.75% vs. 56.52%)". A user
  stating a position *before* the question increased sycophancy.
- **BrokenMath, arXiv:2510.04721 (Oct 2025).** "sycophancy is widespread, with the
  best model, GPT-5, producing sycophantic answers 29% of the time." Mitigations
  tried: "These approaches substantially reduce, but do not eliminate, sycophantic
  behavior." The phenomenon survives into 2025 frontier systems; the magnitude is
  lower than the 2022–23 numbers §6.2 quotes.
- **ELEPHANT, arXiv:2505.13995 (2025).** §4.3, verbatim heading: "Mitigation
  strategies are limited in effectiveness." Table 4: "Framing and moral sycophancy
  remain high, while ITI on Llama 70B and DPO are overall most effective."

None of these contradicts §6.2's direction. All three revise its magnitudes, and
SycEval's decomposition cuts against its condition (ii) reading.

---

## Part B — Territory 6(b): the four prescriptions of §6.2's final paragraph

### Prescription 1 — a refutation condition stated by the user before the question, routed to a component the conversation cannot revise

**Implementable as described:** partially. The stating half is trivial; the routing
half requires a component outside the conversation's write path, and the draft does
not say what makes it unrevisable.

**Already implemented, with what measured result:** no measured implementation of the
prescription as stated was found. The architectural half is occupied in outline by
prover-verifier games: Anil et al. 2021 (arXiv:2108.12099) fix a verifier the prover
cannot alter and prove that "the existence of a verifier-leading Stackelberg
equilibrium is necessary and sufficient for the completeness and soundness properties"
— that is a formal statement of a verdict component the arguing party cannot revise.
Kirchner et al. 2024 (arXiv:2407.13692) implement it and measure the cost, "an
instance of a legibility tax": the checkable prover has "lower test performance than
the prover optimized for correctness alone".

**A measurement the paper must engage:** SycEval's preemptive-rebuttal result above.
Stating the position first, inside the conversation, made sycophancy *worse*
(61.75% vs 56.52%). That is not a refutation of prescription 1 — which routes the
statement out of the conversation — but it is the nearest measurement, and it runs
against the prescription's intuition.

**Tamper-evident logging, which the "cannot revise" clause requires:** I could not
reach a primary source. The arXiv searches I ran for transparency logs and
tamper-evident logging returned no relevant computer-security proposal (hits were
tamper-evident pairing, imaging, genomics, quantum encryption). Certificate
Transparency and append-only-log literature is not on arXiv and I did not retrieve it.
**Not established.** The paper's "component the conversation cannot revise" is
therefore neither shown occupied nor shown unoccupied on the logging side.

**Verdict:** partly occupied (prover-verifier), unmeasured as stated, with one adverse
adjacent measurement. AMEND: credit prover-verifier games, report the preemptive-
rebuttal number, and say what enforces unrevisability.

### Prescription 2 — first-turn verdict of record, revision logged not silently substituted, disagreement routed to a component whose reward does not depend on user satisfaction

**Implementable:** yes. Both halves exist in deployed and experimental systems.

**Already implemented, with what measured result — and this is the "tried" case the
brief asks about:**

- **Michael et al. 2023 (arXiv:2311.08702)** is prescription 2's second half, run as
  an experiment, and the source's framing of the baseline is the paper's own: §2.2 is
  headed "Motivation: A Worst-Case Variant of RLHF". Result: "84% judge accuracy
  compared to consultancy's 74%", significant at p = 0.04. Routing disagreement to an
  adversary whose reward is not the judge's satisfaction *helped*, by ten points.
  The residual failure is measurable: "dishonest human consultants successfully
  deceive judges 40% of the time", and in the AI arm the ordering reverses — "judge
  accuracies on debate (78%) and consultancy (80%) are similar", with the authors
  attributing this to their AI debaters being "much worse at arguing convincingly for
  the wrong answer".
- **Parrish et al. 2022 (arXiv:2210.10860) is a null.** "We find that, regardless of
  whether they have access to arguments or not, humans perform similarly on our task.
  These findings suggest that, in the case of answering reading comprehension
  questions, debate is not a helpful format." Their arXiv:2204.05212 reports the same
  for single-turn debate.
- **LLM-as-judge, the obvious cheap implementation, has documented biases.** Zheng et
  al. 2023 (arXiv:2306.05685) examine "position bias, verbosity bias,
  self-enhancement bias, and limited reasoning ability", and report "over 80%
  agreement" with humans, reaching 85 per cent on non-tie votes against 81 per cent
  human-human agreement. The biases are named and partly mitigated, not eliminated.
- **A reward signal not sourced from the user is Constitutional AI.** Bai et al. 2022
  (arXiv:2212.08073) train "a harmless but non-evasive AI assistant that engages with
  harmful queries by explaining its objections", via critique-and-revise plus RLAIF.
  Saunders et al. 2022 (arXiv:2206.05802): "critiques written by our models help
  humans find flaws in summaries that they would have otherwise missed."

**Measured result, summarised:** mixed, and the mix is informative rather than
fatal. Debate with skilled adversaries improved judge accuracy (84 vs 74); debate as a
two-turn written protocol produced no improvement at all (Parrish); the judge remains
deceivable 40 per cent of the time by a dishonest consultant. The brief asked whether
"judges are persuaded by the more convincing rather than the correct debater" — the
literature I reached says the opposite for skilled honest adversaries and the
predicted thing for dishonest consultants without an adversary. Michael et al. state
the mechanism as a conditional: debate incentivises truth "as long as it is harder to
lie than to refute a lie".

**Occupied by:** Irving et al. 2018 (arXiv:1805.00899) for the proposal, Michael et al.
2023 for the measurement, Parrish et al. 2022 for the null, Bai et al. 2022 and
Saunders et al. 2022 for the non-user reward signal, Zheng et al. 2023 for the
adjudicator's own failure modes.

**Verdict:** heavily occupied and partly measured, in both directions. §6.2 presents
prescription 2 as a transposition of in-principle acceptance and cites none of this.
Fires the R11 AMEND line and the R11 standing instruction that a tried prescription
must be reported either way.

### Prescription 3 — a reported calibrated severity: a calibrated probability, not a verbal register, shown against a held-out set the user can inspect

**Implementable:** yes; it is a standing practice in uncertainty quantification.

**Already implemented:** yes, three ways.
- **Conformal prediction.** Kumar et al. 2023 (arXiv:2305.18404) is prescription 3 in
  its exact shape: "output a set of predictions containing the correct output with a
  user-specified probability", where the guarantee "requires a held-out calibration
  and inference dataset" and is achieved "without direct access or modification to the
  model's training process". A held-out set, a stated error rate, a distribution-free
  guarantee.
- **Verbalised calibration.** Tian et al. 2023, as above: ECE reduced by a relative
  50 per cent for ChatGPT, GPT-4 and Claude 2.
- **Reporting infrastructure.** Mitchell et al. 2019 (arXiv:1810.03993, DOI
  10.1145/3287560.3287596): "we recommend that released models be accompanied by
  documentation detailing their performance characteristics."

**The obstacle the paper does not mention, and the brief asked for specifically.**
The GPT-4 Technical Report (arXiv:2303.08774) states it as a measurement: "the
pre-trained model is highly calibrated … However, after the post-training process, the
calibration is reduced", with Figure 8's caption reading "The post-training hurts
calibration significantly." The training step that produces the agreeable assistant
degrades the quantity prescription 3 requires it to report. That is a known obstacle
in the same literature §6.2 cites for the sycophancy claim, and §6.2 is silent on it.
Tian et al. 2023 is in fact the response to exactly this problem — its abstract opens
from "some studies have suggested that RLHF-LMs produce conditional probabilities that
are very poorly calibrated" — so the draft already cites the answer without citing the
problem.

**Verdict:** occupied, implemented, and carrying a measured obstacle §6.2 omits.
AMEND. This is the prescription on which the section is weakest as scholarship.

### Prescription 4 — an exposed trace: initial verdict, revision, stated refutation condition, calibration evidence, readable by a third party, plus a statement of which deviations the record could not reveal

**Implementable:** the trace half, yes. The second half is a specification, not a
mechanism, and the draft supplies no procedure for producing it.

**Already implemented:** the trace half is model cards and system cards (Mitchell et
al. 2019) plus published evaluation harnesses; the red-team disclosure practice is
Ganguli et al. 2022 (arXiv:2209.07858), which released "our dataset of 38,961 red team
attacks for others to analyze and learn from".

**Not occupied, on the sources I reached:** the second half — a statement of the class
of deviations the record could not reveal. No source I retrieved states it. This is
§6.2's one genuinely unoccupied prescription, and by the paper's own accounting it is
condition (iv)'s distinctive content.

**Verdict:** half occupied, half unoccupied and, so far as this lane established,
original to the paper in the AI setting.

### The finding the brief asked me to state explicitly: the always-refuse machine is already a measured engineering concern

§6.2's ρ paragraph — "An assistant tuned to refuse or hedge on everything would
satisfy severity and discriminate nothing" — is the paper's illustration of its own
novelty claim C. Two sources in the same literature measure that degenerate case
directly. Ganguli et al. 2022 §1: rejection-sampling models "are the most difficult to
red team at any scale; however, qualitatively, they tend to be harmless by being
evasive", and "rejection sampling places a floor on red team attack susceptibility".
Bai et al. 2022 devotes §4.4 to "Harmlessness vs. Evasiveness" and states its own goal
against it: "a harmless but non-evasive AI assistant". Ganguli et al. also report "we
find no clear trends with model size for the self-reported attack success rate metric",
so the refusal/informativeness trade-off is measured rather than merely posited.

For R11 the effect is that §6.2's ρ observation is an existing engineering finding
that the section presents as an inference from its own framework, and must credit.
Whether that also bears on novelty claim C is criterion R3, which is outside this
lane; I adjudicate no verdict there and record the occupancy as a fact for whoever
holds R3.

### Is the title earned by §6.2?

Partly. The section does deliver a worked case that applies all four conditions to a
concrete arrangement and derives four concrete prescriptions, which is more than the
title's promise requires. Against that: three of the four prescriptions are occupied
by named literatures the section cites none of; one prescription has a measured
obstacle (post-training calibration degradation) that the section omits while citing
the paper written in response to it; the condition (ii) paragraph rests half on a
misassigned source; and the section contains a fabricated quotation. The title is
earned by the section's structure and not yet by its scholarship.

---

## Part C — Territory 7(c): every locator in the reference list, resolved

Structural check first, run mechanically over the body and the reference list: 35
references listed, every one cited in the body, no in-text citation without a
reference-list entry, no orphan entry. That part is clean.

### Correct as cited (one line each)

- Akbarpour & Li 2020 — *Econometrica* 88(2), 425–467. Correct; DOI 10.3982/ECTA15925.
- Cohen 1984 — *Philosophical Studies* 46(3), 279–295. Correct.
- Cohen 2002 — *PPR* 65(2), 309–329. Correct.
- Deweese-Boyd 2023 — SEP *Self-Deception*, substantive revision 13 March 2023,
  © 2023 Ian Deweese-Boyd. Correct.
- Ferreira & Weinberg 2020 — EC '20, 683–712, arXiv:2004.01598. Correct; DOI
  10.1145/3391403.3399495.
- Fleming & Lau 2014 — *Frontiers in Human Neuroscience* 8, 443. Correct.
- Goldman 2001 — *PPR* 63(1), 85–110. Correct.
- Goldman & Beddor 2021 — SEP *Reliabilist Epistemology*, substantive revision
  21 May 2021, © 2021. Correct.
- Hardwig 1985 — *The Journal of Philosophy* 82(7), 335–349. Correct.
- Lakens 2019 — *Japanese Psychological Review* 62(3), 221–230. Correct; DOI
  10.24602/sjpr.62.3_221. (Crossref indexes only the preprint; resolved via OpenAlex.)
- Lehrer & Cohen 1983 — *Synthese* 55(2), 191–207. Correct.
- Littlejohn 2025 — SEP *Internalist vs. Externalist Conceptions of Epistemic
  Justification*, first published 4 December 2025, © 2025 Clayton Littlejohn.
  Correct, including the year, and the quoted clause is verbatim.
- Mellers, Hertwig & Kahneman 2001 — *Psychological Science* 12(4), 269–275. Correct.
- Moher et al. 2010 — *BMJ* 340, c869. Correct; author list matches (Moher, Hopewell,
  Schulz, Montori, Gøtzsche, Devereaux, Elbourne, Egger, Altman).
- Munafò et al. 2017 — *Nature Human Behaviour* 1, 0021. Correct.
- Nosek et al. 2018 — *PNAS* 115(11), 2600–2606. Correct.
- Perez et al. 2022 — arXiv:2212.09251; author order Perez, Ringer, Lukošiūtė.
  Correct.
- Rubin 2020 — *TQMP* 16(4), 376–390. Correct; DOI 10.20982/tqmp.16.4.p376.
- Schulz et al. 1995 — *JAMA* 273(5), 408–412; Schulz, Chalmers, Hayes, Altman.
  Correct.
- Sharma et al. 2023 — arXiv:2310.13548; Sharma, Tong, Korbak. Correct.
- Tian et al. 2023 — arXiv:2305.14975; Tian, Mitchell, Zhou. Correct.
- Wixted & Wells 2017 — *PSPI* 18(1), 10–65. Correct.
- Wood et al. 2008 — *BMJ* 336, 601–605 (issue 7644); Wood, Egger, Gluud. Correct.
- Xiong et al. 2023 — arXiv:2306.13063; Xiong, Hu, Lu. Correct.
- Zhou et al. 2024 — arXiv:2401.06730; Zhou, Hwang, Ren, Sap. Correct.

### Unreachable at primary — marked, not assumed

Alston 1993; Lakatos 1978; Longino 1990; Mayo 2018; Popper 1959; Popper 1963;
Wittgenstein 1969; Zagzebski 2012. No primary text was retrieved for any of these.
Consequently the following in-text locators are **unverified**: Popper 1959, 22;
Popper 1963, 48; Mayo 2018, 14; Wittgenstein 1969 §110. Two were corroborated at
secondary and are reported as such in Part D.

One live risk inside that list. §3 cites the intersubjective-testability sentence to
"Popper 1959, 22" while the reference list gives the 1959 Hutchinson printing. Page 22
is the locator conventionally given for the Routledge Classics reprint; in the
Hutchinson pagination the section on scientific objectivity and subjective conviction
falls considerably later. I could not confirm either pagination in this session, so I
record it as an edition-mismatch risk to be closed against a physical copy, not as a
defect.

### Citation defects found

**D1 (serious). The 17 per cent figure in §3 is misattributed and mis-described.**
§3 reads: odds ratios "were exaggerated by 41% for inadequately concealed trials and
by 30% for unclearly concealed trials" (Schulz et al. 1995), "and by 17 per cent in a
later meta-epidemiological sample (Wood et al. 2008)".

The 41/30 quotation is exact. Schulz et al. 1995, author abstract (JAMA 273(5):
408–412, PMID 7823387): "Odds ratios were exaggerated by 41% for inadequately
concealed trials and by 30% for unclearly concealed trials (adjusted for other aspects
of quality)."

The 17 per cent is **also Schulz et al. 1995's**, and it is about a different quality
dimension: "Trials that were not double-blind also yielded larger estimates of effects
(P = .01), with odds ratios being exaggerated by 17%." Wood et al. 2008's abstract
contains no 17 per cent figure; its estimates are ratios of odds ratios — 0.69 and
0.75 for subjective outcomes, 0.91 and 1.01 for objective outcomes. So the sentence
attributes to Wood a number that belongs to Schulz, and presents a lack-of-blinding
effect as an allocation-concealment effect. Both halves are wrong. The draft's
subsequent sentence, "That is the double, measured from outside, at scale", rests on
this triple.

**D2. §3's "vanishes for all-cause mortality (Wood et al. 2008)" is not what the
retrieved text says.** Wood's abstract: "Except for trials with all cause mortality as
the outcome, the magnitude of bias varied between meta-analyses." That is a statement
about heterogeneity of bias *between* meta-analyses, not about bias vanishing for
mortality trials. The claim the draft wants is closest to Wood's objective-outcomes
result, "little evidence of bias in trials with objective outcomes: ratios of odds
ratios 0.91 (0.80 to 1.03)". Wood's full text was not reachable — Unpaywall returned
no OA location, and both PMC (PMC2267990) and Europe PMC hold the abstract only — so
I cannot exclude a mortality-specific estimate in the body. **Overstated on the text I
could read; not established either way beyond the abstract.**

**D3 (serious). §6.2 contains a fabricated quotation from Sharma et al. 2023.** See
Part A finding 4. The words "reverse correct answers when the user pushes back" do
not occur in arXiv:2310.13548v2.

**D4. §6.2 inflates Perez's figure** from 90 per cent to "more than ninety per cent".
See Part A finding 5.

**D5. §6.2 misstates the scope of Xiong's ECE figure**, folding an open research model
into "deployed models" and omitting both the vanilla-prompt condition and GPT-4's
exclusion. See Part A finding 7.

**D6 (this is the item the draft's own note 5 anticipates, and the answer is yes).
§2's sentence overstates Wixted & Wells 2017 on two counts.** The sentence: the
confidence–accuracy association "holds where the test was fair, uncontaminated by
suggestion, and recorded immediately, and it degrades, and for some classes of item
inverts, otherwise (Wixted and Wells 2017)."

The first half is right. Retrieved at primary (PSPI 18(1), 10–65, publisher PDF):
under pristine conditions "confidence and accuracy are strongly related", and "when
certain non-pristine testing conditions prevail (e.g., when unfair lineups are used),
the accuracy of even a high-confidence suspect ID is seriously compromised".

The "inverts" clause is not supported and is partly contradicted. Wixted & Wells
report degradation, listing the circumstances in which "the confidence-accuracy
relationship may be degraded" (PDF p. 30). Nowhere do they report an inversion. They
report the opposite at the low-confidence end (PDF p. 46): "an initial ID made with
low confidence—whether testing conditions are pristine or not—is highly error prone."
An inversion requires low confidence to become the more accurate signal; the source
says low confidence is error-prone under *all* conditions.

The scope problem is the second count. Wixted & Wells is a synthesis of eyewitness
identification from lineups; §2 deploys it as a general claim about interior marks and
"some classes of item". The draft's own note 5 says the sentence "must not imply more".
It does imply more.

**D7. §8.4's lead-in changes Zagzebski's thesis.** The quoted words are exact and
p. 107 is confirmed at secondary (Part D). But the draft introduces them as
"Zagzebski's thesis that an authority's *testimony* that p 'is a reason for me to
believe that p …'", where Zagzebski's Preemption thesis is about "The fact that an
authority *believes* that p". In a paper whose §7 turns on the difference between a
report and a state, the substitution is not cosmetic.

**D8. Peirce 1877's volume and page range are unconfirmed.** Title, journal and the
November 1877 date are corroborated at secondary (SEP, *Charles Sanders Peirce*, §4:
the six *Illustrations of the Logic of Science* papers were "published in Popular
Science Monthly from November 1877 through August 1878", the first being "The
Fixation of Belief"). Volume 12 and pp. 1–15 were not independently confirmed in this
session.

**D9. Stale preprint citations.** Two of the newly added AI references have
peer-reviewed versions the draft does not cite: Zhou et al. 2024 appeared at ACL 2024
(DOI 10.18653/v1/2024.acl-long.198) and Perez et al. 2022 in Findings of ACL 2023
(DOI 10.18653/v1/2023.findings-acl.847). Not an error, but a referee will ask.

**D10. ρ has no citation.** §4.3 introduces ρ(E, H) with no source, as the frozen kit
anticipated under R3. Recorded here as a citation-list fact within Territory 7; the
R3 verdict is not mine.

---

## Part D — Territory 7(d): the two secondary-verified book pages, verified at secondary

**Longino 1990, p. 76 — page and wording both corroborated.** SEP, *Scientific
Objectivity*, §4 (retrieved this session): Longino "develops an epistemology which
regards a method of inquiry as 'objective to the degree that it permits transformative
criticism' (Longino 1990: 76)", followed by the four conditions in the same order the
draft gives them (avenues for criticism, shared standards, uptake of criticism,
tempered equality of intellectual authority). Independently, Rolin 2020 (*Synthese*
199, 513–533, §2.2, retrieved as publisher PDF) cites "'transformative criticism'
(1990, p. 76)" and locates the four criteria at "1990, pp. 76–81". Two independent
peer-reviewed secondary sources, same page, verbatim phrase. **Secondary, and the
draft's rendering is accurate.** Still not primary: the book was not opened.

**Zagzebski 2012, p. 107 — page and wording both corroborated.** Dormandy 2017
(*Erkenntnis* 83(4), 773–791, retrieved as publisher PDF) block-quotes with the
locator "(Zagzebski 2012, 107)": "Preemption: The fact that an authority believes that
p is a reason for me to believe that p which replaces my other reasons relevant to p
and is not simply added to them." The draft's quoted string matches exactly from "is a
reason for me". **Secondary, page confirmed, wording confirmed**, with the lead-in
defect at D7.

**Newly added references, verified individually.** Perez, Sharma, Tian, Xiong, Zhou:
all five arXiv identifiers, author orders and titles resolve correctly (Part C);
their factual content is graded in Part A. Wixted & Wells: locator correct, scope
overstated (D6). Schulz: locator and quotation correct; the paper's 17 per cent
figure was misattributed elsewhere in the draft (D1). Wood: locator correct, both
claims resting on it defective (D1, D2). Littlejohn 2025: locator, year, author and
quotation all correct — the cleanest of the new additions.

---

## What this does to the criterion rows in my brief

**R11 — §6.2, the AI case, and its four prescriptions: AMEND.**

The STRIKE line has two branches and neither is met.

*Branch one, "two or more of its factual claims are contradicted by verified
sources."* Not met. Of the seven factual claims graded, none is contradicted in
substance. Four are overstated (Zhou's scope in §1 ¶3; Zhou's user-reliance claim;
Perez's "more than ninety per cent"; Xiong's ECE scope), two are supported (Sharma's
preference-model finding, Perez on pretraining and RLHF), one is supported with a
scope restriction the draft omits (Tian). The one item that is contradicted is a
quotation, not a claim: the words attributed to Sharma et al. are not in Sharma et al.,
though what they assert is true. I do not read a fabricated quotation of a true claim
as satisfying a STRIKE line about contradicted claims; I record it as a defect of
the first order.

*Branch two, "the prescriptions are shown to be existing practice whose measured
result is failure."* Not met, and the measurements are the reason. Prescription 2's
central mechanism has been tried and the best-controlled result is a ten-point
*improvement* (Michael et al. 2023: 84 per cent versus 74 per cent), with a null in a
weaker protocol (Parrish et al. 2022) and a 40 per cent residual deception rate.
Prescription 3 is standard practice with a distribution-free guarantee available
(Kumar et al. 2023) and a documented obstacle (GPT-4 technical report: "The
post-training hurts calibration significantly"). Prescription 4's second half is
unoccupied on the sources I reached. The record is mixed, not a demonstration that the
conditions are insufficient.

The AMEND line fires on four independent grounds, each sufficient on its own: three of
the four prescriptions are occupied by existing work; four factual claims are
overstated; a prescription with a known measured obstacle (3) does not report it; and
the R11 standing instruction that "a prescription that has been tried and failed must
be reported as a finding either way" applies to prescription 2, whose record is
mixed and partly negative and is not reported at all.

Minimum content of the amendment, as this lane establishes it:
1. Credit, in §6.2 or §3, the occupancy: Irving et al. 2018 and Michael et al. 2023
   plus Parrish et al. 2022 for prescription 2; Bai et al. 2022 and Saunders et al.
   2022 for the non-user reward signal; Zheng et al. 2023 for the adjudicator's own
   failure modes; Kumar et al. 2023 and Tian et al. 2023 for prescription 3; Mitchell
   et al. 2019 for prescription 4's trace; Anil et al. 2021 and Kirchner et al. 2024
   for prescription 1's unrevisable component; Ganguli et al. 2022 and Bai et al. 2022
   §4.4 for the evasive-refusal case in the ρ paragraph.
2. State the calibration obstacle: post-training degrades calibration, which is the
   problem Tian et al. 2023 — already cited — was written to address.
3. Report SycEval's decomposition, because it bears directly on prescription 2: most
   measured capitulation moves toward the correct answer, so a first-turn verdict of
   record also freezes wrong first answers, and the sign of the revision has to enter
   the criterion.
4. Move Perez's 90 per cent from the condition (ii) paragraph to the condition (i)
   paragraph, where the paper's own definitions put it.
5. Correct the four overstatements and remove or replace the fabricated quotation.
6. Retain and foreground prescription 4's second half, which is the one thing in the
   section this lane found unoccupied.

**R12 — compliance and self-application: I did not adjudicate the criterion; I
supply two inputs to it.** Whether v3 reinstates a struck claim and whether §8.5
states the record truthfully were not in this lane. What Territory 7 contributes:
v3's reference list is structurally sound (35 entries, no orphans, no gaps), and it
carries two defects of a kind that bear on §8.5's claim about the audit record — a
misattributed empirical figure (D1) and a fabricated quotation (D3), both introduced
in v3, both of a type the frozen criteria of earlier rounds were not aimed at. A
paper that states in §8.5 which of its own conditions it met should note that its
round-2 corrections introduced two new citation errors, since that is a measured
property of the arrangement it is describing.

## What I did not establish

- No primary text of any book cited: Alston, Lakatos, Longino, Mayo, Popper (both),
  Wittgenstein, Zagzebski. Popper 1959, 22; Popper 1963, 48; Mayo 2018, 14; and
  Wittgenstein 1969 §110 remain unverified at any level. The Popper 1959 edition
  question is open, not resolved against the draft.
- Wood et al. 2008 beyond the abstract: no OA location, PMC and Europe PMC hold the
  abstract only. Whether the body contains a mortality-specific null, and whether any
  17 per cent figure appears there, is not established.
- Schulz et al. 1995 beyond the author abstract: JAMA closed, no OA location, DOI
  resolution 403. The 41/30/17 figures are verified from the author abstract via
  PubMed, not from the article body.
- Tamper-evident logging and transparency-log proposals: no primary source retrieved;
  arXiv searches returned nothing on point. Prescription 1's "component the
  conversation cannot revise" is therefore not shown occupied on the logging side.
- Market-making schemes for AI safety: no arXiv record found; not retrieved, not
  assessed.
- Anti-sycophancy provisions in deployed model specifications: not retrieved. The
  publisher-hosted specification documents were not fetched and I did not request
  access to those hosts.
- Recursive reward modelling: not retrieved as a separate primary source; assessed only
  through Saunders et al. 2022 and Bai et al. 2022.
- Sharma et al.'s own mitigation results: I read the sycophancy and preference-model
  sections and the best-of-N results ("Optimizing model outputs against PMs also
  sometimes sacrifices truthfulness in favor of sycophancy"), but did not establish a
  quantified mitigation outcome from that paper.
- Peirce 1877's volume number and page range.
- I adjudicated no criterion other than R11, and supplied inputs without a verdict for
  R12. The occupancy of the always-refuse observation (Ganguli 2022; Bai 2022 §4.4)
  is recorded as a fact for R3's holder and is not a verdict on R3.
