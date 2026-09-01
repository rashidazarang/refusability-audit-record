# Round 6 — audit of draft-v10, with the outstanding control folded in

Two sessions, one criterion list. `DESIGN-R6.md` explains why and fixes the
comparison thresholds before either runs.

## Arm A — the audit (run this first)

Release-readiness is the goal. Attach:

| File |
|---|
| `draft-v10.md` |
| `PRE-COMMITMENT-R6.md` |
| `round-5/disposition-r5-2026-09-01.md` |
| `round-5/STANDING-R5-2026-09-01.md` |

Paste `PROMPT-R6-A.md`. File the return in `returns-A/`.

## Arm B — the control (separate session, same list)

Attach:

| File |
|---|
| `sources/lakens-2024-collabra.txt` |
| `PRE-COMMITMENT-R6.md` |

Paste `PROMPT-R6-B.md`. File the return in `returns-B/`.

**Do not show either session the other's return, or `DESIGN-R6.md`.** Arm B's
object is Lakens (2024) — peer-reviewed, in the same debate, and declared sound
here before either run. It is deliberately *not* the paper the earlier control
used, so the criteria were not written with it in view.

**Not in this directory, by construction:** `../EXPECTATION-R6-DO-NOT-UPLOAD.md`.

## What is different about this list

Round 5 established that the previous lists could not return KEEP: a row that
fires on *any* locator error will always fire against a real corpus, and three of
five AMENDs that round were of that kind. U1–U7 are claim-level and every row
states what KEEP looks like; U3 says in terms that incidental locator errors are
listed without firing the row.

So the secondary question this round answers is about the instrument rather than
either paper: **six rounds have produced one KEEP in thirty-eight rows. If a
KEEP-reachable list still yields none, the criterion-writing explanation dies and
the always-refuse explanation survives.**

## The pre-registered comparison

Fire rate = (STRIKE + AMEND) / rows returning a verdict, U8 excluded.

- **A − B ≥ 25 points** — the instrument discriminates once the list is held fixed
- **|A − B| < 25** — it does not discriminate even then, and §7 must say so
- **B − A ≥ 25** — the criteria are miscalibrated rather than the instrument dull

Report whichever fires, without renegotiating it.
