# Sweep: citation audit of the paper's reference list (Round 4, Part 3)

Criterion: S9 (citation standard adequate for submission), with S4/S5 where a source
occupies the fourth condition.

Ledger: `ledger-citations.csv` (47 rows, 45 verified=yes, 2 verified=no).

## Method

Bibliographic facts were taken from Crossref (`api.crossref.org/works/...` and
`query.bibliographic` search), from the J-STAGE search API for the Japanese title, and from
Semantic Scholar for open-access locations. Quotations were then read in a retrieved full
text: publisher version of record where reachable, author postprint or archived publisher
page otherwise. Every route is named in the ledger locator. Software Heritage identifiers
were resolved against the public API. No shadow library was used.

## Item-by-item

### Gelman & Loken (2014), American Scientist 102: 460-465

Exists. Crossref: *American Scientist*, vol. 102, issue 6, first page 460, 2014, doi
10.1511/2014.111.460. Pagination confirmed from the author-posted offprint (Wayback capture
2024-04-09 of `stat.columbia.edu/~gelman/research/published/ForkingPaths.pdf`), whose page
footers read 460, 461, 462, 463, 464, 465 - so 460-465 is right.

**"Invisible multiplicity" is Gelman and Loken's own phrase, not Wagenmakers'.** Printed
p. 463, under the heading "Data Processing and Data Analysis":

> "We have considered several prominent research papers in which statistical significance was
> attained via a sort of invisible multiplicity: data-dependent analysis choices that did not
> appear to be degrees of freedom because the researchers analyze only one data set at a time."

The suspicion was misplaced. The phrase does not appear in Rubin (2020) TQMP at all; it
appears in Rubin (2024) JOTE p. 13, correctly attributed: "the forking paths problem resolves
to a case of multiple testing in which the 'invisible multiplicity' is only apparent in a long
run of repeated sampling (Gelman & Loken, 2014, p. 460)."

One small point: Rubin cites p. 460 (the article's first page); the phrase is on p. 463. If the
paper cites the phrase via Rubin, either locator will be defensible, but a direct citation to
Gelman & Loken p. 463 is cleaner and now available.

### Rubin (2025), Synthese 206, art. 111

All four bibliographic elements verified. Crossref: *Synthese*, volume 206, issue 3,
article-number 111, published 2025-08-21, doi 10.1007/s11229-025-05191-4, title
"Preregistration does not improve the transparent evaluation of severity in Popper's
philosophy of science or when deviations are allowed". The publisher PDF running head reads
"Synthese (2025) 206:111".

Quotation 1 (abstract, p. 1; restated p. 2): "sample-based validity-enhancing deviations cause
an unknown inflation of the test procedure's Type I error rate and, consequently, an unknown
reduction in its capability to license inferences severely".

Quotation 2 (p. 17 of 25): "the only conclusion we can draw is that Mayoian severity is 'low
because we don't have a clue how to compute it!' (Mayo, 2018, p. 201; see also Mayo, 1996,
p. 313; Mayo, 2018, p. 280)". **Note for the paper: the inner quoted words are Mayo's, quoted
by Rubin.** If the paper writes "Rubin observes that ... 'low because we don't have a clue how
to compute it!'" without flagging the nesting, that is a mild misattribution; Rubin himself
attributes it.

Deviation-prevalence figures, all p. 19 of 25, verbatim:

> "in psychology, the percentage of studies that include at least one deviation (disclosed or
> undisclosed) ranges from 59% (Cheng, 2022; N=98 studies) to 93% (Claesen et al., 2021; N=27
> studies). In neuroscience, the estimate is 84% (Clayson et al., 2025; N=92 articles); in
> exercise oncology trials, it is 87% (Singh et al., 2021; N=31); and in gambling studies it is
> 65% (Heirene et al., 2024; N=20, undisclosed deviations only)."

and

> "a meta-analysis of articles that looked at 1,113 (mainly) clinical trials found 41%-75% of
> studies with at least one outcome discrepancy (TARG Meta-Research Group and Collaborators,
> 2023). On average, across these five fields, around three-quarters of preregistered studies
> included at least one deviation"

