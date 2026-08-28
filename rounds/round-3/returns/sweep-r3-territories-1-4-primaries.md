# Sweep R3 — Territories 1 and 4: the two supplied primaries, and Mayo

Territory 1 (Rubin 2020, Lakens 2019) and territory 4 (Mayo on selection effects and
use-novelty). Bears on R1, R4, R7, and decisive probes (1) and (4).

## 0. Provenance note — the sources were NOT supplied

`PROMPT.md` and `README.md` both state that `sources/` was uploaded, containing Rubin 2020
and Lakens 2019 as PDF and as extracted text, pinned by `sources/SHA256SUMS.txt`. **No such
directory or file was present in this session's upload set.** The upload consisted of six
markdown files only (`PROMPT.md`, `README.md`, `PRE-COMMITMENT-R3.md`,
`BUILDER-DISCLOSURE.md`, `EXPECTATION-R3.md`, `draft-v3.md`). `round-2/` was likewise not
uploaded, though the round-2 disposition, its standing record and the round-2 criteria were
reachable in the project artifact store and were used for Part 1.

Both primaries were therefore retrieved live, by this auditor, in this session:

- **Rubin 2020** — resolved from `doi:10.20982/tqmp.16.4.p376`, gold OA, publisher PDF at
  `tqmp.org/RegularArticles/vol16-4/p376/p376.pdf`. 15 pages; PDF page *n* carries journal
  page 375 + *n*, confirmed against the running footer on every page, so locators below are
  journal pages.
- **Lakens 2019** — the published J-Stage version was unreachable (host blocked). The author
  preprint named in the prompt, `doi:10.31234/osf.io/jbh4w`, was retrieved from OSF via the
  API-listed file object (`osf.io/download/3h8pv/`). 8 pages. The stored filename is
  `The Value of Registered Reports for Psychological Science A Conceptual Analysis.pdf`,
  which is **not** the title of the paper; the document itself is titled *The Value of
  Preregistration for Psychological Science: A Conceptual Analysis*, by Daniël Lakens,
  Eindhoven University of Technology, and matches the abstract Unpaywall returns for that
  DOI. The filename is a mislabelled upload, not a different paper. Locators below are
  preprint pages; where Rubin gives the published pagination it is noted.

Consequence for the round: the quotations below are from this auditor's own retrieval, not
from a supplied file, and the ledger marks them `verified=yes` on that basis. Nothing in
the round turned on the missing `sources/`; the probes it was assembled to settle are
settled.

---

## 1. Rubin 2020 — what it concludes

**F1.1 — Rubin's organising distinction is between two kinds of transparency, not between
timing and severity.** The paper's whole argument runs on it (p. 376):

> "Historical transparency allows readers to identify differences between a researcher's
> current hypotheses, methods, and analyses and their planned hypotheses, methods, and
> analyses."

and, contrastively, contemporary transparency "allows readers to identify differences
between a researcher's current hypotheses, methods, and analyses and a range of other
potential hypotheses, methods, and analyses, regardless of whether or not those other
hypotheses, methods, and analyses were originally planned" (p. 376). Rubin then states
flatly: "Preregistration only provides historical transparency. It does not provide
contemporary transparency" (p. 377).

**F1.2 — Rubin separates the question of when a hypothesis was fixed from the question of
how severe the test is, explicitly, and in both directions** (p. 383):

> "knowing that a hypothesis is a priori or post hoc does not provide any direct
> information about the severity with which that hypothesis has been tested"

and, in the same paragraph, "preregistered a priori hypotheses can undergo less severe
tests than non-preregistered post hoc hypotheses" (p. 383), together with the heading claim
"Non-preregistered statistical analyses can be severe" (p. 383). The independence is
asserted in both directions: a priori status without severity, severity without a priori
status.

**F1.3 — Rubin uses that separation criterially, to reach a conclusion about credibility.**
The separation is not an aside; it is one of the seventeen reasons the article reviews, and
it feeds the summary judgment. Section conclusion (p. 383):

