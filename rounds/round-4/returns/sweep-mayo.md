# Sweep: Mayo (2018), *Statistical Inference as Severe Testing* (SIST) — territory report

Round 4 adversarial audit, Part 3 source verification. Territory: SIST at primary, plus Mayo
(2014/2015) "Learning from Error". Ledger: `ledger-mayo.csv` (58 rows, 57 verified=yes, 1 verified=no).

---

## 1. How the book was obtained (Step 1)

The audit requires the book independently of any builder-supplied extract. Two independent
live routes were established, and every load-bearing passage was checked on at least one of
them; most on both.

**Route A — author-posted CUP proofs (full continuous text).** Mayo links proof PDFs of SIST
from her own sites. Crawling errorstatistics.com (204 posts, 959,367 words of post text)
surfaced the PDF link inventory. The decisive file is

`https://phil-stat-wars.com/wp-content/uploads/2022/09/sist-uncorrected-proofs_title-itinerary-preface_ex1-6red.pdf`

reached via a 302 from `philstatwars.files.wordpress.com` — **440 pages, 201,348 words**, i.e.
substantially the whole book (published word count ~193,000). Critically, each page carries the
CUP typesetter's running header, e.g.

`C:/ITOOLS/WMS/CUP-NEW/14075547/WORKINGFOLDER/MAYOS/9781107054134C08.3D 236 [219–238] 28.7.2018`

so **every page bears its printed folio**, and PDF page = printed page. This gives page-accurate
citation from a continuous full text rather than snippets. Caveat stated plainly: these are
*uncorrected* proofs. Where wording matters I cross-checked the published edition (Route B).
Proof text also carries OCR artefacts (ligature spacing: `signi ficance`, `e ffects`; occasional
letter-spacing collapse: `isn'tg u i l t yo f`). Quotes in the ledger reproduce the proof text as
extracted; artefacts are flagged in the locator field.

Also obtained: `sist-excursion-4-tour-iii.pdf` (29pp), `ex4-ti.pdf` (19pp),
`ex4-tii_marked-proofs-sect-4.4.pdf`, `farewell_keepsake-proofs.pdf`, `sist-souvenir-g.pdf`
(a Cambridge Core page image of pp. 106–107), `souvenirs-mayo-sist_red.pdf` (58pp, all Souvenirs),
`abstracts-and-keywords-sist-1.pdf`.

**Route B — Google Books search-inside, published edition.** `books.google.com` issues an
unconditional 302 geo-redirect to `books.google.com.mx` (network access granted). Volume
`2LBoDwAAQBAJ` is in snippet view and returns `number_of_results` plus
`{page_number, snippet_text}` for exact-phrase queries. This is the **published** pagination and
was used to confirm folios and wording independently of the proofs. 30+ phrase queries run.

**Route C — errorstatistics.com post text.** Mayo posted Souvenir P in full, in HTML, in
"(Full) Excerpt of Excursion 4 Tour I: The Myth of 'The Myth of Objectivity'"
(errorstatistics.com/2019/01/25/…, 8,231 words). Used to read Souvenir P continuously.

**Routes that failed.** Google Books API (`googleapis.com/books/v1`) — HTTP 429, daily quota
exhausted for the shared project, all session. archive.org — no scanned copy of SIST found
(`advancedsearch.php` on `title:(severe testing) AND creator:(Mayo)` returned zero docs);
`ia-petabox.archive.org` scrape endpoint granted but moot. cambridge.org/core book page for SIST —
HTTP 500 on the volume landing page. No shadow libraries were used or consulted.

---

## 2. Step 2 — the four spine passages, verbatim, with pages

All four page references in the paper are **correct**. Every phrase the paper quotes is present
and verbatim. Details, including two things the paper gets right that look like errors, and two
that are genuinely off:

### (a) Souvenir P, pp. 236–7 — confirmed, title confirmed

Souvenir P is titled **"Souvenir P: Transparency and Informativeness"** and begins on p. 236,
running onto p. 237. Independently confirmed by the Souvenirs list at p. 445 (Google Books,
p. 445): "Souvenir P: Transparency and Informativeness p. 236 … Souvenir S: Preregistration and
Error Probabilities p. 286".

