# Sweep: ML/AI transparency (S4) and metascience outside the Rubin–Lakens axis (S5)

Round 4 source-verification sweep, Part 3. Territories 2 and 3. Companion ledger:
`ledger-transparency.csv` (67 rows; 58 verified=yes, 1 secondary, 8 not reached).

Scope note: this file establishes what sources say. It does not audit the paper's argument.

## 0. Method, and what "verified" means here

Every row marked `verified=yes` rests on text I retrieved in this session and read. Retrieval
routes were: arXiv (abstract pages for identity confirmation, `/pdf/<id>` for full text),
eur-lex.europa.eu, nvlpubs.nist.gov, aclanthology.org, NCBI E-utilities against PMC, the
Crossref REST API for DOI resolution, and DOI-based full-text retrieval which resolved
several items through Unpaywall to institutional OA repositories.

Two mechanical safeguards against fabricated quotation:

1. Source identity was confirmed from retrieved metadata before any quote was taken, not
   assumed from the arXiv ID or DOI. This caught two substitutions: `arXiv:2002.09709` is a
   paper on knot diagrams and string figures, not an AI documentation paper, and PMC6749182
   (the first hit for a RoB 2 author/date query) is "Design characteristics, risk of bias, and
   reporting of randomised controlled trials supporting…", not the RoB 2 tool paper. Both were
   discarded rather than quoted.
2. After the ledger was written, every non-empty `quoted_passage` was re-checked
   programmatically against the retrieved text: each quote was stripped to
   alphanumerics-only and required to occur as a substring of the alphanumeric-flattened
   source. 54 of 55 matched. The single exception is row S5-34 (Carlisle), whose quote comes
   from the publisher-deposited abstract returned by the DOI retrieval rather than from a
   downloaded document; it is marked `verified=secondary` for that reason.

Quotes are verbatim except that soft-hyphen/line-break artefacts introduced by PDF text
extraction were repaired (e.g. `consid\ufffdered` → `considered`). Elisions are marked `[...]`.
One `[sic]` is flagged (a misspelling in the SMACTR source). All page numbers are PDF page
numbers unless a printed page is also given.

---

## 1. TERRITORY 2 — ML/AI transparency (bears_on S4)

### 1.1 Exact strings searched

Applied to every full text in this territory:

`out-of-scope` · `Caveats and Recommendations` · `Limitations` · `unknown` ·
`not (been )?(evaluated|tested|assessed|measured)` · `cannot` · `indistinguishab` ·
`undetect` · `would not (show|reveal|appear)` · `unverifiab` · `not recoverab` ·
`unavailab` · `no longer` · `missing information` · `sources of noise` ·
`should not be used` · `might impact future uses` · `validated` · `errors` ·
`not detect` · `fail(s|ed)? to detect` · `blind spot` · `scope of the audit` ·
`audit scope` · `scope\b.{0,80}disclos` · `what .{0,30}audit .{0,30}(did not|could not)` ·
`residual risk` · `TEVV` · `unmeasurab` · `difficult to measure` · `not readily measur` ·
`cannot be (measured|assessed|reliably)` · `MEASURE \d\.\d` · `GOVERN \d\.\d` · `gaps?` ·
`assumptions` · `did not (evaluate|test|assess)` · `do(es)? not (capture|reveal|reflect)` ·
`not evaluated` · `schema` · `caveat` · `free text` · `known and foreseeable` ·
`level of accuracy` · `not been (tested|trained|assessed|evaluated)`

### 1.2 Sources reached, and what they reach

**Model Cards (Mitchell et al. 2019, arXiv:1810.03993).** Reached, 10pp.

The paper's characterisation needs correcting on one point of fact: **there is no
"Limitations" section in a model card.** The string `Limitations` does not occur anywhere in
the paper. The section list at p.3, Figure 1, is: Model Details, Intended Use (with
*Out-of-scope use cases* as a sub-item), Factors, Metrics, Evaluation Data, Training Data,
Quantitative Analyses, Ethical Considerations, Caveats and Recommendations. "Limitations" is
a sub-item of neither. The functions the paper may have in mind are split across
*Out-of-scope uses* (§4.2, L1) and *Caveats and Recommendations* (§4.9, L2).

Highest level reached: **L2**, twice.

- §4.9: "This section should list additional concerns that were not covered in the previous
  sections. For example, did the results suggest any further testing? Were there any relevant
  groups that were not represented in the evaluation dataset?" (p.6) — unevaluated
  populations, i.e. L2.
