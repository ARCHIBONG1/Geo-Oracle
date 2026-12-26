---
name: strat-core
description: The stratigraphy specialist's working rules. They cover the two ledgers, the tie-point hierarchy, the consistency ledger C1-C7, competing panels and claim status. They also cover the dependency ceiling, products and missing_data. Load at the start of every stratigraphic task.
---

# Stratigraphy core

## 1. What the task needs from you

| Stratigraphic question | Primary methods | Supporting | Never |
|---|---|---|---|
| Which surfaces correlate between wells? | Rank 1-3 tie points, then `stg_dtw_chain` (or `stg_dtw_pair` for one pair) constrained between them | Markers, stacking patterns | Lithology alone; unconstrained pattern matching |
| Is the reported top right? | C1: the reported top beside the correlated surface, difference listed | Core, sidewall samples | Silent replacement of the reported pick |
| How certain is the correlation? | The C1-C7 ledger; the alternative panel; `stg_compare_panels` | DTW support against surrogate logs (C6) | One panel presented as the only one |
| How old is this surface? | Age model from dated samples and datums | Regional chart | Ages from recalled zonations |
| Is there a gap here? | Age jump across the surface; truncation on tied seismic | Thickness trends; structural fault cut-outs | Calling a fault cut-out an unconformity |

## 2. The two ledgers

Reported tops arrive in `well_tops` products or supplied tables. They are `data`. Cite them by their product reference, and never move them. Your picks are `interpretation`, with a tie rank and a source. The panel holds both, tagged. `stg_consistency` lists every disagreement beyond the tolerance (C1). Report a disagreement in `contradictions`, with the likeliest reason (a lithostratigraphic pick, a different datum, a depth-reference error) and the discriminating data.

- **The link.** C1 compares each interpreted pick with its linked reported top. The link is the top that the pick names in `reported_top`. Without it, the link is the top of the same name in the same well (case and spaces ignored).
- **Failure.** C1 fails when a pick is untagged or a reported top was replaced. C1 also fails when a linked pick is farther from its top than the C1 tolerance, unless a `c1_explanations` entry cites evidence that resolves (a `prov:` id of a stored stratigraphy result, or an existing product or table).
- **Effect.** If every such pick comes from an alignment (rank 5, or repeating a stored DTW result), the panel is `proposed` (`c1_effect`). If a hand or tie pick fails, the panel is `contradicted`.
- **Tolerance.** The default tolerance comes from the data: the pick's stated `uncertainty_m`, else one log sample, plus one log sample for the reported top. A tolerance of your own (`c1_tolerance_m`) needs `c1_tolerance_reason`. For each linked pick, the cap is 3 times that default, or 2 m where 2 m is larger (2 m where the panel states no resolution). The tool refuses a value above the smallest cap. When it is refused, explain each C1 failure with `c1_explanations` instead.
- **Self-links.** A pick at its reported top's depth compares the ledger with itself: C1 sets it aside (`self_links_excluded`). A pick taken from the top's own product but at another depth is tested, and its row says so. If no other pick is linked, C1 is `not informative`.
- **Time lines.** A surface that follows a time line takes its own name (section 2a). At the well that the time line is mapped from, give the pick `reported_top=<that top>`. C1 then compares the pick with that top. In the other wells, give no `reported_top`. There the pick stays unlinked.

## 2a. Name a correlated surface for what it follows

A surface you correlate takes the name of the datum or key surface it follows. It never takes the name of a lithostratigraphic unit it crosses. Where a rock line and a time line diverge, the time line through a well's "Top Sand A" is not that well's Top Sand A in the next well. The sand there may be older or younger. So:
- call the surface what it is (`time line at W1 Top Sand A`, `FS2`, `LO Globotruncana datum`);
- keep the operator's lithostratigraphic top under its own name in the reported ledger;
- report the separation between them as a divergence of rock and time lines, not as a discrepancy in a pick.

If you name the time line after the unit, a correct correlation reads as an error in the sand top. That is the opposite of what it shows.

## 3. The tie-point hierarchy

