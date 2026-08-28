# Sweep R3 — Territories 3 and 5

Lane: two-parameter structure of discrimination (bears on **R3**, probe 3) and transmission
failures (bears on **R8**, supplies §4.1(ii) with evidence). Draft sections read: §4.1(ii),
§4.1(iii), §4.3, §4.4, §9 (plus §3 and §8.3 where §4.3 leans on them).

Retrieval convention: `verified=yes` in the ledger means I opened the text and read the words
in this session. Publisher-blocked items and books appear as `verified=no` with what I actually
saw. Quotations are verbatim, under 25 words, with locators.

---

## TERRITORY 3 — the two-parameter structure (R3, probe 3)

### 1. The mapping to the standard apparatus holds exactly, term for term

§4.3 defines σ(E,H) = P(E returns "no" | H false) and ρ(E,H) = P(E returns "no" | H true), and
says "E discriminates for H to the degree that σ(E, H) exceeds ρ(E, H)" (§4.3). Treat the
verdict "no" as the positive test result and "H is false" as the condition present. Then

* σ is the true-positive rate — sensitivity, hit rate, statistical power of the refusal;
* ρ is the false-positive rate — the false-alarm rate, 1 − specificity, the Type I error rate
  of the refusal.

So "σ exceeds ρ" is, algebraically, sensitivity + specificity > 1, i.e. Youden's index J > 0,
i.e. the operating point lies above the chance diagonal of an ROC plot. That identity is stated
in the literature as a rule of thumb, not as a discovery:

> "the sum of sensitivity (se) and specificity (sp) minus 1 must be greater than 0, summarized
> as J = se + sp − 1"
> — Silveira et al. 2025, *Clinics* 80:100804, Discussion (verified)

and the same paper states the *insufficiency* of the paper's condition in the same breath:

> "If the sum is below 0, the diagnostic test is considered useless; if it exceeds 0 but not
> significantly, uncertainty remains."
> — Silveira et al. 2025, Discussion (verified)

**Effect on R3:** the structure is standard. `probe3_standard = yes`.

### 2. Prior occupancy of the measure itself: Peirce 1884, uncited

The draft cites Peirce (1877) three times, for publicity and for the eliminative route. It does
not cite Peirce (1884), which is where the measure in §4.3 comes from. Peirce sets up exactly
the paper's object — a verdict-returning method that can be wrong in two directions:

> "questions of a certain kind, presenting two alternatives, can in every case be
> answered, though not always rightly"
> — Peirce 1884, *Science* ns-4(93):453 (verified; CC0 scan of the Science pages)

and asks for exactly the paper's quantity:

> "to assign a numerical measure to the success or science of the
> method by which the answers have been produced"
> — Peirce 1884, p. 453 (verified)

His worked example is Finley's tornado forecasts, for which he reports "i = 0.523" against a
rival figure of 0.216 (p. 454). The printed cell counts are OCR-damaged in the scan, so I
checked the identification arithmetically rather than by eye: with the standard Finley table
(hits 28, false alarms 72, misses 23, correct rejections 2680), hit rate minus false-alarm rate
= 28/51 − 72/2752 = **0.52286**, reproducing Peirce's 0.523 to three decimals (the OCR's
alternative reading, 1680 correct rejections, gives 0.508 and does not). Peirce's index *is*
σ − ρ.

Peirce 1884 also, on the same page, separates the discrimination measure from a decision-value
measure: "another problem is to measure the utility of the method of prediction", with u the
profit from a correct warning and l the loss from a false one (p. 454, verified). That is
precisely the distinction §4.3 needs and does not draw.

