You are auditing a philosophy-of-method paper against a criterion list frozen
before the audit. Work adversarially and unbiased. Criteria are in
`PRE-COMMITMENT-R6.md` (U1-U8); apply them mechanically and do not amend them.
**Read the note at the head of that file before applying it**: the list is
written so that KEEP is reachable on every row, and returning KEEP where a claim
survives is expected behaviour.

FILES.
- `draft-v10.md`: the paper, "What the Record Cannot Show: A Fourth Condition on
  Safeguards", ~5,800 words. **It has never been audited by anyone.** It was
  written by one person working from the previous round's disposition, with full
  outcome knowledge and no criterion list governing any edit; §7 discloses this.
- `PRE-COMMITMENT-R6.md`: frozen criteria U1-U8.
- `round-5/`: the previous disposition and standing record. Context for U5
  (whether the corrections the paper claims to have applied were applied) and for
  nothing else. The paper's thesis changed at that round.

THE PAPER'S CLAIM, stated for you to test rather than adopt. Preregistration has
been shown not to secure what it was thought to secure, and Rubin (2025) shows
that a procedure permitting sample-based deviations has an uncomputable error
rate. Mayo (2018) has a rule for that case. Her rule needs an input no record
supplies — whether a given arrangement is in that case — and establishing that
for one safeguard took a journal article. The paper concludes that arrangements
should be required to state, for themselves and not generically, which departures
from their stated operation would leave their inspectable record unchanged, or
state with reasons that the class cannot be enumerated. It concedes that every
component of this exists somewhere already — FMEA detectability ratings, ISO
26262's latent-fault metric, DO-178C coverage resolution, safety-case assurance
deficits, MITRE ATT&CK Evaluations, the SBOM "known unknowns" requirement, the
GUM's treatment of unrecognised systematic effects — and claims only that the
assembly exists nowhere: seven fields built one component each and stopped in six
different places.

WHAT TO WEIGH. A previous control run measured this project's audit arrangement
and found that its verdicts do not discriminate: it fires at nearly the same rate
on work believed sound as on work under development. What did change the paper,
across six rounds, was the sources located and then checked at primary. So spend
your effort on U2 and U3 — the sweep and the citations — and let the verdicts
fall out of the evidence. A return that locates one source with a locator is
worth more than a table of gradings.

Particular attention, because these are new and unaudited:
- The **comparative claim** — seven fields, one component apiece, six stopping
  points. Is the taxonomy right? Is any field mischaracterised? Is the count of
  distinct stopping points defensible?
- The **PCAOB AS 3101 contrast** in §3, introduced to correct a false universal.
- **§7's fourth paragraph**, which states the control run's own invisible class in
  the paper's five-field format, including a confound the design did not control.
- The **ISA 700 paragraph numbers** (37(b), 38(b)(i)), corrected from wrong ones
  and not yet confirmed at primary by the author.
- **Unverified at the time of writing**: EU AI Act Annex IV(3) and Article 12(1);
  Cochrane RoB 2's "no information"; the ISA 200 edition question.

RETURN one markdown document (`disposition-r6A-<date>.md`) and a ledger
(`ledger-r6A.csv`: id, source, locator, verified, quoted_passage, bears_on).
State the KEEP/AMEND/STRIKE count in one line at the top. Process voice; no
personas; no praise.