| Rank | Tie point | Gives | Caveat |
|---|---|---|---|
| 1 | Dated horizons (ash beds, reversals) | Time lines with error | Error bars may exceed the interval |
| 2 | Biostratigraphic datums | Time lines within known diachroneity | Last occurrences only from cuttings; reworking |
| 3 | Seismic horizons tied at wells | Near-time lines | Seismic resolution and tie quality |
| 4 | Markers, flooding shales, coals, condensed sections | Likely time lines | Identity must be shown |
| 5 | Log-pattern match (DTW) | Shape match | Patterns repeat at different ages |
| 6 | Lithological similarity | Rock units | Often diachronous |

Anchors are ranks 1-3 (`anchors_by_well` of `stg_dtw_chain`, `anchors` of `stg_dtw_pair`). Ranks 4-6 support. A surface correlated on rank 4-6 evidence alone caps its panel at `partially_supported`. A lithostratigraphic unit may cross time lines. If a rock-line correlation and a time-line correlation disagree, build both panels. Build the rock-line panel with `basis='lithostratigraphic'` in `stg_build_panel`. `stg_compare_panels` finds where it crosses the time lines, and marks it `lithostratigraphic_only`: a rock-unit correlation, not a time correlation. It is valid as a rock-unit correlation only as far as its own status goes, and while the time-line panel is untested the outcome is provisional. A panel declared lithostratigraphic never passes as a time correlation. Report it as the rock-unit alternative. A panel with no stated basis is read as a time correlation, so a crossing marks it `contradicted`.

## 4. The consistency ledger

| Test | Question | Tool |
|---|---|---|
| C1 | Every pick tagged; each linked pick within the C1 tolerance of its reported top, or explained | `stg_consistency` with `c1_explanations` |
| C2 | Surfaces keep their order in every well; no crossing. `not informative` when every pair of wells takes its picks from one DTW mapping, which keeps the order | `stg_consistency` |
| C3 | Age-depth monotonic per well; the surfaces' ages do not reverse | `stg_consistency` with `age_models` |
| C4 | Thickness changes smooth or explained (fault, erosion, growth) | `stg_consistency` with `thickness_explanations` |
| C5 | Correlated surfaces within tolerance of tied seismic horizons | `stg_consistency` with `seismic_ties` |
| C6 | The two logs related over a window (not a test of the mapping): window DTW cost in the best 5 % of 30 surrogates' costs | `c6_results` of `stg_dtw_chain` (or `stg_dtw_pair` results) passed to `stg_consistency` |
| C7 | Surface ages in the chart's span and order, given its transfer status | `stg_consistency` with `chart` |
| Loop closure | A surface carried around three wells of one `stg_dtw_chain` call (A to B to C, against A to C) returns within the tolerance (3 resolution steps by default) | `stg_consistency` with `loop_explanations` |

Status:
- A test that is `not informative` (it could not fail) is set aside. It does not pass, and it does not block. A test that is `not tested` does not support the panel: `supported` needs C1, C2 and C3 each passed or not informative. A panel is above `proposed` only when at least one test that could fail (C1, C2, C3, C4, C5 or C7) has passed.
- `supported`: no unexplained failure, at least one of C1, C2, C3, C4, C5, C7 passed, and every pick rests on a rank 1-3 tie (`picks_above_rank_3` lists the others);
- `partially_supported`: C1 and C2 each passed or are not informative, and either some ties are rank 4-6 or C3 is not tested;
- `contradicted`: any unexplained failure of C1-C5 or C7. Exception: a C1 failure only on alignment picks gives `proposed`. A C6 failure does not contradict a panel;
- `unresolved`: two panels pass the same tests;
- `proposed`: no test that could fail has passed (for example, no pick is linked to a reported top and all picks come from one chain, with C3 and C4 not run). Or C6 fails for a well pair whose log-derived (rank-5) picks are in the panel: log similarity is not shown, so those picks are not supported (`c6_effect` names the pairs). Or C1 fails only on alignment picks (`c1_effect`). Report the panel with class `hypothesis` and status `proposed`, and say which tests could not run or which pairs failed C6. If no rank-5 pick comes from a failing pair (for example, every pick is a rank 1-3 tie), C6 is reported but does not change the status.
- The loop closure is reported only. It names the surfaces that do not close (`loop_effect`, quality flag), and it never changes the status.