**Effect on R3:** the paper's §4.3 apparatus, including the ordering claim it presents without
citation, is occupied by a 1884 paper by the author the draft already cites for its second
principle. This is the R3 note ("v3 cites no source for ρ at all, which is a citation defect on
either verdict") in its strongest form: the defect is not a missing modern citation but a
missing citation to Peirce's own quantitative paper.

### 3. Secondary canonical statements: what I reached and what I did not

* Swets 1988 (*Science* 240:1285) — **abstract only**, publisher HTML not scraped. The abstract
  says ROC analysis "provides a precise and valid measure of diagnostic accuracy" and is "the
  only measure available that is uninfluenced by decision biases and prior probabilities". Owed:
  the claim that the σ/ρ pair, not either alone, is the accuracy of a verdict-returning system.
* Youden 1950 (*Cancer* 3:32) — **not retrieved** (Wiley, no OA PDF). Owed: the index J itself.
  Reached only through the 2025 restatement above, which I mark secondary.
* Deeks & Altman 2004, *BMJ* 329:168 (likelihood ratios) — PMC holds the citation record only,
  no body text; **not retrieved**. Owed: the likelihood-ratio formulation I recommend in §5 below.
* Green & Swets 1966; Macmillan & Creelman; Pepe; Zhou et al. — books, **not retrieved**, no
  attempt beyond confirming they are not in any allowlisted full-text source. Owed: d′, the ROC
  curve, and the biostatistical treatment of the two rates. I establish none of these from the
  primary texts and say so.
* Fleming & Lau 2014 (already cited by the draft, §2) — **verified**; carries the signal-detection
  vocabulary the draft's own reference list already contains: "hits, misses, false alarms and
  correct rejections … for analysis of d′ and meta-d′" (Methods). The apparatus is inside the
  paper's own bibliography.

### 4. Application to methodological safeguards and integrity checks: found, verified

R3's STRIKE line requires the structure to be standard **and** applied to methodological
safeguards or research-integrity checks. It has been, in the error-detection literature, in the
paper's own terms — a screen that returns "no" about a research claim, characterised by both of
its error rates:

> "statcheck's sensitivity (true positive rate) and specificity (true negative rate) were high:
> between 85.3% and 100%, and between 96.0% and 100%"
> — Nuijten & Polanin 2020, *Research Synthesis Methods* 11(5):574, §"statcheck accuracy" (verified);
> the identical sentence, plus "The overall accuracy of statcheck ranged from 96.2% to 99.9%",
> appears in Polanin & Nuijten 2018, *Campbell Systematic Reviews* 14(1):1, §2.2 (verified)

Both papers attribute the numbers to Nuijten et al. 2017, which I could not retrieve; the
numbers are therefore secondary, but the *application of the two-parameter structure to an
integrity check* is verified in two peer-reviewed texts.

Three further applications, at lower verification grade:

* Carlisle 2017 (*Anaesthesia* 72:944), **abstract only**: "A probability threshold of 1 in
  10,000 identified 8/72 (11%) retracted trials … and 82/5015 (1.6%) unretracted trials." That
  is a stated operating point — 11% detection at a 1.6% flag rate in the presumed-clean
  stratum — for a fabrication screen.
* Barnett 2022 (*F1000Research* 11:783, baseline-table dispersion), **verified**: "The Bayesian method
  only detected 16% of under-dispersed trials in the simulation" (Limitations) — a sensitivity,
  reported as such, for an automated fabrication screen.
* Crone & Green 2025, *Theory & Psychology* 35(3):359, "Tools of the data detective", **verified**: "Within
  the realm of data anomalies, having false positives is disastrous" — the field reasons in the
  two-error frame explicitly, and trades σ against ρ deliberately.

**What I did not establish.** I found no source applying the σ/ρ or ROC frame to
preregistration, registered reports, blinded analysis, adversarial collaboration, allocation
concealment, or peer-review triage *as safeguards in the paper's sense*; and none stating the
paper's conjunction (outcome-blind selection together with a two-parameter severity condition)
in ROC vocabulary. My PMC searches for peer-review triage and for audit/acceptance sampling
returned nothing usable, and I did not reach the acceptance-sampling primary literature (Wald;
ISO 2859) at all — that lane is unexamined, not cleared.

**Effect on R3:** `probe3_applied_to_safeguards = yes` for research-integrity checks, which is
one of the two disjuncts the STRIKE line offers. **R3 = STRIKE.** Novelty C, as stated
("this paper's own … the observation, forced on the argument by its own audit, that
discrimination is a two-parameter notion"), is not available. What survives is not a novelty but
a transposition: the paper may say that it imports the standard two-rate apparatus — Peirce's
index, Youden's J, ROC — into the philosophy-of-method setting where σ is not computable, and
must credit Peirce 1884 and Youden at the point of definition in §4.3.

### 5. THE COUNTERMODEL — "σ > ρ" is the wrong condition, and (iii)'s "substantial" clause does not rescue it

Take E to be a safeguard with σ = 0.501, ρ = 0.500. Then σ > ρ holds, and

| σ | ρ | J = σ−ρ | LR₊ = σ/ρ | LR₋ | d′ | P(H false \| "no") at even prior |
|---|---|---|---|---|---|---|
| 0.501 | 0.500 | 0.001 | 1.002 | 0.998 | 0.0025 | 0.5005 |
| 0.990 | 0.980 | 0.010 | 1.010 | 0.500 | 0.273 | 0.5025 |
| 0.950 | 0.850 | 0.100 | 1.118 | 0.333 | 0.608 | 0.528 |
| 0.150 | 0.050 | 0.100 | 3.000 | 0.895 | 0.608 | 0.750 |
| 0.100 | 0.001 | 0.099 | 100.0 | 0.901 | 1.809 | 0.990 |

Row 1 is the coin-flip safeguard: it refuses half of everything, its refusals move an even prior
to 0.5005, and it satisfies §4.3's stated ordering.

**Row 2 is the one that matters, because it also satisfies (iii)'s rescue clause.** Condition
(iii) requires two things of σ: that it be "substantial and stated", and that it exceed ρ. At
σ = 0.99 the first is satisfied on any reading of "substantial"; the second is satisfied
strictly. Yet LR₊ = 1.010 and a refusal moves an even prior to 0.5025. This is the machine that
refuses ninety-eight per cent of everything — the paper's own applause/refusal machine, moved
one step in from the corner where the paper catches it. §4.4 says "remove the ρ clause and it
cannot say anything else"; the ρ clause as written is a strict inequality on two numbers that
can be arbitrarily close, so it does not do that work. The threshold σ* is stated on σ alone
(§4.3: "σ(E, H) ≥ σ* for a threshold σ* stated by the inquiry"), so no choice of σ* excludes
row 2. **The "substantial and stated" clause does not rescue σ > ρ.**

Rows 3 and 4 fix which replacement to require. They have the same J (0.100) and the same d′
(0.608), but LR₊ of 1.118 and 3.000 — a refusal from row 4 triples the odds against H, a refusal
from row 3 barely moves them. J and d′ are blind to exactly the distinction the paper cares
about, because the paper's worry lives at the high-refusal corner of the ROC plane.

**The replacement I would require.** Keep two clauses on σ and add one on the pair:

1. σ(E,H) ≥ σ*, stated — capacity to refuse (this is Mayo's severity, credited as the draft
   already credits it);
2. Λ₊(E,H) = σ(E,H)/ρ(E,H) ≥ k, with k stated — informativeness of a returned refusal;
3. and, where the safeguard's silence is also relied on, Λ₋ = (1−σ)/(1−ρ) ≤ k′, stated.

Clause 2 replaces "σ exceeds ρ". It is the quantity that makes the paper's own sentence — "a
safeguard whose verdict is the same whatever the truth of H … discriminates nothing" — literally
true: as ρ → σ, Λ₊ → 1 and the refusal carries no evidence, whatever σ is. It kills the
refuse-everything machine and every neighbourhood of it, which J and d′ do not.

**What each option buys and costs, including where σ is not computable (§8.3: "a proof, an
audit, a historical argument, a conversation").**

* **Λ₊ ≥ k.** Buys the evidential weight of the delivered "no" on a scale that is prevalence-free
  and directly interpretable as a Bayes factor; kills the high-refusal corner. Costs: Λ₊ alone
  licenses a safeguard that almost never refuses but is decisive when it does (row 5: σ = 0.10,
  ρ = 0.001, Λ₊ = 100) — hence clause 1 must stay, which is why I recommend the pair and not a
  substitution. Where σ and ρ are not computable, Λ₊ ≥ k degrades to a *stated ordering with a
  stated ground*: the arrangement must name the routes by which it returns "no" on a true claim
  and say why they are rarer than the routes by which it returns "no" on a false one. That is the
  same kind of object as δ(E) in condition (iv) — a stated class, ordered — so the degradation is
  in the paper's existing idiom rather than an extra apparatus.
* **Youden J = σ − ρ ≥ J\*.** Buys a single scale-free threshold, is the direct minimal repair of
  the sentence as written, and has the best pedigree (Peirce 1884, Youden 1950), so it comes with
  the citations the section needs anyway. Costs: it is insensitive to position on the ROC plane
  (rows 3 and 4), so at the high-refusal corner J ≥ J\* still admits near-useless machines; and it
  reads as a difference of probabilities, which invites the mistake that a refusal from a J = 0.1
  safeguard is worth the same wherever it sits.
* **Stated d′.** Buys threshold-invariance, attractive because many safeguards have an adjustable
  strictness. Costs: an equal-variance Gaussian assumption with no motivation for proofs, audits
  or conversations; it is undefined at σ or ρ ∈ {0,1} — the exact corner cases the paper's
  argument turns on (the applause machine, ρ = 0 or σ = 0; the refusal machine, σ = ρ = 1) — and,
  per rows 3 and 4, it does not separate the cases the paper needs separated. In §8.3's
  non-statistical settings it degrades to nothing at all: there is no qualitative reading of a
  z-score difference. I would not require it.

**Effect on R3 beyond the STRIKE:** independently of the occupancy finding, §4.3's ordering
condition and §4.4's "remove the ρ clause" argument are unsound as written and need clause 2 or
clause J above. `sigma_gt_rho_adequate = no`.

---

## TERRITORY 5 — transmission failures (R8; evidence for §4.1(ii))

§4.1(ii) reads: "three things can still go wrong that are not selections: the verdict can be
overridden … suppressed … or the adjudicator can be captured", and §4.3 restates it as "what
(ii) adds is the exclusion of override, suppression, and capture". No source is cited anywhere in
(ii). The literature on this exact phenomenon is large, measured, and already taxonomised twice.

### 6. There is a published typology, and it is ten items long and organised on the axes the paper omits

> "Dissemination bias — Occurs when the dissemination profile of a study's results depends on the
> direction or strength of its findings."
> — Song et al. 2010, *Health Technology Assessment* 14(8), Box 1, p. 3 (verified)

and, in the same box, the spectrum of the dissemination profile runs "according to whether, when,
where and how research is published" (p. 3, verified). Box 1 then defines, separately: publication
bias, outcome reporting bias, time lag bias, grey literature bias, full publication bias, language
bias, multiple publication bias, place of publication bias, citation bias, database (indexing)
bias. Individual definitions I read and will quote once each:

* "Time lag bias — Occurs when the speed of publication depends on the direction and strength of
  the trial results." (p. 3)
* "Place of publication bias … occurring when the place of publication is associated with the
  direction or strength of the study findings." (p. 3)
* "Grey literature bias — "Occurs when the results reported in journal articles are
  systematically different from those presented in reports, working papers, dissertations"" (p. 3)

The paper's trichotomy is a partition of *whether* (suppression), plus *who calls it* (capture),
plus *who overrules it* (override). *When* and *where* are absent.

### 7. A 2023 consensus instrument enumerates four modes, two of which the paper does not name

> "the speed at which a study report is published (time lag bias)" … "type of journal (indexed or
> not) in which a study report is published (location bias)"
> — Page et al. 2023, *BMJ* 383:e076754 (ROB-ME), Introduction (verified)

with a fourth, "whether, or how completely, particular results are reported (selective
non-reporting of study results or outcome reporting bias)", in the next sentence. Seventeen-person
consensus development, top-five general medical journal, 2023. A paper claiming a closed
three-item list for the same phenomenon must engage it.

A third taxonomy exists at trial level: the ORBIT project's "nine point classification system …
to assess the risk of ORB within trial reports" (Dwan et al. 2010, *Trials* 11:52, Background, verified;
the classification is attributed there to a prior ORBIT report).