- §4.8, "Risks and harms" prompt: "If these cannot be determined, note that they were
  considered but remain unknown." (p.6) — this is the closest structural analogue in the whole
  ML corpus to the paper's *second* clause ("or, where that class cannot be enumerated, state
  that it cannot"). It is the same move: declare the boundary of your own knowledge rather
  than pass over it. But the object is risks and harms, not the class of deviations that
  would leave the record unchanged. **L2, not L3.**

Searched for and absent: `indistinguishab`, `undetect`, `would not show/reveal/appear`,
`unverifiab`, `not recoverab`, `not (been) evaluated/tested/assessed/measured`.

**Datasheets for Datasets (Gebru et al., arXiv:1803.09010).** Reached, 18pp.

The brief asked specifically whether any question asks what is unknown, unverifiable, or not
recoverable from the dataset record. **No.** The nearest items are:

- Composition: "Is any information missing from individual instances? If so, please provide a
  description, explaining why this information is missing (e.g., because it was
  unavailable)." (p.5) — a gap in the *data*, not in what the datasheet reveals. L2 at most.
- Uses: "Are there tasks for which the dataset should not be used? If so, please provide a
  description." (p.9) — L1.

"Unknown to the authors of the datasheet" appears only as a *permitted answer* in the worked
example (p.4, and repeatedly on pp.15–17), never as a required question. `unverifiab`,
`indistinguishab`, `undetect`, `not recoverab` do not occur. Highest level: **L2**.

**Data Statements for NLP (Bender & Friedman 2018, TACL 6:587–604, ACL Anthology Q18-1041).**
Reached, 18pp. Access to `aclanthology.org` was requested and granted.

Schema (§5.1, pp.4–5): A Curation Rationale, B Language Variety, C Speaker Demographic,
D Annotator Demographic, E Speech Situation, F Text Characteristics, G Recording Quality,
H Other, I Provenance Appendix. **No "what this does not tell you" element.**

The paper's premise is nonetheless slightly complicated by one sentence at p.6, introducing
the two sample statements: "Both illustrate how even when specific information is not
available, the explicit statement of its lack of availability provides a more informative
picture of the dataset." That is an explicit endorsement of declaring absence — but it is
commentary on the examples, not a schema element, and it concerns unavailable *facts about
the dataset*. **L2, advisory.**

**FactSheets (Arnold et al. 2019, arXiv:1808.07261).** Reached, 31pp. Highest level: **L1**.

The only relevant convention is the answer taxonomy at p.12: "Valid answers include 'N/A'
(not applicable) and 'Proprietary' (cannot be publicly disclosed, usually for competitive
reasons)." This permits declared non-disclosure; it requires nothing about what a FactSheet
would fail to reveal. `unknown`, `undetect`, `indistinguishab`, `not tested/evaluated/assessed`
all absent.

**Dataset Nutrition Label (Holland et al. 2018, arXiv:1805.03677).** Reached, 21pp.
The paper discusses *its own* limitations (abstract and §1). The Label imposes no requirement
of any of the three levels. Stance: adjacent.

**Reward Reports (Gilbert et al., arXiv:2204.10817).** Reached, 47pp. Highest level: **L2**.

Template element §5.5(3): "Evaluation validity: To what extent is it reasonable to draw
conclusions about the behavior of the deployed system based on the available offline
evaluations?" (p.7) — this bounds what the evaluation supports, i.e. L2. There is also a
`Limitations` element (§5.4(6), p.7), which is L1: "Discussion and justification of modeling
choices arising from computational, statistical, and measurement limitations." Advisory
template prompts throughout.

**Algorithmic auditing.** Two sources reached, both L1 and both *self-referential*.

- SMACTR (Raji et al. 2020, arXiv:2001.00973), §5 "Limitations of Internal Audits", p.10:
  "Internal auditors necessarily share an organizational interest with the target of the
  audit. While it is important to maintain an independent and objective viewpoint during the
  execution of an audit, we awknowledge [sic] that this is challenging." This is the *paper*
  declaring the *method's* limitation. The SMACTR framework itself — its five stages and its
  artefact list — contains no requirement that an audit document what it could not detect.
  Searched: `not detect`, `undetect`, `fail(s|ed) to detect`, `blind spot`, `audit scope` +
  `disclos` — all nil.
- Costanza-Chock, Harvey, Raji, Czernuszenko & Buolamwini, *Who Audits the Auditors?*
  (arXiv:2310.02521), §3.1 "Limitations", p.6. Same pattern: the field scan declares its own
  sampling limitations; no recommendation obliges an audit to state what it could not detect.
  Note on citation: my brief dates this 2022 (the FAccT version); the arXiv record I retrieved
  is dated 2023/10/04, with the five authors above.
- Raji & Buolamwini 2019 and Metaxa et al. 2021 were **not reached** — see §3.

