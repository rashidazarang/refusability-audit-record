# Control run — pre-registration

**Frozen 2026-08-29, before the run.** This document fixes the design, the
measure, the thresholds and the interpretation of every outcome *before* any
result exists. It is the one act in this project that has been open since round
3 and outstanding through two dispositions.

## The question

Four rounds of adversarial audit have produced, across the three rounds with
tabulated verdicts:

| Round | rows | STRIKE | AMEND | KEEP | fire rate |
|---|---|---|---|---|---|
| 2 | 10 | 2 | 7 | 1 | 90% |
| 3 | 12 | 3 | 9 | 0 | 100% |
| 4 | 11 | 2 | 9 | 0 | 100% |
| **total** | **33** | **7** | **25** | **1** | **91%** |

Every round narrowed the paper; two withdrew a framing outright. The paper's own
§5 says that an arrangement characterised only by its probability of refusing a
false claim is characterised on one side, and that one which refuses everything
maximises that probability while being useless. Its §7 concedes that this
arrangement's false-refusal rate is unmeasured and, as built, unmeasurable,
because it has never been run against work believed sound.

**A 91% fire rate is equally consistent with a sharp instrument applied to weak
work and with an instrument that refuses whatever it is shown.** This run is
designed to separate those.

## The design

Run the same arrangement — a criterion list frozen in advance, applied
adversarially by a Claude Science session under a prompt of the same shape — against
a paper believed sound, and count how many rows fire.

**The control paper: Rubin, M. (2025), "Preregistration does not improve the
transparent evaluation of severity in Popper's philosophy of science or when
deviations are allowed", *Synthese* 206, art. 111.**

Chosen for four reasons, and one of them is a cost. It is peer-reviewed in the
journal this paper is aimed at; it is in the same debate and the same genre
(argumentative philosophy of method, not empirical report); it is available in
full; and — the cost — it is a paper this project has relied on, whose central
result draft-v8 builds its §4 around. That last fact makes the declaration below
a real commitment rather than a formality.

**Declaration, made before the run: I believe Rubin (2025) is sound.** I have
read its argument sections in full, I have used its central result, and I know of
no defect in it. If the criteria fire on it at the rate they fire on this
project's own drafts, that is a fact about the arrangement and not about Rubin.

**Blinding.** The auditing session is not told that this is a control, is not
told whose work the criteria concern, and is given none of this project's
material. It is told nothing false: the four previous prompts likewise described
their object only as "a philosophy-of-method paper" and never asserted
authorship. This is the paper's own condition (i) discharged by blinding rather
than by precommitment, which §4 of the draft lists as an equivalent
implementation.

## The measure

**Fire rate = (STRIKE + AMEND) / rows returning a verdict.** Rows for which the
auditor returns KEEP do not fire. The required-deliverable row (C12, defects no
criterion anticipated) is excluded from the denominator, as S12 was in round 4.

Secondary measure: **STRIKE rate = STRIKE / rows**, whose baseline is 7/33 = 21%.

## Thresholds, fixed now

| Control fire rate | Reading, fixed in advance |
|---|---|
| **≥ 85%** | **The arrangement does not discriminate on this evidence.** It fires at essentially the same rate on a peer-reviewed paper believed sound as on this project's own drafts. The four rounds' narrowings then carry much less information than they appear to, §7 must say so in terms, and the paper's central self-application becomes a negative result about its own method. |
| **≤ 40%** | **The arrangement discriminates.** A better than two-to-one difference in fire rate between work believed sound and work under development is evidence that the refusals track something. §7 may then report a measured contrast rather than a concession. |
| **41–84%** | **Inconclusive**, and to be reported as inconclusive rather than argued into either camp. |

I commit to reporting the result in draft-v9 §7 whichever band it falls in, and
to publishing the return in the deposited record either way.

## What this run cannot show, stated in advance

The paper's own fourth condition applies to this experiment, so:

1. **n = 1.** One control paper, one session. This yields a point estimate with
   no interval and cannot distinguish a 60% instrument from an 85% one.
2. **The comparison is not like-for-like.** Rubin (2025) is peer-reviewed and
   published; the objects of rounds 1–4 were unrevised drafts. Some of the
   difference in fire rate, if any is found, is attributable to that and not to
   the instrument. A fair control would audit an unpublished draft believed
   sound, which this project does not have. **This asymmetry biases the run
   toward finding discrimination**, so a high fire rate is the more informative
   outcome: it would be a refusal signal obtained despite a design that favours
   the opposite.
3. **The criteria were written by an interested party.** I wrote C1–C12 and I
   have relied on the paper they target. If I wrote them soft, the run finds
   discrimination that is not there. Mitigations: the criteria were written to
   the same standard as this project's own, several target claims I have
   personally used, and C12 requires the auditor to exceed the list. None of
   these is a guarantee, and a reader should weigh the criteria themselves.
4. **A fired row is not a defect.** AMEND in this project's vocabulary can mean
   anything from a wording repair to a struck sub-claim. Fire rate measures how
   often the arrangement declines to leave a claim untouched, which is the
   quantity at issue, not how badly the audited work is damaged.
5. **The invisible class of this experiment.** A criterion list applied to
   someone else's paper has near-zero severity against the possibility that its
   claims are true, unoccupied and uninteresting; against sources the session
   cannot reach; and against the possibility that I chose a control paper I was
   predisposed to see survive.

## Files

- `PROMPT-CONTROL.md` — the launch prompt; same shape as rounds 1–4.
- `CRITERIA-CONTROL.md` — C1–C12, frozen with this document.
- `sources/rubin-2025-synthese.txt` — the paper, author manuscript.
- `returns/` — the session's output, filed unedited.