**typology_sources: Song et al. 2010 (10 items); Page et al. 2023 ROB-ME (4 modes); Dwan et al.
2010 / ORBIT (9-point classification).**

### 8. The magnitudes §4.1(ii) currently lacks

Verified in this session:

* Publication depends on the result: "pooled OR = 2.93 (2.31 to 3.71)" for publication of positive
  versus non-positive results, and 3.19 (2.21 to 4.61) for significant versus non-significant
  (Song et al. 2010, Figures 2–3 notes, verified).
* Outcome-level reporting: "statistically significant outcomes had a higher odds of being fully
  reported compared to non-significant outcomes (range of odds ratios: 2.2 to 4.7)"; and "40–62% of studies had at least one primary outcome that was changed,
  introduced, or omitted" (Dwan et al. 2013, *PLoS ONE* 8(7):e66844, Abstract, verified).
* Delay, trial-level: "4.8 years for studies with significant results as compared with 8.0 years
  for studies with null results (HR 2.32; 95% CI: 1.47 to 3.66)" (Stern & Simes 1997, as restated in Song et al.
  2010, Ch. 4, p. 24 — the restatement is verified, the primary is not).
* Delay, systematic: 165,135 trials; "Just over half (53%) of these trials were published in
  full"; positive results "were published in a shorter time (adjusted HR 1.92, 95% CI 1.51 to
  2.45)"; "trials with positive results took 2 years to publish, whereas trials with negative or
  null results took 2.6 years" (Showell et al. 2024, Cochrane MR000011.pub3 — **structured
  abstract only**, review body not in PMC).
