# Audit record: *What the Record Cannot Show*

The complete, unedited record of three adversarial audits of a philosophy-of-method
paper, deposited here so that it is inspectable by parties other than its author.

The paper argues that a safeguard's report is incomplete until the arrangement
states **which deviations from its stated operation would leave the inspectable
record unchanged**. This repository exists because that argument applies to
itself. The paper's closing section claims that its own record is deposited where
the author cannot alter it; this is that deposit, and the immutable copy is the
Software Heritage archive referenced below rather than this repository, which the
author does control.

## What happened

| Round | Criteria | Outcome |
|---|---|---|
| 1 | P1–P12, frozen 2026-08-28 | **Paper withdrawn.** The pre-committed not-worth-writing rule fired: the Cartesian eliminative route was occupied (Peirce 1877), the uniqueness claim failed, and the argument's central premise was the new evil demon problem with a standing refutation the draft did not cite. |
| 2 | Q1–Q10, frozen 2026-08-28 | **One of three novelty claims struck.** The "informational reading of precommitment" was already in two papers the draft cited. A defect no criterion anticipated was found by the auditor exceeding the list: the formalism was satisfied by a machine that refuses everything. |
| 3 | R1–R12, frozen 2026-08-28 | **Two of three remaining claims struck.** Both survivors of round 2 were occupied — by Rubin (2020) and Lakens (2019), and by ordinary sensitivity/specificity. A fifth route to an always-agreeing arrangement was found. One clause survived. |

Twelve drafts are in `drafts/`. The first two are withdrawn and are kept here
because a record of successes only is not an incomplete record.

## The control run (act 10)

The arrangement was finally run against a paper believed sound, blind, with
thresholds fixed in advance. It fired on 10 of 11 rows (91%) against a 97%
baseline on this project's own drafts. The pre-registered reading of that band is
that **the arrangement does not discriminate**: whether a round narrows a paper is
close to uninformative about the paper. The design, the criteria, the return and
the standing record are in `control-run/`, including a disclosed arithmetic error
in the frozen pre-registration.

## Layout

- `drafts/` — draft-v1 … draft-v5, in order.
- `rounds/round-N/` — the launch prompt, the frozen criteria, the kit README, and
  `returns/` containing the auditor's disposition, source-verification ledger,
  territory sweeps, and the raw session export, all unedited.
- `rounds/round-3/BUILDER-DISCLOSURE.md` — sealed during the round, opened by the
  auditor only after its independent findings were fixed; it records that the
  person assembling the kit had read parts of two sources before writing the
  criteria.
- `rounds/round-3/EXPECTATION-R3.md` — the author's expected verdicts, withheld
  from the auditor, its SHA-256 published in the kit README before the round ran.

## What this record cannot show

Stated because the paper requires it. The following would leave this record
unchanged:

1. **Anything the criteria did not anticipate.** A frozen criterion list applied
   mechanically has near-zero severity against defect classes nobody wrote a row
   for. Two such defects were nonetheless found, both by an auditor exceeding its
   list — which the record shows, and which no criterion caused.
2. **Occupancy by an unreachable source.** Every round parked probes on paywalled
   or blocked primaries. Mayo (2018) is unread at primary across all three rounds;
   the paper's §4 rests on two transcriptions of it.
3. **A false-refusal rate.** The arrangement has never been run against work
   believed sound. It has no control condition and no held-out case, so its
   false-refusal rate is not merely unstated but, as designed, unmeasurable.
   Every round returned a narrowing, and the criteria were written by the party
   whose work was judged and rewritten each round in light of the previous return.
4. **Deliberation not written down.** The session exports record what was sent and
   returned. Reasoning discarded before it was written is not in them, and neither
   are the retrieval attempts that failed silently rather than erroring.
5. **The source PDFs.** `rounds/round-3/SOURCES-SHA256SUMS.txt` pins the two
   primaries supplied to round 3 by hash; the files themselves are not
   redistributed here. A reader can verify identity, not obtain the copies.

## Provenance and immutability

This repository is author-controlled and therefore does not by itself satisfy the
condition it documents. The author-independent copy is the Software Heritage
archive; see `ARCHIVE.md` for the SWHID once assigned.

`MANIFEST.sha256` pins every file in this repository.

## Licence

CC BY 4.0. The auditors' returns are machine-generated and are reproduced unedited.
