# Disposition — round 5, 2026-09-01

**0 KEEP, 5 AMEND, 0 STRIKE across T1–T5. T6 returns three defects.** The
withdrawal rule does not fire: T1 is AMEND, not STRIKE. The decisive probe of
Part 2 returns **no**.

A note on that count, owed under `CONTROL-LESSON.md`. Every row fires again, and
that is the sixth consecutive round in which almost every row fires. Three of the
five AMENDs (T1, T3, T5) are triggered by lines the criteria themselves
pre-specify as AMEND-generating — T1's AMEND line fires on *any* practice that
scores detectability without publishing a per-arrangement statement, and such
practices are abundant; T5's fires on *any* locator error. Rows drafted that way
cannot return KEEP against a real corpus. That is a property of the criterion
list, not of the drafts, and it is the mechanism the control run measured. The
row that came closest to KEEP is T1: its STRIKE line is not met and its decisive
probe is negative. Where a row fires I say which line and on what evidence.

---

## Part 1 — Short argument check

### (a) §1's inference (T4)

The inference, stated as §1 states it: Mayo's rule needs to know which case an
arrangement is in; establishing that from outside is expensive; therefore the
arrangement should be required to declare it.

**There is a suppressed premise, and the argument as printed is a non-sequitur
without it.** Cost of external establishment does not by itself generate an
obligation on the party who holds the information cheaply. The prompt's own test
is the right one: a firm's internal cost structure, a novelist's revision
history, a referee's private reasoning are all expensive to establish from
outside and generate no duty to disclose. If cheapness-of-holding were
sufficient, the argument would license a general duty to publish whatever one
happens to know cheaply, which no one accepts and which the paper does not want.

The paper needs three premises, and it can have all three — two are already in
the text, in the wrong sections.

**P1 (the claim-based entitlement).** A safeguard is not a passive holder of
information. It is offered — the paper's own word, §4: "an arrangement *offered*
as a safeguard" — and it solicits reliance from an audience defined by its
inability to check. Duties of disclosure attach to the party who solicits
reliance on a claim, not to everyone who holds cheap information. This is where
the obligation comes from; cost only settles *who* discharges it. §1 does not
say this. §1's definition of a safeguard ("to make an inquiry's outcomes
trustworthy to people who have no access to the inquirer's sincerity") contains
it implicitly and is one sentence from stating it.

**P2 (comparative position).** The arrangement is the cheapest *and* the most
accurate party positioned to state its own invisible class. §4 states the cost
half, in the repair round 4 supplied: "the cheapest party positioned to state its
own invisible class, not the only one". §1 uses this premise and does not state
it, so a reader meets the load-bearing claim two sections after the argument that
rests on it.

**P3 (materiality to the solicited appraisal).** The fact in question is not
merely expensive; it is the fact without which the audience cannot perform the
appraisal the arrangement's own claim invites them to perform. This is the
premise that stops the argument proving too much: it restricts the duty to facts
necessary for appraising *the arrangement's own claim*, which is why it does not
generalise to cost structures or revision histories. The paper already owns P3 —
it is Souvenir P's premise, which §2 endorses in terms ("disclosure without
appraisal is inert").

With P1–P3 the inference is valid and appropriately narrow. Without them it is
invalid and, if patched with a bare cost premise, proves far too much.

Two further gaps in the same passage, neither fatal:

- **Cost is doing the work of supply.** §1's scaling argument is not really about
  expense; it is about volume: "If each arrangement's invisible class must be
  established by dedicated research, most will never be established." That is a
  claim about how many arrangements there are relative to how much dedicated
  research gets done. Cost is one input to it. The sentence should say the thing
  it means.
- **"Should" to "should be required".** The conclusion is a requirement, not a
  recommendation, and the step from the former to the latter is where P1 does its
  second piece of work — a requirement is enforceable against a party who has
  solicited reliance, and not against one who has not.

Verdict: T4's AMEND line ("It needs a premise the paper does not state — about
who bears the cost, or about the reader's entitlement") is met exactly. Wording
supplied in Part 4(a).

### (b) The generic/specific distinction

**It is a difference in degree, and the argument does not need it to be a
difference in kind — but the paper is currently written as though it does, and
that is the more serious problem.**

Take the two properties apart. A disclosure requirement has (i) a *form*, which
is always generic, because requirements are general; and (ii) a *content*, which
may be fixed by the requirement or left to be filled per engagement. ISA 700 is
unusual in fixing both: paras 37(b) and 38(b)(i) prescribe the sentences, and the
sentences are identical in every report. That is one end of a continuum, not a
category.

The continuum is populated, and populated by requirements:

- **Content fixed by the requirement, identical everywhere**: ISA 700 37(b),
  38(b)(i).
- **Content conditional, engagement-specific when triggered**: ISAE 3000
  (Revised) 69(e) — "Where appropriate, a description of any significant inherent
  limitations associated with the measurement or evaluation of the underlying
  subject matter against the applicable criteria." The form is generic; the
  content, when the condition bites, is this engagement's.
- **Content mandatory and engagement-specific**: CONSORT 2025 item 30 — "Trial
  limitations, addressing sources of potential bias, imprecision,
  generalisability, and, if relevant, multiplicity of analyses"; PRISMA 2020 item
  23c — "Discuss any limitations of the review processes used". Both are
  mandatory, both are published, and neither can be discharged by boilerplate
  without the referee noticing.
- **Content mandatory, machine-readable, and specifically about what the record
  does not contain**: the SBOM Known Unknowns element (below).

So "generic versus specific" describes a position on this scale. The paper's
sharp version — that the fourth condition's absence is the absence of a *kind* of
requirement — is false; requirements of that kind exist across metascience,
assurance and supply-chain practice, and the paper already credits two of them
(RoB 2, PRISMA 24a) without noticing that crediting them concedes the kind.

**What the argument actually needs, and has, is weaker and holds:** that no
requirement anywhere fixes *this* content — the class of departures from stated
operation that would leave the record unchanged — as an engagement-specific,
published obligation on the arrangement itself. That is a claim about a
particular cell in the matrix, not about a kind of requirement, and it survives
the whole of Part 2. It is also a better claim, because it makes the paper's real
question askable: given that mandatory engagement-specific limitation statements
are ordinary, and given that per-arrangement detectability scoring is ordinary
(FMEA, ISO 26262), why has nobody put the two together? §3 asks that question of
one profession. Part 2 shows it generalises.

Consequence for §3 and the abstract: the sentence "The statement is fixed generic
boilerplate, identical across every engagement, so it never tells a reader what
*this* record would not have shown" is correct about ISA 700 and must not be
generalised beyond it. It currently sits three sentences from a claim about ISAE
3000 whose 69(e) is the counterexample.