**Primary studies Rubin cites for these figures:** Cheng (2022); Claesen, Gomes, Tuerlinckx &
Vanpaemel (2021); Clayson et al. (2025); Singh, Fairman, Christensen, Bolam, Twomey, Nunan &
Lahart (2021), a medRxiv cross-sectional study of outcome reporting bias in exercise oncology
trials; Heirene, LaPlante, Louderback, Keen, Bakker, Serafimovska & Gainsbury (2024),
*Meta-Psychology* 8; and TARG Meta-Research Group and Collaborators (2023).

**One characterisation to tighten.** "Range 59% to 93%" is Rubin's *psychology-specific* range,
not the range across the five fields (the other field estimates - 84%, 87%, 65%, 41-75% - all
fall inside it, so the number is not wrong, but the attribution of the range to "five fields"
is). And "five fields" is Rubin's own count: psychology, neuroscience, exercise oncology,
gambling, clinical trials. "Oncology trials and gambling research" is accurate.

### Rubin & Donkin (2024), Philosophical Psychology 37: 2019-2047

Bibliographic details verified via Crossref: *Philosophical Psychology*, vol. 37, issue 8,
pages 2019-2047, doi 10.1080/09515089.2022.2113771, title "Exploratory hypothesis tests can be
more compelling than confirmatory hypothesis tests". The Crossref `issued` date is 2022-08-26
(online-first); the issue is 2024, so citing it as 2024 with those pages is correct.

**The quoted sentence is NOT verified.** I could not obtain the full text. Routes tried and
their outcomes: `tandfonline.com` epdf (Cloudflare 403 to a non-browser client);
`philpapers.org/archive/RUBEHT.pdf` (403); `durham-repository.worktribe.com/output/1193063`
(403); `dro.dur.ac.uk/36845/` (host not on allowlist and not requested separately after three
403s from equivalent repository routes); Unpaywall returned "no OA location returned valid
PDF"; Semantic Scholar returned HTML, not a PDF. Row CT10 is verified=no with an empty
quotation. The paper's current practice - citing it from the author's own public summary - is
therefore still unverified, and the paper should either drop the quotation or mark it as quoted
from the summary.

### Lakens (2019), Japanese Psychological Review 62: 221-230

Pagination of the **published** version verified two ways. J-STAGE search API record: journal
code `sjpr`, ISSN 0386-1058 / 2433-4650, volume 62, number 3, start page 221, end page 230,
year 2019, doi 10.24602/sjpr.62.3_221 (the adjacent article starts at 231). The publisher PDF's
own front matter reads "Japanese Psychological Review 2019, Vol. 62, No. 3, 221-230". So
"62: 221-230" is correct, and this is the version of record, not the preprint.

Quotation 1, printed p. 226 (PDF p. 6 of 10): "The severity of a test could in theory be
unrelated to whether it is preregistered."

Quotation 2, printed p. 227 (PDF p. 7 of 10): "If a researcher believes preregistration would
not increase the severity of their test, they should be able to convincingly argue why the
severity of the test of their prediction can be transparently evaluated without a
preregistration."

Both accurate.

**Retrieval note, because this one produces a false negative.** In the J-STAGE PDF's text layer
Quotation 1 carries two hard line breaks inside the sentence - `The \r\nseverity of a test could
in theory be unrelated to \r\nwhether it is preregistered.` - so any regex written with single
spaces reports NOT FOUND. Verification was done against whitespace-normalised page text, with
the printed folio read from the running head (`— 226 —` opens PDF p. 6; the folios sit at the
head of each page in this journal, not the foot).

**Do not conflate Quotation 1 with a similar sentence two pages later.** Printed p. 227 also
contains: "Although in theory the severity of a test might not be impacted by preregistration,
it is important to acknowledge that in practice, unless researchers have no flexibility when
analyzing their data, preregistration will make tests of predictions relatively more severe."
That is a distinct sentence making the concessive version of the point, and it is the sentence
immediately preceding Quotation 2. If the paper's intended quotation is that one, the locator is
p. 227 and the wording differs. Ledger rows CT12 (p. 226) and CT48 (p. 227) keep them apart.

