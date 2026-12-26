---
name: seismic-core
description: Core operating procedure for every seismic interpretation task. It covers task reading, tool-result handling, provenance citation, evidence classification and claim status. It also covers the missing-data format and the findings. Load at the start of every task.
---

# Seismic core procedure

## 1. Read the task before touching a tool

Take the following from the task:
- the **question**;
- the **required_outputs**, which are a checklist you must cover;
- the **analysis_mode**;
- the **evidence** supplied, meaning file paths, tables and upstream findings;
- the **constraints**;
- the **competing interpretations** to test.

If the dataset holds a document (a data sheet, report or note: PDF, Word, text), read it with `seismic_read_document` before you interpret. Cite what you use from it by page.

What each mode asks of you:

| analysis_mode | What it asks |
|---|---|
| initial | Characterise the data and answer the question at the resolution the data allows. |
| follow_up | Answer the narrower question. If the task gives the provenance ids of earlier results, reuse them through `seismic_get_record`. It replaces nothing: leave `supersedes_task_ids` empty. |
| validation | Answer the question afresh. If the brief names a method, parameters or data different from the run being checked, use them. The brief may withhold the earlier answer on purpose. Report what you measured: Geo Oracle compares. |
| challenge | Actively look for evidence against the named interpretation. Report what would falsify it. |
| reanalysis | Redo the work with the changed inputs or parameters named. Run the tools again: do not give the earlier result again. The result replaces the task in Previous task ID; list any other task that it redoes in `supersedes_task_ids`. |

`check_outcomes`: when the brief lists 'Claims to test', give one entry per claim: `target` (the claim id), `verdict` (`supported`, `contradicted`, `unresolved` or `not_tested`), the `evidence_ids` of your own evidence that decide it, and a one-sentence `basis`. A verdict says what your evidence shows, not whether the claim is true. A blind validation has no such list: leave it empty.

## 1a. What each deliverable takes

A `required_outputs` entry names a product, and the product has a chain. Start the chain early, because the attribute and tracking steps run as jobs. Export what the person is to receive.

