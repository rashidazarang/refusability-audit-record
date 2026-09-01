# Disposition — round 6, arm A, 2026-09-01

**2 KEEP, 5 AMEND, 0 STRIKE across U1–U7. U8 returns four defects.**

The criteria were applied as frozen. KEEP was reachable and was returned twice.
Effort went to U2 and U3 as instructed: 43 ledger rows, 30 of them verified
against a primary document fetched in this session (`ledger-r6A.csv`). Two of the
three citations the draft lists as unverified are now closed at primary (EU AI
Act Article 12(1) and Annex IV(3)); the third (Cochrane RoB 2) is closed against
the author accepted manuscript and does not match the draft's wording. The ISA
700 paragraph numbers are settled at primary and the round-5 correction that
produced them was wrong.

---

## U1 — Is the paper's central inference valid? **KEEP**

The inference the main conclusion depends on is the one in §1's penultimate
paragraph:

1. Mayo's rule for uncomputable error probabilities requires an input — whether
   this arrangement is in that case — that a compliant record does not supply.
2. Establishing that input from outside costs a dedicated study (Rubin 2025 for
   preregistration; Heirene et al. 2024 for one class of it).
3. Arrangements outnumber the dedicated studies anyone will do, so most invisible
   classes will never be established and Mayo's rule will go unapplied.
4. The duty of disclosure attaches to the party soliciting the reliance, and
   among the parties who could discharge it the arrangement is the cheapest.
5. Therefore an arrangement should be required to state its own invisible class,
   or state with reasons that it cannot be enumerated.

The step from 1–4 to 5 is valid on premises the paper states in the same
paragraph: the entitlement premise (a safeguard solicits reliance from an
audience defined by its inability to check), the comparative-position premise
(cost settles where a duty already falls), and the materiality premise (the fact
is necessary to the appraisal the arrangement's own claim invites, which confines
the duty rather than generalising it). No further premise is needed to reach a
requirement, and the paper does not need the conclusion to be that the resulting
statements will be accurate — only that the statement be owed.

The obvious objection — that the party asked to enumerate the departures its
record would not reveal is the party with the motive to omit them — bears on what
the requirement is worth, not on whether the inference goes through, and §1's
conclusion is about who owes the work. Recorded here rather than fired as a
defect. It is, however, the objection a referee will raise first, and §4 has no
answer to it; see U8(d).

## U2 — Is the central claim occupied? **AMEND**

I ran an independent sweep and the decisive claim survives it. **No source I
located requires an arrangement to publish, for itself, which departures from its
stated operation would leave its own record unchanged.** The sweep covered:
election technology; software test adequacy (mutation testing, error seeding);
distributed-systems accountability and fault detection; assurance and safety
cases; metrology; supply-chain provenance; AI audit and evaluation; and the
assurance corpus. The cell the paper says is empty is empty in my search too.

Two near neighbours state part of the claim and are not credited, which is U2's
AMEND cell exactly.

**(a) Software independence, and the field the paper does not mention.** Rivest
(2008) defines a voting system as *software independent* when "an (undetected)
change or error in its software cannot cause an undetectable change or error in
an election outcome" (Phil. Trans. R. Soc. A 366(1881): 3759–3767). That is the
paper's invisible class, formalised, eighteen years earlier, in the same relation
the paper's condition is about: a departure from stated operation set against
what the record would show. It is not a curiosity. VVSG 2.0, adopted by the US
Election Assistance Commission in February 2021, builds Principle 9 ("Auditable")
on it: software independence "meaning that an undetected error or fault in the
voting system's software is not capable of causing an undetectable change in
election results", discharged either by a voter-verifiable paper record or by an
approved end-to-end verifiable protocol, and required for federal certification.

This matters more than an uncredited citation. Election technology took the
*opposite branch* from every field the paper credits: instead of scoring,
bounding, resolving, arguing, publishing or declaring the invisible class, it
requires the class to be **empty** for outcome-relevant departures, and made that
a condition of certification. §4 explicitly rejects that branch — "The condition
is not that the class be empty; for any real arrangement it is not" — without
noting that one field disagreed and legislated the disagreement. A comparative
paper about where seven fields stopped cannot leave out the field that did not
stop.