* Delay, regulatory: 4209 trials due to report under FDAAA; "1722 (40·9%…) did so within the
  1-year deadline"; "The median delay from primary completion date to submission date was 424
  days" (DeVito, Bacon & Goldacre 2020, *Lancet* 395:361 — **abstract only**).
* Correction blocked and delayed at the journal: of 67 trials assessed, "Fifty-eight trials had
  discrepancies requiring a correction letter (87%…)"; "Twenty-three letters were published (40%)";
  "Where letters were published, there were delays (median 99 days, range 0–257 days)" (Goldacre
  et al. 2019, *Trials* 20:118, Abstract, verified). The companion qualitative paper records the
  background expectation being tested: "correspondence raising legitimate criticisms is rejected by
  journal editors" (Goldacre et al. 2019, *Trials* 20:124, Introduction, verified).
* Reframing: spin defined as the "reporting strategies, from whatever motive, to highlight that the
  experimental treatment is beneficial, despite a statistically non-significant difference" (Boutron's definition as quoted in Jankowski, Boutron &
  Clarke 2022, *BMJ Open* 12:e056503, Discussion, verified). In their randomised trial of 404
  readers, "spin influenced readers' perception when the results were not statistically
  significant but did not appear to have an impact when results were statistically significant"
  (Abstract, verified).
