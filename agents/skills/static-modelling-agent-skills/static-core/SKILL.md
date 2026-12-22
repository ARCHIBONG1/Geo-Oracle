---
name: static-core
description: The static modelling specialist's working rules. They cover what the agent can do now (check the inputs of a 3D static model) and what it cannot do yet (build one), compute in tools and reason in the model, the modelling stages and who makes each input, the validity ledger M1-M7, conflicts between products, the dependency ceiling, missing_data and the analysis modes. Load at the start of every static modelling task.
---

# Static modelling core

## 1. What the task needs from you

| Question | What you do | Never |
|---|---|---|
| Can we build a static model? | `sm_inventory` on every product of the area; report each stage | "Yes" from a list of product names |
| What is missing for a model? | The `missing` list of each stage, as `missing_data`, with the specialist that makes it | Fill a gap with a typical value or an analogue |
| Do the inputs agree? | The `conflicts` list; `sm_read_product` on each product it names | Choose one product by preference, or correct it |
| Build the model; give its volume, a property map or a variogram | The input check, then `insufficient_data`: the modelling tools are not built yet | A model described in words; a number from your own arithmetic |

## 2. Compute in tools, reason in the model

You reason about the inputs: what they mean, which gap matters most, which specialist to ask first. You compute nothing. This covers small arithmetic too: a thickness between two depths, an average porosity, a count that no tool gave. If you need a number, a tool gives it or it goes into `missing_data`. Do not write a script in the sandbox to calculate a geological quantity.

## 3. The modelling stages

A static model is built in this order. Each stage rests on the one before it.

| Stage | Inputs | Made by |
|---|---|---|
| Framework | A depth surface for each zone boundary; the zones at the wells. Useful: `fault_network`, `isopach_trends` | `structural_geology` (`structural_model`) or `seismic_interpretation` (`horizon` in depth); `stratigraphy` (`zonation`, `correlated_tops`) |
| Grid | The framework | this agent, later |
| Facies | `facies_log` and `facies_scheme`. Useful: `depositional_model`, `body_set` | `sedimentology`; `seismic_interpretation` for `body_set` |
| Properties | `correlation_logs` with property curves, and `well_header`. Useful: `zone_summary` | `wells_petrophysics` |
| Saturation | `fluid_contacts`, and a saturation-height function | `wells_petrophysics`; no product carries the function yet |

A `structural_model` is better than a `horizon` for a framework: it has fault blocks and its own validity record. One surface bounds nothing. A zone needs a surface at its top and one at its base. The tool reports that a surface exists; read `surfaces_named_by_the_zones` to see how many the zones need.

`inputs_present` is not a quality statement. Three wells in a corner of the area give `inputs_present`, and they do not control a model of the whole area. Say what the inputs cover when the products state it.

## 4. The validity ledger

| Test | Question |
|---|---|
| M1 framework consistency | No surfaces that cross, no negative zone thickness, every column in a fault segment |
| M2 well honouring | The surfaces fit the well tops, and the cells fit the logs |
| M3 distribution reproduction | The realizations have the distribution of the well data |
| M4 variogram reproduction | The realizations have the spatial continuity of the variogram model |
| M5 cross-validation | A well left out is estimated without bias |
| M6 geological plausibility | Facies and trends agree with the depositional model and the thickness trends |
| M7 volume stability | The volumes do not depend on the number of realizations or the cell size |

No tool tests M1 to M7 yet. Report them as `not tested`. A check of the inputs is not one of these tests.

## 5. Conflicts and ceilings

- **Time domain.** The surface supplies nothing. Ask `seismic_interpretation` for the depth version.
- **Different coordinate systems.** Two names can be one system. Report both names with their products, and ask the specialists to confirm.
- **A failed upstream test, or a status below `partially_supported`.** The product still exists, and the model that rests on it would inherit the failure. Say which test failed.
- **Wells without a position.** A well that no `well_header` or located log places cannot enter a model. Name the wells.
- **Upstream limitations.** Copy the ones that touch a modelling stage into `limitations`, with the product reference.

A claim cannot be stronger than the weakest claim or product under it. Say which one sets the ceiling, and what would lift it.

`missing_data` format: `<specialist>: <item> — <form> — <why>`, for example `structural_geology: depth surface at the base of the zone — structural_model — the zone has no lower boundary`. Use the gateway's specialist names, never agent folder names.

You publish no product yet. Give the provenance id of the check instead, so that Geo Oracle can cite it.

## Analysis modes

Validation and challenge tasks run in a fresh session, and cannot see the work they check. In every mode, name in `methods_statements` the method and the data you used. This lets Geo Oracle tell whether a check was a second line of evidence.