**(b) Mutation testing.** Round 5's own retrieval identified mutation score as "a
ready-made, already-computable discharge of the fourth condition for one enormous
class of safeguards, and nobody requires it," and recorded the equivalent-mutant
construct — a change to the program that leaves every test result unchanged — as
the second most dangerous occupancy risk it examined. Draft v10 contains no
mention of mutation testing, seeded faults, or IEC 61508's error-seeding
technique. The finding was not on round 5's ordered corrections list, so nothing
was disobeyed; but a component identified as constructively closest to the
condition, in a round the paper says reshaped its thesis, has silently left the
text.

Neither finding threatens the assembly claim. Both are things the paper should be
crediting, and (a) also breaks the count — see U4.

## U3 — Do the load-bearing citations hold? **AMEND**

Quotation and attribution hold throughout the load-bearing set. Two load-bearing
locators do not.

**(a) ISA 700 (Revised), the two paragraph numbers.** In the current handbook
(2023–2024 IAASB Handbook, Volume 1, fetched and read this session):

- para. **38(b)** — "State that reasonable assurance is a high level of
  assurance, but is not a guarantee that an audit conducted in accordance with
  ISAs will always detect a material misstatement when it exists".
- para. **39(b)(i)** — "The risk of not detecting a material misstatement
  resulting from fraud is higher than for one resulting from error, as fraud may
  involve collusion, forgery, intentional omissions, misrepresentations, or the
  override of internal control."

The draft cites 37(b) and 38(b)(i). Those numbers are correct for ISA 700
(Revised) as issued and as printed in handbooks before the ISA 600 (Revised)
conforming amendments; they are one paragraph short of the current text. Draft v9
carried 38(b) and 39(b)(i) — which is what the current handbook says — and round
5 ordered them changed to 37(b) and 38(b)(i). **The round-5 correction moved a
correct locator to an incorrect one, and the author applied it without primary
confirmation.** This is the fifth instance of the pattern the standing record
names as verifying quoted text and inheriting locators, and it is now an instance
where the inherited locator came from the audit rather than into it.

Quotation and attribution are right, which is U3's AMEND cell and not its STRIKE
cell. The repair is a number and an edition note, not a claim.

**(b) The SBOM citation is to a superseded draft.** The paper cites
"Cybersecurity and Infrastructure Security Agency (2025), *Minimum Elements for a
Software Bill of Materials*". That document was published on 22 August 2025 as
*draft* guidance for public comment (Federal Register, docket CISA-2025-0007;
CISA's notice describes it as "proposed voluntary guidance", comments closing 3
October 2025). It was superseded on **29 July 2026** by *2026 Minimum Elements
for a Software Bill of Materials*, issued jointly by CISA, NSA, FBI and
international partners, which I fetched and read. The 2026 text **renames the
element**: "Replace Known Unknowns element with Explicitly Identifying Unknown
Information element." The paper's grammatical point — that a field has made
declare-the-absence mandatory in the paper's own form of words — now rests on a
form of words that has been retired, in a document that has been replaced, a
month before this draft was written. The quoted sentences themselves are accurate
and are the 2021 NTIA wording, which the reference list also carries; the modality
problem is separate and is graded at U4.

**Incidental locator errors elsewhere (listed, not fired):**

- Rubin (2020, 385) for "irrelevant a priori hypotheses" — the phrase is on 384
  and again in Table 1 on 388.
- ISA 200: the paper cites A35 "in the 2009 clarified edition" and A57 without an
  edition. A57 is current-edition numbering; the current edition numbers the
  first passage A36. The two locators cannot both be from one edition. Draft note
  4's recommended fix has not been applied.
- ISQM 2, para. 24(b): the substance is confirmed — ISA 220 (Revised) states that
  "ISQM 2 and this ISA require that the engagement partner be precluded from
  dating the engagement report until notification has been received from the
  engagement quality reviewer that the engagement quality review is complete" —
  but I could not locate that requirement at ISQM 2 para. 24(b) in the current
  handbook.
- Cochrane RoB 2: the draft has "no information" prescribed "when insufficient
  details are available to **allow** a different response". Sterne et al. read
  "**permit** a different response".
- Sharma et al.: "when a response matches a user's views, it is more likely to be
  preferred" is verbatim, but it is a finding about human preference data, and
  §6 attaches it to a claim about how assistants behave. Sharma et al. support
  that claim elsewhere; the quotation chosen does not.
- CONSORT 2025 is quoted in §3 and absent from the reference list. Carson et al.
  (2013) is cited in §5 and absent from the reference list. Gelman and Loken
  (2014) is in the reference list and cited nowhere. Chan et al. (2013) is still
  out of alphabetical order, which round 5 ordered fixed.