**NIST AI RMF 1.0 (NIST AI 100-1).** Reached, 48pp. Access to `nvlpubs.nist.gov` was
requested and granted (the framework is not on `www.nist.gov`).

**This is the high-water mark of the entire ML/AI territory.** Subcategory MEASURE 1.1
(PDF p.34 / report p.29, Table 3):

> "Approaches and metrics for measurement of AI risks enumerated during the MAP function are
> selected for implementation starting with the most significant AI risks. The risks or
> trustworthiness characteristics that will not — or cannot — be measured are properly
> documented."

That second sentence is a documentation requirement whose object is the *unmeasurable*. It is
squarely **L2**: it requires a statement of what the evaluation did not and could not cover.
It is not L3: it says nothing about which departures from the system's described operation
would leave the documentation unchanged.

Two more:

- MEASURE 2.5 (p.34): "The AI system to be deployed is demonstrated to be valid and reliable.
  Limitations of the generalizability beyond the conditions under which the technology was
  developed are documented." — **L2**, untested conditions.
- MANAGE 1.4 (PDF p.37 / report p.32, Table 4): "Negative residual risks (defined as the sum of all
  unmitigated risks) to both downstream acquirers of AI systems and end users are
  documented." — **L1**, residual risk.

Searched across all four functions and found nil: `unmeasurab`, `difficult to measure`,
`not readily measur`, `cannot be measured/assessed/reliably`, `not been tested/evaluated/
assessed`, `indistinguishab`. MEASURE 1.1 is the only occurrence of "cannot" in a
requirement position in the document.

**EU AI Act (Regulation (EU) 2024/1689).** Reached in full from eur-lex (OJ:L_202401689,
585k chars of extracted text). Access to `eur-lex.europa.eu` was already granted.

The brief asked specifically whether Annex IV or Art. 13 requires stating foreseeable
unintended outcomes, limitations, or the conditions under which performance was **not**
assessed. Answer: the first two yes, the third no.

- **Annex IV, point 3** (mandatory: "shall contain at least the following information"):
  "its capabilities and limitations in performance, including the degrees of accuracy for
  specific persons or groups of persons on which the system is intended to be used […] the
  foreseeable unintended outcomes and sources of risks to health and safety, fundamental
  rights and discrimination in view of the intended purpose". Foreseeable unintended
  outcomes: yes. Limitations: yes. Conditions not assessed: **no.** L1/L2.
- **Art. 13(3)(b)(ii)** (mandatory): "the level of accuracy, including its metrics, robustness
  and cybersecurity referred to in Article 15 against which the high-risk AI system has been
  tested and validated and which can be expected, and any known and foreseeable circumstances
  that may have an impact on that expected level of accuracy, robustness and cybersecurity".
  This bounds the evidence base by naming what the system *was* tested against — the nearest
  the Act comes to L2 — but the qualifier "known and foreseeable" caps it, and nothing
  requires stating what the documentation would not reveal. **L2.**
- **Annex XI, Section 2, point 1** (GPAI models with systemic risk, per Art. 53(1)(a)) is the
  strongest binding-law hit: "Evaluation strategies shall include evaluation criteria, metrics
  and the methodology on the identification of limitations." A mandatory second-order
  requirement — document *how* you identify limitations. Still **L2**, still silent on
  record-invariance.
- **Art. 9(5)**: residual risk must be "judged to be acceptable" — **L1**.
- **Art. 50**: concerns informing natural persons that they are interacting with an AI system
  and marking synthetic content. Nothing on documentation blind spots. **L0.**
- **Art. 12 "Record-keeping"** deserves flagging for the paper's benefit: "High-risk AI systems
  shall technically allow for the automatic recording of events (logs) over the lifetime of the
  system." The Act legislates the inspectable record itself, in detail, and imposes no
  obligation anywhere to state what the log cannot capture. This is the paper's target
  condition arising precisely where it would be most apposite, and absent.

Searched and nil across the whole Act: `not been tested/trained/assessed/evaluated`,
`indistinguishab`, `undetect`.

**System cards from a major lab.** One instance reached: the GPT-4 Technical Report
(arXiv:2303.08774, 100pp.), which contains the GPT-4 System Card after the appendix. §2, p.2:

> "Given both the competitive landscape and the safety implications of large-scale models like
> GPT-4, this report contains no further details about the architecture (including model size),
> hardware, training compute, dataset construction, training method, or similar."