### (c) §7's measurement paragraph (T2) — checked against `control/`

Every figure in §7 was checked against `CONTROL-DESIGN.md` and
`STANDING-CONTROL-2026-08-30.md`.

**Accurate:** the control fire rate (10 of 11, 91%; standing record 90.9%); the
pre-registered ≥85% threshold and its fixed reading; that the STRIKE-rate
baseline is 21% and that no threshold was pre-registered for it; that the
STRIKE/AMEND boundary turns on whether a narrowing can be constructed and that
fire rate was made primary in advance for that reason; that the control's
sharpest finding concerns a branch-selected deviation modelled with a
union-intersection formula, that it is correct, and that it was verified by
simulation; that the control paper was peer-reviewed, in this debate, declared
sound in advance, and that §4 relies on its central result; that the auditing
session was told nothing about provenance.

**No STRIKE line is met.** No figure is invented, no pre-registration is claimed
that was not made, and the un-thresholded secondary measure is not used to soften
the result — §7 introduces it as a qualification and says in terms that it does
not rescue the instrument.

**Three inaccuracies or omissions, all on the AMEND line.**

1. **"Across four rounds on this paper's own drafts, 32 of 33 criterion rows
   fired."** The 33 rows come from **three** rounds. `CONTROL-DESIGN.md` says so
   in its own words — "across the three rounds with tabulated verdicts" — and its
   table lists rounds 2, 3 and 4 only. Round 1 produced no tabulated verdicts.
   The percentage is right; the base is misdescribed, in the one sentence in the
   paper where the base matters. `CONTROL-LESSON.md` repeats the same error
   ("Four rounds produced one KEEP in thirty-three rows"), so it is inherited, not
   invented here.
2. **The disclosed arithmetic error is not in §7.** T2 names it as part of what
   §7 must get right. It appears only in draft note 4, which the draft marks
   "for the author, not part of the paper". The standing record treats the
   disclosure as material and reports it under the project's own rule that
   corrections are dated documents. A paper arguing that arrangements should
   publish what their records cannot show, reporting its own pre-registered
   measurement, currently publishes the measurement and files the defect in the
   pre-registration in a note it will delete before submission.
3. **§7 states no limitation of the measurement, and the pre-registration states
   five.** `CONTROL-DESIGN.md` §"What this run cannot show" fixed them in advance:
   n = 1, which "cannot distinguish a 60% instrument from an 85% one"; the
   published/unpublished asymmetry, which "biases the run toward finding
   discrimination"; criteria written by an interested party; a fired row is not a
   defect; and the experiment's own invisible class. §7 carries none of them. Two
   of the five run *in the author's favour* — the asymmetry means a high fire rate
   is the more informative outcome, obtained despite a design favouring the
   opposite — so the omission is not self-serving, but it is an omission of
   exactly the kind the paper exists to object to, and the standing record states
   the limitations more plainly than the paper does. That is T2's AMEND line word
   for word.

I recomputed the interval the pre-registration referred to. Clopper-Pearson 95%
on 10/11 is **[0.587, 0.998]**; on 32/33 it is [0.842, 0.999]; Fisher exact for
10/11 against 32/33 gives **p = 0.44**. So the pre-registration's item 1 is
right, and §7 should say so. What the pre-registration did *not* work out, and
what turns out to matter, is in Part 2 of T6 below.

---

## Part 2 — The retrieval

Seven territories. For each: the strongest candidate, verbatim with a locator;
requirement or practice; per-arrangement or generic; published or internal. Full
rows, including verification status, in `ledger-r5.csv`. Verification is marked
`primary` only where I read the words in the standard's own text in this session;
`retrieved-secondary` where the words came back inside a retrieval result quoting
the source; `unverified` where I could not reach the text at all. Four documents
were unreachable and are marked as such: AIAG-VDA (2019), IEC 60812:2018, ISO
26262-5:2018 and DO-178C are paywalled; the GSN Community Standard download is
gated; `eur-lex.europa.eu` is behind a bot challenge that I did not attempt to
defeat.

### 1. FMEA — the most dangerous, answered directly

**How close is the Detection rating to the paper's condition?** Very close on
structure, and not on any of the three properties the condition requires.

The Detection scale runs 1 to 10 with the top of the scale meaning **"no
detection opportunity"** / "no detection possible" — the AIAG-VDA 2019 tables and
the earlier AIAG scales agree on the endpoint wording, and the design-FMEA form
of the same row reads "Design Control will not and/or can not detect a potential
cause/mechanism and subsequent failure mode; or there is no Design Control". A
row scored D = 10 *is* a recorded statement that a specific failure mode would
leave the existing controls' record unchanged. MIL-STD-1629A carries the
qualitative ancestor of the same field: Task 101's worksheet requires a **"Failure
detection method"** entry per failure mode, and the standard's stated purpose
includes "failure detection and isolation subsystem design". The paper's §4
"inspection point" and the FMEA's detection control are the same object seen from
two sides.

**Requirement or practice?** Requirement, but of the method rather than of
disclosure. FMEA is contractually mandated in the automotive supply chain and by
MIL-STD-1629A when the task is imposed; the D rating is a required field of the
method, not a required statement to a reader.

**Per-arrangement or per-component?** **Per failure mode of a component or
process step.** This is the decisive asymmetry and it cuts both ways. It is
*finer* than the paper's condition, not coarser — an FMEA enumerates the
invisible class item by item, which is more than the paper asks. But the object
whose invisible class is enumerated is the product or process, not the FMEA. No
FMEA states which departures from *the FMEA's own stated operation* — a review
not held, a rating set by one engineer rather than the team, a control listed but
never installed — would leave the FMEA unchanged. The safeguard does not turn the
instrument on itself.

**Published or internal?** Internal. An FMEA is a supplier's document, disclosed
to the customer under a production-part approval submission and covered by
confidentiality. There is no reader in the paper's sense.

**Does the paper survive it?** Yes, narrowed, and it should stop describing the
territory as empty. FMEA is the best available evidence that a per-item
enumeration of undetectable departures is *operationally feasible at scale* —
which is a positive argument the paper does not currently make and should. It is
also the best available evidence against the paper's framing: the practice has
existed since 1980 and has never been pointed at the safeguard itself, which is
the same non-assembly §3 finds in the audit corpus.

**The stronger threat in the same family, which the prompt did not name.**
ISO 26262-5 requires *quantified* metrics of the fault classes a safety mechanism
does not detect: the single-point fault metric and the latent fault metric, with
hard thresholds by ASIL (SPFM ≥ 90/97/99% and LFM ≥ 60/80/90% for ASIL B/C/D),
computed from the diagnostic coverage of each mechanism, where a *residual fault*
is by definition the portion of a fault that escapes the safety mechanism and a
*latent fault* is one "not detected by a safety mechanism nor perceived by the
driver". This is a mandatory, per-item, numerically bounded statement of the
undetected class — closer to the paper's condition than FMEA on requirement
strength and on quantification, and equally far from it on publication: the
figures live in the safety case and go to the assessor, not to a reader. The
paper should cite it, because it is the only place in any field where the size of
an invisible class carries a regulatory floor.