* File drawer: Franco, Malhotra & Simonovits 2014 — **not retrieved**; the *Science* editor's
  summary, which is all I reached, states "only 10 out of 48 null results were published, whereas
  56 out of 91 studies with strongly significant results made it into a journal".
* Rosenthal 1979, Chan et al. 2004, Boutron et al. 2010, Chalmers 1990 — **not retrieved**
  (paywalled or DOI not registered). None of my quotations rests on them.

### 9. ADJUDICATION OF THE TRICHOTOMY

**DELAY** — the verdict returns after the decision it should have informed.
*Named by an existing item?* No. Override leaves the verdict unchanged; capture concerns the
adjudicator's incentives; suppression as worded is "the 'no' never returned or never published",
and a delayed verdict is both returned and published.
*Must (ii) cover it?* Yes. §4.4's necessity argument assigns (ii) the route "the standard stands
but its verdict does not arrive" — for the decision at issue, a verdict that arrives late has not
arrived. Documented: HR 1.92 for faster publication of positive results and 2 vs 2.6 years
(Cochrane MR000011.pub3); 4.8 vs 8.0 years (Stern & Simes via Song); 424-day median FDAAA delay;
99-day median delay on published COMPare corrections.
*Absorbed by rewording?* Yes, but only by converting suppression into a timeliness condition
("not withheld past the decision it was to inform"). That is a rewording of one of the three, so
the STRIKE line is not met; the closed-list implication is false.