> "preregistration's historical transparency is not necessary to evaluate test severity.
> Contemporary transparency is sufficient to evaluate test severity."

Article conclusion (p. 385): "it is concluded that preregistration's historical
transparency does not facilitate judgments about the credibility of research findings when
contemporary transparency is available." The paper's title is a credibility question and
the answer is negative.

**F1.4 — Rubin proposes a positive replacement for the timing criterion, and states it in
his abstract.** Abstract, p. 376:

> "preregistration's historical transparency does not facilitate judgments about the
> credibility of research findings when researchers provide contemporary transparency in
> the form of (a) clear rationales for current hypotheses and analytical approaches, (b)
> public access to research data, materials, and code, and (c) demonstrations of the
> robustness of research conclusions to alternative interpretations and analytical
> approaches."

He closes with a policy recommendation built on it (p. 385): "in my view, the open science
movement should push more towards contemporary transparency and less towards historical
transparency."

**F1.5 — Rubin also detaches outcome-blindness of the adjudicator from timing**, which is
adjacent to the paper's conditions (i) and (ii) (p. 384): "preregistration is not necessary
to undertake results-blind peer review… Editors and peer reviewers can review the
Introduction, Method, and quality check sections of a nonpreregistered study without being
provided with access to the study's substantive results." He concludes "results-blind peer
review is not an essential feature of preregistration" (p. 384).

**F1.6 — Rubin locates contamination inside preregistration itself** (p. 382):
"Researchers' personal biases influence the design of preregistered tests, which influences
the type of results that are possible", and historical transparency reveals only "when
researchers have changed their initial, preregistered biases to a different set of biases."
This is the draft's own §4.2 example (a preregistration whose conditions were steered)
stated by Rubin two years earlier, with the same moral.

### Clause-by-clause comparison of Rubin's replacement with the draft's four conditions

| Draft condition | Rubin's contemporary transparency | Covered? |
|---|---|---|
| (i) outcome-blind selection | Nothing. Rubin's thesis is that historical transparency, the thing that tracks outcome-blindness of selection, is *not necessary*. His (a) asks for rationales, not for unsteered selection | **No — and denied** |
| (ii) transmission | Nothing. Rubin treats publication bias under a separate heading and answers it with results-blind review, not with protection of a returned verdict | **No** |
| (iii) severity, substantial and stated | (c) robustness demonstrations, and the express claim that contemporary transparency suffices "to evaluate test severity" (p. 383). Evaluability of severity, not a stated threshold; no ρ analogue | **Partly — the "stated"/evaluable half only** |
| (iv) graded inspectability | (b) public access to data, materials and code. No statement of the class of deviations the record would not reveal | **Partly — inspectability without δ** |

So Rubin's replacement covers about half of (iii) and half of (iv), covers neither (i) nor
(ii), and explicitly rejects the necessity of the thing (i) generalises. It is a **rival
account of the same problem that does not cover the four conditions' ground.**

---

## 2. Lakens 2019 — what it concludes

**F2.1 — Lakens states a positive criterion, in the abstract and three more times in the
body, and it is a publicity criterion about severity.** Abstract, p. 1:

> "Preregistration has the goal to allow others to transparently evaluate the capacity of a
> test to falsify a prediction, or the severity of a test."

Body, p. 2: "Preregistration has the goal to allow others to transparently evaluate the
capacity of a test to falsify a prediction." Body, p. 3: "The reason to write down an
analysis plan is not to merely prevent bias, but to transparently allow others to evaluate
the capacity of a test to falsify a prediction." Body, p. 5: "Preregistration itself does
not make a study better or worse compared to a non-preregistered study. Instead, it merely
allows researchers to transparently evaluate the severity of a test."

**F2.2 — the sentence at p. 3 is the draft's two-principle split, in one clause.** Lakens
separates *preventing bias* — which he says "it suffices to verbally agree upon the planned
analysis with collaborators as long as everyone will perfectly remember the agreed upon
analysis" (p. 3) — from *transparent evaluability by others*, and assigns the goal of
preregistration to the second. Non-contamination is the first; publicity is the second;
Lakens names both, distinguishes them, and says which one the safeguard is for.