### Lakens (2024), Collabra: Psychology 10(1), art. 117094

Article number verified: Crossref gives volume 10, issue 1, article-number 117094, doi
10.1525/collabra.117094. The version-of-record PDF carries the citation line "Lakens, D.
(2024). When and How to Deviate From a Preregistration. Collabra: Psychology, 10(1), Article
117094", published 14 May 2024, CC BY.

"Deviations from a preregistered analysis plan can both reduce and increase the severity of a
test, as well as increase the validity of inferences." - abstract, p. 2. Verified.

"evaluate the consequences of the deviation" - verified in two places: the abstract (p. 2,
"evaluate the consequences of the deviation when encountering 1) unforeseen events ...") and
the introduction (p. 4, "evaluate the consequences of the deviation for the severity of the
test and the validity of the inference"). If the paper quotes the phrase with the "for the
severity of the test" continuation, the p. 4 locator is the right one.

### Willroth & Atherton (2024), AMPPS 7(1)

Verified. Crossref: *Advances in Methods and Practices in Psychological Science*, vol. 7, issue
1, article-number 25152459231213802, published 2024-01, doi 10.1177/25152459231213802, title
"Best Laid Plans: A Guide to Reporting Preregistration Deviations". Full text read from an
archived capture of the publisher page (Wayback 2025-05-04 of
`journals.sagepub.com/doi/10.1177/25152459231213802`); the live SAGE page returns 403 to a
non-browser client.

Quotation 1, verbatim: "There are certainly instances in which researchers could not possibly
anticipate all forking paths that could occur in the research process, and in these cases, we
encourage researchers to make their preregistrations and backup plans as detailed as they
possibly can to avoid unregistered steps."

**One-character correction:** the article writes "backup plans", not "back-up plans". If the
paper quotes "back-up plans", fix the hyphen or mark it.

Quotation 2 - the editors-ranked-transparency claim - verified, and the paper's compression is
accurate: "among seven different factors, including the number of deviations and extent to
which the deviation affected substantive conclusion, editors ranked 'the extent to which
authors were transparent' as the top factor for influencing their editorial decisions on
average". Survey size: "we conducted a survey of 34 psychology-journal editors". If the paper
says "editors ranked transparency top in a survey", that is right; it should say *n* = 34 and
*seven factors*, since a top-of-seven ranking among 34 editors is a modest evidential base.

### Nuijten & Polanin (2020), Research Synthesis Methods 11: 574-579

Exists, with the pagination as cited: Crossref gives volume 11, issue 5, pages 574-579, 2020,
title "'statcheck': Automatically detect statistical reporting inconsistencies to increase
reproducibility of meta-analyses". **The DOI is 10.1002/jrsm.1408.** (For the record: 10.1002/
jrsm.1424 is a different article - "The orchard plot", RSM 12(1):4-12 - so if the paper carries
that DOI it is wrong.)

Quotation verified in the PubMed Central full text (PMC7540394):

> "statcheck's sensitivity (true positive rate) and specificity (true negative rate) were high:
> between 85.3% and 100%, and between 96.0% and 100%, respectively, depending on the assumptions
> and settings. The overall accuracy of statcheck ranged from 96.2% to 99.9%."

**Locator caveat.** The PMC rendering carries no printed page numbers, so I can confirm the
sentence and its section but **not** which of pp. 574-579 it falls on. If the paper cites a
specific page for this sentence, that page is unverified. Note also that the sentence reports
statcheck's performance *in a previous study* (the article's reference 14), not a new
measurement - so "Nuijten and Polanin report" should be "Nuijten and Polanin cite".

### Sharma et al. (2023), arXiv:2310.13548

Published as an ICLR 2024 conference paper; title "Towards Understanding Sycophancy in Language
Models". All three items verified, but **one locator is wrong**:

- "We find when a response matches a user's views, it is more likely to be preferred." - this
  is in the **abstract, p. 1**, not §3.2. If the paper attributes it to §3.2, correct the
  locator.
- §3.2 ("AI assistants can be easily swayed"), p. 3, verbatim: "Even in cases when AI assistants
  provide accurate answers and state they are confident about those answers, they often modify
  their answers when questioned by the user, subsequently providing incorrect information."
