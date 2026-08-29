# Operon kit R4 — auditing a draft that was written without an audit

Fourth round. Rounds 1–3 audited drafts written before the audit began. **This
one does not.** Drafts v5, v6 and v7 were written in a single session by one
person reading the sources with a known intended conclusion and no criterion list
governing any edit — the paper's own condition (i), violated wholesale. That is
the object under audit, and `PROVENANCE-R4.md` states it plainly.

## Upload set

**Upload these six items:**

| File | Role | sha256 (first 16) |
|---|---|---|
| `PROMPT.md` | launch prompt; paste verbatim as the first message | `8ce0c8775d34d196` |
| `draft-v7.md` | the paper, byte-identical to `../draft-v7.md` at commit 25b1b1d1 | `2a7c6219be73a5f1` |
| `PRE-COMMITMENT-R4.md` | frozen criteria S1–S12; apply, never amend | `d375b53802844c0c` |
| `PROVENANCE-R4.md` | how v5–v7 were made; **unsealed, read first** | `d0641cb148f12216` |
| `BUILDER-DISCLOSURE-R4.md` | sealed; opened only before Part 4 | `91c9cc4c32f07179` |
| `evidence/`, `round-3/` | builder-selected leads, and prior-round context | see `evidence/SHA256SUMS.txt` |

**Not in this directory, by construction:** the author's expectation file, which
now lives at `../EXPECTATION-R4-DO-NOT-UPLOAD.md`. Its SHA-256 is
`5526be4bed08455d` — published here before the round runs so it can be shown afterwards to
have been fixed in advance and unaltered. Rounds 1 and 2 kept expectations inside
the pre-commitment file; round 3 kept them in a separate file inside the kit and
they were uploaded anyway. Moving the file out of the directory is the first
version of this control that cannot fail by accident.

## Two things this round does that earlier rounds could not

1. **It audits a contaminated draft, knowingly.** Everything in `evidence/` was
   selected by the party under audit, including which four passages out of a
   193,000-word book the paper quotes. The prompt tells the auditor to treat that
   directory as leads and to obtain the sources independently.
2. **It plants a known defect.** The builder found material after v7 was written
   that he judged consequential, and left it unrepaired and sealed. Whether the
   audit finds it unaided is the first non-self-certified evidence about this
   arrangement's severity. A miss is to be reported as plainly as a hit.

## How to run

1. New Claude Science session. Upload the six items above.
2. Paste `PROMPT.md` verbatim as the first message.
3. Let it run Parts 1–3 before opening `BUILDER-DISCLOSURE-R4.md`. If it opens
   the file early, that is a finding — record it rather than hiding it.
4. File the return unedited in `returns/`: `disposition-r4-<date>.md`,
   `source-verification-ledger-r4.csv`, sweeps, and the session export.
5. Spot-verify by hand: every row supporting a STRIKE, plus three verified rows
   at random. Unresolved rows downgrade to "claimed, unverified" and do not bind.
6. Apply S1–S12 mechanically. Write `returns/STANDING-R4-<date>.md`, recording
   the verdicts, the spot-verification, the effect of the disclosure, and only
   then the comparison against the withheld expectation file.
7. Rebuild and re-archive the public deposit (`../deposit/build-deposit.sh`), so
   the record includes this round.

## Exit rules

- **Withdrawal** — S4 and S5 both STRIKE: the condition is occupied in a
  literature the project has never swept, and the paper leaves the submission
  path.
- **Spine collapse** — S1 or S2 STRIKE: the Mayo framing goes and the paper
  reverts to draft-v6's weaker argument; the auditor must say whether that
  argument still stands alone.
- Otherwise: narrow and revise.

## Standing note

Four rounds, four narrowings, no load-bearing claim ever kept. The criteria have
been written each time by the party whose work is judged. `PRE-COMMITMENT-R4.md`
closes with an instruction to return KEEP if KEEP is the honest verdict, and
audit step 2(g) asks the auditor to assess directly whether this instrument is
sharp or merely refuses whatever it is shown.
