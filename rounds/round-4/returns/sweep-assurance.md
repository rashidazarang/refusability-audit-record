# Sweep: the assurance standards (Round 4, Part 3)

Territory: IAASB / IESBA / PCAOB standards, plus the auditing research literature on
false-refusal rates. Criteria: S9 (citation standard), S10 (the ISAE 3000 concession and
its mapping), S4/S5 (where a source occupies the condition), S12 (the "without measuring
it" half of the false-refusal claim).

Ledger: `ledger-assurance.csv` (45 rows, 43 verified=yes, 1 secondary, 1 no).

## 1. What I retrieved, and from where

All IAASB text below is read from primary PDFs downloaded in this session:

| Document | Route | Edition |
|---|---|---|
| Handbook of International Quality Control, Auditing, Review, Other Assurance, and Related Services Pronouncements, Part I | `www.ifac.org/_flysystem/azure-private/publications/files/IAASB-2021-Handbook-Volume-1.pdf` (902 pp.) | 2021 |
| Same, Part I | `.../IAASB-2020-Handbook-Volume-1.pdf` (1480 pp.) | 2020 |
| ISAE 3000 (Revised) + International Framework for Assurance Engagements, final pronouncement | `www.ifac.org/system/files/publications/files/ISAE 3000 Revised - for IAASB.pdf` | December 2013 |
| Handbook of the International Code of Ethics for Professional Accountants | `ifacweb.blob.core.windows.net/publicfiles/2023-09/2023 IESBA Handbook Final.pdf` (381 pp.) | 2023 |
| PCAOB AS 1220, Engagement Quality Review | `pcaobus.org/oversight/standards/auditing-standards/details/AS1220` (HTML) | current, with amendments effective 2026-12-15 flagged |

Page references marked "printed p. N" are the handbook's own printed folios, read off the
page footers, not PDF page indices.

Note on the IAASB volumes: the 2021 Handbook Part I still contains ISQC 1 **and** the new
ISQM 1 / ISQM 2 / ISA 220 (Revised) at the back (printed pp. 706-796), so ISQM 2 is
available at primary in this edition.

## 2. Exact search strings run

Against the 2021 and 2020 Handbook Part I full text (regex, case-insensitive):

- `high, but not absolute, level of assurance`
- `audit risk does not include the risk`
- `Inherent Limitations of an Audit`
- `persuasive rather than conclusive`
- `carefully organized schemes designed to conceal`
- `unavoidable risk that some material misstatements`
- `not a guarantee that an audit conducted in accordance`
- `It is neither necessary nor practicable`
- `Audit documentation shall be sufficient to enable an experienced auditor`
- `documentation shall include the following amounts and the factors`
- `When establishing the overall audit strategy`
- `ISQM 2|International Standard on Quality Management 2`
- absence probes: ISQM 2 (printed pp. 761-762) for `override` (0 hits), `overrule` (0),
  `veto` (0), `final say` (0); ISA 320 (printed pp. 246-254) for `publish` (0 hits)

Against ISAE 3000 (Revised):

- `inherent limitation` (5 hits: paras 69(e), A14, A165, and Framework paras 73-74)
- `undetected` (0 hits), `not be detected` (2 hits, both in the Framework)
- paragraph probes `\n22\.`, `\n24\.`, `\n25\.`, `\n69\.`, `\n74\.`, `\n79\.`

Against the IESBA 2023 Handbook:

- `independence of mind and independence in appearance` (0 hits - the Code never uses that
  conjunction), then `independence of mind` (hits at 120.15 A1, 400.5, 900.4, Glossary)

## 3. PART A - the five never-verified citations

### A1. ISA 320 (materiality)

Verified. ISA 320 para 4 (printed p. 248): "The auditor's determination of materiality is a
matter of professional judgment, and is affected by the auditor's perception of the
financial information needs of users of the financial statements." Paras 10-11 (printed
p. 249) require the auditor to *determine* materiality and performance materiality. Para 14
(printed p. 249) requires: "The auditor shall include in the audit documentation the
following amounts and the factors considered in their determination: (a) Materiality for the
financial statements as a whole ... (c) Performance materiality ... (d) Any revision of
(a)-(c) as the audit progressed".

**The paper's use is correct.** "A magnitude fixed by professional judgment and filed rather
than published" is an accurate compression: para 4 supplies "professional judgment", para 14
supplies "filed", and the standard contains no requirement to publish the figure (zero
occurrences of "publish" in ISA 320).

