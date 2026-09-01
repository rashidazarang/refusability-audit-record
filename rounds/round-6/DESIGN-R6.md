# Round 6 — design, and why it has two arms

**Frozen 2026-09-01, before either run.**

## The problem this round is built around

Six rounds have fired on 37 of 38 criterion rows. The control run measured that
and returned "does not discriminate" on a pre-registered threshold. Round 5 then
found the confound that neither the control's design nor its standing record had
named:

> Fire rate is a property of a (criterion list, object, session) triple, and
> nothing in the design held the criterion list fixed across the comparison — the
> baseline rows come from three lists written for drafts under development, the
> control from an eleven-row list written by an interested party for a published
> paper.

And it diagnosed the author's criterion-writing directly: three of round 5's five
AMENDs fired on lines that **cannot** return KEEP against any real corpus — a row
that fires on *any* locator error will always fire. That is a third explanation
for the 97% fire rate, alongside "sharp instrument" and "always-refuse
instrument", and no run so far can separate them.

## The design

**One criterion list. Two objects. Two separate sessions.**

- **Arm A** applies `PRE-COMMITMENT-R6.md` to `draft-v10.md` — the paper, which
  has never been audited by anyone.
- **Arm B** applies the *identical* list to Lakens (2024), *Collabra: Psychology*
  10(1) art. 117094 — peer-reviewed, in the same debate, and **declared sound
  here before either run**. It is not the paper the control used, so the criteria
  were not written with it in view.

Run them in separate sessions so neither can balance against the other.

The criteria are written to be **claim-level, generic, and KEEP-reachable**. Every
row states what KEEP looks like. Rows that fire on any blemish have been removed:
U3 fires only where a *load-bearing* citation fails, and says in terms that
incidental locator errors are listed without firing the row. If KEEP is still
unreachable, that is a finding about me and should be reported as one.

## The pre-registered comparison

| Arm A minus Arm B, fire rate | Reading, fixed now |
|---|---|
| **A − B ≥ 25 points** | The instrument discriminates once the list is held fixed. The control run's null result was driven by list variation, and the six rounds' narrowings carry more information than the control suggested |
| **\|A − B\| < 25 points** | The instrument does not discriminate even with the list fixed. This confirms the control on a design without its principal confound, and §7 must say so |
| **B − A ≥ 25 points** | The list is harder on published work than on this paper, which would indicate the criteria are miscalibrated rather than the instrument dull |

Secondary, and reported without a threshold: whether **any** row returns KEEP in
either arm. Six rounds have produced one KEEP in thirty-eight rows. If a
KEEP-reachable list still yields none, the criterion-writing explanation is dead
and the instrument explanation survives.

## What this design still cannot show

- n is two papers and two sessions. It cannot estimate a rate.
- Arm B's object is published and Arm A's is a draft — the same asymmetry the
  control named, uncorrected, and it biases toward A − B ≥ 25.
- The criteria were written by the author of the Arm A object, who has read
  Lakens (2024) and relies on it in §2.
- Session-to-session variance is uncontrolled and confounded with arm.
- Neither arm is blind: an auditor can tell which paper is whose.

## Order

Arm A first if only one is run — release-readiness is the primary goal and Arm B
is the experiment. Do not show either session the other's return.