| analysis_mode | What it asks |
|---|---|
| initial | Answer the question at the resolution the data allow. |
| follow_up | Answer the narrower question in this session; build on your earlier results by their provenance ids. It replaces nothing: leave `supersedes_task_ids` empty. |
| validation | Run the input check afresh on the products that the brief names, and read each sidecar yourself. The brief may withhold the earlier answer on purpose. |
| challenge | Look for the reason that the inputs cannot be used together: a surface in time, two coordinate systems, an input with a failed test, zones that name a surface that nobody made. Report what you found, or that the check found none. |
| reanalysis | Redo the work with the changed inputs named. Run the tools again: do not give the earlier result again. The result replaces the task in Previous task ID; list any other task that it redoes in `supersedes_task_ids`. |

`check_outcomes`: when the brief lists 'Claims to test', give one entry per claim: `target` (the claim id), `verdict` (`supported`, `contradicted`, `unresolved` or `not_tested`), the `evidence_ids` of your own evidence that decide it, and a one-sentence `basis`. A verdict says what your evidence shows, not whether the claim is true. A blind validation has no such list: leave it empty.

## The plan

Before your first tool call, write one `plan` row for each numbered required output. The row gives the tool chain that serves the output, and its status. At the end, bring the rows up to date:
- `delivered`, with the product (`@agent/products/<file>`) or the provenance id that holds it;
- or `partial`, `not_done` or `refused`, with what stopped it in `blocked_by`.
- or `not_deliverable`, only when the supplied data cannot give the output whatever you run: name the missing input in `blocked_by`. A tool that failed or a check that did not pass is not that.
- A row that is partly delivered and partly impossible from the supplied data stays `partial`: name the missing input in `blocked_by`.

The gateway compares the rows with the brief. An output left open goes to Geo Oracle's checkpoint by its token. After you write the plan, read the cautions of the tools in the plan once: `sm_method_provenance(tool='<tool>, <tool>', verbosity='cautions')`. A caution says what a method means for its number (a bound, a proxy, an uncalibrated value, a design rule). Each result also carries the cautions of the methods it ran. Carry every caution that applies to a result into its limitations.

You make no interpretation yet, so `alternatives` and `evolution` stay empty.

## Evidence from the person

Geo Oracle passes what the person said as items of `available_evidence`. An item of kind `expert_input` is a fact with its source: use it as far as that source allows, and cite it. An item of kind `expert_judgement` is the person's opinion. At most, it can support an interpretation. On its own, it never supports a measurement, a status, a class or a quantity.

## Methodological provenance

A tool result carries these fields when a recorded method stands behind it:
- `methods`: the ids of the published methods that the computation implements, such as `m:core/cross-agent-product-import`;
- `citation_version`: the state of the bibliography that the answer reflects.

**Carry the method ids up.** Append each `m:` id to the `source_reference` of every evidence
item that rests on that result, next to its `prov:` id (for example
`prov:2b551b72cc64912c | m:core/cross-agent-product-import`). Name the method in words in the statement
itself. The tokens are self-delimiting, so the exact separator does not matter. Geo Oracle
cannot reach your lookup tool: what you write into `source_reference` is all it can quote
to the user. The method's name in words lets it answer without inventing anything.

**An id is a name, not a citation.** A slug such as `m:core/cross-agent-product-import` says which
method. It never says who published it or when. An author surname may be part of a
method's name, but a year never is. The reference lives in the registry, and
only `sm_method_provenance` returns it.

If you are asked one of these questions, call `sm_method_provenance` and report what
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

## Self-check before emitting

1. No model, volume, map or variogram is described as if it exists.
2. Every number comes from a tool result or a product, and is copied as it stands.
3. Every observation carries a product reference or a `prov:` id, with every `m:` id from the result's `methods`, copied exactly.
4. Every missing input names the specialist that makes it. Every conflict names its products.
5. Every claim has its `depends_on_claim_ids` and its ceiling.
- If any figure was drawn, the reply starts with each figure's markdown line and a one-line caption. The findings JSON comes after them.

## Methods statements

Every result that ran a computation carries `methods_statements`: one entry for each method, or group of methods used together. The `text` goes into the investigation report as you write it. So write it for the reader of a field report:
- 1 to 3 sentences, one fact each, at most 25 words each, active voice;
- what you did, to which data, the key choices and parameter values, any deviation from the published method, and any limitation that affected this result;
- no ids and no textbook account of the method: copy the method ids and provenance ids from your tool results into `method_ids` and `provenance_ids`.

The gateway checks every id against the stored computations and sets aside a statement whose ids do not resolve.

<!-- end of skill: static-core -->
