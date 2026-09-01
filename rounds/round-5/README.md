# Audit of draft-v9 — two instruments, two jobs

Neither v8 nor v9 has been audited by anyone. Both were written by one person
from the previous disposition, with full outcome knowledge and no criterion list
governing any edit. This round closes that, in two independent passes.

## A. The human referee

Give the reader these two files and nothing else:

- `human/FOR-THE-HUMAN-READER.md` — two pages: what to do, six questions, what to skip
- `human/draft-v9.md` — the paper

The six questions are the ones no machine round could answer: is it interesting,
would you referee-reject it, is §7 the best thing here or an embarrassment, is
the claim the right size, does §1's inference work, and where does a reader trip.
The control run established that a frozen criterion list has near-zero power
against "true, unoccupied, and of no interest". Only a person can return that.

**Do not give the reader the audit history.** It is 400KB and it will bias them
toward questions already asked four times.

## B. The Claude Science round

Six criteria instead of twelve, and the weight moved to retrieval — see
`CONTROL-LESSON.md` for the measurement that motivates the change.

Upload set:

| File | Role |
|---|---|
| `PROMPT-R5.md` | launch prompt; paste verbatim |
| `PRE-COMMITMENT-R5.md` | frozen criteria T1–T6 |
| `CONTROL-LESSON.md` | unsealed; why this round is shaped differently |
| `draft-v9.md` | the paper |
| `round-4/` (2 files) | context for T3 |
| `control/` (3 files) | evidence base for T2 |

**Not in this directory, by construction:** `../EXPECTATION-R5-DO-NOT-UPLOAD.md`.

The round exists for one thing: **T1**, the last untested occupancy risk. Five
rounds have swept the preregistration debate, metascience guidelines, the
assurance corpus, AI transparency and Mayo. Nobody has looked at FMEA, mutation
testing, assurance cases, threat modelling, metrology or supply-chain
attestation. FMEA's Detection rating scores exactly the quantity this paper says
nobody states. If it turns out to be published per-arrangement anywhere, the
withdrawal rule fires and the paper is finished.

## Order

Run them in parallel or the human first; they are independent and neither should
see the other's return until both are in. If they disagree, that disagreement is
the most informative thing this round can produce and should be recorded rather
than resolved by whichever arrived second.