**F2.3 — Lakens separates the two parameters, in terms, and states their independence and
their empirical correlation separately** (p. 5):

> "The severity of a test could in theory be unrelated to whether it is preregistered.
> However, in practice there will almost always be a correlation between the ability to
> transparently evaluate the severity of a test and preregistration"

and (p. 5): "in theory the severity with which a claim is tested is not necessarily
impacted by preregistration. Preregistration simply allows researchers to evaluate the
severity with which a claim is tested." The draft's §4.2 sentence — "Timing tracks (i)
imperfectly, and severity is a separate condition, which is why timing predicts severity
imperfectly" — is this finding.

**F2.4 — Lakens uses the separation criterially, as a burden-shifting rule** (p. 5): "If a
researcher believes preregistration would not increase the severity of their test, they
should be able to convincingly argue why the severity of the test of their prediction can be
transparently evaluated without a preregistration." That is the separation put to criterial
use: it tells a reader what to demand and of whom.

**F2.5 — the quotation the draft attributes to Lakens is accurate** (p. 6): "This once more
highlights how preregistration does not automatically increase the severity of a test."
Rubin quotes the same sentence at p. 227 of the published version (Rubin 2020, p. 383).

**F2.6 — Lakens concedes severity is in part subjective and reader-relative** (p. 5): "This
example illustrates how the severity of a test is in part based on a subjective evaluation",
and (p. 6) "There will rarely be unanimous agreement on whether these aspects lead to a
more or less severe test". This bears on the draft's §4.3 σ: Lakens, arguing from the same
error-statistical base, holds that the quantity the draft asks inquiries to *state* is one
on which competent readers will disagree.

### Clause-by-clause comparison of Lakens's criterion with the draft's four conditions

| Draft condition | Lakens's criterion | Covered? |
|---|---|---|
| (i) outcome-blind selection | Present as the *problem* (HARKing, optional stopping, selective reporting reduce severity) but not as a condition on the safeguard; bias-prevention is explicitly demoted from the goal (p. 3) | **No — demoted** |
| (ii) transmission | Registered Reports "prevents publication bias on the part of the journal" (p. 2), stated as a fact about the format, not as a condition | **Adjacent, not stated as a condition** |
| (iii) severity substantial and stated | This is the criterion. Severity is the quantity; transparent evaluability is the requirement. Explicitly asks researchers to "specify when they will conclude their prediction is not supported" (p. 4) | **Yes for the "stated" half; no threshold, no ρ** |
| (iv) graded inspectability | The preregistration "should give us all the information that allows future readers to evaluate the severity of the test… the theoretical and empirical basis for predictions, the experimental design, the materials, and the analysis code" (p. 4). No δ: no statement of what deviations the record would not reveal | **Partly — inspectability without δ** |

Lakens's criterion is (iii)-stated conjoined with (iv)-as-disclosure, and it is silent on
(i) as a condition and on (ii). It is a **rival account that does not cover the four
conditions' ground** — but it covers the specific ground the draft's §4.2 claims for the
publicity/severity relation.

---

## 3. Territory 4 — Mayo on selection effects and use-novelty

**Status.** Mayo 2018 was not supplied and is not open: Crossref resolves the monograph at
`doi:10.1017/9781107286184` (Cambridge University Press, 14 September 2018), full text
paywalled. `philsci-archive.pitt.edu` and `errorstatistics.com` are outside the sandbox
allowlist. Per the prompt, Mayo 2018 is treated as **unread**. What follows is Mayo's text
as transcribed, with page locators, inside the two primaries verified above. Every row is
marked in the ledger as a quotation-in-verified-source, not as primary.

**F3.1 — the side that occupies non-contamination.** Lakens's epigraph, attributed to Mayo
2018, p. 439 (Lakens 2019, p. 1):