Verbatim, in order (proofs p. 236–7; all but the first also confirmed in the published edition
via Google Books p. 237):

- p. 236, opening: "There are those who would replace objectivity with the fashionable term
  'transparency.'"
- pp. 236–7: "Being transparent about what was done and how one got / from the raw data to the
  statistical inferences certainly promotes objectivity, provided I can use that information to
  critically appraise the inference."
- p. 237: "For example, being told about stopping rules, cherry picking, altered endpoints, and
  changed variables is useful in auditing your error probabilities."
- p. 237: "If your account doesn't use error probabilities, however, it's unclear how to use
  reports of what would alter error probabilities."
- p. 237: "You can't make your inference objective merely announcing your choices and your
  reasons; there needs to be a system in place to critically evaluate that information."
- p. 237: "It should not be assumed the scientist is automatically to be trusted."
- p. 237: "Leading experts might arrive at rival statistical inferences, each being transparent as
  to their choices of a host of priors and models. What then? It's likely to descend into a battle
  of the experts."
- p. 237: "On the other hand, if well-understood techniques are provided for critical appraisal of
  the elements of the statistical inference, then transparency could have real force."

**On the "merely announcing" wording the audit flagged.** The paper renders it "you can't make
your inference objective merely announcing your choices…". That is **exactly what the book says**.
The missing "by" is Mayo's, not the paper's — the printed sentence reads "merely announcing", with
no "by", on both routes (proofs p. 237; Google Books p. 237 snippet). No elision, no dropped word
introduced by the paper. This is not a defect in the paper.

**On the ellipsis in "if your account doesn't use error probabilities … it's unclear how".** The
paper's ellipsis replaces the single word-pair ", however,". Faithful elision; nothing is
suppressed.

### (b) p. 49 — confirmed

Proofs p. 49; Google Books p. 49: "In one sense, all test specifications are determined by a
researcher's intentions; that doesn't make them private or invisible to us. They're visible to
accounts with antennae to pick up on them!"

**Not noted by the paper:** the "antennae" figure recurs at **p. 270**, in a form more damaging to
the paper's thesis: "Error probabilities and severity are altered, but if your account has no
antennae to pick up on them, then, to you, there's no effect."

### (c) p. 222 — confirmed

Proofs p. 222; Google Books p. 222: "The ability to register how hunting, optional stopping, and
cherry picking alter their error-probing capacities is a crucial part of a method's objectivity."

### (d) p. 439 — confirmed, with one material omission in the paper

Proofs p. 439 (Excursion 6 Tour II); each sentence separately confirmed in Google Books at p. 439.
The passage in full sequence:

> "…and error probability control is necessary (though not sufficient) for severe testing. The
> problem with cherry picking, hunting for significance, and a host of biasing selection effects —
> the main source of handwringing behind the statistics crisis in science — is they wreak havoc
> with a method's error probabilities. **It becomes easy to arrive at findings that have not been
> severely tested.** Ask yourself: what bothers you when cherry pickers selectively report
> favorable findings, and then claim to have good evidence of an effect? You're not concerned that
> making a habit out of this would yield poor long-run performance. What bothers you, and rightly
> so, is they haven't done a good job in ruling out spurious findings in the case at hand."

Two points.

1. The sentence before "wreak havoc" is indeed the "error probability control is necessary (though
   not sufficient) for severe testing" sentence — correct as the paper has it, though it is the
   tail of a longer sentence beginning "To regard the sampling distribution irrelevant is to render
   error probabilities irrelevant, and…".
2. **The paper's "sentences after" skip one.** Between "wreak havoc with a method's error
   probabilities." and "Ask yourself:" stands "It becomes easy to arrive at findings that have not
   been severely tested." This is not a trivial omission: it is the sentence in which Mayo states
   the *verdict* consequence — the deficiency is registered as a finding not severely tested —
   which is precisely the rival answer the audit's Step 4 hypothesis is about.

---

## 3. Step 3 — Souvenir P read in full, in context