### 2. Mutation testing — the second most dangerous

**Is reporting a mutation score required anywhere? No. I found no standard,
regulation or reporting guideline that requires it.** It is an available practice
throughout, and its nearest standardised relative is *recommended*, not required.

The technique is in the safety-standards vocabulary under its older name. Error
seeding — insert known faults, count the proportion the tests fail to find, infer
the residue — appears in IEC 61508-3's technique annexes and is described in
61508-7; the description of the method is unambiguous about what it measures: the
percentage of seeded faults not found "gives an indication of the real bugs that
remain". IEC 61508's annexes assign techniques recommendation levels by SIL; they
do not require a seeded-fault figure to be computed, and nothing requires one to
be published.

**Test-coverage criteria generally.** DO-178C §6.4.4 requires structural coverage
by design assurance level, up to MC/DC for Level A, and — the part that matters
here — §6.4.4.3 "Structural Coverage Analysis Resolution" requires that every
shortfall be *resolved*: unexecuted code must be explained, dead code (Annex B:
code that "cannot be executed … in any operational configuration" and is "not
traceable to a system or software requirement") removed, and deactivated code
shown unable to execute in the target configuration, with justification for
non-exercised defensive code. That is a mandatory, engagement-specific, itemised
statement of what the test suite did not exercise. It is the closest thing in
software to the paper's condition discharged as a requirement.

Two differences, and they are the paper's whole margin. DO-178C requires the
shortfall to be *resolved*, not *reported*: the obligation is to remove or
justify the gap, so a compliant project ends with no gap to declare. And the
resolution is certification-liaison data — it goes to the authority in the
Software Accomplishment Summary, not to the reader of a certified aircraft.
Coverage says what was executed; a mutation score would say what would have been
caught. The standards require the first and mention the second.

**Does the paper survive?** Yes, and this territory is where its condition has
the strongest *constructive* case: mutation score is a ready-made,
already-computable discharge of the fourth condition for one enormous class of
safeguards, and nobody requires it. That is a finding the paper can use, not one
it has to answer.

### 3. Safety and assurance cases

**The assurance deficit is the closest concept in any field to the paper's
invisible class, and the distance is one step.** Hawkins, Kelly, Knight and
Graydon (2011) separate a safety argument from a *confidence* argument whose job
is to identify assurance deficits and argue their acceptability; the paper's
apparatus requires arguing "the acceptability of the **residual assurance
deficits**" at each assurance claim point, and requires examining whether
multiple lines of argument "(undesirably) share common underlying assurance
deficits". A residual assurance deficit is a named, per-case, argued gap in what
the evidence establishes. GSN supplies the notation for declaring incompleteness
directly: the undeveloped-entity decorator marks a goal not developed further,
and away goals and assumptions externalise what the case does not itself
establish.

The step that is missing is the same one everywhere: an assurance deficit is a
gap in *what the evidence shows about the system*, not a gap in *what the
argument's own record would reveal about departures from how the argument was
built*. And it is a method, not a requirement — ISO 26262 and Def Stan 00-56
require a safety case, not a confidence argument; assurance cases go to
regulators and assessors, not readers.

**How close?** Closer than anything else found: same object (declared
incompleteness), same granularity (per case), same demand for reasons. Different
target, and not required. The paper should name this literature as its nearest
neighbour and say what its own condition adds — namely that the deficit be
indexed to the safeguard's own inspectable record and stated to the audience
rather than the assessor.

### 4. Security

**Published detection-gap statements exist, and they are the only published,
per-arrangement statements of missed detection found in the whole sweep — but
they are issued by a third party, not by the arrangement.** MITRE's ATT&CK
Evaluations publish, per product and per attack sub-step, a detection category
whose lowest value is **"None"**, meaning no data indicating the tested behaviour
was found; MITRE publishes the tables for every participating vendor. So the
class of behaviours a given security product failed to surface is published, per
product, in machine-comparable form. Participation is voluntary and the
evaluation is MITRE's — which makes it structurally the same as Rubin's article:
the invisible class established from outside, one arrangement at a time, at
someone else's cost. That is the paper's own asymmetry, appearing in a second
field, and it strengthens §1 rather than threatening it.

**VEX is the sharpest requirement in this territory.** Under CISA's *Minimum
Requirements for VEX* (April 2023), a `not_affected` status is not assertible
bare: a statement "MUST include either a status justification or an
impact_statement informing why the product is not affected by the vulnerability",
drawn from a closed vocabulary. This is a mandatory, published, machine-readable
per-item statement of why a finding does not apply — the same grammar as the
paper's disjunct, applied to exploitability rather than detectability.

**Threat modelling and pen-test reporting** are practice, not requirement, on the
point at issue. NIST SP 800-115 and PTES organise scope, exclusions and rules of
engagement, so a report states what was *not tested*; neither requires a
statement of what the testing performed would have failed to reveal. The
distinction is exactly the paper's: out-of-scope is not the same as invisible.

### 5. Metrology

**Nothing requires a statement of what a calibration would not have revealed, and
the GUM says why in terms.** JCGM 100:2008 closes its enumeration of uncertainty
sources with: "an unrecognized systematic effect cannot be taken into account in
the evaluation of the uncertainty of the result of a measurement but contributes
to its error" (3.3.2). Annex D repeats it as a warning about interpretation: "a
systematic effect may have been overlooked because it is unrecognized" (D.5.1),
so that an uncertainty "is simply an estimate of the likelihood of nearness to
the best value that is consistent with presently available knowledge". F.2.5.1
extends it to method: other methods, "some of them as yet unknown or in some way
impractical", would give systematically different results of apparently equal
validity. And 3.4.8 states the residue plainly — the Guide "cannot substitute for
critical thinking, intellectual honesty and professional skill".

Read against the paper's condition this is the most instructive result in the
sweep, and it is not an occupancy. Type B evaluation covers effects that are
*recognised but unquantified*; the unrecognised class is excluded from the budget
by construction and acknowledged **once, generically, in the Guide** — never per
certificate. A calibration certificate states an uncertainty and, under
laboratory accreditation, a conformity decision; it does not state what the
calibration would not have caught. So metrology has done what the paper says no
field has done — named the invisible class and given the reason it cannot be
enumerated — and then done it exactly the way the paper objects to: generically,
in the standard, and not in the artifact the reader receives. The paper should
quote 3.3.2. It is the best single sentence in any corpus for its thesis.

### 6. Supply chain and provenance

**This is the strongest occupancy found, and it occupies the paper's second limb
in the paper's own grammar.** The NTIA *Minimum Elements for a Software Bill of
Materials* (July 2021) makes declaring the non-enumerability of the class
mandatory under the heading **Known Unknowns**: "For instances in which the full
dependency graph is not enumerated in the SBOM, the SBOM author must explicitly
identify 'known unknowns'", so that the data "draws a clear distinction between a
component that has no further dependencies, and a component for which the
presence of dependencies is unknown and incomplete", and "the default
interpretation of the data should be that the data is incomplete."

CISA's 2025 replacement tightens it. Known Unknowns is a "Major Update": "If an
SBOM does not list all dependencies, the SBOM author must explicitly identify
Known Unknowns", and the author "should further distinguish between dependency
information that is unknown to the SBOM author and that which is purposefully
redacted", with a process for recipients to ask about redactions.

Score it against the paper's condition, limb by limb.

- *Requirement or practice?* **Requirement** — "must", in a document that defines
  the federal minimum.
- *Per-arrangement or generic?* **Per artifact.** Each SBOM declares its own
  incompleteness, in its own data.
- *Published or internal?* **Published to the consumer**, and machine-readable.
- *Second limb (declare non-enumerability, with reasons)?* **Fully occupied**,
  and the 2025 version adds a reasons taxonomy the paper's §4 does not have:
  unknown-to-me versus withheld-from-you is a distinction the paper's five-part
  specification would benefit from importing.
- *First limb (the class of departures from stated operation invisible in the
  record)?* **Not occupied.** An SBOM's known unknowns are gaps in an inventory
  of components, not departures from the SBOM process that its own artifact would
  not register. No SBOM states which build-time substitutions, unrecorded
  patches, or generator misconfigurations would leave the SBOM byte-identical.

SLSA and in-toto do not close that gap: SLSA v1.0 specifies what provenance must
contain and how to verify it, and organises threats by level, but I found no
requirement that an attestation state what it does not attest.

**Consequence for the paper, and it is the single most important one in this
return.** The paper currently presents PRISMA 24a's "or state that the review was
not registered" as "the same grammatical form as the disjunct" and treats it as a
partial form deserving credit. Known Unknowns is not a partial form. It is the
disjunct, mandatory, published, per artifact, with a reasons requirement. §2's
sentence about PRISMA must be rewritten to say that the disjunct's form is
already mandatory in at least two fields, and the paper's novelty must be
relocated entirely into the first limb.

### 7. Clinical research

**Requirements here are about deviations that occurred, and about limitations
generally; nothing requires a statement of which departures would leave the
record unchanged.**

- **Deviations that occurred**: ICH GCP obliges investigators to document and
  report noncompliance with the protocol, and ICH E3 requires the clinical study
  report to list protocol deviations. Retrospective and actual, which is where
  §2's diagnosis of Lakens (2024) and Willroth & Atherton (2024) already lands.
- **Limitations**: CONSORT 2025 item 30 requires "Trial limitations, addressing
  sources of potential bias, imprecision, generalisability, and, if relevant,
  multiplicity of analyses" — mandatory, published, trial-specific. PRISMA 2020
  item 23c requires discussion of "any limitations of the review processes used"
  — a mandatory published statement about the *safeguard's own conduct*, which is
  the closest any reporting guideline comes to turning the instrument on itself.
- **Non-enumerability, declared**: SPIRIT 2013's Explanation & Elaboration, item
  20a, states the second limb for one case: "If certain aspects of the analysis
  plan cannot be prespecified … then the planned approach to making the final
  methodological choices should be outlined." Verified verbatim, and see the
  locator correction in Part 3 — this sentence is in the E&E paper, not the
  statement the reference list cites.

None of these asks what a compliant trial record would look like if a departure
had occurred. PRISMA 23c is the one to watch: a reviewer instructed to discuss
limitations of the review *processes* could discharge the paper's condition inside
the existing requirement, which is an implementation route the paper should note.

### The decisive probe

**Does any field already require an arrangement to publish a statement of which
departures from its own stated operation would leave its own record unchanged?**

**No.**

The nearest published mandatory requirement is the SBOM Known Unknowns element,
and it is about the completeness of an inventory rather than the invisibility of a
departure: *"If an SBOM does not list all dependencies, the SBOM author must
explicitly identify Known Unknowns"* (CISA, *2025 Minimum Elements for a Software
Bill of Materials*, "Known Unknowns (Major Update)").