**REFRAMING** — delivered, but its scope reinterpreted.
*Named?* Closest is override, but override as drafted is "the inquirer substituting their own
judgment for the adjudicator's", which reads as refusing to abide, not as glossing. Spin is a
distinct, defined, measured phenomenon (Boutron's definition; the 404-reader RCT).
*Must (ii) cover it?* Yes — an accurately transmitted number under a conclusion that reverses its
import is not "the verdict E returned" in the sense (ii) needs.
*Absorbed?* Yes, by widening override to include restatement of the verdict's scope or import.
AMEND, with the widening made explicit.

**VENUE SELECTION** — published where the relevant audience will not read it.
*Named?* No: not override, not capture, and not suppression as worded, since it is published.
*Must (ii) cover it?* Yes, and here the paper's own publicity principle forces it: "Others must be
able to establish that non-contamination held" (§4.2) and §5's "keep the record for the outside"
both presuppose reach, not mere existence. Documented and named twice: place of publication bias,
grey literature bias, language bias and database bias (Song 2010, Box 1); "location bias"
(ROB-ME 2023).
*Absorbed?* Only by rewording suppression from an act on the verdict into a condition on the
verdict's reach — "not returned, not published, or published where the relevant audience will not
find it". Construed as a rewording of one of the three, that is AMEND, not STRIKE; but it is a
change of kind, not of adjective, and it drags (ii) from "the verdict delivered is the verdict E
returned" to a reach-and-timeliness condition.

**POST-HOC NARROWING** — redefining what the verdict was about.
*Named?* Not in (ii)'s list, and it should not be: §4.3 already assigns it elsewhere —
"post-outcome re-selection of verdict conditions is already a failure of S(E)". Outcome switching
is re-selection after seeing the outcome, so it lands in (i). Documented: 40–62% of trials with a
primary outcome changed, introduced or omitted (Dwan 2013); 87% of COMPare trials requiring
correction.
*But two residues.* (a) §4.4 restricts (i) to steering by "the *inquirer's*" expectation. Narrowing
performed by a third party — an editor trimming an abstract, a sponsor's communications office —
is not steered by the inquirer's expectation and is not override, suppression or capture either.
It falls between (i) and (ii). (b) Where the record does not disclose the original scope, the
narrowing is invisible, which is a δ(E) matter under (iv). The paper should say which condition
owns each case; a reader currently looks in (ii)'s list and does not find it.

**Should the paper claim exhaustiveness at all?** No. Three published taxonomies of this exact
phenomenon exist (ten items, four modes, nine points); none is cited in the draft; all are longer
than three. The defensible move is to state (ii) functionally — the verdict E returned reaches,
intact, in time, and where they will look, the parties whose reliance the safeguard exists to
license — and to present override, suppression and capture as the inquiry-internal examples,
citing Song 2010, Page 2023 and Dwan 2013 for the reach-and-timing family.

**Effect on R8: AMEND, not STRIKE.** Two failures that (ii) must exclude are named by none of the
three (delay, venue selection), and a third (third-party narrowing) is named by no condition at
all; but each is absorbed by rewording, so the STRIKE line as frozen ("no rewording of the three
absorbs it") is not met. The AMEND branch fires in full: "the trichotomy is illustrative rather
than exhaustive; then the paper says so and stops implying a closed list." I record that a reader
who construes "rewording" narrowly — as changing words, not the kind of condition — could reach
STRIKE on venue selection; I do not, and the wording above is what I would require instead.

---

## What this lane did not establish

1. No primary reading of Youden 1950, Green & Swets 1966, Macmillan & Creelman, Pepe, Zhou, or
   Deeks & Altman 2004. Standardness rests on Peirce 1884 (primary, verified), Silveira et al.
   2025 (verified restatement of J), Swets 1988 (abstract), and Fleming & Lau 2014 (verified).
2. No application of the σ/ρ frame to preregistration, registered reports, blinded analysis,
   adversarial collaboration, allocation concealment or peer-review triage. R3's STRIKE rests on
   the integrity-check disjunct (statcheck; fabrication screens), not on the safeguard disjunct.
3. Audit/acceptance sampling and the sequential probability ratio test were not reached at all
   (no allowlisted full text found; not attempted beyond PMC). That literature would, if reached,
   only strengthen the standardness finding.
4. Rosenthal 1979, Chan et al. 2004, Boutron et al. 2010 and Chalmers 1990 were not retrieved, so
   the file-drawer and outcome-switching evidence in §8 rests on Song 2010, Dwan 2013, the
   Cochrane methodology review and COMPare rather than on the canonical primaries.
5. Nothing here bears on R1, R2, R4–R7, R9–R12, which are other lanes.