Read continuously on Route C (Mayo's own full HTML posting of Excursion 4 Tour I) and Route A
(proofs pp. 236–7).

**What it argues for and against.** Souvenir P is, on its face and from its first line, a warning
against transparency being taken as a *substitute* for objectivity. It opens: "There are those who
would replace objectivity with the fashionable term 'transparency.'" It then concedes transparency
a conditional and *limited* role — "certainly promotes objectivity, **provided I can use that
information to critically appraise the inference**" — and spends the rest of its length arguing
that disclosure without an appraising apparatus is idle: rival experts "each being transparent"
descend into "a battle of the experts"; "Salesmanship, popularity, and persuasiveness are already
too much a part of what passes for knowledge." The positive conclusion is conditional on the
*appraisal side*: "if well-understood techniques are provided for critical appraisal of the
elements of the statistical inference, then transparency could have real force."

**Whose obligation is "there needs to be a system in place"?** The passage settles this against
reading it as a further obligation on the discloser. Three things settle it:

1. The proviso is first-personal from the *appraiser's* side: "provided **I** can use that
   information to critically appraise the inference."
2. The immediately preceding sentence makes the condition a property of the appraising *account*:
   "If **your account** doesn't use error probabilities, however, it's unclear how to use reports
   of what would alter error probabilities." The deficiency is located in the framework that
   receives the report, not in the report.
3. The same thought is put as a property of methodological equipment elsewhere in exactly the same
   words: p. 49 "They're visible to accounts with **antennae to pick up on them**!"; p. 270 "if
   your account has **no antennae to pick up on them**, then, to you, there's no effect";
   p. 106 (Souvenir G) "your statistical method **should pick up on them**"; p. 439 "**The critical
   reader** of a registered report, post-data, looks at the probability that one or another
   hypothesis, stopping point, choice of grouping variables, and so on, could have led to a false
   positive — in effect, she looks at the sampling distribution even without a formal error
   probability computation."

The one countervailing item, and it should be recorded: on the same page, immediately before
Souvenir P, Mayo does impose something on the claimant — "the knower or group of knowers must be
able to respond to skeptical challenges such as: you're overlooking flaws, you haven't taken
precautions to block errors and so on. **They must display the ability to put to rest reasonable
skeptical challenges.**" (p. 236). And p. 89: "The onus is on interpreters of data to show how they
are countering the charge of a poorly run test." These are obligations to *withstand* appraisal,
not to *announce the limits of one's own record*.

**The closing movement.** Souvenir P does not end on transparency at all. It ends: "One last thing.
Viewing statistical inference as severe testing doesn't mean our sole goal is severity. … We are
after the dual aims of severity and informativeness," then Popperian high-content claims, Fisher
on making theories elaborate, and the mutual reinforcement of stringency and informativeness.
That is what the Souvenir's title ("Transparency **and Informativeness**") is pairing.

**Verdict on the paper's use.** Using Souvenir P as authority for *an additional disclosure
requirement* runs **against its grain**. Souvenir P's argument is that disclosure is not
sufficient and that what is missing is an appraising system with error probabilities; it is not
that disclosure is incomplete and needs a further clause. The paper's fourth condition is a
requirement on the discloser; Souvenir P's remedy is a requirement on the appraiser's method.

---

## 4. Step 4 — auditing, and the Step 4 hypothesis

### What "auditing" is

- p. 236: "Warranting purported severity claims is the task of auditing."
- p. 94: "I will call an audit of a P-value, a check of any of these concerns, generally in order,
  depending on the inference." (The "concerns" are her three numbered fallacies of rejection:
  spurious nominal significance from biasing selection effects or violated model assumptions; an
  isolated effect; magnitude error or unwarranted substantive interpretation.) *This is the phrase
  the audit brief called "P-value audit"; the book's wording is "an audit of a P-value".*
- p. 234: "A statistical inference **fails an audit** if either the statistical assumptions aren't
  adequately met, or the error probabilities are invalidated by biasing selection effects."
- p. 269 (Section 4.6, Excursion 4 Tour III): biasing selection effects "must be taken account of
  in auditing a result, which includes checking for (i) selection effects, (ii) violations of model
  assumptions, and (iii) obstacles to any move from statistical to substantive causal or other
  theoretical claims."
- p. 204: "Also important is showing the test passes an audit (it isn't guilty of selection biases,
  or violations of statistical model assumptions)."

### HYPOTHESIS: Mayo already has an answer — SUPPORTED, and more strongly than stated