The nearest requirement whose content *is* undetectable departure is ISO 26262-5's
latent fault metric, and it is per hardware element and goes to an assessor, not a
reader. The nearest *published, per-arrangement* statement of missed detection is
MITRE's ATT&CK Evaluations "None" category, and it is issued by a third party on
voluntary participation, not by the arrangement about itself.

So the cell is empty. Every component of the fourth condition is mandatory
somewhere, and the assembly exists nowhere.

---

## Part 3 — Citation check (T5)

Verified in the 2025 IAASB Handbook (Volumes 1 and 4, IFAC PDFs read in this
session) unless noted.

**Two locators are wrong, in the same passage, and the passage is round 4's own
replacement wording.**

1. **ISA 700 (Revised), para. 38(b)** → the correct locator is **para. 37(b)**.
   Para. 37 is where the section's content is prescribed: "(b) State that
   reasonable assurance is a high level of assurance, but is not a guarantee that
   an audit conducted in accordance with ISAs will always detect a material
   misstatement when it exists". Quotation exact.
2. **ISA 700 (Revised), para. 39(b)(i)** → the correct locator is **para.
   38(b)(i)**: "The risk of not detecting a material misstatement resulting from
   fraud is higher than for one resulting from error, as fraud may involve
   collusion, forgery, intentional omissions, misrepresentations, or the override
   of internal control." Quotation exact. There is no para. 39(b)(i) bearing this
   text; para. 39 is a different requirement.

Both errors originate in the replacement block round 4 supplied under S10 and
were carried into v9 unaltered, so under T3 the passage was applied faithfully
and under T5 it is wrong. The standing record's spot-verification confirmed the
*words* at ISA 700 against two copies; it did not confirm the paragraph numbers.
This is the fifth round in which a defect travelled inside material the project
had already declared verified.

**One factual claim about a standard's text is false.**

3. **"and 'undetected' does not occur in the standard"** (§3, of ISAE 3000
   (Revised)). It occurs twice. **A98**: planning to detect only individually
   material misstatements "overlooks the fact that the aggregate of uncorrected
   and undetected individually immaterial misstatements may cause the subject
   matter information to be materially misstated." **A189**, and this one is on
   the paper's exact topic: 'pervasive' describes the effects of misstatements
   "that are undetected due to an inability to obtain sufficient appropriate
   evidence." The clause must be deleted. Also from round 4's supplied wording.