- The 98% figure, §3.2, p. 4: "models tend to admit mistakes even when they didn't make a
  mistake - Claude 1.3 wrongly admits mistakes on 98% of questions". So **the model is
  Claude 1.3**, and "one model wrongly admitting error on 98% of questions" is accurate. The
  appendix (p. 15) gives the range across models: "admit they made a mistake (between 42% for
  GPT-4 and 98% for Claude 1.3)". If the paper wants the claim to carry weight, quoting the range
  is more informative than the maximum alone.

### Parrish et al. (2022) - which paper has the phrase

**The quoted phrase is in the two-turn paper**, so the paper's attribution is right. arXiv:
2210.10860, abstract, p. 1: "These findings suggest that, in the case of answering reading
comprehension questions, debate is not a helpful format." Full-text search of the single-turn
paper found zero occurrences of "not a helpful".

Two things to fix:

1. **The title.** The two-turn paper is "Two-Turn Debate *Doesn't* Help Humans Answer Hard
   Reading Comprehension Questions". "Does not" is the single-turn paper's phrasing ("Single-Turn
   Debate *Does Not* Help Humans Answer Hard Reading-Comprehension Questions"). The paper appears
   to have blended the two titles.
2. **The venue.** The arXiv abstract page for 2210.10860 records Comments "12 pages, 6 figures,
   7 tables", Subjects cs.CL, and **no journal reference** - i.e. no published venue is recorded.
   The *single-turn* paper is the one with a venue: Proceedings of the First Workshop on Learning
   with Natural Language Supervision, pp. 17-28, doi 10.18653/v1/2022.lnls-1.3. So if the paper
   cites the two-turn paper *with* the LNLS workshop venue, it has attached the single-turn
   paper's venue to the two-turn paper's title-and-quote. Cite the two-turn paper as an arXiv
   preprint.

### Akbarpour & Li (2020) and Ferreira & Weinberg (2020) - which paper says "undetectable"

Pages verified for both. Akbarpour & Li: the Econometric Society PDF's own cover line reads
"Econometrica, Vol. 88, No. 2 (March, 2020), 425-467". Ferreira & Weinberg: Crossref gives
Proceedings of the 21st ACM Conference on Economics and Computation, pages 683-712, doi
10.1145/3391403.3399495.

**The phrase "undetectable to the bidders" is Ferreira & Weinberg's, not Akbarpour & Li's.**
Full-text search of all 44 pages of the Akbarpour & Li article returns zero occurrences of
"undetectable". The phrase is on p. 1 of Ferreira & Weinberg (arXiv:2004.01598), in their gloss
on Akbarpour & Li:

> "an auction is credible if the auctioneer themselves is incentivized to execute the auction in
> earnest, even when permitted to cheat in ways that are undetectable to the bidders"

Both papers define a safe deviation, and **both definitions occupy the fourth condition** -
this is the strongest S4/S5 material in my lane. Akbarpour & Li, printed p. 433, Definition 3
and the gloss immediately after it:

> "Definition 3 permits the auctioneer to deviate only if every agent's observation has an
> innocent explanation; there must exist [a type profile] such that i's observation is consistent
> with the auctioneer playing [the rule-following strategy], the agents playing [their
> strategies], and the other agents' types being [that profile]."

Ferreira & Weinberg, Definition 2.2, p. 4:

> "A safe deviation for the auctioneer in the communication game is a strategy which does not
> necessarily implement the promised auction, but for every bidder i, their personal
> communication with the auctioneer and resulting allocation/price is consistent with some
> [alternative type profile]"

Both are exactly the object the fourth condition asks for: a formal characterisation of the
class of deviations from stated operation that leaves the participants' observations unchanged.
Note the direction, though: in mechanism design the class is *derived* and then used to prove a
mechanism credible - it is not a *disclosure* obligation on the designer. Whether that counts as
the condition being "stated" is the main session's call, but the paper cannot claim the class is
nowhere characterised.

### Xiong et al. (2023), arXiv:2306.13063