The hypothesis was that where error probabilities cannot be computed or audited, Mayo's verdict is
that the claim has not been severely tested and one should say so, the deficiency charged to the
account rather than discharged by a disclosure requirement. Every element of this is in the text,
and one element is stated as a formal *rule*.

**(i) The class of cases is formally defined and named — including the uncomputable case.**
p. 92, Section 2.4, her canonical definition (confirmed in the published edition, Google Books
p. 92):

> "Biasing Selection Effects: when data or hypotheses are selected or generated (or a test
> criterion is specified), in such a way that the minimal severity requirement is violated,
> seriously altered, or **incapable of being assessed**."

Restated at p. 269: "…violated, altered (**without the alteration being mentioned**), or **unable
to be assessed** (Section 2.4)." The third disjunct is exactly the space the paper's fourth
condition occupies, and Mayo has a term of art for it.

**(ii) The verdict rule for the uncomputable case is stated twice, explicitly.**
p. 201 (Excursion 3 Tour III; published edition confirmed at p. 201):

> "Should the severity for μ > μ0 be low or undefined? You are free to choose either. The severe
> tester says SEV(μ > μ0) is low. … But if it cannot be computed, it's also awful, since **the onus
> on the researcher** is to satisfy the minimal requirement for evidence. I'll follow her: If we
> cannot compute the severity even approximately (which is all we care about), **I'll say it's low,
> along with an explanation as to why: It's low because we don't have a clue how to compute it!**"

and p. 280 (Excursion 4), flatly:

> "**It's the onus of the researcher to demonstrate the validity of her inference. Inability to
> compute error probabilities, even approximately, entails low severity in our system.**"

Note the structure of the p. 201 rule: the verdict is *low severity*, and it is to be issued
**"along with an explanation as to why"** — i.e. a statement that the appraisal could not be
performed, and why. That is a structural analogue of the fourth condition's own fallback clause
("or, where that class cannot be enumerated, state that it cannot, and why"), arrived at from the
appraiser's side rather than the discloser's.

**(iii) "Say so" is a standing reporting convention, not an ad hoc remark.**
p. 94: "**Until audits are passed, the relevant statistical inference is to be reported as
'unaudited.'**" (published edition confirmed at p. 94). p. 275: "it's important to have an alert
that the unaudited P-value is invalid or questionable."

**(iv) The deficiency is charged to the account/method.**
p. 270: "So let me raise an 'either or' question: Either your methodology picks up on influences on
error probing capacities of methods or it does not. … If you care, but your method fails to reflect
that concern, **then a supplement is in order**." p. 439: "If you're in the market for a method
that directly registers flexibilities, p-hacking, outcome-switching and all the rest, then you
want one that picks up on a method's error probing capacities." And the verdict form: p. 439 "It's
essential to be able to say that, a claim is plausible but horribly tested by these data."

**Does she require anyone to announce that appraisal is unavailable?** Yes — but the addressee is
the reporter of the inference, not specifically the designer of a safeguard, and the content is
"unaudited" / "severity is low because we cannot compute it", not "here is the class of deviations
my record would not reveal". So: a rival answer, clearly; not the fourth condition.

**One passage where Mayo does impose a disclosure requirement on authors.** p. 270, on Simmons,
Nelson and Simonsohn's first requirement ("Authors must decide the rule for terminating data
collection before data collection begins and report this rule in the article"):

> "**I'd relax it a little, requiring they report how their stopping plan alters the relevant error
> probability.**"

