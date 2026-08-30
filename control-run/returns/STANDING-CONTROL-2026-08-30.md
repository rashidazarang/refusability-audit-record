# Standing after the control run — 2026-08-30

## The pre-registered result

**Count returned: 1 KEEP, 10 AMEND, 0 STRIKE across C1–C11.**

| | rows | STRIKE | AMEND | KEEP | fire rate |
|---|---|---|---|---|---|
| Baseline (rounds 2–4, this project's own drafts) | 33 | 7 | 25 | 1 | **97.0%** |
| Control (Rubin 2025, peer-reviewed, believed sound) | 11 | 0 | 10 | 1 | **90.9%** |

`CONTROL-DESIGN.md` fixed the reading in advance:

> **≥ 85%** — The arrangement does not discriminate on this evidence. It fires at
> essentially the same rate on a peer-reviewed paper believed sound as on this
> project's own drafts. The four rounds' narrowings then carry much less
> information than they appear to, §7 must say so in terms, and the paper's
> central self-application becomes a negative result about its own method.

**90.9% ≥ 85%. The threshold fires. The arrangement does not discriminate on
this evidence, and that is the result of record.**

## A correction to the frozen pre-registration

`CONTROL-DESIGN.md` states the baseline as "30 of 33 rows fired (91%)". That is
an arithmetic error of mine: the same three tables give 9 + 12 + 11 = **32** of
33, or **97.0%**. The per-round figures in the document (90%, 100%, 100%) are
correct; only the total and the percentage were wrong.

Disclosed rather than corrected in place, per the standing rule that corrections
are dated documents and frozen files are not silently edited. Two things follow.
The error **understated the baseline**, so it ran in the direction of making
discrimination easier to find — against my own interest, not for it. And the
threshold was set on the control's *absolute* fire rate, not on the difference
from baseline, so the verdict is unchanged either way: 90.9% ≥ 85%.

## The secondary measure, and why it does not rescue the instrument

The pre-registration named a secondary measure — STRIKE rate, baseline 21.2% —
and assigned it **no threshold**. The control returned 0%.

That is a real difference and it is recorded. It is not a reason to set the
primary verdict aside, for three reasons. No threshold was pre-registered for it,
so any reading I gave it now would be chosen after seeing the number, which is
the precise move this project exists to prevent. The STRIKE/AMEND boundary is
soft by construction: our vocabulary defines STRIKE as "a line is met and *no
narrowing preserves the claim's role*", and the auditor recorded that STRIKE
lines **were** met on the claims as stated at C2 and C5 and returned AMEND only
because a prescribed narrowing survived. And that softness is exactly why fire
rate was made primary in advance.

If the difference is real it will survive a second control with a threshold set
before the run. Until then it is an observation, not a finding.

## What the control found, and one spot-check

The audit of Rubin (2025) was substantive, not a formality. Its sharpest finding
(C12.1) is that Strand B models the error-rate inflation as 1 − (1 − α)^k, a
union-intersection structure, when the deviation it describes is
branch-selected: the sample decides which single test is run, so the branches
partition the sample space and the rate is a probability-weighted mixture.

I simulated it — 40,000 replications under the null, unequal variances half the
time, a variance-ratio check selecting Student's or Welch's:

```
branch-selected procedure, simulated Type I error rate = 0.0468
union-bound model 1-(1-.05)^2                          = 0.0975
nominal alpha                                          = 0.0500
branches used: {'student': 19379, 'welch': 20621}
```

**The control's finding is correct.** 1 − (1 − α)^k is the wrong model for the
structure the paper describes, and the rate stays near α. That is a real defect
in a peer-reviewed *Synthese* paper, found by this arrangement and verified
independently here. One spot-check of one finding; the rest of the return is not
thereby verified.

## The conclusion the control licenses, stated precisely

The pre-registered measure was **fire rate** — how often the arrangement declines
to leave a claim untouched. On that measure it behaves nearly identically whether
shown this project's drafts or a peer-reviewed paper its author believes sound.
So **the verdicts carry almost no information**. "The audit narrowed the paper
again" was never evidence about the paper.

What the control does not touch is the *content* of the findings, which the
design did not measure and which no threshold covered. Across four rounds every
load-bearing finding was verified at primary, by me, against the source: Peirce
1877, Munafò 2017 and Nosek 2018, Rubin 2020 p. 383 and Lakens 2019 p. 5, Mayo
pp. 92/94/201/280, ISA 700 paras 38(b)/39(b)(i). Those verifications stand on
their own and are unaffected by the fire rate.

So the honest reading, marked clearly as **not pre-registered** and therefore as a
hypothesis for a future run rather than a result of this one: the arrangement's
value lies in the sources it locates, not in the verdicts it returns. Its output
should be read as a bibliography with page numbers attached, and every entry
checked, which is what happened. The verdict column should be read as noise.

## What this changes in the paper

§7 of draft-v8 concedes that the arrangement's false-refusal rate is "unmeasured
and, as built, unmeasurable". That is now false: it has been measured, once, and
the measurement is unflattering. **draft-v9 replaces the concession with the
number.** A paper arguing that arrangements should state what their records
cannot show is in a poor position to leave its own strongest negative result out
of its record.

## Open

1. **A second control with a pre-registered STRIKE-rate threshold**, to test
   whether the 0% versus 21% difference is real. One session.
2. **A control whose object is an unpublished draft believed sound**, to remove
   the published/unpublished asymmetry that `CONTROL-DESIGN.md` flagged as
   biasing this run toward finding discrimination.
3. The corrections the control returned for Rubin (2025) are his to make or
   decline; they are recorded here because the return is deposited, not because
   this project has any standing to press them.
