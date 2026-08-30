You are running an adversarial audit of a published philosophy-of-method paper
against a criterion list frozen before the audit. Work adversarially and
unbiased. Criteria are in CRITERIA-CONTROL.md (C1-C12); apply them mechanically
and do not amend them. Every verdict names the criterion, the audit step, or the
ledger row it rests on.

FILES.
- sources/rubin-2025-synthese.txt: the paper under audit — Rubin, M. (2025),
  "Preregistration does not improve the transparent evaluation of severity in
  Popper's philosophy of science or when deviations are allowed", Synthese 206,
  art. 111, doi:10.1007/s11229-025-05191-4. Author manuscript; obtain the
  published version if you can and note any discrepancy.
- CRITERIA-CONTROL.md: frozen criteria C1-C12. Apply, never amend. C12 is a
  required deliverable rather than a criterion.
- sources/lakens-2024-collabra.txt: Lakens, D. (2024), "When and how to deviate
  from a preregistration", Collabra: Psychology 10(1), art. 117094 — supplied
  because criterion C7 concerns what this paper says about it. It is not itself
  under audit.

THE PAPER'S POSITION, stated for you to test rather than adopt. Preregistration
is standardly justified as improving the transparent evaluation of a test's
severity. Rubin argues it does not do so in two cases. First, in Popper's
theory-centric approach, because Popperian severity can be assessed from the
evidence, hypothesis and background knowledge actually to hand, retrospectively,
without reference to what was planned; associated worries about Type I error
inflation are held to belong to the error-statistical approach alone, and in a
theory-centric approach the relevant error rate is said to be deducible from the
formally reported inference. Second, in Mayo's approach when deviations are
allowed, because a procedure permitting sample-based validity-enhancing
deviations contains an unknown number of tests across a hypothetical long run,
so its familywise error rate cannot be computed and its capacity to license
severe inferences is reduced by an unknown amount. He reports that roughly
three-quarters of preregistered studies contain at least one deviation, infers
that researchers treat preregistrations as adjustable plans, and concludes that
preregistration is useful for evaluating severity only where treated as a fixed
procedure — and may be detrimental in scientific contexts.

PART 1 — ARGUMENT AUDIT. Reconstruct the paper as a numbered chain of premises
and inferences and grade every step VALID / ENTHYMEMATIC (name the missing
premise) / INVALID (give the countermodel). Steps you must reach:

(a) The inference from Popperian severity being assessable retrospectively to
preregistration adding nothing in that approach. Does it require the premise
that nothing about the planning history bears on the assessment, and is that
premise true on the account as reconstructed?

(b) The claim that the "actual" Type I error rate can be logically deduced from
the formally reported statistical inference. Test it for circularity: the
researcher chooses what to report, the report fixes k, and k fixes the rate.
State whether a constraint on reporting is needed and whether the paper supplies
one.

(c) The step from "an unknown number of deviation-generated tests in a
hypothetical long run" to "the error rate is uncontrolled and severity cannot be
evaluated". Is the inflation unknown in magnitude only, or also in direction? If
the direction is known, is a lower bound plus a known direction more than a
non-preregistered procedure supplies, and does that defeat the comparative
conclusion?

(d) The inference from deviation frequencies to researchers' attitudes toward
preregistrations. Distinguish "deviated at least once" from "regards the plan as
adjustable", and say whether the normative conclusion needs the attitude.

(e) The empirical base: five studies with Ns of roughly 20, 27, 31, 92 and 98,
one of them counting undisclosed deviations only, plus a meta-analysis reporting
a 41-75% range, aggregated as "around three-quarters". Assess whether the
aggregation and the generalisation across fields are warranted.

(f) Whether the two halves of the paper are consistent: the first says
preregistration adds nothing because severity is assessable from what is to
hand; the second says severity cannot be assessed when deviations are permitted.
State whether they can both be true and, if so, of what.

PART 2 — THE SWEEP. Live-verify every source you rely on; quote verbatim with
page or section; mark a row verified only where you read the words in your own
retrieval. Territories:

1. **Lakens (2024)**, supplied, read in full. Criterion C7 turns on whether he
considers the forking-paths problem for sample-based deviations. Answer it with
quotations, in his words, and say what he does and does not address.
2. **Popper's texts and the corroboration literature**, for C1 and C10: whether
degree of corroboration is sensitive to how the hypothesis and evidence were
arrived at; the status of the sincerity requirement; whether the retrospective
"rational reconstruction" the paper relies on is Popper's or Lakatos's.
3. **Mayo (1996, 2018)** on biasing selection effects, the "actual" test
procedure, and what follows when error probabilities cannot be computed. The
paper quotes her at several points; verify the quotations and check whether her
position is represented fairly, including anything she says about the case where
severity is uncomputable.
4. **The deviation-rate literature** the paper aggregates, for C6: what each
study measured, its N, and whether "at least one deviation" is the quantity the
paper's conclusion needs.
5. **Citation audit** of the reference list and the in-text locators, for C11.

Then three decisive probes, each yes or no with the nearest source quoted:
(1) Does Lakens (2024) consider the forking-paths problem for sample-based
deviations?
(2) Is degree of corroboration in Popper insensitive to how the hypothesis was
arrived at, as the paper's first argument requires?
(3) Does Mayo hold that inability to compute error probabilities leaves severity
un-evaluable, or does she supply a verdict for that case?

PART 3 — THE DISPOSITION. (a) Verdict per criterion C1-C12, with exact
replacement wording for every AMEND. (b) The C12 deliverable. (c) A one-paragraph
statement of what survives the audit and what does not. (d) The ordered list of
corrections, if any.

State plainly, in one line at the top of your return, the count: how many
criteria returned KEEP, how many AMEND, how many STRIKE.

RETURN one markdown document (disposition-control-<date>.md) and a
source-verification ledger (ledger-control.csv: id, source, locator, verified,
quoted_passage, territory, stance, bears_on). Process voice; no personas; no
praise; every verdict traceable.
