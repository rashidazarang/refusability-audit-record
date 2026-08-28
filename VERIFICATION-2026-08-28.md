# Author verification pass — 2026-08-28

Executing the three acts left open by the round-3 disposition. Everything below
was resolved by the author's own retrieval, not the auditor's, and each row says
plainly what was and was not reached.

## Act 1 — Mayo 2018

**Status: discharged at secondary, with a decisive reading. Primary still unread.**

Mayo 2018 remains unreachable (`philsci-archive` serves a bot challenge in place
of the PDF; Cambridge is paywalled; the publicly posted uncorrected proofs cover
only the front matter and excerpts 1–6). Both passages the argument relies on were
however located in the sources that transcribe them, with their locators:

- **p. 439**, the epigraph of Lakens 2019, read in the supplied preprint:
  "The problem with cherry picking, hunting for significance, and a host of
  biasing selection effects – the main source of handwringing behind the
  statistics crisis in science – is they wreak havoc with a method's error
  probabilities. It becomes easy to arrive at findings that have not been
  severely tested."
- **2015, p. 61**, quoted in Rubin 2020 at p. 385, read in the supplied PDF:
  "what matters is not whether [hypothesis] H was deliberately constructed to
  accommodate data x, but how well the data, together with background
  information, rules out ways in which an inference to H can be in error."
- **p. 222**, also quoted in Lakens: "The good scientist deliberately arranges
  inquiries so as to capitalize on pushback…"
- Corroborating structure: SIST contains a tour titled "Auditing: Biasing
  Selection Effects and Randomization" (publisher's table of contents).

**Consequence, and it is not the one the disposition feared.** The two passages
are consistent and jointly locate Mayo's position: *how* a hypothesis was
arrived at is not itself the defect; biasing selection effects are defects
exactly insofar as they alter error probabilities. So outcome-blind selection is
**instrumental to severity rather than independent of it**, and the first of the
paper's four conditions folds into the third on Mayo's account.

This was recorded in R7 as a possible STRIKE against the paper. It is better than
that: the reduction *sharpens* the residue, because the fourth condition does not
fold into anything — severity is a property of the test, while the invisible
class is a property of what an audience can see, and no statement of error
probabilities entails it. Written into draft-v5 §4 as a named reduction the paper
concedes rather than resists.

## Act 2 — the assurance paragraph numbers

**Status: ISAE 3000 and ISA 230 discharged at primary. One citation corrected.
Five citations still auditor-reported.**

| Citation | Status | Evidence |
|---|---|---|
| ISAE 3000 (Rev.) para. 22(a) | **VERIFIED** | "The practitioner shall accept or continue an assurance engagement only when: (a) The practitioner has no reason to believe that relevant ethical requirements, including independence, will not be satisfied" |
| ISAE 3000 para. 24(b)(ii) | **VERIFIED** | criteria "exhibit the following characteristics: a. Relevance. b. Completeness. c. Reliability. d. Neutrality. e. Understandability." |
| ISAE 3000 para. 24(b)(iii) | **VERIFIED** | criteria "will be available to the intended users" |
| ISAE 3000 para. 25 | **VERIFIED, wording corrected** | "…the practitioner shall not accept the engagement as an assurance engagement **unless required by law or regulation to do so**". The trailing clause was absent from the disposition's rendering and is restored in v5. |
| ISAE 3000 para. 74(l)(v) | **VERIFIED, characterisation corrected** | The paragraph governs what the report **shall contain when** a modified conclusion is expressed; it is not itself a free-standing grant of a capacity to refuse. v5 states it that way. |
| ISAE 3000 para. 79 | **VERIFIED** | documentation "sufficient and appropriate to enable an experienced practitioner, having no previous connection with the engagement, to understand" |
| ISA 230 A4 | **VERIFIED** | "The auditor need not include in audit documentation superseded drafts of working papers and financial statements, notes that reflect incomplete or preliminary thinking, previous copies of documents corrected for typographical or other errors, and duplicates of documents." |
| ISA 200 audit-risk exclusion | **VERIFIED, LOCATOR CORRECTED** | The passage is at **A35**, not A36: "For purposes of the ISAs, audit risk does not include the risk that the auditor might express an opinion that the financial statements are materially misstated when they are not. This risk is ordinarily insignificant." A36 in the consulted edition concerns risks of material misstatement. Paragraph numbering shifts between handbook editions; v5 cites A35 and the draft notes flag the edition question. |
| ISA 705 para. 8; ISA 320; IESBA 400.5; ISQM 2; PCAOB AS 1220 and Rule 3520 | **NOT VERIFIED** | Auditor-reported only. Flagged in v5's draft notes; confirm or soften before submission. |

Sources used: ISAE 3000 (Revised) from IRBA South Africa; ISA 230 from the IFAC
2012 handbook; ISA 200 from a PASAI-hosted copy of the clarified standard. All
three read as PDF text, not as search summaries.

## Unplanned find — Rubin (2025), *Synthese*

Not on any act list, and material. Searching for Mayo turned up
**Rubin, M. (2025), "Preregistration does not improve the transparent evaluation
of severity in Popper's philosophy of science or when deviations are allowed",
*Synthese* 206, art. 111, doi:10.1007/s11229-025-05191-4.**

Its conclusion, from the abstract read in the author manuscript: sample-based
deviations "cause an **unknown** inflation of the test procedure's Type I error
rate and, consequently, an unknown reduction in its capability to license
inferences severely."

This is the closest neighbour the paper has, and it cuts both ways. It is strong
evidence that the fourth condition is worth stating — an unknown quantity the
record does not yield is exactly what the condition demands be declared — and it
raises the occupancy risk, because Rubin reaches the edge of the claim from
inside the preregistration debate. v5 §3 engages it explicitly and concedes the
proximity. **Draft note 3 of v5 makes reading it in full a blocking
pre-submission act, with instructions to withdraw if it states the general
requirement rather than the preregistration-specific instance.**

It also moves the venue question: the debate now demonstrably lives in *Synthese*.

## Act 3 — depositing the audit record

**Status: BUILT AND STAGED, NOT PUBLISHED. Blocked on permission.**

The full record was assembled, scanned, and prepared for publication, and the
publishing step was refused by this session's permission classifier. Details and
the one command needed are in `deposit/`. What was done:

- Assembled 43 files: five drafts (including the two withdrawn), the three
  rounds' prompts, frozen criteria and kit READMEs, all auditors' dispositions,
  ledgers and sweeps, the raw session exports, the sealed builder disclosure, and
  the withheld expectation file.
- Scanned for secrets and client references across every markdown, CSV and JSON
  file: **none found**. The three session exports were parsed and confirmed to
  concern only this paper.
- Excluded the two source PDFs (Rubin 2020, Lakens 2019) from redistribution;
  their SHA-256 pins are included so a reader can verify identity without the
  files being republished.
- Wrote the deposit README, whose central section is **"What this record cannot
  show"** — five stated items, including that the arrangement has no measurable
  false-refusal rate. That section is the paper's own fourth condition applied to
  the paper's own record, and it is the reason the deposit is worth making.

**Not done:** creating the public repository and archiving it to Software
Heritage. Until the Software Heritage archive exists the deposit is
author-controlled and does not satisfy the condition, and **draft-v5 §6's closing
sentence is not yet true**. Either publish, or cut that sentence before
circulating.