This is worth the main session's attention because it is **L3-shaped in form**: an enumerated
statement of the class of facts the record does not contain. But two differences from the
paper's condition are decisive. First, it enumerates *withheld* information, not deviations
that would be indistinguishable from compliance. Second, it is voluntary self-description in a
single artefact — no framework requires it. Searched the report for `did not evaluate/test/
assess`, `does not capture/reveal/reflect`, `not evaluated` — all nil.

### 1.3 PROBE 2 — does any source in this literature require an artefact to state what its documentation would not reveal?

**NO.**

Nearest source, and the only one that puts a "cannot" inside a documentation requirement,
is NIST AI RMF 1.0, subcategory MEASURE 1.1 (PDF p.34 / report p.29, Table 3):

> "The risks or trustworthiness characteristics that will not — or cannot — be measured are
> properly documented."

Status: **advisory.** The AI RMF is a voluntary framework; its subcategories are outcomes to be
achieved, not legal obligations. Level: **L2** — what the measurement did not cover. It does
not require a statement of which departures from described operation would leave the
documentation unchanged.

The strongest *mandatory* requirement in the territory is EU AI Act Annex XI §2(1)
("Evaluation strategies shall include evaluation criteria, metrics and the methodology on the
identification of limitations"), also **L2**.

The nearest thing to an L3 *statement* anywhere in the territory is not a requirement at all:
GPT-4 Technical Report §2, quoted above, which enumerates what the record omits. An instance
exists; the obligation does not.

---

## 2. TERRITORY 3 — metascience outside the Rubin–Lakens axis (bears_on S5)

### 2.1 Exact strings searched

`limitations of the evidence` · `limitations of the review processes` · `Item 2[0-6]` ·
`24c` · `was not registered` · `not registered` · `Important changes to methods after trial
commencement` · `Trial limitations` · `changes to (trial )?outcomes after the trial` ·
`protocol amendments` · `not (be )?(verifiab|possible to)` · `cannot be` ·
`Item 20[abc]` · `No information` · `unmeasured confounding` · `residual confounding` ·
`confounding domains?` · `important confounding` · `not (be )?(measured|available)` ·
`target trial` · `Deviations from intended interventions` · `Selection of the reported
result` · `signalling question` · `free text` · `sources of information` ·
`should be (reported|presented|made available)` · `transparen` · `cannot be (detected|
recovered|discerned|known)` · `not (be )?apparent` · `invisibl` · `indistinguishab` ·
`should (be )?(declar|disclos|report)` · `hidden universe` · `idiosyncra` ·
`undeclared deviation` · `without declaring` · `2.25` · `Unable to determine` ·
`lack of specificity` · `Recommendation \d+` · `declare` · `does not detect` · `not detect` ·
`false (positive|negative)` · `limitation` · `undisclos` · `undeclar` ·
`state in the text whether` · `whether and where` · `Preregistration of studies` · `Standard`

### 2.2 Reporting guidelines

**TOP guidelines (Nosek et al. 2015, Science 348:1422–5, PMC4550299).** Reached.

**This is a clean negative, and a strong one.** In the deposited full text the words
`limitation`, `unknown`, `cannot` and `deviation` do not occur *at all*. TOP contains no
requirement at L1, L2 or L3.

What it does contain is a declare-the-absence move at Level 1, quoted here because it shares
the paper's second-clause grammar: "For example, under the analytic methods (code) sharing
standard, authors must state in the text whether and where code is available." Mandatory for
adopting journals, but about artefact availability. **L1.**

TOP 2.0 was **not reached** (see §3).

**CONSORT 2010 (Schulz, Altman & Moher, BMJ 340:c332, PMC2844940).** Reached; checklist
verbatim.

- Item 3b: "Important changes to methods after trial commencement (such as eligibility
  criteria), with reasons"
- Item 6b: "Any changes to trial outcomes after the trial commenced, with reasons"
- Item 20: "Trial limitations, addressing sources of potential bias, imprecision, and, if
  relevant, multiplicity of analyses"

Items 3b and 6b are **L0** for the paper's purposes: they require disclosure of changes that
*did* occur, which is the requirement whose failure mode the paper is about. Item 20 is **L1**.
Nothing at L2 or L3.

**SPIRIT 2013 (Chan et al., BMJ 346:e7586; the explanation-and-elaboration version,
PMC3541470).** Reached, 523k chars.

Highest level: **L2**, and it is a genuine structural analogue of the paper's second clause.
In the explanatory preamble to the "Statistical methods" items (immediately preceding item
20a):

> "If certain aspects of the analysis plan cannot be prespecified (eg, the method of handling
> missing data is contingent on examining patterns of 'missingness' before study unblinding),
> then the planned approach to making the final methodological choices should be outlined."