This is a requirement on the disclosing party to state the *effect of a design choice on the
method's error-probing capacity*. It is the nearest thing in SIST to the paper's condition in
*form* (an obligation on the party, about what the method's error properties are), while differing
in *content* (it is about a stated plan's effect on error probabilities, not about which deviations
would leave the record unchanged).

---

## 5. Step 5 — everything SIST says about preregistration and registered reports

Full-text counts across the 440-page proofs: `preregistration` 12 occurrences on 9 pages
(3, 91, 106, 107, 286, 320, 377, 439, 441); `preregistered` 5 (95, 98, 127, 270, 320);
`registered report` 4 on 3 pages (106, 320, 439). Verbatim, the load-bearing ones:

**Souvenir G: The Current State of Play in Psychology, p. 106** (also read as a Cambridge Core page
image of pp. 106–107 via `sist-souvenir-g.pdf`):

> "The widespread growth of preregistered studies is all to the good; it's too early to see if
> better science will result. … I say it makes no sense to favor preregistration and also deny the
> relevance to evidence of optional stopping and outcomes other than the one observed. That your
> appraisal of the evidence is altered when you actually see the history supplied by the registered
> report is equivalent to worrying about biasing selection effects when they're not written down;
> **your statistical method should pick up on them.**"

**p. 107, Souvenir G continuation** (published edition confirmed at p. 107) — the most
condition-like sentence in the book:

> "The papers are provisionally accepted before the results are in. **To the severe tester, that
> requires the author to explain how she will pinpoint blame for negative results. I see nothing in
> preregistration, in and of itself, to require that.**"

Structurally this is the paper's move: identify something a party offering an arrangement must
state, and observe that the framework does not require it. The content differs (pinpointing blame
for negative results, not enumerating record-invisible deviations), but a reviewer will see the
family resemblance, and it is in Mayo, in a Souvenir, at p. 107.

**Souvenir S: Preregistration and Error Probabilities, p. 286:**

> "'One of the best-publicized approaches to boosting reproducibility is preregistration … to
> prevent cherry picking statistically significant results' (Baker 2016, p. 454). It shouldn't be
> described as too onerous to carry out. Selection effects alter the outcomes in the sample space,
> showing up in altered error probabilities. **If the sample space (and so error probabilities) is
> deemed irrelevant post-data, the direct rationale for preregistration goes missing.** Worse, in
> the interest of promoting a methodology that downplays error probabilities, researchers who most
> deserve lambasting are thrown a handy line of defense."

and, closing Souvenir S: "no fair critic of error statistics should proclaim error control is all
about hidden intentions that a researcher can't be held responsible for. They should be."

**p. 320:** "Preregistered reports are promoted to advance replication by blocking selective
reporting. Thus there is a tension between preregistration and probabilist accounts that downplay
error probabilities, that declare them only relevant for long runs, or tantamount to considering
hidden intentions."

**p. 439, the passage the paper cites, in full:**

> "There is a tension between popular calls for preregistration — arguably, one of the most
> promising ways to boost replication — and accounts that downplay error probabilities (Souvenir G,
> Section 4.6). **The critical reader of a registered report, post-data, looks at the probability
> that one or another hypothesis, stopping point, choice of grouping variables, and so on, could
> have led to a false positive — in effect, she looks at the sampling distribution even without a
> formal error probability computation.**"

The continuation assigns the work to the *reader*, not to the report — a second, independent
confirmation of the Step 3 finding.

Also: p. 3 lists "preregistration of experiments, transparency about data collection" among
"proposed methodological reforms — many are generally welcome"; p. 91 "Preregistration of the
detailed protocol is supposed to cure this"; p. 95 "If you obtained your apparently impressive
result by violating Fisherian strictures, preregistered tests will give you a much deserved hard
time when it comes to replication"; p. 127 the Oliver Lodge "'preregistered' in advance" joke;
p. 270 "Paradox of Replication"; p. 377 "If you're planning, you're prespecifying, perhaps,
nowadays, by explicit preregistration"; p. 441 the replication-paradox recap.

Souvenir G's location is p. 106 (Excursion 2), notwithstanding that p. 439 cross-references it as
"(Souvenir G, Section 4.6)".

**Nowhere in any of this does Mayo require a registered report, or preregistration, to state which
departures from the registered plan would leave the registration record looking the same.**

---

## 6. Step 6 — occupancy sweep, and the reach of the sweep

**Reach, stated honestly.** My sweep is **wider than the author's**, in both phrase list and
method. The author searched eight phrases. I searched 55+ patterns as regular expressions over a
**continuous 201,348-word full text** of the whole book (Route A), so hits and — importantly —
*absences* are real absences from the book's text, not gaps in a snippet index. Cross-checks in the
published edition used Google Books exact-phrase search-inside, which is a snippet index and
therefore *not* reliable for negative results: three phrases I had verified in the proofs
("Inability to compute error probabilities", "report how their stopping plan alters the relevant
error probability", "unable to be assessed") returned zero results on Google Books, which reflects
gaps in Google's phrase index (line-break hyphenation), not absence from the book. Negative results
below are from Route A, the full text.

The one limitation to declare: Route A is the *uncorrected proofs*. A phrase absent from the proofs
but introduced in final copy-editing would be invisible to my negative sweep. Nothing I found
suggests such a change, and every positive I cross-checked matched the published edition.

### Zero occurrences in the full text (the fourth condition's own vocabulary)

`cannot be detected` · `not detectable` · `would leave no` · `no trace` · `unable to tell` ·
`cannot tell whether` · `we can't tell` · `conceal*` · `not reported` · `taken on trust` ·
`opaque` · `unauditable` · `cannot audit` · `can't audit` · `no way to tell` ·
`would look the same` · `would not show` · `fail to register` · `report all` · `must report` ·
`not severely tested`

### Occurrences, and what they turn out to be

| term | count | pages | what it is |
|---|---|---|---|
| `auditing` / `audit` | 103 / 134 | 89 / 105 pp. | the book's central apparatus; see §4 |
| `undetect*` | 1 | 119 | the 1919 eclipse light deflection, not records |
| `invisible` | 2 | 49, 119 | p. 49 antennae; p. 119 eclipse glare |
| `disclos*` | **1** | 268 | "nor did he disclose the searching expedition had been conducted" (Dr. Hack) |
| `transparen*` | 8 | 3, 216, 236, 237, 415 | concentrated in Souvenir P |
| `cannot be computed` | 1 | **201** | the verdict rule (§4) |
| `can't compute` | 1 | 156 | — |
| `don't have a clue` | 1 | **201** | the verdict rule (§4) |
| `unable to be assessed` | 1 | **269** | Section 2.4 restatement |
| `without the alteration being mentioned` | 1 | **269** | third disjunct of biasing selection effects |
| `unaudited` | 2 | **94, 275** | the reporting convention (§4) |
| `onus` | 8 | 31, 89, **106, 201, 280**, 396, 411, 443 | burden-assignment; §4 |
| `burden` | 1 | 270 | — |
| `horribly tested` | 1 | **439** | — |
| `poorly tested` | 14 | 12 pp. | the standing verdict vocabulary |
| `should report` | 1 | 442 | section heading "Inference Should Report Effect Sizes" — effect sizes, not disclosure |
| `what was done` | 1 | 236 | Souvenir P |
| `questionable research practices` | 7 | 20, 28, 78, 235, 267, 283, 436 | — |
| `intentions` | 14 | 11 pp. | the stopping-rule/LP debate |
| `stopping rule` | 45 | 15 pp. | — |
| `biasing selection effects` | 22 | 21 pp. | — |
| `indistinguishable` | 1 | 288 | randomization, not records |
| `hidden` | 10 | 10 pp. | mostly "hidden intentions" (LP debate) |
| `trust` | 15 | 11 pp. | incl. p. 237 "automatically to be trusted" |
| `registered report` | 4 | 106, 320, 439 | §5 |
| `preregistration` | 12 | 9 pp. | §5 |

**Conclusion of the sweep.** SIST contains no statement of the fourth condition, and no phrase in
the record-invisibility register at all. What it contains instead is a fully developed alternative:
a named category for the case where severity is "incapable of being assessed", a verdict rule for
that case, a reporting label ("unaudited") for inferences that have not passed audit, and the
burden placed on the researcher's account.

---

## 7. Step 7 — Mayo, "Learning from Error: How Experiment Gets a Life (of its Own)"

**Not verified at primary. verified=no; quoted_passage empty.**

The sentence the paper quotes via Rubin (2020, 385) — "what matters is not whether [hypothesis] H
was deliberately constructed to accommodate data x, but how well the data, together with background
information, rules out ways in which an inference to H can be in error" — **I could not read at
source.** I will not reconstruct it.

What I did establish at primary:
- The chapter exists and is **Chapter 3** of *Error and Uncertainty in Scientific Practice*
  (Boumans, Hon & Petersen, eds.), sole author Deborah G. Mayo. Cambridge Core landing page
  retrieved live; page title "Learning from Error: How Experiment Gets a Life (of its Own)
  (Chapter 3) — Error and Uncertainty in Scientific Practice"; book ISBN **9781781440421**
  (Pickering & Chatto), distributed via Cambridge Core. Abstract retrieved (opens "'Experiment
  Lives a Life of its Own!'"); body paywalled.
- OpenAlex work `W3172300723`: `first_page` **57**, `last_page` **78**, `publication_date`
  **2014-12-01**, no DOI, no open-access location. So p. 61 falls inside the chapter — consistent
  with Rubin's locator — and the imprint year in the metadata is **2014**, not 2015. The paper
  (following Rubin) dates it 2015. I flag this as *unresolved*, not as an error: reissues and
  imprint dates differ, and I did not see a title page.

Routes tried and their outcomes: Google Books — volume not indexed (ISBN 9781781440421 → 404);
Crossref — no record of the chapter or the volume; Cambridge Core — abstract only; OpenAlex —
metadata only, no OA copy; `www.phil.vt.edu` (Mayo's faculty page, network access granted) —
host unreachable, connection failed on both http and https; errorstatistics.com corpus — no copy
of this chapter and no occurrence of "gets a life" in 204 posts. No shadow libraries used.

**Variant wording found elsewhere, at primary.** SIST p. 92 contains the closest counterpart, and
it is not the same sentence: "**What matters is not novelty, in any of the senses, but severity in
the error statistical sense.**" (published edition confirmed, Google Books p. 92). None of
"deliberately constructed to accommodate", "rules out ways in which", "together with background
information", or "what matters is not whether" occurs anywhere in the 201,348-word SIST full text.
So the Rubin-quoted sentence is not a paraphrase of anything in SIST; if it is Mayo's, it is
peculiar to the chapter.

---

## 8. PROBE 1

**(i) Does Mayo state the fourth condition itself — a requirement that an arrangement state what
its record would not reveal? NO.**

Nothing in the SIST text I reached states it, and the vocabulary in which it would have to be
stated is absent from the book (§6: zero occurrences of "cannot be detected", "not detectable",
"would leave no", "no trace", "unable to tell", "cannot tell whether", "would look the same",
"would not show"). The nearest approach is a requirement on the *appraiser's* side, p. 237:
"there needs to be a system in place to critically evaluate that information" — which, read in its
context (§3), is a demand on the receiving account's equipment, not on the discloser's statement.
The nearest approach on the *discloser's* side is p. 270, "I'd relax it a little, requiring they
report how their stopping plan alters the relevant error probability" — a requirement to state a
design choice's effect on error probabilities, not to state which deviations the record would not
reveal.

**(ii) Does Mayo state a rival answer to the problem the condition addresses? YES — and she states
it as a rule, twice, with the burden explicitly assigned.**

Nearest source, SIST p. 280:

> "It's the onus of the researcher to demonstrate the validity of her inference. Inability to
> compute error probabilities, even approximately, entails low severity in our system."

and SIST p. 201:

> "But if it cannot be computed, it's also awful, since the onus on the researcher is to satisfy
> the minimal requirement for evidence. I'll follow her: If we cannot compute the severity even
> approximately (which is all we care about), I'll say it's low, along with an explanation as to
> why: It's low because we don't have a clue how to compute it!"

with the supporting apparatus: the case is a named category (p. 92, "incapable of being assessed");
the verdict has a reporting label (p. 94, "Until audits are passed, the relevant statistical
inference is to be reported as 'unaudited.'"); the verdict form is stated for the reader (p. 439,
"a claim is plausible but horribly tested by these data"); and the remedy is charged to the method
(p. 270, "If you care, but your method fails to reflect that concern, then a supplement is in
order").

**On the exact wording of the inner quotation the main session flagged.** Rubin renders it "low
because we don't have a clue how to compute it!" (Mayo 2018, p. 201). Mayo's printed sentence
reads "**It's low because we don't have a clue how to compute it!**" — "It's low because" is
Mayo's, and **the exclamation mark is Mayo's**. Confirmed on both routes (proofs p. 201; published
edition, Google Books p. 201: "clue how to compute it ! A probabilist, working with a single
'probability pie' as it were, …"). Rubin's second locator, SIST p. 280, is also correct: it carries
the same rule in declarative form. Neither p. 201 nor p. 280 appears in the audited paper.