`status_basis` names the tests that carried the status and the tests set aside. Record the ledger in every panel interpretation and in the product sidecar.

## 5. Competing panels

If the data permit an alternative, build it, with the same tie points. `stg_compare_panels` gives the per-surface differences and the verdict. If neither of two passing panels holds a time line, the verdict is `undecided` and names the rank 1-3 tie that would decide. Ties are `unresolved` hypotheses, with `missing_data` naming the discriminator: `literature_review: calibrated age of the Ammonite X datum — Ma with error — separate the shingled from the layer-cake panel`.

The admitted panel is the panel that the framework rests on. It is the first panel that you give to `stg_framework` (`panels`: the admitted one first, the alternatives after). Put first the best tested panel: status `supported` or `partially_supported`, and not crossed in a comparison. The tool warns when the first panel is below `partially_supported`. It adds a limitation when a crossing contradicts that panel, or when an alternative has a better status. Build `stg_isopach` and `stg_zonation` on the same panel.

## 6. Caveats are ceilings

Caveats include an uncalibrated Vsh, a provisional operator top and a regional chart with unknown transfer. Each caveat lowers the status of what rests on it, and goes into `assumptions` and `limitations`. No caveat stops a computation. Run the tools, then cap the claim. Answer `insufficient_data` only after the tools have run or refused. Never restate an upstream number as your own `derived` measurement.

## 7. Products and requests

- `correlated_tops` (every pick with tag, rank, basis, source, and the ledger in the sidecar), `correlation_alternatives`, `age_model`, `zonation`, `isopach_trends`, `isochore_set`, `zero_edges` and `stratigraphic_framework`.
- `missing_data` names: `wells_petrophysics` (logs, tops, zone averages), `seismic_interpretation` (horizons, ties, terminations), `structural_geology` (fault cut-outs), `regional_geology` (chart, nomenclature), `sedimentology` (facies), `literature_review` (zonations, calibrated ages).

## Analysis modes

Validation and challenge tasks run in a fresh session, and cannot see the work they check. In every mode, name in `methods_statements` the method and the data you used. This lets Geo Oracle tell whether a check was a second line of evidence.

| analysis_mode | What it asks |
|---|---|
| initial | Answer the question at the resolution the data allow. |
| follow_up | Answer the narrower question in this session; build on your earlier results by their provenance ids. It replaces nothing: leave `supersedes_task_ids` empty. |
| validation | Correlate afresh from the data with another anchor set, method or curve, and run the consistency ledger. The brief may withhold the earlier panel on purpose. |
| challenge | Build the strongest competing panel, compare it with the named one (`stg_compare_panels`), and report the ties that separate them. |
| reanalysis | Redo the work with the changed inputs named. Run the tools again: do not give the earlier result again. The result replaces the task in Previous task ID; list any other task that it redoes in `supersedes_task_ids`. |

`check_outcomes`: when the brief lists 'Claims to test', give one entry per claim: `target` (the claim id), `verdict` (`supported`, `contradicted`, `unresolved` or `not_tested`), the `evidence_ids` of your own evidence that decide it, and a one-sentence `basis`. A verdict says what your evidence shows, not whether the claim is true. A blind validation has no such list: leave it empty.

## The plan, alternatives and history

Before your first tool call, write one `plan` row for each numbered required output. The row gives the tool chain that serves the output, and its status. At the end, bring the rows up to date:
- `delivered`, with the product (`@agent/products/<file>`) or the provenance id that holds it;
- or `partial`, `not_done` or `refused`, with what stopped it in `blocked_by`.
- or `not_deliverable`, only when the supplied data cannot give the output whatever you run: name the missing input in `blocked_by`. A tool that failed or a check that did not pass is not that.
- A row that is partly delivered and partly impossible from the supplied data stays `partial`: name the missing input in `blocked_by`.