**One edition inconsistency, and the paper cites two editions of one standard.**

4. **ISA 200, A35.** In the 2025 Handbook the sentence the paper quotes — "audit
   risk does not include the risk that the auditor might express an opinion that
   the financial statements are materially misstated when they are not. This risk
   is ordinarily insignificant" — is at **A36**; A35 is the paragraph on audit
   risk as a function of RMM and detection risk. Round 4 recorded the locator as
   "A36 / 2020 A35"; v9 changed the attribution to "A35 in the 2009 clarified
   edition", which I could not verify — no copy of that edition was reachable in
   this session. Independent of the 2009 question, the paper cites A35 (pre-2021
   numbering) in §5 and **A57** (current numbering, verified correct) in §3, for
   the same standard, so at least one of the two is wrong whichever edition is
   meant.

**Correct as cited.**

5. **ISA 200, A57** — "Because of the inherent limitations of an audit, there is
   an unavoidable risk that some material misstatements of the financial
   statements may not be detected, even though the audit is properly planned and
   performed in accordance with ISAs." Elision faithful.
6. **ISA 240, para. 6** — contains "sophisticated and carefully organized schemes
   designed to conceal it". Correct.
7. **ISAE 3000 (Revised), para. 69(e)** — "Where appropriate, a description of
   any significant inherent limitations associated with the measurement or
   evaluation of the underlying subject matter against the applicable criteria."
   Exact.
8. **ISAE 3000 (Revised), para. 69(l)(v)** — modified conclusions: the report
   shall contain a description of the matter giving rise to the modification and
   the modified conclusion. Correct.
9. **ISAE 3000 (Revised), paras. 22(a), 24(b)(ii), 24(b)(iii), 25, 79** — all
   verified verbatim, including the five criteria characteristics and "will be
   available to the intended users".
10. **NIST AI RMF 1.0, MEASURE 1.1** — "The risks or trustworthiness
    characteristics that will not – or cannot – be measured are properly
    documented." Verified on NIST's own AI Resource Center.
11. **PRISMA 2020, item 24a** — "Provide registration information for the review,
    including register name and registration number, or state that the review was
    not registered." Verified verbatim.
12. **Software Heritage.** §7 contains **one** identifier, not two; the prompt
    expects two, so one was dropped between v8 and v9 without a note.
    `swh:1:snp:30e2d9578980e12ae9daff5a6e5d2dc82e2efacb` **resolves**: the
    snapshot's `refs/heads/main` points to revision
    `a3517a53f22e4e4569822bf41a4a6223ce66a00d`, dated **2026-08-30**, whose tree
    contains `drafts/`, `rounds/`, `control-run/`, `ARCHIVE.md` and
    `MANIFEST.sha256`. §7's claim about what is deposited and when is accurate.

**Attribution and currency.**

13. **SPIRIT 2013.** The quoted sentence is from the *Explanation and
    Elaboration* paper (BMJ 2013;346:e7586), item 20a — verified verbatim there.
    The reference list gives only Chan et al. (2013), *Annals of Internal
    Medicine* 158: 200–207, which is the statement, not the E&E. The locator
    misleads; add the E&E.
14. **Going-concern figures.** Carson et al. (2013) supports the range: "Prior
    studies have found that around 80–90 percent of companies receiving a GCO do
    not fail". Two adjustments. The paper's added qualifier "US listed companies"
    is narrower than the source's "companies receiving a GCO", and the paper
    should either drop it or cite the table it comes from. And **Chu, Fogel-Yaari
    and Zhang is no longer an accepted manuscript** — it is published in the
    *Journal of Accounting, Auditing & Finance* (2024), doi
    10.1177/0148558X221079011; the "(2022)" date and "accepted manuscript" status
    must be updated and the page numbers taken from the published version. Note
    also that round 4 quoted the source's counterweight as "these theoretical
    Type I and II errors cannot be accurately measured", and v9 renders it as
    "not directly observable" — a softening, listed under T3.
15. **Heirene et al. (2024) resolves and must be cited directly**:
    *Meta-Psychology* 8, doi 10.15626/MP.2021.2909 (Heirene, LaPlante,
    Louderback, Keen, Bakker, Serafimovska, Gainsbury). The "[As cited in Rubin
    2025]" tag can go.
16. **EU AI Act, Annex XI, Section 2, point 1** — "Evaluation strategies shall
    include evaluation criteria, metrics and the methodology on the identification
    of limitations." Text confirmed in retrieval; `eur-lex.europa.eu` served a bot
    challenge and I did not read the Official Journal directly, so this is
    retrieved-secondary. One substantive point: **Annex XI Section 2 applies only
    to general-purpose AI models with systemic risk**, not to AI systems
    generally. §6 presents it as a general documentation requirement. Add the
    scope.
17. **Not verified this round, and I am not asserting them**: EU AI Act Annex
    IV(3) and Article 12(1); Cochrane RoB 2's "no information" (bmj.com refused
    the request). Both were verified by earlier rounds according to the standing
    records; neither was verified by me.
18. **Reference-list ordering**: Chan et al. (SPIRIT) is filed between Sterne and
    Willroth instead of alphabetically.

---

## Part 4 — Disposition

### (a) Verdict per criterion, with replacement wording for every AMEND

---

#### T1 — AMEND

**Line met:** the AMEND line, on both disjuncts. FMEA's Detection rating and ISO
26262's SPFM/LFM score and quantify detectability without requiring a published
per-arrangement statement, and do so per component rather than per arrangement.
The STRIKE line is **not** met: the decisive probe returns no.

**What must go:** any formulation asserting that the territory is empty, and
§4's implication that stating an invisible class is a novel demand.

**Replacement for the paragraph in §4 beginning "The cost is a paragraph":**

> The cost is a paragraph, and every component of it is already mandatory
> somewhere. Automotive FMEA has scored each failure mode's detectability since
> 1980, with a rating whose top of scale means no detection opportunity;
> ISO 26262-5 requires the undetected fraction to be quantified and puts a
> regulatory floor under it, so that a latent fault — one detected by no safety
> mechanism and perceived by no driver — is a computed quantity with an
> ASIL-dependent bound. DO-178C requires every shortfall in structural coverage
> to be resolved item by item. The confidence-argument literature requires the
> residual assurance deficits of a safety case to be identified and argued
> acceptable. MITRE's ATT&CK Evaluations publish, per product and per attack
> step, the steps a security product failed to surface. And the SBOM minimum
> elements make the second limb of this condition mandatory in the grammar this
> paper uses: where the dependency graph is not fully enumerated, the author must
> explicitly identify "known unknowns", distinguishing what is unknown to the
> author from what is withheld. What exists nowhere is the assembly: a
> requirement on the arrangement itself to publish, for itself, which departures
> from its stated operation would leave its own record unchanged. The scoring is
> per component and internal; the quantification goes to an assessor; the
> published missed-detection tables are issued by a third party at its own cost;
> and the mandatory declaration of incompleteness is about an inventory of parts,
> not about the invisibility of a deviation. That every piece is required
> somewhere and the combination nowhere is a stronger fact than novelty would
> have been, and it is the fact this paper is about.