> "The problem with cherry picking, hunting for significance, and a host of biasing
> selection effects… is they wreak havoc with a method's error probabilities. It becomes
> easy to arrive at findings that have not been severely tested."

And Mayo 2018, p. 222, as quoted by Lakens (2019, p. 4): "The ability to register how
hunting, optional stopping, and cherry picking alter their error-probing capacities is a
crucial part of a method's objectivity."

Read together: selection practices that steer toward the wanted result *are* what lower
severity, and registering their effect on error-probing capacity is part of objectivity.
That is the substance of the draft's non-contamination principle, and of the draft's claim
that contamination is "the quantity that contamination erodes" — with the erosion relation
already stated as internal to error probabilities.

**F3.2 — the side that attacks condition (i) as independent.** Mayo 2015, p. 61, as quoted
by Rubin (2020, p. 383):

> "what matters is not whether [hypothesis] H was deliberately constructed to accommodate
> data x, but how well the data, together with background information, rules out ways in
> which an inference to H can be in error"

And Mayo 1996, p. 295, as quoted by Rubin (2020, p. 383): "violating predesignation does not
necessarily conflict with NP [Neyman-Pearson] principles"; with Mayo 1996, p. 318, that
"considerations of the creative postdesignationist provide the groundwork for justifying a
break with overly narrow construals of NP methodology."

Read together: how a hypothesis came to be selected does not matter as such; what matters is
error-ruling-out. That is a direct attack on the draft's condition (i) as a condition
*independent of* (iii).

**F3.3 — the two sides are consistent in Mayo and jointly fatal to the draft's
architecture.** Mayo's position, on this evidence, is that selection effects matter *exactly
and only insofar as they alter error probabilities*. Predesignation is not the criterion
(F3.2); biasing selection is a defect (F3.1) *because* it wrecks error probabilities. So
Mayo holds both of the things R7's two branches treat as alternatives, and the conjunction
of them is worse for the draft than either alone: it says that (i) is neither original nor
independent — not original, because steering-lowers-severity is Mayo's; not independent,
because on Mayo's account the whole content of the selection requirement is its effect on
σ, which is condition (iii).

The draft has pre-conceded the fallback at §8.3 ("if it does, what remains to this paper is
the bridge from that principle to conditions (ii) and (iv)"), and §4.2 has already conceded
that the bridge is not a derivation but a second, borrowed principle. The residue is
therefore the conjunction alone.

---

## 4. Answers to the decisive probes in this territory

**Probe (1) — Does any source already separate outcome-blind selection from severity as two
independent dimensions and use the separation criterially? YES.** Two sources, both cited by
the draft. Lakens 2019, p. 5: "The severity of a test could in theory be unrelated to
whether it is preregistered", put to criterial use in the burden-shifting rule on the same
page. Rubin 2020, p. 383: "knowing that a hypothesis is a priori or post hoc does not
provide any direct information about the severity with which that hypothesis has been
tested", put to criterial use in the conclusion at p. 385. The dimension they separate from
severity is stated as *preregistration / a priori status* rather than as *outcome-blind
selection*; the generalisation from the former to the latter is Munafò et al. 2017 and Nosek
et al. 2018, and was struck as novelty 1 in round 2. The draft's novelty A is the
conjunction of two things each independently occupied.

**Probe (4) — Does either Rubin or Lakens propose a replacement criterion that covers the
ground the four conditions cover? NO — but both propose a replacement.** Rubin's is
contemporary transparency in three named components (p. 376, p. 385); Lakens's is transparent
evaluability by others of the test's severity (p. 1, p. 3, p. 5). Neither covers (i) — Rubin
denies its necessity, Lakens demotes it from the goal — and neither states (ii). Both cover
the "stated"/evaluable half of (iii) and the disclosure half of (iv). R4's STRIKE line is
therefore not met and its AMEND line is: each proposes a positive replacement that does not
cover the ground, so §3 and §8.1 must engage both by name as rival accounts and say what the
draft's account adds. R4's closing instruction applies: "Silence about a rival proposal is
not an option on either branch."