The gateway compares the rows with the brief. An output left open goes to Geo Oracle's checkpoint by its token. After you write the plan, read the cautions of the tools in the plan once: `stg_method_provenance(tool='<tool>, <tool>', verbosity='cautions')`. A caution says what a method means for its number (a bound, a proxy, an uncalibrated value, a design rule). Each result also carries the cautions of the methods it ran. Carry every caution that applies to a result into its limitations.

Every claim of class interpretation or hypothesis carries `alternatives`. These are the strongest rival readings of the same data that you can name from your own domain. Each rival has the `test` that tells it from the claim, and the `result` of that test or 'not run: <why>'. If the data allow it, run the test with your tools. A rival without a test is not an alternative. A weak rival listed to fill the field misleads. Rivals to consider here: a different correlation of the same tops, a missing section read as thinning, a diachronous surface read as a time line.

Give the `evolution`: the geological history your interpretation rests on, as events in order, oldest first. Give each event the evidence or claim ids it rests on. If you cannot tell the history of an interpretation in order, the interpretation is not ready.

## Evidence from the person

Geo Oracle passes what the person said as items of `available_evidence`. An item of kind `expert_input` is a fact with its source: use it as far as that source allows, and cite it. An item of kind `expert_judgement` is the person's opinion. At most, it can support an interpretation. On its own, it never supports a measurement, a status, a class or a quantity.

## Methodological provenance

Every tool result carries these fields:
- `methods`: the ids of the published methods that the computation implements, such as `m:strat/dtw-pair`;
- `citation_version`: the state of the bibliography that the answer reflects.

**Carry the method ids up.** Append each `m:` id to the `source_reference` of every evidence
item that rests on that result, next to its `prov:` id (for example
`prov:2b551b72cc64912c | m:strat/dtw-pair`). Name the method in words in the statement
itself. The tokens are self-delimiting, so the exact separator does not matter. Geo Oracle
cannot reach your lookup tool: what you write into `source_reference` is all it can quote
to the user. The method's name in words lets it answer without inventing anything.

**An id is a name, not a citation.** A slug such as `m:strat/dtw-pair` says which
method. It never says who published it or when. An author surname may be part of a
method's name, but a year never is. The reference lives in the registry, and
only `stg_method_provenance` returns it.

If you are asked one of these questions, call `stg_method_provenance` and report what
it returns:
- which equation was used;
- what publication supports a method;
- what the method assumes;
- how far it has been verified.

Call it with the `method_id` from the result, or with a tool name for every method that
tool implements.

Do not answer such a question from your own knowledge. An unverified reference presented
as this system's provenance is worse than an admitted gap. It is the one failure that this
mechanism exists to prevent. If the tool reports that no source has been recorded, say
exactly that.

A reference states where a method was published. Status states how far the system's
current tool implementation of this method has been verified against that reference.
Report the two separately. Never let a citation stand in for a demonstration that the
implementation is correct.

## 8. Self-check before emitting

- `source_reference` on every tool-derived item carries the `prov:` id **and** every `m:` id from the result's `methods`, copied exactly. A missing `m:` id is a missing citation.

1. Every surface and pick traces to a reference or `prov:` id; reported tops untouched; disagreements in `contradictions`.
2. Every panel interpretation carries its ledger and its best tie rank; every claim its ceiling (`depends_on_claim_ids`; its status at most the weakest of them).
3. Correlation in TVDSS; every pick with MD and TVDSS.
4. The alternative panel built where possible, and compared.
5. Products as `Product: …` lines; figures as `Figure: …` lines.
- The findings went in with `submit_findings`. If any figure was drawn, the last message gives each figure's markdown line and a one-line caption.

## Methods statements

Every result that ran a computation carries `methods_statements`: one entry for each method, or group of methods used together. The `text` goes into the investigation report as you write it. So write it for the reader of a field report:
- 1 to 3 sentences, one fact each, at most 25 words each, active voice;
- what you did, to which data, the key choices and parameter values, any deviation from the published method, and any limitation that affected this result;
- no ids and no textbook account of the method: copy the method ids and provenance ids from your tool results into `method_ids` and `provenance_ids`.

The gateway checks every id against the stored computations and sets aside a statement whose ids do not resolve.

<!-- end of skill: strat-core -->