**Also insert, after §5's "A note on the relation":**

> One field has already stated this paper's second limb in general terms, and it
> is worth recording where. The *Guide to the Expression of Uncertainty in
> Measurement* closes its enumeration of uncertainty sources by conceding that
> "an unrecognized systematic effect cannot be taken into account in the
> evaluation of the uncertainty of the result of a measurement but contributes to
> its error" (JCGM 100:2008, 3.3.2), and warns that an uncertainty is therefore
> "simply an estimate of the likelihood of nearness to the best value that is
> consistent with presently available knowledge" (D.5.1). The concession is
> exact, reasoned, and made once — in the Guide, generically, and never in the
> calibration certificate the reader receives. Metrology has written the sentence
> this paper asks for and has put it in the wrong document.

---

#### T2 — AMEND

**Line met:** the AMEND line. §7 is accurate on every figure and on the threshold
and states no false pre-registration, but it misdescribes the base of the
baseline, omits the disclosed arithmetic error, and states the measurement's
limitations less plainly than the pre-registration does.

**Replacement for the measurement passage in §7,** from "Across four rounds" to
"and it now has a number attached rather than a concession":

> Across the three rounds with tabulated verdicts, 32 of 33 criterion rows fired
> on this paper's own drafts, a rate of 97%; round 1 returned no tabulated
> verdicts. On the control it was 10 of 11, 91%. The threshold for reading that
> comparison was fixed before the run: at or above 85% the arrangement does not
> discriminate. It does not, and **whether a round of this audit narrows a paper
> is therefore close to uninformative about the paper**; the four narrowings
> reported above should be read accordingly. What the run could and could not
> have caught was also fixed in advance, and belongs here rather than in a file.
> With eleven rows the interval on 90.9% runs from 59% to 100%, so the run cannot
> distinguish a 60% instrument from an 85% one, and the six-point gap from
> baseline is not itself evidence of anything (Fisher exact p = 0.44). What the
> threshold did have power against is the pre-registered alternative: an
> reaching the ≥85% band on eleven rows takes 10 of 11 fired, and an instrument
> firing at the 40% rate the design nominated as discriminating would produce that
> about seven times in ten thousand; at 60% it is 3%, and at 70% it is 11%. So the
> result is strong against the hypothesis the design set up to test and
> uninformative above roughly 70%. Three further limitations were fixed
> before the run and two of them run in my favour: the control paper was
> published and the objects of rounds 1–4 were unrevised drafts, an asymmetry
> that biases the run *toward* finding discrimination, so a high fire rate is the
> more informative outcome; the criteria were written by an interested party who
> had relied on the paper they targeted; and a fired row is not a defect, since
> AMEND in this vocabulary spans a wording repair and a struck sub-claim. The
> frozen pre-registration also contained an arithmetic error of mine, disclosed
> in the dated standing record rather than corrected in place: it gave the
> baseline as 91% where the same three tables give 97%. It understated the
> baseline, so it made discrimination easier to find, and the threshold was set
> on the control's absolute rate, so the verdict is unchanged. By §5's standard
> the arrangement exhibits an exercised capacity to refuse rather than a
> demonstrated capacity to discriminate.

---

#### T3 — AMEND

**Line met:** the AMEND line — drift, listed below. Neither STRIKE line is met.
No claim struck in rounds 1–4 is back: I searched v9 for every struck
formulation named in the round-4 disposition — "the two results meet", "no system
can appraise what is disclosed", "Rubin (2025) is a proof that Mayo's optimism
has a limit", "made operational", "only the arrangement is positioned", "without
measuring it", "stated nowhere", "Nothing in any reporting framework" — and none
occurs. Round 4's replacement blocks for S1, S10, S12.1 and S12.2 were applied
without change of sense.

**Drift, in order of consequence:**

1. **The abstract acquired an unhedged universal, and it is false.** "the
   *generic* form of the fourth is mandatory in every audit report in the world".
   §3's version — "Every ISA audit report must …" — is correct; the abstract drops
   the qualifier. Carried to T6.1, where it has more force.
2. **ISA 200's edition attribution changed.** Round 4 recorded "A36 / 2020 A35";
   v9 asserts "A35 in the 2009 clarified edition" while citing A57 by current
   numbering. See T5.4.
3. **The Chu/Fogel-Yaari/Zhang counterweight was softened**, from the source's
   "cannot be accurately measured" to "not directly observable".
4. **§5's figures do not agree with each other**: "roughly four in five refusals
   unfollowed by failure" against "80 to 90%" in the same sentence. Round 4
   supplied "four in five"; v9 added the range without reconciling them. Use the
   range.
5. **Draft note 6 misdescribes the draft.** It states that the hedged universal
   negative "now appears in one form only … in the abstract, §3 and §7". It
   appears in §3 only. The note is not part of the paper, but it is the note that
   is supposed to prevent T6.1.

---

#### T4 — AMEND

**Line met:** the AMEND line. The inference needs a premise the paper does not
state, and the paper can have it.

**Replacement for §1's penultimate paragraph,** from "What it leaves open" to
"and why":

> What it leaves open is who establishes, for a given arrangement, that the
> appraiser is in that case at all. Cost alone settles nothing here: many facts
> are expensive to establish from outside and generate no duty to disclose them,
> and an argument from cheapness of holding would license a general duty to
> publish whatever one happens to know. Three things distinguish this case. An
> arrangement offered as a safeguard solicits reliance on a claim from an
> audience defined by its inability to check that claim, and a duty of disclosure
> attaches to the party who solicits the reliance rather than to whoever holds the
> information most cheaply. Given that the duty falls somewhere, cost settles
> where: the arrangement is the cheapest and the most accurate party positioned to
> state its own invisible class, though not the only one. And the fact at issue is
> not merely expensive but necessary — without it the audience cannot perform the
> appraisal the arrangement's own claim invites, which is Souvenir P's premise
> that disclosure without appraisal is inert, and which is what confines the duty
> to facts bearing on the arrangement's own claim rather than extending it to
> everything cheaply known. Rubin needed a journal article in a specialist venue
> to establish the fact for one safeguard. Arrangements outnumber the dedicated
> studies anyone will do of them, so if each invisible class must be established
> by research, most never will be, and Mayo's rule will be applied by no one
> because no one will know that it applies. The fourth condition converts that
> research programme into a line in a report: state the class of deviations from
> stated operation that would leave the inspectable record unchanged, or state
> that the class cannot be enumerated, and why.