### A2. ISA 200 para 13(m), and the audit-risk exclusion

13(m) verified verbatim, printed p. 54: "Reasonable assurance - In the context of an audit of
financial statements, a high, but not absolute, level of assurance." The glossary entry
(printed p. 23) is identical. Nothing in ISA 200 quantifies the level further.

The audit-risk exclusion is verified verbatim in both editions, **but the paragraph letter is
edition-dependent**:

- 2020 Handbook, ISA 200 **A35**, printed p. 98.
- 2021 Handbook, ISA 200 **A36**, printed p. 62.

The renumbering is caused by the ISA 315 (Revised 2019) conforming amendments, which insert a
new A35 ("Audit risk is a function of the risks of material misstatement and detection risk.
... The assessment of risks is a matter of professional judgment, rather than a matter capable
of precise measurement."). So "A35" is right for editions up to 2020 and wrong for 2021
onward. The paper must name the edition.

### A3. IESBA Code s. 400

Verified. The two-limbed formulation is **para 400.5** (2023 Handbook, printed pp. 135-136),
not a 400.5 A-paragraph: "Independence is linked to the principles of objectivity and
integrity. It comprises: (a) Independence of mind - the state of mind that permits the
expression of a conclusion without being affected by influences that compromise professional
judgment, thereby allowing an individual to act with integrity, and exercise objectivity and
professional skepticism. (b) Independence in appearance - the avoidance of facts and
circumstances that are so significant that a reasonable and informed third party would be
likely to conclude that a firm's, or an audit team member's, integrity, objectivity or
professional skepticism has been compromised."

Parallels: para 120.15 A1 (printed p. 37, "audit or assurance team member"), para 900.4
(printed p. 258, Part 4B, "assurance team member"), and the Glossary entry (printed p. 311),
which confirms the operative locators: "As set out in paragraphs 400.5 and 900.4, references
to an individual or firm being 'independent' mean that the individual or firm has complied
with Parts 4A and 4B, as applicable."

**The paper's use is correct** as to substance; the citation should be "IESBA Code, para 400.5
(2023 Handbook)".

### A4. ISQM 2 - and a defect

Verified, and the paper's characterisation is **wrong as stated**. ISQM 2 contains no
non-override clause. The words "override", "overrule" and "veto" do not appear anywhere in
ISQM 2.

What the standard actually says:

- Para 24(b) (printed p. 761): the firm's policies must address "the responsibilities of the
  engagement partner in relation to the engagement quality review, including that the
  engagement partner is precluded from dating the engagement report until notification has
  been received from the engagement quality reviewer in accordance with paragraph 27 that the
  engagement quality review is complete".
- Para 26 (printed p. 762): "The engagement quality reviewer shall notify the engagement
  partner if the engagement quality reviewer has concerns that the significant judgments made
  by the engagement team, or the conclusions reached thereon, are not appropriate. If such
  concerns are not resolved to the engagement quality reviewer's satisfaction, the engagement
  quality reviewer shall notify an appropriate individual(s) in the firm that the engagement
  quality review cannot be completed."

The mechanism is a *dating block*, and the reviewer's remedy for unresolved disagreement is
*escalation to the firm*, not a veto over the partner's judgment. The reviewer does not
approve the opinion; the reviewer certifies that the review is complete. The paper's phrase
"a second sign-off the engagement partner cannot override" overstates ISQM 2 and should be
rewritten to the date-block formulation, or re-anchored on PCAOB AS 1220 (below), which does
contain an approval gate.

### A5. PCAOB AS 1220

Verified. Two provisions, and they are stronger than ISQM 2:

- Para .12: "In an audit, the engagement quality reviewer may provide concurring approval of
  issuance only if, after performing with due professional care the review required by this
  standard, he or she is not aware of a significant engagement deficiency."
- Para .13: "In an audit, the firm may grant permission to the client to use the engagement
  report only after the engagement quality reviewer provides concurring approval of issuance."

But AS 1220 also runs partly against the paper, at para .07: "The engagement partner remains
responsible for the engagement and its performance, notwithstanding the involvement of the
engagement quality reviewer and others who assist the reviewer."

So the accurate statement is: under PCAOB standards the report cannot be *issued* without the
reviewer's concurring approval, while responsibility for the engagement stays with the
partner. That is an issuance gate, not a non-override rule over judgment.

## 4. PART B - the decisive mapping question

**Question.** Does the assurance corpus already require a published statement of what the
audit record cannot show - and if so, at what grain?

**Answer: YES for the audit corpus, and the grain is higher than a bare disclaimer, but it
is a fixed generic class, not an engagement-specific enumeration.**

The strongest quote either way is ISA 700 (Revised) para 38(b), printed p. 494 of the 2021
Handbook Part I - a *requirement*, in the mandatory-reporting section, applying to every audit
report issued under the ISAs:

> "38. This section of the auditor's report shall: ... (b) State that reasonable assurance is
> a high level of assurance, but is not a guarantee that an audit conducted in accordance with
> ISAs will always detect a material misstatement when it exists;"

introduced by para 37: "The auditor's report shall include a section with the heading
'Auditor's Responsibilities for the Audit of the Financial Statements.'"

And para 39(b)(i), same page, requires the report to *characterise the class*:

> "The risk of not detecting a material misstatement resulting from fraud is higher than for
> one resulting from error, as fraud may involve collusion, forgery, intentional omissions,
> misrepresentations, or the override of internal control."

This is not merely "results may vary". It is a named list of five mechanisms - collusion,
forgery, intentional omission, misrepresentation, management override - each of which is a way
of departing from the audited state of affairs while leaving the auditor's inspectable record
looking compliant. It is published, in every audit report in the world, by requirement.

Behind the report wording, the standards' own doctrine goes further:

- ISA 200 para A52, printed p. 62: "Fraud may involve sophisticated and carefully organized
  schemes designed to conceal it. Therefore, audit procedures used to gather audit evidence may
  be ineffective for detecting an intentional misstatement that involves, for example, collusion
  to falsify documentation which may cause the auditor to believe that audit evidence is valid
  when it is not."
- ISA 200 para A56, printed p. 63, enumerates where the limitation bites hardest: "Fraud,
  particularly fraud involving senior management or collusion"; related party relationships and
  transactions; non-compliance with laws and regulations; going concern.
- ISA 200 para A57, printed p. 63: "Because of the inherent limitations of an audit, there is
  an unavoidable risk that some material misstatements of the financial statements may not be
  detected, even though the audit is properly planned and performed in accordance with ISAs."
  (2020 Handbook: same text at A54.)
- ISA 240 para 6, printed p. 104: "... fraud may involve sophisticated and carefully organized
  schemes designed to conceal it, such as forgery, deliberate failure to record transactions, or
  intentional misrepresentations being made to the auditor. Such attempts at concealment may be
  even more difficult to detect when accompanied by collusion. Collusion may cause the auditor to
  believe that audit evidence is persuasive when it is, in fact, false."
- ISA 240 para 7, printed p. 104: management fraud carries a greater risk of non-detection
  "because management is frequently in a position to directly or indirectly manipulate accounting
  records, present fraudulent financial information or override controls".
- ISA 240 para 8, printed p. 104: "... recognizing the fact that audit procedures that are
  effective for detecting error may not be effective in detecting fraud."
- ISA 240 para A4, printed p. 110: "Fraudulent financial reporting often involves management
  override of controls that otherwise may appear to be operating effectively."

**The narrowing the paper needs.** The corpus states, at requirement level and in public, that
the record cannot show a class of departures, and characterises that class by mechanism
(concealment, collusion, forgery, management override, undisclosed related parties,
non-compliance). What it does *not* do is either of the two things the fourth condition asks
for: it never states the class *for the particular arrangement in front of the reader* (the
wording is boilerplate, identical across engagements, and carries no engagement-specific
content), and it never says that the class cannot be enumerated *and why*. ISA 200 A57 asserts
the residual risk exists; it does not concede non-enumerability as such. So the paper's claim
should be restated as: the requirement to publish an engagement-specific statement of the
undetectable class, or a reasoned declaration that it cannot be enumerated, is stated nowhere -
while a generic, mechanism-level statement of the class is in fact mandatory in every ISA audit
report.

### ISAE 3000 (Revised) - the concession, and a mis-citation

The paper's four-conditions mapping is verifiable at primary:

- Para 22(a)-(c): acceptance conditioned on ethical requirements, competence, and an agreed
  basis.
- Para 24(b)(ii): criteria must exhibit "Relevance. Completeness. Reliability. Neutrality.
  Understandability."
- Para 24(b)(iii): "The criteria that the practitioner expects to be applied ... will be
  available to the intended users."
- Para 25, with the tail the paper quotes: "If changes cannot be made to meet the preconditions,
  the practitioner shall not accept the engagement as an assurance engagement unless required by
  law or regulation to do so. However, an engagement conducted under such circumstances does not
  comply with ISAEs." - the sanction.
- Para 79: engagement documentation sufficient for "an experienced practitioner, having no
  previous connection with the engagement".

**Correction.** The paper cites "74(l)(v)". Para 74 is the requirement to *express* a modified
conclusion ("The practitioner shall express a modified conclusion in the following
circumstances: (a) ... a scope limitation exists ..."), and it has only sub-paragraphs (a) and
(b) - there is no 74(l). The modified-conclusion report-content provision the paper wants is
**69(l)(v)**: "When the practitioner expresses a modified conclusion, the assurance report shall
contain: a. A section that provides a description of the matter(s) giving rise to the
modification; and b. A section that contains the practitioner's modified conclusion." Para 69 is
the "basic elements" list for the assurance report.

**On inherent limitations in ISAE 3000.** There is a provision, and it is weaker than ISA 700's.
Para 69(e): "Where appropriate, a description of any significant inherent limitations associated
with the measurement or evaluation of the underlying subject matter against the applicable
criteria." Note "Where appropriate" - it is conditional, and para A165 makes the discretion
explicit: "While in some cases, inherent limitations can be expected to be well-understood by
the intended users of an assurance report, in other cases it may be appropriate to make explicit
reference to them in the assurance report." Its worked example concerns the staleness of an
internal-control evaluation, not undetectable departures. There is no ISAE 3000 analogue of ISA
700 para 38(b) or 39(b)(i). Whole-document count: "inherent limitation" occurs five times, at
69(e), A14, A165, and Framework paras 73-74; "undetected" occurs zero times.

So: within the assurance corpus, the paper's absence claim is at its weakest against ISA 700 and
ISA 240, and at its strongest against ISAE 3000 - which is where the paper's own concession
lives. That asymmetry is worth stating in the paper rather than leaving the reader to find it.

### ISA 230 A4 - the "wrong way" provision

The paper's characterisation is **correct**, and the locator is correct for the 2021 edition.
ISA 230 para A4, printed p. 96: "The auditor need not include in audit documentation superseded
drafts of working papers and financial statements, notes that reflect incomplete or preliminary
thinking, previous copies of documents corrected for typographical or other errors, and
duplicates of documents." Para 8 (printed p. 95) is the positive standard. A separate provision,
A7 (printed p. 97), adds "it is neither necessary nor practicable for the auditor to document
every matter considered, or professional judgment made, in an audit" - arguably a stronger
version of the same point, and worth citing alongside A4.

## 5. The false-refusal claim (S12)

**What the profession's own literature says.** I reached one verified verbatim sentence that
measures the false-refusal side, from an accepted manuscript in the auditing literature:

> "These numbers are consistent with previous studies, which document that 80 to 90% of listed
> companies in the U.S. that receive GCARs do not fail in the following year (Carson et al.,
> 2013)."

Chu, L., Fogel-Yaari, H., & Zhang, P. (2022), "The estimated propensity to issue going concern
audit reports and audit quality", *Journal of Accounting, Auditing & Finance*; accepted
manuscript in the University of Toronto TSpace repository, p. 20 (PDF p. 23).

The same paper names the two error types (p. 7): "A Type I error is an issuance of a GCAR to an
undeserving client ... A Type II error is a failure to issue a GCAR to a client that deserved
one." Its Appendix B (PDF p. 66) surveys the literature that measures them, e.g. "Type I
misclassification is defined per clients' subsequent viability. Increased Type I errors indicate
auditors may be applying an overly strict approach in their audits."

**Consequence for the paper.** The sentence "declared the other side negligible without measuring
it" is not sustainable as written. The going-concern reporting literature measures the
false-refusal side routinely, by proxy (subsequent survival), and puts the rate at 80-90% of
GCO recipients. The defensible version of the paper's claim is narrower and, I think, stronger:
*the standards* declare the risk "ordinarily insignificant" (ISA 200 A36 / 2020 A35) and never
measure it, while *the research literature* measures a proxy for it and finds it large - so the
standard-setter's assertion is contradicted by the profession's own empirical literature rather
than merely unsupported by it.

**The opposite finding, recorded as required.** The same paper argues the theoretical quantity
is unmeasurable (p. 8): "Unfortunately, neither [the true probability of failure nor the
auditor's cut-off] are observable. Therefore, these theoretical Type I and II errors cannot be
accurately measured." What the literature measures is a survival proxy, not the auditor's actual
false-refusal rate. The paper should quote the proxy figure and the caveat together.

## 6. Not reached

- **Geiger & Rama (2006), Accounting Horizons 20(1).** Paywalled. `publications.aaahq.org`
  returned HTTP 403 to a non-browser client; no OA copy indexed by OpenAlex or Unpaywall.
  Row AS44, verified=no, no quote.
- **Carson et al. (2013) at primary.** AJPT 32(S1):353-384 is closed (Unpaywall: "no OA
  location"; DOI resolve 403). The author-hosted copy at `msbfile03.usc.edu` has an expired TLS
  certificate; the Richmond repository record links only to an SSRN abstract page. Recorded as
  verified=secondary (row AS43) on the strength of the Chu et al. quotation, which reproduces
  the 80-90% figure with attribution.
- **Wiley, MDPI and AAA open-access PDFs** (`onlinelibrary.wiley.com`,
  `www.mdpi.com`, `publications.aaahq.org`) were granted at the allowlist but each returned
  HTTP 403 to a non-browser client. I did not spoof a browser user agent. Where an alternative
  route existed (PubMed Central for Nuijten & Polanin; TSpace for Chu et al.) I used it.

## 7. Corrections the paper needs (assurance side)

1. **ISQM 2 does not say the engagement partner cannot override the engagement quality review.**
   Replace with the actual constraint: the partner "is precluded from dating the engagement report
   until notification has been received from the engagement quality reviewer ... that the
   engagement quality review is complete" (ISQM 2 para 24(b)). For an approval gate, cite PCAOB
   AS 1220 .12-.13 instead.
2. **ISAE 3000 (Revised) "74(l)(v)" should be "69(l)(v)".** Para 74 is the modified-conclusion
   requirement and has no sub-paragraph (l).
3. **ISA 200 "A35" is edition-specific.** A35 in the 2020 Handbook; A36 in the 2021 Handbook.
   Name the edition.
4. **The absence claim needs narrowing against ISA 700 (Revised) paras 38(b) and 39(b)(i).**
   A published statement that the record cannot show a characterised class of departures is
   mandatory in every ISA audit report. What is absent is the *engagement-specific* statement and
   the *reasoned non-enumerability* concession.
5. **"Without measuring it" is wrong about the research literature.** Going-concern Type I
   error rates are measured; 80-90% of U.S. listed GCO recipients do not fail in the following
   year (Chu et al. 2022, p. 20, citing Carson et al. 2013).
6. **The IESBA locator should be para 400.5**, with 120.15 A1 and 900.4 as parallels.

## 8. Addendum: the IESBA locator is edition-stable (unlike ISA 200's)

A second IESBA edition became reachable after the main sweep
(`www.ifac.org/system/files/publications/files/IESBA-Handbook-Code-of-Ethics-2018.pdf`,
254 pp., "2018 Edition"), so I checked whether para 400.5 drifts the way ISA 200's A35/A36
does. It does not.

- **2018 Edition, para 400.5, printed p. 118:** "Independence is linked to the principles of
  objectivity and integrity. It comprises: (a) Independence of mind - the state of mind that
  permits the expression of a conclusion without being affected by influences that compromise
  professional judgment ... (b) Independence in appearance - the avoidance of facts and
  circumstances that are so significant that a reasonable and informed third party would be
  likely to conclude that a firm's, or an audit or assurance team member's, integrity,
  objectivity or professional skepticism has been compromised."
- **2023 Handbook, para 400.5, printed pp. 135-136:** same numbering, same two limbs. The only
  textual difference is in limb (b), which reads "a firm's, or an audit team member's" in 2023
  against "a firm's, or an audit or assurance team member's" in 2018 - a consequence of the
  Part 4A / Part 4B split, not a change of substance.

The Glossary cross-reference is identical in both editions: "As set out in paragraphs 400.5 and
900.4, references to an individual or firm being 'independent' mean that the individual or firm
has complied with Parts 4A and 4B, as applicable."

One number does move: the conceptual-framework parallel is **120.12 A1** in the 2018 Edition and
**120.15 A1** in the 2023 Handbook. So if the paper cites the conceptual-framework paragraph
rather than 400.5, it must name the edition; if it cites 400.5, it need not.

Practical consequence for S9: of the two edition-sensitive locators in this lane, only ISA 200's
requires an edition to be named. Ledger rows AS46-AS47.