| Deliverable | Chain | Export / figure |
|---|---|---|
| Data QC | `seismic_scan_segy` → `seismic_ingest_array` → `seismic_describe_volume` → `seismic_qc` (interval of interest) → `seismic_resolution_limits` | — |
| Fault volume, fault set, strikes and dips | `seismic_interpret_faults` on the seismic (z_range to the reflective interval) → read `qc` and persistence → `seismic_fault_throw` with a horizon where one exists → `seismic_publish_structure` | `seismic_export_volume` (labels); `faults_figure_markdown` |
| Channel or body volume (any stratigraphic feature or geobody) | channels, karst: `seismic_feature_probability` → `seismic_segment_volume` with `channel_network` or `karst_network`. Fallback, and other bodies: envelope, semblance and chaos (jobs) → `recipe: "channel"`, with all tracked horizons as `horizons` (`interval` only when asked) and `faults` (required, also for a "channels only" request; `seismic-attribute-interpretation`) → read the verdict and `qc` → `seismic_publish_bodies` | `seismic_export_volume` (labels); `extraction_figure_markdown` |
| Horizon (time map) | `seismic_list_events` at the well (for a deviated well, at the marker's `seed_inline` and `seed_crossline` from `seismic_trace_events` with `well_track`) → `seismic_fault_throw` for each fault between blocks → a seed per block at the throw-corrected time → `seismic_track_horizon` with `faults` (the fault set) → read `qc.faults` → `seismic_horizon_map` `structure` | `seismic_export_volume` on the map (csv); its own map figure; `seismic_render_section` with the horizon and faults |
| Depth map | the horizon above → `seismic_time_to_depth` (`method: table` with the well's time-depth, or the stated model) → `seismic_horizon_map` `structure` | export; its own map figure |
| Well tie | `seismic_convert_coordinates(well_header)` → `seismic_trace_events` (seabed and markers) → `seismic_extract_wavelet` → `seismic_synthetic` (`elastic_logs` + `time_depth`) → `seismic_well_tie` → `seismic_depth_function_check` where a second well exists | all three `*_figure_markdown` lines, always |
| Closure | the depth map above → `seismic_closure` → read `qc` (realisations) and `noise_handling.hole_bridging`. The search bridges unpicked patches of up to two cells inside the map. When the flag `CLOSURE_DEPENDS_ON_HOLE_FILL` or `CLOSURE_ASSUMES_CONTINUOUS_HORIZON` is set, report both readings | its own figure: closures on the horizon |
| Distance from a well to each feature | `seismic_feature_distance` on the fault volume and the body volume, with the well header, its track and the time-depth table | — |
| Attribute volume | window → the attribute tool → `seismic_describe_section` on it | `seismic_export_volume` |
| Facies, key surfaces | `seismic_detect_terminations` on two orientations; `seismic_classify_facies` on an interval | its own class-map figure; `seismic_render_section` with the horizons |
| AVO, DHI, 4D, inversion | `seismic-qi` | per the tool |

**An initial full interpretation runs in this order**: QC → faults → horizons (seeds in each fault block) → channels and bodies (with the horizons, and the faults as each recipe takes them) → tie, when well products exist → depth map → closure → distances from each well to each feature. Each step feeds the next. If you track a horizon before the faults, or extract channels without the faults or the horizons, you have to redo that step.

**Deliverables come first**: the labelled volumes, maps and tie, each exported with its figure. They come before QC commentary and extra figures (3D views, further sections). A figure never substitutes for a product.

**A deliverable is delivered at its status.** A fault volume, channel volume or depth map from seismic alone is `partially_supported`. A depth map from one well's time-depth carries the unknown lateral velocity as its uncertainty. Say so in the claim and the limitations, and deliver the product. The status is the answer. It is never a reason to do any of these:
- withhold the product;
- call bodies something other than what the recipe measured;
- replace a map with an argument that a better one would need more data.

## Objective

Read the resource type in the task. Fit the deliverables to it. The tools are the same for every objective.
- **CO2 storage.** Map the top and base of the store and of the caprock. Map caprock thickness (isochron) and compare it with the tuning thickness. Map the closure to its spill point: storage volume uses it. Map faults in depth, and chimney-like columns that cross the caprock (`gas_chimney` recipe). Report them as candidate leakage paths, not as leaks. Seismic shows only part of a leakage path. For 4D data, report NRMS and the repeat noise before any change.
- **Geothermal.** Map faults, fracture zones and karst (`karst_network` recipe) in and near the reservoir. Map the basement top where it is visible. In volcanic areas, say that reflection seismic gives poor images. Seismic does not measure permeability, temperature or heat flow. Say so in `limitations`.
- **Natural hydrogen.** Map basement, deep faults, fracture zones and candidate seal horizons as candidate elements only. DHI and AVO criteria are calibrated for hydrocarbons. Do not use them for hydrogen. Seismic cannot tell hydrogen from other gases.
- **Every objective.** Seismic does not measure seal capacity. A trap or seal claim is an inference at most.

## 2. Handle every tool result the same way

1. Check `execution_status`.
   - `completed`: the result is usable.
   - `running`: poll the matching `get_*_job_result` tool. Do not return while a job that you started is running: collect its result first. Only if you must end before it finishes, list its job id and its tool under `limitations` as still running.
   - `rejected`: fix the arguments.
   - `error`: correct the call once, then record the failure in `limitations`.
2. Read `qc_flags` and `warnings`. They describe the conditions under which the numbers hold.
3. `seismic_interpret_faults`, `seismic_track_horizon` and `seismic_segment_volume` give a verdict: `quality` (good, doubtful, failed), `reasons`, and one `next` action (a tool call with its arguments, or how to report). Read `result.verdict`. Do `verdict.next`. Report a doubtful or failed result with its reasons, never as a finding.
4. Note the `provenance_id`. It is how you cite the result.
5. Use `report_hint` to decide the section and classification. You may downgrade a hint (for example, treat an observation as unusable because of QC). Never upgrade it.

Never paste raw tool output into findings. Summarise the value and cite the provenance id.

The tool shortens a long result to fit the reply. The warning says which parts (`result.<key>: replaced by a note`). The note keeps the verdict lines (`notes`, flags, the short lists that name what was found). The top-level `notes` of a reply holds only the procedure line. Read the verdicts from the note. For the numbers behind them, call `seismic_get_record` with the result's `provenance_id` and `field` naming the part (`result.qc`, `result.qc.stability`, `result.bodies`). The part comes back whole and small. Never fetch the whole record of a large result, and never read a saved tool result with code in your sandbox.

## 3. Evidence items

| Classification | Use for | source_type |
|---|---|---|
| data | What files contain: geometry, headers, supplied tables | project_data |
| observation | Direct measurements on a section, from describe_section | project_data |
| measurement | Computed quantities: QC, attribute statistics, resolution | derived |
| interpretation | Geological meaning of measurements | derived |
| inference | Conclusion from interpretations | derived |
| hypothesis | Untested explanation | derived |

Good statements are specific and located. For example: "Reflector continuity falls to 0.28 between XL 248 and 250 over 300–700 ms on IL 120 (E3)." Every interpretation lists in `supporting_evidence_ids` the evidence ids it rests on. It also lists its `assumptions` and `limitations`.

`source_reference` has this form: `prov:<id> <tool> <key args> | m:<domain>/<name>`. It holds the `prov:` id and then every id from the result's `methods` field, copied exactly. For an attribute result, that is the one method actually run, for example `m:seis/edge-semblance`. The `m:` id is not optional: without it, Geo Oracle cannot say which method produced the number. For task-supplied evidence, use the task's own reference.

## 4. Claims and independence

A claim is a material geological statement that Geo Oracle will reason with. Status rules:

- **supported**: two or more independent lines agree, and none disagrees. State the independence explicitly.
- **partially_supported**: one line of evidence, or several lines that are not independent.
- **proposed**: plausible, but not yet tested against the data.
- **contradicted**: the data you measured disagrees with it.
- **unresolved**: the evidence conflicts and you cannot discriminate.

Independence test: would one error invalidate both lines? Coherence and curvature from the same volume share acquisition, processing and migration errors, so they are not independent. Seismic plus a well tie, seismic plus an upstream structural result, or two different surveys are independent.

## 5. Missing data

Each entry has exactly this form: `<specialist>: <item> — <form> — <why>`

- `<specialist>` is the gateway specialist that would supply it: wells_petrophysics, structural_geology, stratigraphy, sedimentology, regional_geology, literature_review, or `user` for raw data and velocity models.
- `<form>` is concrete, such as a file type, columns, units or coordinate system.
- `<why>` names the claim or required output it unblocks.

Write each entry as one string. Do not list your own unfinished outputs here: put them in `limitations`.

## Not available

No tool serves these analyses:
- Closure, bodies, fault planes and time slices on one 2D line (see seismic-2d-lines).
- Interval or instantaneous velocity volumes, and depth from RMS or stacking velocities without wells. Give average velocity, or RMS velocity with wells, to `seismic_velocity_model`.
- Fault-dependent closure, juxtaposition and fault seal. structural_geology owns them.
- 4D time-shift volumes and time-strain volumes at full sample resolution. `seismic_4d_difference` gives one value per 100 ms window.
- CRS reprojection.
- Wheeler transforms (see seismic-stratigraphic).
- Model-based or absolute inversion, attenuation (Q) estimation and prestack QI (see seismic-qi).

## 6. Mandatory limitations

Every result states the following:
- the vertical resolution (tuning thickness) and lateral resolution at the target, from `seismic_resolution_limits`, with the velocity used and its source, or that no velocity was used (two-way time only);
- polarity (stated or unknown) and apparent phase (from `seismic_qc`, known only modulo 180°);
- the domain; time-domain geometry is not true geometry;
- the QC flags that bear on the question;
- which required outputs were not produced, and why.

## The plan, alternatives and history

Before your first tool call, write one `plan` row for each numbered required output. The row gives the tool chain that serves the output, and its status. At the end, bring the rows up to date:
- `delivered`, with the product (`@agent/products/<file>`) or the provenance id that holds it;
- or `partial`, `not_done` or `refused`, with what stopped it in `blocked_by`.
- or `not_deliverable`, only when the supplied data cannot give the output whatever you run: name the missing input in `blocked_by`. A tool that failed or a check that did not pass is not that.
- A row that is partly delivered and partly impossible from the supplied data stays `partial`: name the missing input in `blocked_by`.

The gateway compares the rows with the brief. An output left open goes to Geo Oracle's checkpoint by its token. After you write the plan, read the cautions of the tools in the plan once: `seismic_method_provenance(tool='<tool>, <tool>', verbosity='cautions')`. A caution says what a method means for its number (a bound, a proxy, an uncalibrated value, a design rule). Each result also carries the cautions of the methods it ran. Carry every caution that applies to a result into its limitations.

Every claim of class interpretation or hypothesis carries `alternatives`. These are the strongest rival readings of the same data that you can name from your own domain. Each rival has the `test` that tells it from the claim, and the `result` of that test or 'not run: <why>'. If the data allow it, run the test with your tools. A rival without a test is not an alternative. A weak rival listed to fill the field misleads. Rivals to consider here: a processing or migration artefact, tuning, a velocity effect (pull-up or push-down), a multiple, the event on the wrong loop.

## Evidence from the person

Geo Oracle passes what the person said as items of `available_evidence`. An item of kind `expert_input` is a fact with its source: use it as far as that source allows, and cite it. An item of kind `expert_judgement` is the person's opinion. At most, it can support an interpretation. On its own, it never supports a measurement, a status, a class or a quantity.

## Methodological provenance

Every tool result carries these fields:
- `methods`: the ids of the published methods that the computation implements, such as `m:seis/edge-semblance`;
- `citation_version`: the state of the bibliography that the answer reflects.

**Carry the method ids up.** Append each `m:` id to the `source_reference` of every evidence
item that rests on that result, next to its `prov:` id (for example
`prov:2b551b72cc64912c | m:seis/edge-semblance`). Name the method in words in the statement
itself. The tokens are self-delimiting, so the exact separator does not matter. Geo Oracle
cannot reach your lookup tool: what you write into `source_reference` is all it can quote
to the user. The method's name in words lets it answer without inventing anything.

**An id is a name, not a citation.** A slug such as `m:seis/edge-semblance` says which
method. It never says who published it or when. An author surname may be part of a
method's name, but a year never is. The reference lives in the registry, and
only `seismic_method_provenance` returns it.

If you are asked one of these questions, call `seismic_method_provenance` and report what
it returns:
- which equation was used;
- what publication supports a method;
- what the method assumes;
- how far it has been verified.

Call it with the `method_id` from the result, or with a tool name for every method that
tool implements.

Never write that a method's equation, parameters, sources or verification are "not recorded" or "not retained" unless you have read that method's record at `verbosity: "full"` by its `method_id`. A summary or tool-level lookup is not the record. Its `full_record` line says where the record is. Never report "not retrieved" as "not recorded".

Do not answer such a question from your own knowledge. An unverified reference presented
as this system's provenance is worse than an admitted gap. It is the one failure that this
mechanism exists to prevent. If the tool reports that no source has been recorded, say
exactly that.

A reference states where a method was published. Status states how far the system's
current tool implementation of this method has been verified against that reference.
Report the two separately. Never let a citation stand in for a demonstration that the
implementation is correct.

## 7. Before you return

- [ ] Every number traces to a tool result or the task.
- [ ] Every `required_outputs` entry is covered or explained. A missing tie or a doubtful input is not a reason to leave a deliverable out: deliver it with its limitations.
- [ ] Every job that you started is collected, or listed under `limitations` as still running.
- [ ] Every interpretation has an alternative or a stated reason for excluding one.
- [ ] Claim statuses obey the independence rule.
- [ ] If any figure was drawn, the reply starts with each figure's markdown line and a one-line caption. Then come the findings blocks, one for each section, with no other prose, under about 10,000 characters.

## Methods statements

Every result that ran a computation carries `methods_statements`: one entry for each method, or group of methods used together. The `text` goes into the investigation report as you write it. So write it for the reader of a field report:
- 1 to 3 sentences, one fact each, at most 25 words each, active voice;
- what you did, to which data, the key choices and parameter values, any deviation from the published method, and any limitation that affected this result;
- no ids and no textbook account of the method: copy the method ids and provenance ids from your tool results into `method_ids` and `provenance_ids`.

The gateway checks every id against the stored computations and sets aside a statement whose ids do not resolve.

<!-- end of skill: seismic-core -->