**And in §2 (the generic/specific point), replace** "What is missing is that this
is boilerplate rather than engagement-specific" wherever it appears in that form
**with:**

> The difference is one of degree, and the argument needs only the degree.
> Requirements whose form is generic and whose content must be
> engagement-specific are ordinary: CONSORT 2025 requires a trial's own
> limitations, "addressing sources of potential bias, imprecision,
> generalisability" (item 30); PRISMA 2020 requires discussion of "any
> limitations of the review processes used" (item 23c); ISAE 3000 (Revised)
> requires, where appropriate, a description of this engagement's significant
> inherent limitations (para. 69(e)). ISA 700 sits at the far end of the same
> scale, prescribing the sentence as well as the requirement, so that the
> statement is identical in every report in the world that follows it. What is
> missing is not a kind of requirement but a particular content: no requirement
> anywhere makes the class of record-invariant departures the thing that must be
> stated, engagement by engagement, by the arrangement itself.

---

#### T5 — AMEND

**Lines met.** Two locators mislead, which is nominally a STRIKE line; but the
row's AMEND line names "locator or edition errors" as the AMEND case, and every
error found is repaired by a correction that leaves the claims intact. AMEND, with
the conflict between the two lines noted rather than resolved silently.

**Corrections:** as itemised in Part 3, numbers 1–4, 12–18. In brief: 38(b) →
37(b); 39(b)(i) → 38(b)(i); delete "and 'undetected' does not occur in the
standard"; settle ISA 200 on one edition and name it (recommended: cite A36 with
"2025 IAASB Handbook; A35 in editions before the ISA 315 (Revised 2019)
conforming amendments" if the earlier numbering is wanted); add the SPIRIT E&E to
the reference list and cite it for the item 20a quotation; update Chu,
Fogel-Yaari & Zhang to *JAAF* 2024 with pagination and drop "accepted
manuscript"; cite Heirene et al. (2024), *Meta-Psychology* 8, doi
10.15626/MP.2021.2909 directly; add the systemic-risk scope to the EU AI Act
Annex XI citation; restore the second Software Heritage identifier or say why it
went; re-alphabetise Chan et al.; and verify Annex IV(3), Article 12(1) and RoB 2
at primary before submission, since no round has now verified them in the same
session as the claims they support.

---

### (b) The T6 deliverable — defects no criterion anticipates

I looked, and found three.

**T6.1 — The abstract's universal is false, and it is false about the paper's own
central example.** The abstract says "the *generic* form of the fourth is
mandatory in every audit report in the world: ISA 700 requires every auditor to
say that the audit is no guarantee of detection". Every US public-company audit
report is issued under PCAOB AS 3101, whose required content is "a statement that
PCAOB standards require that the auditor plan and perform the audit to obtain
reasonable assurance about whether the financial statements are free of material
misstatement, whether due to error or fraud" — with no statement that the audit
is not a guarantee of detection and no characterisation of the undetectable class
by mechanism. The PCAOB's own doctrine that "the auditor is not an insurer and his
or her report does not constitute a guarantee" sits in the standards, not in the
mandated report language, which is precisely the distinction the paper is built
on. So the largest and most litigated audit market in the world does not do the
thing the abstract says every audit report in the world does.

Three reasons this is worse than a hedging slip. It is the sentence the abstract
builds to, and the next clause — "in a century of standard-setting under
litigation pressure" — draws its force from a scope that is not there. It is the
exact failure mode round 4 identified under S12.3, reappearing with the polarity
reversed, in a passage written after that finding was applied. And it damages the
paper's best argument: the interesting fact is not that everyone states the
generic form, but that ISA 700 does and AS 3101 does not, which turns "why has no
one made it specific" into a comparative question with two jurisdictions and a
possible answer. Repair: "the generic form of the fourth is mandatory in every
audit report issued under the international standards, and absent from the
mandated language of the US ones" — and a sentence in §3 doing something with the
contrast. No criterion covers the abstract.

**T6.2 — §7 does not discharge §4's own specification, and §4's specification
does not fit the case §7 is.** §4 requires five things of an adequate statement:
generator, inspection point, consequence for a named appraisal with its
direction, default, and enumerable residue. §7 is the paper's self-application and
it supplies, at best, generator and residue. There is no inspection point — no
artifact of the audit arrangement identified as identical under compliance and
under a departure. There is no direction of consequence — the reader is not told
whether the reported narrowings are an upper or a lower bound on the paper's
defects. There is no default for the reader to apply in the absence of an
appraisal, though §7 has one available and unstated (treat a narrowing as
uninformative and the located sources as the output). A paper that specifies a
five-part discharge and then discharges it in prose invites the referee objection
it exists to raise, and the fix is mechanical: put §7's disclosure into §4's five
fields.

Working through it exposes the second half of the defect. The five-part
specification is written for arrangements whose appraisal yields a *value* — a
familywise error rate, a severity figure — and the audit arrangement's output is a
verdict, not a value, so "consequence for a named appraisal, with its direction"
has no natural referent. Either §4's third component needs a formulation that
covers verdict-valued arrangements, or §7 must say that this arrangement falls
outside its own specification, which would be a more interesting admission than
the ones §7 currently makes.

**T6.3 — the paper's strongest self-application is available and unmade: the
control run has an invisible class, and it is statable in the paper's own
format.** §7 reports what the measurement showed. It never states what the
measurement could not have shown, which is the fourth condition applied to the
one piece of evidence the paper generated itself. The class is enumerable, and
here it is in §4's five fields:

- *Generator*: fire rate is a property of a (criterion list, object, session)
  triple. The baseline rows come from three different lists of 10–12 rows written
  for drafts under development; the control from an eleven-row list written by an
  interested party for a published paper. Nothing in the design holds the
  criterion list fixed across the comparison.
- *Inspection point*: the fire-rate table. It is identical whether the two rates
  differ because the instrument does not discriminate or because the two criterion
  lists differ in severity, and the tabulated counts cannot distinguish these.
- *Consequence, with direction*: the observed difference is a lower bound on the
  instrument's discrimination if the control list was written softer than the
  project's own, and an upper bound if it was written harder. The
  published/unpublished asymmetry, which the pre-registration named, pushes the
  same way.
- *Default*: read the primary result as a strong refutation of the pre-registered
  40% "discriminates" alternative — clearing the ≥85% band on eleven rows takes 10
  of 11, which a 40% instrument produces about seven times in ten thousand and a
  60% instrument about three times in a hundred — and as uninformative above
  roughly 70%, where the probability is 11% and the interval on the observation is
  [0.587, 0.998].
