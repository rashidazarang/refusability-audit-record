# Operon kit: The Residue of Doubt Is an Instrument (draft v1)

Kit for one Claude Science (Operon) session: adversarial argument audit,
live-verified literature sweep, and disposition for the refusability paper.
Staged inside epistemics per the standing rule (no Desktop staging folders).

## Contents

| File | Role | sha256 (first 16) |
|---|---|---|
| `PROMPT.md` | the launch prompt; paste verbatim as the session's first message | `b6b70314f52251a8` |
| `draft-v1.md` | the paper, byte-identical to `~/Downloads/residue-of-doubt-refusability-draft-v1.md` | `f7ec0205f8ca1d83` |
| `PRE-COMMITMENT.md` | author's frozen defeaters P1-P12; the auditor applies, never amends | `f1664b69c0dbd52f` |
| `returns/` | where the session's outputs are filed, unedited | — |

Companion paper ("elsewhere", draft section 2): NOT supplied, not located
on this machine. The prompt tells the auditor to treat it as an unsupported
forward reference.

## How to run

1. Open a Claude Science session. Upload `draft-v1.md` and `PRE-COMMITMENT.md`.
2. Paste `PROMPT.md` verbatim. Do not add the author's expectation from
   PRE-COMMITMENT section 3 to the chat; it is in the file for the auditor to
   find, not to be primed with.
3. When the session returns, save into `returns/`:
   - `disposition-2026-08-28.md` (required)
   - `source-verification-ledger.csv` (required)
   - `sweep-*.md` per territory group (if produced)
   - `conversation-export-2026-08-28.json` (export the session)
4. Spot-verify before acting: pick three ledger rows marked verified and
   resolve them by hand; pick the row supporting any STRIKE and resolve it.
   A STRIKE whose supporting row does not resolve is downgraded to "claimed,
   unverified" and does not bind.
5. Apply verdicts mechanically against PRE-COMMITMENT. Write `draft-v2.md`
   beside this kit (never overwrite v1). Record the mapping verdict -> edit in
   `returns/STANDING-<date>.md`, as the contextual-gravity kits do.
6. Update the registry ledger memory: close the "Residue of doubt Operon
   disposition" loop, open the next act.

## Disclosure line for the paper (if it proceeds)

Process voice, single disclosure, per the program's standing rule: the
argument audit and literature sweep were run as verification sessions; the
author adjudicated every verdict against a pre-committed criterion list frozen
before the sessions returned. No model is presented as a referee or co-author.