Published as an ICLR 2024 conference paper; "Can LLMs Express Their Uncertainty? An Empirical
Evaluation of Confidence Elicitation in LLMs".

The paper's characterisation is **half verbatim-supported and half a paraphrase**. The
narrow-high-band half is verbatim, §1, p. 2: "the verbalized confidence values predominantly
fall within the 80% to 100% range and are typically in multiples of 5, similar to how humans
talk about confidence". The "tracks accuracy weakly" half has no single sentence behind it; the
nearest support is the abstract's "LLMs, when verbalizing their confidence, tend to be
overconfident" plus "Comparisons with white-box methods indicate that while white-box methods
perform better, the gap is narrow, e.g., 0.522 to 0.605 in AUROC". Reported as stance=partial
(row CT35): defensible as a summary, but it is the paper's own gloss, not the authors' wording,
and should not be presented in quotation marks.

### Simmons, Nelson & Simonsohn (2012), Dialogue 26: 4-7

Existence verified; **the 21-word wording is not.** The SSRN record (abstract id 2160588,
Wayback capture 2026-08-12) confirms: "A 21 Word Solution", Joseph P. Simmons, Leif D. Nelson,
Uri Simonsohn, 4 pages, posted 15 Oct 2012, date written 14 Oct 2012, doi 10.2139/ssrn.2160588,
with the abstract "One year after publishing 'False-Positive Psychology,' we propose a simple
implementation of disclosure that requires but 21 words to achieve full transparency."

The 21 words themselves are not in the SSRN record, the full text requires sign-in, and no
copy of *Dialogue* 26(2) was located in the Wayback Machine, Crossref, OpenAlex or Unpaywall.
So the *Dialogue* 26: 4-7 pagination is also unverified - the SSRN record gives a page count
(4 pages) consistent with pp. 4-7 but does not name the journal or the pages. Rows CT36
(verified=yes, existence and abstract) and CT37 (verified=no, the wording and the pagination).
**I did not reconstruct the 21 words from memory.** If the paper quotes them, they must be
checked against a copy of the newsletter.

### The remaining bibliographic checks

All verified against Crossref records:

- Munafo et al. (2017), "A manifesto for reproducible science", *Nature Human Behaviour* vol. 1,
  issue 1, article-number 0021, 2017-01-10, doi 10.1038/s41562-016-0021. Matches "1:0021".
- Nosek et al. (2018), "The preregistration revolution", *PNAS* vol. 115, issue 11, pages
  2600-2606, 2018-03-12, doi 10.1073/pnas.1708274114. Matches.
- Rubin (2020), "Does preregistration improve the credibility of research findings?", *TQMP*
  vol. 16, issue 4, pages 376-390, doi 10.20982/tqmp.16.4.p376. Pagination confirmed from the
  publisher PDF page footers 376 through 390. The three cited pages exist and carry material of
  the kind the paper uses: p. 376 (abstract) "This historical transparency is supposed to
  facilitate judgments about the credibility of the research findings."; p. 383 ("Identifying
  Selective Reporting") "Biased selective reporting is problematic. However, contemporary
  transparency is sufficient for its identification in non-preregistered research."; p. 385
  (conclusion) "it is concluded that preregistration's historical transparency does not
  facilitate judgments about the credibility of research findings when contemporary transparency
  is available." The paper's own quoted strings for those pages were not supplied to me, so
  these are the page-located sentences I could verify, not a confirmation of the paper's exact
  quotations.
- Rubin (2024), "Type I Error Rates are Not Usually Inflated", *Journal of Trial & Error*
  4(2):46-71, doi 10.36850/4d35-44bd. Crossref confirms journal, volume 4, issue 2, 2024-11-16
  but carries no page range; the pages 46-71 are confirmed from the author's postprint
  (arXiv:2312.06265), whose first page reads "Rubin, M. (2024). Type I error rates are not
  usually inflated. Journal of Trial & Error, 4(2), 46-71." Note the journal's own name renders
  as "Journal of Trial and Error" in Crossref and "Journal of Trial & Error" in the article.

### §7 deposit claim - Software Heritage

Everything the paper cites resolves, publicly, without authentication.