The move is exactly "where the class cannot be enumerated, say so and say what you will do
instead". The object, though, is prespecification, not record-invariance, and the modality is
"should". Item 25 (protocol amendments) is L0 — communication of modifications that occur.

**PRISMA 2020 (Page et al., BMJ 372:n71, PMC8005924; E&E at PMC8005925).** Reached; item
numbers and wording verbatim from Table 1.

- Item 23b: "Discuss any limitations of the evidence included in the review." — **L1**
- Item 23c: "Discuss any limitations of the review processes used." — **L2**, and notable
  because its object is the *arrangement's own operation*, not the evidence. Still not which
  departures from that process would leave the review report unchanged.
- Item 24a: "Provide registration information for the review, including register name and
  registration number, **or state that the review was not registered**." — **L2-shaped**,
  mandatory declare-the-absence: the reader must be told when the safeguard was not used.
- Item 24b: "Indicate where the review protocol can be accessed, or state that a protocol was
  not prepared." — same form.
- Item 24c: "Describe and explain any amendments to information provided at registration or in
  the protocol." — **L0**.

Items 24a/24b are the nearest analogue in the reporting-guideline corpus to the paper's second
clause, and unlike SPIRIT's they are mandatory checklist items.

### 2.3 Risk-of-bias instruments — the strongest candidate in the territory

**RoB 2 (Sterne et al., BMJ 366:l4898, 2019).** Reached, 9pp. `www.bmj.com` returned HTTP 403
behind a Cloudflare interstitial; access had been granted but the challenge is not an
allowlist problem and I did not spoof a user agent. The article was instead retrieved by DOI
through Unpaywall, which resolved to the White Rose institutional repository copy
(`eprints.whiterose.ac.uk/150579/1/bmj.l4898.full.pdf`) — the published BMJ typesetting.

The brief's four sub-questions, answered:

**(a) Is "no information" a distinct judgement?** Yes, explicitly. p.4: "The response options
are 'yes,' 'probably yes,' 'probably no,' 'no,' and 'no information.'" And the rule of use:
"The 'no information' response should be used only when insufficient details are available to
allow a different response, and when, in the absence of these details, it would be
unreasonable to respond 'probably yes' or 'probably no.'"

**(b) The two named domains.** Both carry NI.
- Domain 2, *Bias due to deviations from intended interventions*, signalling question 2.3
  (p.5, Table 1): "If Y/PY/NI to 2.1 or 2.2: Were there deviations from the intended
  intervention that arose because of the trial context?" — NI propagates forward rather than
  being silently resolved.
- Domain 5, *Bias in selection of the reported result*, question 5.1 (p.5): "Were the data
  that produced this result analysed in accordance with a prespecified analysis plan that was
  finalised before unblinded outcome data were available for analysis? Y/PY N/PN NI". This is
  the domain nearest the paper's concern, and it concedes on its face that the record may not
  settle the question.

**(c)/(d) Is there an instruction to report that the record was insufficient?** Only
indirectly, and one sentence caps how far RoB 2 goes. p.8:

> "The algorithms include explicit mappings for situations where there is no information to
> answer a signalling question, which do not necessarily map to a negative assessment of the
> trial."