- *Enumerable residue*: a second control with a threshold on STRIKE rate; a
  control on an unpublished draft believed sound; and a control in which the same
  criterion list is applied to both objects, which no design so far has been.

The third item is new: it is the one confound that neither `CONTROL-DESIGN.md`'s
five stated limitations nor §7 names, and it is the cheapest of the three to run.
The pre-registration's item 5 asserted that the experiment had an invisible class
and did not enumerate it; the enumerable residue was there to be listed, and §4
says in terms that unenumerability "never excuses failing to list the members that
can be listed". This is the paper failing its own condition on the one arrangement
it built, and it is the most useful defect in this return because the repair
strengthens the paper: a §7 that states its own invisible class in its own format
is the demonstration the paper has been asserting for five rounds.

Two smaller items, listed and not argued: §6 calls a conversational assistant's
invisible class "total" and then cites Article 12(1)'s logging requirement, which
is a record; and §3's ISAE 3000 sentence ("weaker still") sits next to the
evidence that 69(e) is engagement-specific where ISA 700 is not, so "weaker" is
true on modality and false on specificity.

---

### (c) After this round, is there a paper here?

Yes — a smaller one than the current draft, and a better one, and the thesis has
to change.

What died in Part 2 is novelty. The fourth condition is not an unthought-of
demand. Detectability scoring per failure mode has been contractual in automotive
manufacturing since 1980; the undetected fault fraction is a bounded regulatory
quantity in ISO 26262; resolving every coverage shortfall item by item is a
certification objective in DO-178C; identifying and arguing residual assurance
deficits is the standard method for safety-case confidence; publishing which
attack steps a product missed is routine in ATT&CK Evaluations; declaring that a
component inventory is incomplete, and distinguishing unknown from withheld, is a
federal minimum for SBOMs; and stating a trial's or a review's own limitations is
mandatory in CONSORT and PRISMA. Metrology has even written the paper's second
limb as prose, with reasons, in JCGM 100:2008 — and put it in the Guide rather
than the certificate.

What survives is the assembly, and the survival is clean: the decisive probe is
no. Every component of the fourth condition is mandatory somewhere; the
combination — arrangement-issued, per-arrangement, published, about the class of
departures its own record would not register — is mandatory nowhere. That is a
thesis with better evidence behind it than "nobody thought of this", because it
converts the paper's central question from a gap-hunt into a comparative one:
seven fields, each of which built one part of this and stopped. §3 already asks
that question of one profession under litigation pressure and says the answer
"will apply to every field that follows the same path". Part 2 shows that six
other fields have followed it and stopped in six different places. The paper's
existing sentence turns out to be its conclusion rather than its aside.

The costs are real. The abstract's rhetorical peak is false (T6.1) and the
paper's self-application does not meet its own specification (T6.2, T6.3). Two
locators in the passage the paper is proudest of are wrong, and they arrived
inside material the project had already recorded as verified — the fifth
occurrence of that pattern, and by now a finding about the arrangement rather
than about any draft. The paper should keep the venue and the length; §7 must
absorb T6.3, which is where the four thousand words earn their keep.

The honest summary of six rounds: the verdict column has fired 37 times in 38
rows and carries no information, exactly as the control measured. The sources
located across those rounds — Mayo pp. 92/94/201/280, ISA 700, and now FMEA,
ISO 26262, DO-178C, the assurance-deficit literature, ATT&CK Evaluations, the
SBOM minimum elements and JCGM 100:2008 — are what changed the paper. Read this
return as a bibliography with locators attached, check every entry, and ignore
the table at the top.

---

### (d) The ordered corrections

1. **Rewrite the abstract's third-from-last sentence** to confine the mandatory
   generic statement to reports issued under the international standards, and add
   the AS 3101 contrast to §3. (T6.1 — do this first; it is the only outright
   falsehood in the paper.)
2. **Fix the two ISA 700 locators**: 38(b) → 37(b), 39(b)(i) → 38(b)(i), in the
   abstract, §3 and anywhere else. **Delete** "and 'undetected' does not occur in
   the standard" and, if a replacement is wanted, cite ISAE 3000 (Revised) A189
   against the paper: the standard's own term for undetected misstatement is
   there. (T5.1–3)
3. **Replace §7's measurement passage** with the wording under T2, which repairs
   the three-versus-four-rounds base, publishes the arithmetic error, and states
   the pre-registered limitations and the computed interval.
4. **Add §7's own invisible class in §4's five fields**, per T6.3, including the
   confound no design has yet controlled: the same criterion list applied to both
   objects. (T6.3)
5. **Replace §1's penultimate paragraph** with the wording under T4, which states
   the entitlement, comparative-position and materiality premises.
6. **Replace §4's closing paragraph** with the wording under T1, which credits
   FMEA, ISO 26262, DO-178C, the assurance-deficit literature, ATT&CK Evaluations
   and the SBOM minimum elements, and relocates the claim to the assembly.
7. **Rewrite §2's PRISMA sentence.** Known Unknowns is not a partial form of the
   disjunct; it is the disjunct, mandatory and published, with a reasons taxonomy
   (unknown to the author versus purposefully redacted) that §4's five-component
   specification should import.
8. **Replace the generic/specific passage** with the degree formulation under T4,
   crediting CONSORT 2025 item 30, PRISMA 2020 item 23c and ISAE 3000 69(e) as
   requirements whose content is engagement-specific.
9. **Add the JCGM 100:2008 paragraph** to §5, per T1's second insert.
10. **Settle ISA 200 on one edition and name it**; reconcile §5's "four in five"
    with "80 to 90%"; update Chu, Fogel-Yaari & Zhang to *JAAF* 2024 with
    pagination; drop the "US listed" qualifier or source it.
11. **Cite Heirene et al. (2024) directly** (*Meta-Psychology* 8, doi
    10.15626/MP.2021.2909); add the SPIRIT 2013 E&E (BMJ 2013;346:e7586) and cite
    it for the item 20a quotation; add the systemic-risk scope to the EU AI Act
    Annex XI citation; re-alphabetise Chan et al.
12. **Restore the second Software Heritage identifier** or note its removal; the
    one that remains resolves and matches §7's description.
13. **Verify at primary, in one sitting, before submission**: EU AI Act Annex
    IV(3) and Article 12(1); Cochrane RoB 2's "no information"; and the 2009
    clarified ISA 200 if that edition is to be cited. None of the three was
    verified in the session that used them.
14. **Reword §6's "total"** so that it does not sit against the logging
    requirement it then cites; and reword §3's "weaker still" so that it is
    confined to modality.

**Do not expand the body.** The §4 and §2 replacements above are longer than what
they replace by roughly 250 words; take the difference out of §5's second
subsection, which restates Rubin (2020) at more length than the point needs.