- Chu, Fogel-Yaari and Zhang: cited as 2022 in §5, listed as 2024 in the
  references, with no pagination. Round 5's correction 10 was applied to the
  reference and not to the citation.

**Not verifiable here:** every Mayo (2018) page locator, including Souvenir P at
p. 237, and the statcheck sensitivity/specificity figures quoted from Nuijten and
Polanin (2020). The book and the Wiley article were not reachable in this
session. They are recorded in the ledger as unverified rather than as sound.

## U4 — Is the empirical base adequate to the strength claimed? **AMEND**

Three claims are stated more strongly than their base supports, and a weaker
version of each survives.

**(a) The comparative count.** "Seven fields built one component of this apiece
and stopped in six different places" is the abstract's closing sentence and, by
§4's own statement, "the fact this paper is about". It is not reconstructible
from the paper. The abstract's list is FMEA, ISO 26262, DO-178C, safety cases,
ATT&CK Evaluations, the SBOM minimum elements, and the audit corpus — seven. But
the body credits metrology (§5, JCGM 100:2008), NIST (§6 and §7), the EU AI Act
(§6) and Cochrane (§2 and §7) with components as well, and §7's inventory names
NIST and Cochrane explicitly. That is at least eleven, not seven. The six
stopping points are never enumerated anywhere in the paper: a reader is told the
count and given no list to check it against. And the sweep at U2 adds a field
whose stopping point is not among any of them.

The weaker version survives intact and is the one the argument actually uses:
every component of the condition is required or standard practice somewhere, the
assembly nowhere, and the fields stopped at different points. Drop the two
numbers or put the table in.

**(b) "Mandatory" for the SBOM element.** §2 calls it "not a partial form of the
disjunct but the disjunct itself, mandatory and published"; the abstract says the
SBOM minimum elements "make declaring a class non-enumerable mandatory". The
document is voluntary guidance. The 2026 edition states that "the minimum
elements specify the baseline an SBOM should meet" and carries an express
disclaimer that the publication "is not intended to, and does not constitute
advice for compliance, regulatory, or legal purposes". The internal "must" is a
must inside a should. Whatever binding force the 2021 elements had ran through
OMB memoranda M-22-18 and M-23-16, and M-26-05 (January 2026) rescinded the
mandatory self-attestation memoranda in favour of an agency-led risk-based
approach. The weaker version — a published, standard-setting requirement in
declare-the-absence form, in the paper's own grammar — does the same work in the
argument and is true.

**(c) Rubin's deviation rates.** The draft: "across five sources, deviations
occur in 59% to 93% of preregistered studies." Rubin's five *fields* are
psychology (59%, Cheng 2022; 93%, Claesen et al. 2021), neuroscience (84%),
exercise oncology (87%), gambling (65%), and a meta-analysis of 1,113 mainly
clinical trials (41%–75%). 59–93% is the psychology range from two sources; the
spread across the five fields is 41% to 93%. Rubin's own summary sentence is
"across these five fields, around three-quarters of preregistered studies
included at least one deviation", which is the claim the paper wants and is
stronger for being the author's own aggregate.

**Also recorded:** §1 and §4 say the arrangement is "the most accurate party
positioned to state its own invisible class". Nothing in the paper supports
accuracy, and §4's own two examples of invisible classes actually established —
Rubin's and Heirene et al.'s — were established from outside. The argument needs
only "cheapest", which §1 states and defends.

## U5 — Does the paper do what it says it does? **AMEND**

Self-description matches the text in the places the criterion is most likely to
catch: §7 does state the control run's invisible class in §4's five fields, and
it does name the field that does not fit rather than fitting it. I recomputed
every statistic in §7 and all of them reproduce: 32/33 = 97.0%, 10/11 = 90.9%,
P(X≥10 | n=11, p=0.40) = 0.0007, p=0.60 → 3.0%, p=0.70 → 11.3%, and the exact
95% interval on 10/11 is [0.587, 0.998], which is the "roughly 59% to 100%" the
paper reports. The disclosed arithmetic error and its direction are stated
correctly.

Two overstatements, both repairable by stated correction.