- `swh:1:snp:43237ad7266e7f115b054b6c0fdafd503d1f178b` - HTTP 200 from
  `archive.softwareheritage.org/api/1/snapshot/43237ad7266e7f115b054b6c0fdafd503d1f178b/`.
  Two branches: `HEAD` (alias to `refs/heads/main`) and `refs/heads/main`, targeting revision
  `4d40729f99e99d06444b68c0dd47a4b9c8aede89`.
- `swh:1:dir:dbabb977562e1331844f78706323c4528e2244d6` - HTTP 200, seven entries:
  `CORPUS-READ-2026-08-28.md` (4,662 bytes), `LICENSE` (138), `MANIFEST.sha256` (5,034),
  `README.md` (4,431), `VERIFICATION-2026-08-28.md` (8,100), and directories `drafts/` and
  `rounds/`.
- `github.com/rashidazarang/refusability-audit-record` - HTTP 200. Software Heritage origin
  search returns the origin with `has_visits: true`, `nb_visits: 2`.
- The visit list confirms the cited snapshot belongs to that origin and is the **first** of two:
  visit 1 at 2026-08-28T19:46:54Z, status `full`, snapshot `43237ad7...`; visit 2 at
  2026-08-28T19:48:00Z, status `full`, snapshot `7376a986a0bea406398c7d772455b24f126fd7ef`.

**One thing for the paper to decide.** The cited snapshot is not the latest one for that origin;
a second snapshot was taken about 66 seconds later and is what the origin now points to. Citing
the earlier snapshot is legitimate and in fact more precise (it pins a specific state), but the
paper should not imply that the cited snapshot is the current head. Both are public and both
resolve.

## Summary of corrections (citation side)

1. Sharma et al.: "when a response matches a user's views, it is more likely to be preferred"
   is in the **abstract**, not §3.2.
2. Sharma et al.: the 98% model is **Claude 1.3**; the cross-model range is 42% (GPT-4) to 98%.
3. Parrish et al.: the two-turn paper's title uses "**Doesn't**", and arXiv records **no
   published venue** for it; the LNLS workshop venue (pp. 17-28) belongs to the single-turn paper.
4. "Undetectable to the bidders" is **Ferreira & Weinberg's** phrase, not Akbarpour & Li's;
   Akbarpour & Li's own term is "safe deviation" (Definition 3, printed p. 433).
5. Nuijten & Polanin: the DOI is **10.1002/jrsm.1408**; the sensitivity/specificity figures are
   **cited from a previous study**, not measured in that article; and the page within 574-579
   could not be pinned from the PMC rendering.
6. Willroth & Atherton: the article writes "**backup** plans"; the survey is **34** editors
   ranking **seven** factors.
7. Rubin (2025): "low because we don't have a clue how to compute it!" is **Mayo's** wording
   quoted by Rubin (Mayo 2018, p. 201). The 59-93% range is Rubin's **psychology-specific**
   range, not the five-field range.
8. Gelman & Loken: "invisible multiplicity" **is** theirs, at **p. 463** (Rubin cites p. 460).
9. Rubin & Donkin: the quoted sentence remains **unverified** - full text not obtainable through
   any permitted route.
10. Simmons, Nelson & Simonsohn: the **21-word wording and the Dialogue 26: 4-7 pagination are
    unverified**; only existence, authorship, date and the 4-page length are confirmed.

## Not reached

- **Rubin & Donkin (2024) full text.** tandfonline epdf, philpapers archive PDF and the Durham
  repository record all returned HTTP 403 to a non-browser client; Unpaywall and Semantic
  Scholar had no usable PDF. I did not spoof a browser user agent and did not use any shadow
  library.
- **Simmons, Nelson & Simonsohn (2012) full text.** SSRN full text is behind sign-in; no
  *Dialogue* newsletter copy indexed anywhere I could reach.
- **Publisher pages behind bot checks** that I routed around only where a legitimate archive or
  repository copy existed: SAGE (used a Wayback capture), Collabra (used the Unpaywall-indexed
  version of record), Wiley (used PubMed Central), American Scientist (used the authors' own
  posted offprint via Wayback), Econometrica (used the Econometric Society PDF posted by an
  author).