**This is the limiting fact and it should decide the grade.** A record that cannot show
whether a deviation occurred may still yield a low-risk judgement. RoB 2 therefore does *not*
treat record-invariance as a defect requiring declaration; it treats it as a gap to be
resolved by inference or by contacting authors (p.3: "Review authors should contact trial
authors in order to obtain information that is omitted from published and online sources, so
far as this is feasible"). Free-text justification is required (p.6), and step 3 of the
process requires the assessor to "List sources of information used to inform assessment"
(p.3) — the evidence base of the assessment, not its blind spots.

**How close is RoB 2, in L1/L2/L3 terms?** It reaches **L2 and points at L3 without arriving.**
The recording of "no information" *is* a statement, per question, that the artefact does not
discriminate compliance from non-compliance — which is the content of the paper's condition.
Three things keep it short of L3:

1. It is a **third-party judgement about someone else's artefact**, made by a reader
   downstream. The paper's condition is a first-person obligation on the arrangement offered
   as a safeguard, discharged at the time it is offered.
2. It is **per-question, not a class**. RoB 2 never asks for an enumeration of the deviations
   that would leave the record unchanged; it asks five domains' worth of specific questions
   and permits "don't know" on each.
3. Record-insufficiency **carries no adverse consequence by design** (the p.8 sentence above),
   so nothing in the instrument treats it as something the trialist owed the reader.

**ROBINS-I (Sterne et al., BMJ 355:i4919, PMC5062054).** Reached. Same shape as RoB 2:
"The response options are: 'Yes'; 'Probably yes'; 'Probably no'; 'No'; and 'No information'.
[…] The 'No information' category should be used only when insufficient data are reported to
permit a judgement." Table 2 carries it into the overall judgement: "No information on which
to base a judgement about risk of bias for this domain […] There is no clear indication that
the study is at serious or critical risk of bias and there is a lack of information in one or
more key domains of bias (a judgement is required for this)". **L2**, same three reservations.

On the brief's specific question about **unmeasured confounding**: negative. The phrases
`unmeasured confounding` and `residual confounding` do not occur in the deposited text.
ROBINS-I asks assessors to identify confounding domains *in advance* ("Relevant confounding
domains are the prognostic factors that predict whether an individual receives one or the
other intervention of interest") but imposes no requirement to state which confounders could
not be measured.

### 2.4 Many-analysts literature

**Breznau et al. 2022 (PNAS 119(44), PMC9636921).** Reached. This is the most useful source in
the territory for the paper's *premise*, and it requires nothing.

> "Researchers must make analytical decisions so minute that they often do not even register
> as decisions. Instead, they go unnoticed as nondeliberate actions following ostensibly
> standard operating procedures." (Discussion, "Implications")

> "This reveals a universe of uncertainty that remains hidden when considering a single study
> in isolation."

The first quote is a direct assertion that consequential analytic variation is *not
recordable*, because it does not register to the actor as a decision in the first place — a
stronger claim than "researchers fail to report it". The paper's premise is well served. But
the conclusion drawn is epistemic humility, not declaration: nothing here requires that the
gap be stated. The authors do apply it to themselves — "we note that the conclusions of this
study were themselves derived from myriad seemingly minor (meta-)analytical decisions, just
like those we observed among our analysts" — which is an **L1/L2 self-declaration** binding on
no one else.

**Botvinik-Nezer et al. 2020 (Nature 582:84–88, PMC7771346).** Reached. The prescription runs
the other way: "The results emphasize the importance of validating and sharing complex
analysis workflows, and demonstrate the need for multiple analyses of the same data." More
record, not a statement of the record's limits. Searched `cannot be detected/recovered/
discerned/known`, `not apparent`, `invisibl`, `indistinguishab`, `should be declared/
disclosed/reported` — all nil. **L0.**

**Silberzahn et al. 2018** — **not reached**, see §3.

**Devezer et al. 2021 (R. Soc. Open Sci. 8:200805, PMC8101540).** Reached, ~90k chars.
Negative on all probes: `cannot be detected/recovered/discerned/known`, `not apparent`,
`invisibl`, `indistinguishab`, `should be declared/disclosed/reported` — all nil. No
requirement of the paper's kind.

### 2.5 Registered-report outcome studies

**Heirene et al. 2024, "Preregistration specificity and adherence" (Meta-Psychology 8,
doi 10.15626/mp.2021.2909).** Reached, 32pp., gold OA. Note the citation: the brief calls this
"Heirene et al." for undisclosed deviation rates; the Meta-Psychology version of record is
**2024**, from a 2021 preprint.

**The actual finding and locator**, which is what Rubin 2025 cites for measured undisclosed
deviations — p.21, Results, "Adherence" subsection:

> "We found 13 (65%) articles included at least one undeclared deviation (i.e., a score of 3).
> The number of undeclared deviations per study ranged from 0 to 8 (M = 2.25, SD = 2.34)."

Denominator matters and is easy to misreport: **20 articles**, not 53. 53 preregistrations met
eligibility; 20 had associated published articles or preprints available to score for
adherence. The abstract states it as "Thirteen (65%) of the 20 associated published articles or
preprints deviated from the protocol without declaring as much". Per-year counts (p.21): 3/3
(100%) in 2017, 4/6 (66.7%) in 2018, 4/8 (50%) in 2019, 2/3 (66.7%) in 2020. Only 4 articles
declared a deviation and gave a rationale.

**But the more important find in this paper, for the paper under audit, is its coding scheme.**
The authors needed a category for cases the record cannot settle, and they needed three of
them (p.11, Methods):

> "U = Unable to determine due to lack of detail reported in: [1] the preregistration (scored
> as UP) […] [2] the article (scored as UA) […] or [3] both (scored as UB)"

And they then report *which classes of methodological choice* fall into it (p.21):

> "UB scores, which indicate a lack of specificity in both the preregistration and article
> despite being relevant to the study, were common in relation to the procedures used to
> randomly allocate participants to conditions […] dealing with missing data, handling
> outliers, testing statistical assumptions, the software used to perform analyses, and
> possible constraints on publishing findings."

That is an **empirical enumeration of the class of deviations on which neither the
preregistration nor the article permits a judgement** — very nearly the content the paper's
condition demands be stated. It arrives as a research finding produced by external assessors,
required of nobody. It is the closest *content* match in my two territories.

**Scheel et al. 2021 (AMPPS 4(2), doi 10.1177/25152459211007467).** Reached, 13pp. Has a
"Limitations" section (p.10) — self-referential **L1** — and no requirement of the paper's
kind.

**Soderberg et al. 2021** — **not reached**, see §3.

### 2.6 Forensic metascience / integrity screening

**statcheck (Nuijten & Polanin 2020, Research Synthesis Methods 11:574–579,
doi 10.1002/jrsm.1408).** Reached via PMC. §3.2, titled "statcheck's accuracy and
limitations":

> "statcheck is specifically designed to recognize and check statistics reported in APA style
> in full text. This means that statcheck will not recognize statistics reported with
> deviations from APA style. Furthermore, statcheck will often not recognize statistics
> reported in tables, because statistics in tables are often not fully reported […]"

My brief flagged that a paper reporting its own blind spot is a real partial hit. **This is the
best example of one in either territory, and it is L3-shaped in content.** The consequence of
the quoted sentence is precisely that for an identifiable class of inputs, a clean statcheck
result is indistinguishable from a genuinely consistent paper. The tool's authors state which
non-compliances their screen cannot see.

What it is not: a *requirement*. It is one tool's authors documenting one tool. Nothing in the
statcheck literature obliges a screening arrangement to do this, and the paper's condition is
a normative requirement, not a report of existing practice. Graded `partial` for that reason.

**GRIM (Brown & Heathers 2017)** and **Carlisle (2017)** — largely **not reached**; see §3.
For Carlisle I have one sentence from the publisher-deposited abstract, marked
`verified=secondary` because I read it as DOI metadata and not in the article body:
"Fraud, unintentional error, correlation, stratified allocation and poor methodology might
have contributed to the excess of randomised, controlled trials with similar or dissimilar
means". This is an L2/L3-shaped admission that the screen does not discriminate fraud from
benign causes — but any stronger statement would sit in the body text, which I could not
reach, so the row should not be leaned on.

### 2.7 PROBE 3 — does any metascience source outside the Rubin–Lakens axis require it?

**NO.**

Nearest *requirement* is Cochrane RoB 2 / ROBINS-I, which oblige an assessor to record
record-insufficiency as a distinct judgement rather than resolve it silently.
RoB 2, p.4:

> "The 'no information' response should be used only when insufficient details are available
> to allow a different response, and when, in the absence of these details, it would be
> unreasonable to respond 'probably yes' or 'probably no.'"

Status: **mandatory within the instrument** (an assessor using RoB 2 must answer each
signalling question, and NI is the prescribed answer when the record is insufficient), but
**advisory as a norm** — no one is obliged to use RoB 2, and the instrument binds the *reader*
of the record, never its author. Level: **L2 pointing at L3**, held back by the three
reservations in §2.3 and decisively by RoB 2 p.8 (prose discussion of the algorithms, no section heading): "The algorithms include explicit mappings
for situations where there is no information to answer a signalling question, which do not
necessarily map to a negative assessment of the trial."

Nearest *statement* at L3, again not a requirement: statcheck §3.2, quoted in §2.6.

Nearest *content* match, again not a requirement: Heirene et al. 2024 p.21, the UB inventory,
quoted in §2.5.

---

## 3. Not reached, route tried, and why

| Source | Territory | Routes tried | Outcome |
|---|---|---|---|
| Raji & Buolamwini 2019, *Actionable Auditing* (AIES '19) | S4 | arXiv API full-text query `all:"Actionable Auditing"` — no matching record; no OA location identified | not reached |
| Metaxa et al. 2021, *Auditing Algorithms* (Found. Trends HCI) | S4 | arXiv API — not present; publisher not on allowlist and no OA location identified, so no request made | not reached |
| "Method Cards" (ML documentation artefact) | S4 | arXiv title query `ti:"Method Cards"` returned only arXiv:1904.06120, *Method Cards for Designing for Situational Impairment* — a different proposal in accessibility design | not reached; may not exist as briefed |
| Silberzahn et al. 2018, *Many Analysts, One Data Set* | S5 | Crossref bibliographic query (twice, different phrasings) returned only the corrigendum doi 10.1177/2515245918810511 and two Faculty Opinions records, never the article DOI; PMC phrase search nil. **I declined to guess the DOI.** | not reached |
| Soderberg et al. 2021, Nat. Hum. Behav. | S5 | DOI 10.1038/s41562-021-01142-4: Unpaywall (no OA location), Semantic Scholar (no OA PDF), PMC (no PMCID), Crossref TDM, DOI resolve (landing page only). `oa_status: closed` | not reached |
| Brown & Heathers 2017, GRIM test | S5 | DOI 10.1177/1948550616673876: Unpaywall (no OA location), Semantic Scholar 404, PMC (no PMCID), Crossref TDM, DOI resolve 403. PeerJ Preprints version: access to `peerj.com` requested and **granted**, but `peerj.com/preprints/2064.pdf` returned HTTP 403 with a bot-challenge page. I did not spoof a user agent | not reached; abstract only, not quoted in the ledger |
| Carlisle 2017, Anaesthesia 72(8) | S5 | DOI 10.1111/anae.13938: Unpaywall (no valid PDF), Semantic Scholar 403, PMC (no PMCID), Crossref TDM, DOI resolve 403 | body not reached; one abstract sentence, `verified=secondary` |
| Szollosi & Donkin 2021 | S5 | DOI 10.1177/1745691620966796 resolved via Crossref; no retrieval attempted within budget. Brief marked this "if reachable" | not reached |
| TOP 2.0 / TOP revision | S5 | Not on the allowlist (topfactor.org / cos.io); no request made. Only Nosek et al. 2015 verified | not reached |
| Cochrane RoB 2 full guidance document | S5 | Not attempted: `riskofbias.info` and `training.cochrane.org` not on the allowlist. The BMJ tool paper (reached) describes the response options and domains, but the detailed per-question elaborations live in the web appendix | not reached |
| SPRITE | S5 | Not attempted within budget | not reached |

Domains requested and granted during this sweep: `nvlpubs.nist.gov`, `aclanthology.org`,
`www.bmj.com`, `peerj.com`. Of these, `www.bmj.com` and `peerj.com` then returned bot
challenges (HTTP 403) rather than content; the grants were not the binding constraint.

---

## 4. Corrections to the paper arising from this territory

1. **Model cards have no "Limitations" section.** The string does not occur in
   arXiv:1810.03993. The section list is at p.3, Figure 1, and reads: Model Details;
   Intended Use (incl. *Out-of-scope use cases*); Factors; Metrics; Evaluation Data;
   Training Data; Quantitative Analyses; Ethical Considerations; Caveats and Recommendations.
   If the paper cites a model-card "Limitations" section, that is wrong; the correct
   references are §4.2 *Out-of-scope uses* (L1) and §4.9 *Caveats and Recommendations* (L2).

2. **"Nowhere in the ML transparency literature" needs qualifying at L2.** NIST AI RMF 1.0
   MEASURE 1.1 (PDF p.34 / report p.29) does require documenting what "will not — or cannot —
   be measured". If the paper asserts that no source in this literature requires any statement
   of what an evaluation could not cover, that assertion is false as stated. The defensible
   claim is narrower: no source requires a statement of which *departures from stated
   operation* would leave the *record* unchanged.

3. **The paper's second clause is not unprecedented as a grammatical move.** Three sources
   independently require "state that you cannot": Model Cards §4.8 ("If these cannot be
   determined, note that they were considered but remain unknown"); PRISMA 2020 items 24a/24b
   ("or state that the review was not registered" / "or state that a protocol was not
   prepared", both mandatory); SPIRIT 2013 E&E, Statistical methods preamble ("If certain
   aspects of the analysis plan cannot be prespecified […] then the planned approach […]
   should be outlined"). The novelty claim should be located in the *object* of the
   requirement, not its form.

4. **Costanza-Chock et al. citation year.** My brief dates the field scan 2022 (FAccT);
   the arXiv record I retrieved (2310.02521) is dated 2023/10/04, authors Costanza-Chock,
   Harvey, Raji, Czernuszenko, Buolamwini. If the paper cites a 2022 version, both may be
   correct (conference vs. arXiv), but the author list should be checked against whichever is
   cited.

5. **Heirene denominator.** The 65% undisclosed-deviation figure is 13 of **20** scored
   articles, not of the 53 preregistrations identified. Mean undeclared deviations per article
   2.25 (SD 2.34), range 0–8. Version of record is Meta-Psychology **2024**
   (doi 10.15626/mp.2021.2909), from a 2021 preprint.

6. **If the paper claims no arrangement anywhere states its own blind spot, that is too
   strong.** Two counter-instances, neither a requirement: statcheck §3.2 (Nuijten & Polanin
   2020) states which classes of input its screen will silently fail to check; GPT-4 Technical
   Report §2 enumerates the classes of fact the record does not contain. The paper's claim
   should be about the absence of a *requirement*, which this sweep supports, not the absence
   of the *practice*, which it does not.