**(a) §7's measurement passage is one round out of date.** It says "The argument
was audited four times" and "Across the three rounds with tabulated verdicts, 32
of 33 criterion rows fired on this paper's own drafts, a rate of 97%". Round 5
was a fifth audit and a fourth tabulated round: it returned 0 KEEP, 5 AMEND, 0
STRIKE across T1–T5, and it is the round that produced this draft. The frozen
criterion list governing this audit, dated the same day as the draft, states the
count as "37 of 38 rows". The paper's own headline number therefore disagrees
with the record it is drawn from, in the one section whose subject is that
record. The rate is unchanged — 37/38 is 97.4% — so nothing downstream moves,
which is why this is AMEND and not STRIKE.

**(b) §7 does not disclose the defect the author's own record calls recurring.**
The section is titled by what the record cannot show and enumerates three, then
four, such things. It does not state that the paper verifies quoted text and
inherits locators, and it does not state that three of its citations were
unverified at the time of writing. The standing record after round 5 says
explicitly that this "belongs in §7 as a named defect of the arrangement, not as
a general confession." §7 alludes to one instance ("the pointer to one of them
was inside a sentence the draft quotes") without naming the pattern. Given U3(a)
— where the same pattern turned a correct locator into an incorrect one at this
very round — the omission is material to the paper's own honesty claim.

**Round 5's ordered corrections, checked one by one.** Ten of fourteen were
applied as written (1, 2 first limb, 3, 4, 5, 6, 7, 8, 9, 14). Partly applied:
10 (Chu updated in the reference list only, no pagination, in-text year still
2022); 11 (Heirene cited directly ✓; SPIRIT 2013 E&E not added; EU AI Act
systemic-risk scope not added; Chan not re-alphabetised); 13 (two of three
verifications still owed, which the draft notes concede). Not evidenced: 12
(second Software Heritage identifier neither restored nor its removal noted). The
"do not expand the body" instruction was not followed, which draft note 7
concedes accurately and in detail; the paper itself makes no claim about length,
so this is not a self-description failure.

## U6 — Is it internally consistent? **KEEP**

I found no pair of load-bearing passages that cannot both be true. The abstract's
narrowed universal now matches §3's AS 3101 contrast; §2's promotion of the SBOM
element to the disjunct itself is consistent with §4's statement that it concerns
an inventory of parts rather than the invisibility of a deviation, because those
are claims about form and about content respectively; §5's reduction of the first
condition to the third is stated as accepted in both §5 and §7.

Three tensions that do not rise to contradiction, recorded: §1 calls the
arrangement "the cheapest and the most accurate party" where §4 says only "the
cheapest party"; §7 opens "Three things that record does not show must be said"
and then supplies four; and the draft banner says the paper supersedes v9 "after
round 5" while §7 says the argument was audited four times. The third is the
substantive one and is graded at U5(a).

## U7 — Are its universals true as stated? **AMEND**

**True as stated, and now confirmed at primary:**

- "Mandatory in every audit report issued under the international standards." ISA
  700 (Revised) para. 41 permits the description required by **paragraphs 39–40**
  to be relocated to an appendix or to a website of an appropriate authority. It
  does **not** extend to paragraph 38, which carries the non-guarantee sentence.
  The universal holds for the sentence the abstract is about. The paper should
  know this, because the same provision means the mechanism characterisation §3
  relies on — 39(b)(i) — *can* leave the body of the report, and in some
  jurisdictions the reader is sent to a website for it.
- "Absent from the mandated language of the US ones." AS 3101.09 requires only "A
  statement that PCAOB standards require that the auditor plan and perform the
  audit to obtain reasonable assurance about whether the financial statements are
  free of material misstatement, whether due to error or fraud", with no
  non-guarantee sentence and no mechanism characterisation. The §3 contrast holds.
- §6's "imposing no obligation anywhere to state what the log cannot capture."
  Article 12(1) is verbatim as quoted; Annex IV(3) requires capabilities and
  limitations in performance and foreseeable unintended outcomes, neither of
  which is about the log. Survives, narrowly.

**Needing narrowing:**

- **§3: "no statement is required of what *this engagement's* documentation would
  fail to reveal"** and **"nothing in the corpus concedes non-enumerability with
  reasons."** ISA 705 (Revised), para. 24: "If the modification results from an
  inability to obtain sufficient appropriate audit evidence, the auditor shall
  include in the Basis for Opinion section the reasons for that inability." That
  is a mandatory, published, engagement-specific statement of something the
  auditor could not see, with reasons. It is not the invisible class — it is
  about evidence the auditor knows it failed to obtain, not about departures that
  would look the same either way — and it fires only on a modified opinion. Both
  universals need confining to the unmodified report, and both do the same work
  once confined. The paper is weaker for not having found ISA 705 itself: the
  standard shows the profession *can* write an engagement-specific
  non-availability statement when it wants to, which sharpens rather than
  softens the question §3 asks.
