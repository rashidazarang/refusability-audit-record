# Operon kit R3 — decisive round: *The Machine That Never Says No* (draft v3)

Third and decisive round. Round 1 withdrew the paper's original Cartesian
framing on a pre-committed criterion. Round 2 struck one of the narrowed
paper's three claimed novelties and replaced its unifying claim. This round
tests the three claims that survive, using two primaries round 2 could not
reach, and can end the paper.

## Upload set

**Upload these six items:**

| File | Role | sha256 (first 16) |
|---|---|---|
| `PROMPT.md` | launch prompt; paste verbatim as the first message | `a6a320c04c825918` |
| `draft-v3.md` | the paper, byte-identical to `../draft-v3.md` at commit 16860e84 | `977c889bc500ccfc` |
| `PRE-COMMITMENT-R3.md` | frozen criteria R1-R12; apply, never amend | `c3a37682b56e1be5` |
| `BUILDER-DISCLOSURE.md` | sealed; the auditor opens it only before Part 4 | `4dfa2c2c319f43c3` |
| `sources/` | Rubin 2020 and Lakens 2019, PDF + extracted text, pinned in `sources/SHA256SUMS.txt` | see that file |
| `round-2/` | prior disposition, standing, and R2 criteria — context for the compliance audit only | — |

**Do NOT upload:**

| File | Why | sha256 (first 16) |
|---|---|---|
| `EXPECTATION-R3.md` | the round-2 control failure was that expectations were inside the pre-commitment file and went up with it; the auditor read them before adjudicating. They are now held back, and this hash is the proof they were fixed in advance | `6fca087c0b628aeb` |

## How to run

1. New Claude Science session. Upload the six items above. Do not paste or
   summarise `EXPECTATION-R3.md`, and do not describe what it contains.
2. Paste `PROMPT.md` verbatim as the first message.
3. Let the session run Parts 1-3 before it opens `BUILDER-DISCLOSURE.md`. The
   prompt instructs this; if the session opens it early, that is itself a
   finding and should be recorded in the standing document rather than hidden.
4. File the return unedited in `returns/`: `disposition-r3-<date>.md`,
   `source-verification-ledger-r3.csv`, sweeps, and the session export as
   `conversation-export-r3-<date>.json`.
5. Spot-verify by hand: every row supporting a STRIKE, plus three verified
   rows chosen at random. A row that does not resolve downgrades its STRIKE to
   "claimed, unverified" and does not bind.
6. Apply R1-R12 mechanically. Write `returns/STANDING-R3-<date>.md` recording
   the verdicts, the spot-verification, the effect of the disclosure, and the
   comparison against `EXPECTATION-R3.md` (which is opened only at this step).
7. Then follow whichever rule fired: build `../draft-v4.md` (never overwrite
   v3), or execute the restructure instruction, or execute the withdrawal.
8. Update the registry ledger memory.

## What this round can return

- **Withdrawal** (R1 and R2 and R3 all STRIKE): nothing novel survives; the
  paper leaves the submission path and stays in the record, as v1 did.
- **Restructure, do not revise** (R4 and R5 both STRIKE): a claim survives but
  the architecture does not; the auditor names the surviving claim's natural
  home rather than prescribing a v4.
- **Narrow and revise**: anything else.

## Why the sources are supplied

Round 2 parked three probes on network access. Rubin 2020 and Lakens 2019 are
the two papers the paper's entire positioning rests on, and round-2 act 1 made
reading them the first pre-submission act. They are bundled here so that this
round settles the question at primary rather than parking it a second time.
The cost is that the builder read parts of them while assembling the kit;
`BUILDER-DISCLOSURE.md` is the repair, and the effect of the exposure is
measured rather than assumed.

## Still unreachable at freeze

Mayo 2018 (`philsci-archive` returns a bot challenge), the IESBA code (HTTP
403), ISA 700 (landing page only), J-Stage (HTTP 500). Territory 2 of Part 3
— the audit and assurance standards — is the last untested occupant of the
one novelty claim with a real chance of surviving. If the session cannot reach
those primaries either, peer-reviewed accounting research restating them is
acceptable, marked secondary.
