You are auditing a philosophy-of-method paper. Read `CONTROL-LESSON.md` first:
it explains, with the measurement behind it, why this round weights retrieval
over adjudication and why KEEP is expected to be the common verdict. Criteria are
frozen in `PRE-COMMITMENT-R5.md` (T1-T6); apply them mechanically and do not
amend them.

FILES.
- `draft-v9.md`: the paper, "What the Record Cannot Show: A Fourth Condition on
  Safeguards", ~4,500 words. **Neither v8 nor v9 has ever been audited by
  anyone.** Both were written by one person working from the previous audit's
  disposition, with full outcome knowledge and no criterion list governing any
  edit; §7 of the paper discloses this.
- `PRE-COMMITMENT-R5.md`: frozen criteria T1-T6.
- `CONTROL-LESSON.md`: unsealed, read first.
- `round-4/`: the previous disposition and its standing record — context for T3.
- `control/`: the control run's pre-registration, return and standing record —
  the evidence base for T2. Read these when you reach T2, not before.

THE PAPER'S CLAIM, stated for you to test rather than adopt. A live debate has
established that preregistration does not secure what it was thought to secure;
Rubin (2025) shows that a procedure permitting sample-based deviations has an
uncomputable error rate. Mayo (2018) has a rule for that case — severity judged
low, onus on the researcher, inference reported as "unaudited". Her rule needs an
input no record supplies: whether a given arrangement is in that case. Rubin
needed a journal article to establish it for one safeguard. The paper concludes
that arrangements should be required to state, for themselves and not
generically, which departures from their stated operation would leave their
inspectable record unchanged — or state with reasons that the class cannot be
enumerated. It concedes that three adjacent conditions are already jointly
required by ISAE 3000, and that the *generic* form of the fourth is mandatory in
every ISA audit report worldwide.

PART 1 — SHORT ARGUMENT CHECK. Not a full reconstruction; four rounds have done
that. Three questions only:

(a) **§1's inference** (T4): from "establishing which case an arrangement is in
is expensive to do from outside" to "the arrangement should be required to
declare it". Is there a suppressed premise, and is it one the paper can have?
Consider whether the argument proves too much — many facts are expensive to
establish from outside without generating a duty to disclose them.

(b) **The generic/specific distinction** on which everything now rests. ISA 700
already requires every auditor to state that the audit is no guarantee of
detection and to characterise the undetectable class by mechanism. The paper says
what is missing is that this is boilerplate rather than engagement-specific. Is
that a difference in kind or in degree, and does the paper's argument need it to
be a difference in kind?

(c) **§7's measurement paragraph** (T2), checked against `control/`.

PART 2 — THE RETRIEVAL. **This is the round.** Four previous rounds swept the
preregistration debate, metascience reporting guidelines, the assurance and
auditing corpus, the ML/AI transparency literature, and Mayo's book. The
following territories have never been swept, and two of them are serious threats
to the paper's one surviving claim. For each: does any standard, method or
established practice require, or supply, a per-arrangement statement of which
departures from stated operation would leave the inspectable record unchanged?

1. **FMEA, and this is the most dangerous.** Failure Mode and Effects Analysis
scores every failure mode on **Detection** — the likelihood the existing controls
will detect it before effect. AIAG-VDA FMEA Handbook (2019); MIL-STD-1629A;
IEC 60812. A low-detectability failure mode recorded in an FMEA table *is* a
statement that a specific departure would leave the record unchanged. Answer
directly: how close is the Detection rating to the paper's condition, is the FMEA
published or internal, is it per-arrangement or per-component, and does the paper
survive it?

2. **Mutation testing, the second most dangerous.** A mutation score is the
proportion of injected faults a test suite fails to detect — a direct measurement
of a safeguard's invisible class. Look for whether reporting it is *required*
anywhere, or merely available. Also: test-coverage criteria generally, and
DO-178C's structural coverage and its dead-code/deactivated-code obligations.

3. **Safety and assurance cases**: Goal Structuring Notation and its treatment of
assumptions, context and away-goals; ISO 26262; the "confidence argument" and
assurance-deficit literature (Hawkins, Kelly). An assurance deficit is close to
this paper's territory; say how close.

4. **Security**: threat modelling and its treatment of out-of-scope threats;
detection engineering; MITRE ATT&CK coverage mapping and the practice of
publishing detection gaps; penetration-test reporting standards on scope
limitations.

5. **Metrology**: the GUM uncertainty budget, Type B evaluation, and the
treatment of *unrecognised* systematic error. A calibration certificate states an
uncertainty; does anything require a statement of what the calibration would not
have revealed?

6. **Supply chain and provenance**: SLSA levels, in-toto, SBOM completeness
claims, and any requirement to state what an attestation does not attest.

7. **Clinical research**: ICMJE requirements, FDA and EMA guidance on protocol
deviations, and CONSORT's treatment of what a trial report cannot establish.

For each territory, report: the strongest candidate found, verbatim with a
locator; whether it is a *requirement* or an available practice; whether it is
per-arrangement or generic; and whether it is published to the reader or held
internally. Mark every row verified only where you read the words in your own
retrieval.

Then the decisive probe, yes or no with the nearest source quoted: **does any
field already require an arrangement to publish a statement of which departures
from its own stated operation would leave its own record unchanged?**

PART 3 — CITATION CHECK (T5). Everything new since round 4: ISA 700 (Revised)
paras 38(b) and 39(b)(i); ISA 200 A35 and its edition; ISA 240 para. 6; ISAE 3000
paras 69(e) and 69(l)(v); the going-concern figures attributed to Carson et al.
via Chu, Fogel-Yaari and Zhang; NIST AI RMF MEASURE 1.1; EU AI Act Annex XI
§2(1), Annex IV(3) and Article 12(1); Cochrane RoB 2's "no information"; SPIRIT
2013; PRISMA 2020 item 24a; Heirene et al. (2024), which the paper cites at
second hand; and whether the two Software Heritage identifiers in §7 resolve.

PART 4 — THE DISPOSITION. (a) Verdict per criterion T1-T6 with replacement
wording for every AMEND. (b) The T6 deliverable. (c) One paragraph: after this
round, is there a paper here? Answer it plainly, including "no" if that is the
answer. (d) The ordered corrections.

State in one line at the top of your return: how many criteria returned KEEP,
AMEND, STRIKE.

RETURN one markdown document (`disposition-r5-<date>.md`) and a ledger
(`ledger-r5.csv`: id, source, locator, verified, quoted_passage, territory,
requirement_or_practice, per_arrangement_or_generic, published_or_internal,
bears_on). Process voice; no personas; no praise.