- **§6's EU AI Act sentence.** "The EU AI Act requires that 'evaluation strategies
  shall include evaluation criteria, metrics and the methodology on the
  identification of limitations' (Annex XI, §2(1))." Annex XI Section 2 is headed
  "Additional information to be provided by providers of general-purpose AI
  models **with systemic risk**". As written the sentence attributes to the Act a
  general requirement that binds a small class of providers. Round 5 ordered this
  scope added; it was not added.
- **§4's "every component of it is already mandatory somewhere."** The SBOM
  element is voluntary guidance (U4(b)); ATT&CK Evaluations are a voluntary
  third-party programme, as the paper itself says two sentences later; the
  assurance-deficit material is a literature, not a requirement. "Required or
  standard practice somewhere" is true and sufficient.
- **§3's "Every US public-company audit report is issued under PCAOB AS 3101."**
  AS 3101 governs unqualified opinions; AS 3105 governs departures. Insert
  "unqualified".

---

## U8 — Defects no row above covers

**(a) The decisive probe has no method, in a paper that is now a survey result.**
Since round 5 the paper's contribution is an occupancy finding: every component
somewhere, the assembly nowhere. A negative existential over seven-to-eleven
fields is an empirical claim, and the paper states it without a word about how
the search was conducted — no sources searched, no terms, no date, no languages,
no statement of which fields were looked at and which were not. §7 concedes that
a frozen criterion list has near-zero severity "against sources it cannot reach"
and that "three of the five occupancy findings that reshaped this paper came from
sources already in its own bibliography," which is an admission that the search
was opportunistic. This is the paper's own condition applied to the paper and
failed: the reader is given a conclusion whose inspectable record — the text —
is identical whether the sweep was exhaustive or whether it stopped at the
seventh field someone happened to think of. U2 found an eighth field in one
afternoon, which is evidence about the search rather than about the claim. A
methods paragraph would fix it.

**(b) The comparative claim is asserted in prose and never tabulated.** Round 5's
own return carried a field-by-field table with a column for why each case is not
the condition. Draft v10 dissolved that table into three separate prose passages
(§3, §4, §5) plus scattered mentions in §2, §6 and §7, and the reader cannot
count the fields, cannot see the stopping points, and cannot check either number
in the abstract's last sentence. For a paper whose thesis is a pattern across
fields, the pattern is the one thing not displayed.

**(c) The condition has no verification limb, and §5 supplies the reason to want
one.** §4 says what an adequate statement contains and what discharges the second
limb. Nothing says what follows if the statement is wrong, incomplete, or
transplantable — and §4's own test for the second limb ("a statement that would
remain true if transplanted into another arrangement's report has not discharged
it") is a test a reader can apply only by holding two reports side by side.
Meanwhile §5 documents a profession that "measures a quantity its standards
define away". A requirement to self-report the class of departures one's own
record would not reveal is addressed to exactly the party that benefits from
under-reporting it, and the paper's answer — that the arrangement is the cheapest
and most accurate party — is asserted rather than argued (U4). This is the
referee objection, and it is cheaper to meet in the paper than in review.

**(d) Editorial, load-bearing enough to list.** §3 contains a sentence that ends
mid-construction: "...its only inherent-limitations provision is conditional —
'where appropriate, a description of any significant inherent limitations
associated with the measurement or evaluation of the underlying subject matter
against the applicable criteria' (para. 69(e)) —." The dash closes nothing. §7
announces three things and lists four. The reference list runs A–X and then
starts a second alphabetical sequence (AIAG, CISA, Hawkins, ISO, JCGM, MITRE,
RTCA) before returning to R and ending with Chan out of order.

---

## Ordered corrections

1. **Fix the two ISA 700 locators back**, and name the edition. In the 2023–2024
   and later IAASB Handbooks the passages are **38(b)** and **39(b)(i)**; the
   draft's 37(b) and 38(b)(i) are the pre-ISA 600 (Revised) numbering. Cite as
   "ISA 700 (Revised), para. 38(b) (2023–2024 Handbook; para. 37(b) in editions
   before the ISA 600 (Revised) conforming amendments)". Do the same for ISA 200:
   settle on the current edition and cite A36 and A57, or cite the 2009 clarified
   edition for both. Verified at primary this session.
2. **Update the SBOM citation to the 2026 Minimum Elements** (CISA/NSA/FBI and
   international partners, 29 July 2026), note that the element has been renamed
   from "Known Unknowns" to "Explicitly Identifying Unknown Information", and
   **replace "mandatory" with the accurate modality** in the abstract, §2, §4 and
   §7. Voluntary guidance whose internal verb is "must" is worth saying exactly.
3. **Correct §7's measurement passage to five audits and four tabulated rounds,
   37 of 38 rows, 97%.** The rate and every downstream inference are unchanged;
   the correction costs two numbers and removes a disagreement between the paper
   and the record it cites.
4. **Add the recurring defect to §7 by name**: that the project verifies quoted
   text and inherits locators, that this has now happened five times, and that at
   round 5 it converted a correct ISA 700 locator into an incorrect one because
   the correction arrived inside an audit return. Add, in the same place, that
   three citations were unverified at the time of writing and which they were.
5. **Credit software independence and fix the count.** Add Rivest (2008) and
   VVSG 2.0 Principle 9 to §4's list as the field that required the class to be
   empty rather than stated, and either enumerate the stopping points in a table
   or delete "Seven fields ... six different places" and state the pattern
   without the arithmetic. A table is the better fix and answers U8(b) as well.
6. **Correct the Rubin deviation figure** to Rubin's own aggregate: across five
   fields, around three-quarters of preregistered studies included at least one
   deviation, with field estimates from 41% to 93%.
7. **Narrow the two §3 universals** to the unmodified report, and cite ISA 705
   (Revised), para. 24 as the counterexample the narrowing accommodates. Add one
   sentence on why it is not the condition: it reports evidence known to be
   missing, not departures that would look the same either way.
8. **Add the systemic-risk scope to the Annex XI citation** in §6 (round 5's
   correction 11, still outstanding), and note in the same paragraph that ISA 700
   para. 41 permits the mechanism characterisation to be relocated to an appendix
   or a website — which strengthens §3's point rather than weakening it.
9. **Restore mutation testing to §4** as the constructive case: an
   already-computable discharge of the condition for one large class of
   safeguards, required nowhere. Round 5 found it; v10 dropped it.
10. **Add a methods paragraph for the decisive probe** — fields searched, sources
    searched, when, and what was not searched. Two hundred words. Without it the
    paper's central empirical claim is the kind of claim the paper exists to
    object to.
11. **Add a paragraph on self-report** — what the condition is worth when the
    party stating the invisible class is the party that benefits from omitting
    members of it, and why a stated-and-checkable class is better than none.
    Either defend "most accurate" or drop it and rely on "cheapest", which §1
    already defends.
12. **Bibliography and editorial.** Add Carson et al. (2013) and CONSORT 2025 to
    the reference list; reconcile Chu, Fogel-Yaari and Zhang to one year and add
    pagination; delete Gelman and Loken (2014) or cite it; re-alphabetise Chan et
    al. and the second alphabetical block; close the broken sentence at the end of
    §3; change "Three things" to "Four things" in §7; change "Every US
    public-company audit report" to "Every unqualified US public-company audit
    report"; correct the RoB 2 quotation from "allow" to "permit"; move the
    Sharma et al. quotation to the claim it supports; restore or annotate the
    second Software Heritage identifier.
13. **Verify at primary before submission**, in one sitting, the two items this
    audit could not reach: every Mayo (2018) page locator including Souvenir P at
    p. 237, and the statcheck sensitivity and specificity ranges in Nuijten and
    Polanin (2020).

---

## Note on the criteria

KEEP was reachable on every row I applied, and two rows returned it. The rows
that fired did so on findings that survive restatement, not on the presence of a
blemish: U3 fired on a locator that is wrong at primary, U4 on a count the paper's
own body contradicts, U5 on a headline number one round out of date, U7 on two
universals with a mandatory counterexample in the same corpus. U2 fired on the
weakest ground of the five — an uncredited near neighbour, which is the mildest
cell in that row — and the row's substantive answer, that the claim is
unoccupied, is the one this audit spent most of its effort establishing and did
establish.

One observation about the list rather than the paper: U3 as drafted lets
incidental locator errors be listed without firing, and that clause did real work
here — it kept a row that would otherwise have fired on the Rubin page number
free to fire on the ISA 700 numbers, which are the ones that matter. It is the
first row in this series I have seen that discriminates within itself.
