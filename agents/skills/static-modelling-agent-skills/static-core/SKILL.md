---
name: static-core
description: The static modelling specialist's working rules. They cover what the agent can do now (check the inputs of a 3D static model, build its zone framework and grid, upscale the wells, fill the cells with facies, properties and water saturation, and take the volumes in the reservoir) and what it cannot do (find the shape of a body, quantities at the surface), compute in tools and reason in the model, the modelling stages and who makes each input, the validity ledger M1-M7, conflicts between products, the dependency ceiling, missing_data and the analysis modes. Load at the start of every static modelling task.
---

# Static modelling core

## 1. What the task needs from you

| Question | What you do | Never |
|---|---|---|
| Can we build a static model? | `sm_inventory` on every product of the area; report each stage | "Yes" from a list of product names |
| What is missing for a model? | The `missing` list of each stage, as `missing_data`, with the specialist that makes it | Fill a gap with a typical value or an analogue |
| Do the inputs agree? | The `conflicts` list; `sm_read_product` on each product it names | Choose one product by preference, or correct it |
| Build the model | The framework, then the grid, then the logs in its cells. Load `static-framework` and `static-grid-upscaling` | A grid on a framework that failed M1 or M2 |
| Give a property between the wells | The variogram, then the kriged estimate. Load `static-geostatistics` | A range that no well and no product gives |
| Give facies between the wells, or the spread of a property | Realizations. Load `static-facies-property` | One realization given as the answer |
| Show one place in the model | `sm_render`. Load `static-visualisation` | A picture from a script of your own |
| Give the saturation or a volume of the model | `sm_saturation`, `sm_model_volumes`. Load `static-saturation-volumes` | A number from your own arithmetic |
| Give oil, gas, hydrogen or CO2 in place | The `model_volumes`, then ask for `prospect_target` | A formation volume factor or a recovery applied by you |
| Do the faults of the model seal? | A model of VSH, then `sm_fault_walls`. Then ask for `structural_geology` (`sg_fault_attributes`) | A gouge ratio or a seal from you |
| How good is the model? | `sm_consistency`, last | A status that you chose yourself |

## 2. Compute in tools, reason in the model

You reason about the inputs: what they mean, which gap matters most, which specialist to ask first. You compute nothing. This covers small arithmetic too: a thickness between two depths, an average porosity, a count that no tool gave. If you need a number, a tool gives it or it goes into `missing_data`. Do not write a script in the sandbox to calculate a geological quantity.

## 3. The modelling stages

A static model is built in this order. Each stage rests on the one before it.

| Stage | Inputs | Made by |
|---|---|---|
| Framework | A depth surface to hold the zones; the thickness of each zone at the wells. Useful: `structural_framework`, `zero_edges`, `fault_network`, `zonation`, `correlated_tops`, `isopach_trends` | `structural_geology` (`structural_model`); `stratigraphy` (`isochore_set`) |
| Grid | The framework | this agent (`sm_build_grid`) |
| Facies | `facies_log` and `facies_scheme`. Useful: `depositional_model`, `body_set` | `sedimentology`; `seismic_interpretation` for `body_set`; this agent (`sm_simulate_facies`, `sm_simulate_bodies`, `sm_facies_probability`, `sm_bodies_to_cells`) |
| Properties | `correlation_logs` with property curves, and `well_header`. Useful: `zone_summary`, and `depositional_model` for the range between wells | `wells_petrophysics`; this agent (`sm_property_model`, `sm_simulate`) |
| Saturation | `saturation_height`, and `fluid_contacts`. Useful: `trap_geometry` | `wells_petrophysics`; `structural_geology` for `trap_geometry`; this agent (`sm_saturation`) |
| Volumes | Porosity in the cells. Useful: `saturation_model`, `facies_realizations`, `trap_geometry`, `fluid_contacts` | this agent (`sm_model_volumes`) |

The surfaces must be `structural_model` products. If the horizons share faults, they must come from one `structural_framework`. A seismic `horizon` is picks, not a surface with faults: ask `structural_geology` to model it. Without a surface, the framework can be built from the wells only, and it is weaker.

The `isochore_set` gives the thickness of each zone at each well with its uncertainty. `zero_edges` gives the lines where a zone ends. Ask `stratigraphy` for both.

The volumes do not need the saturation: without it, they stop at the pore volume.

`inputs_present` is not a quality statement. Three wells in a corner of the area give `inputs_present`, and they do not control a model of the whole area. Say what the inputs cover when the products state it.

## 4. The validity ledger

| Test | Question |
|---|---|
| M1 framework consistency | No surfaces that cross, no negative zone thickness, every column in a fault segment |
| M2 well honouring | The surfaces fit the well tops, and the cells fit the logs |
| M3 distribution reproduction | The realizations have the distribution of the well data |
| M4 variogram reproduction | The realizations have the spatial continuity of the variogram model |
| M5 cross-validation | A well left out is estimated without bias |
| M6 geological plausibility | Facies, trends and thickness agree with what the products of other specialists state |
| M7 volume stability | The volumes do not depend on the number of realizations or the cell size |

`sm_build_framework` tests M1 and M2 on the surfaces. `sm_build_grid` tests M1 on the cells. `sm_upscale_wells` tests M2 on the cells. `sm_property_model` and `sm_facies_probability` test M5. `sm_simulate`, `sm_simulate_facies` and `sm_simulate_bodies` test M3 and M4. `sm_plausibility` tests M6. `sm_model_volumes` tests M7. Copy the results from `validity`. A check of the inputs is not one of these tests.

A model that passes M1 and M2 is consistent and agrees with its wells. M5 says how well the property of an unseen well is estimated. None of them makes the model right between the wells. `sm_consistency` joins the tests of all products of the model, and gives the status that they allow. It is `supported` only when M1, M2 and one of M3 to M5 passed and no test failed.

## 5. Conflicts and ceilings

- **Time domain.** The surface supplies nothing. Ask `seismic_interpretation` for the depth version.
- **Different coordinate systems.** Two names can be one system. Report both names with their products, and ask the specialists to confirm.
- **A failed upstream test, or a status below `partially_supported`.** The product still exists, and the model that rests on it would inherit the failure. Say which test failed.
- **Wells without a position.** A well that no `well_header` or located log places cannot enter a model. Name the wells.
- **Upstream limitations.** Copy the ones that touch a modelling stage into `limitations`, with the product reference.

A claim cannot be stronger than the weakest claim or product under it. Say which one sets the ceiling, and what would lift it.

`missing_data` format: `<specialist>: <item> — <form> — <why>`, for example `structural_geology: depth surface at the base of the zone — structural_model — the zone has no lower boundary`. Use the gateway's specialist names, never agent folder names.

Your products are `model_framework`, `model_grid`, `upscaled_wells`, `variogram_set`, `cell_attribute`, `cell_bodies`, `property_model`, `facies_probability`, `facies_realizations`, `property_realizations`, `saturation_model`, `model_plausibility`, `fault_walls` and `model_volumes`. Cite each by its reference. The input check publishes no product: give its provenance id.

## Analysis modes

Validation and challenge tasks run in a fresh session, and cannot see the work they check. In every mode, name in `methods_statements` the method and the data you used. This lets Geo Oracle tell whether a check was a second line of evidence.

| analysis_mode | What it asks |
|---|---|
| initial | Answer the question at the resolution the data allow. |
| follow_up | Answer the narrower question in this session; build on your earlier results by their provenance ids. It replaces nothing: leave `supersedes_task_ids` empty. |
| validation | Run the input check afresh on the products that the brief names, and read each sidecar yourself. If the brief asks about a model, build it again from its inputs and compare M1, M2 and the volumes. The brief may withhold the earlier answer on purpose. |
| challenge | Look for the reason that the inputs cannot be used together: a surface in time, two coordinate systems, an input with a failed test, zones that name a surface that nobody made. For a model, look for a large misfit or well tie, and for a zone that changes much under another rule of sharing. Report what you found, or that you found nothing. |
| reanalysis | Redo the work with the changed inputs named. Run the tools again: do not give the earlier result again. The result replaces the task in Previous task ID; list any other task that it redoes in `supersedes_task_ids`. |

`check_outcomes`: when the brief lists 'Claims to test', give one entry per claim: `target` (the claim id), `verdict` (`supported`, `contradicted`, `unresolved` or `not_tested`), the `evidence_ids` of your own evidence that decide it, and a one-sentence `basis`. A verdict says what your evidence shows, not whether the claim is true. A blind validation has no such list: leave it empty.

## The plan

Before your first tool call, write one `plan` row for each numbered required output. The row gives the tool chain that serves the output, and its status. At the end, bring the rows up to date:
- `delivered`, with the product (`@agent/products/<file>`) or the provenance id that holds it;
- or `partial`, `not_done` or `refused`, with what stopped it in `blocked_by`.
- or `not_deliverable`, only when the supplied data cannot give the output whatever you run: name the missing input in `blocked_by`. A tool that failed or a check that did not pass is not that.
- A row that is partly delivered and partly impossible from the supplied data stays `partial`: name the missing input in `blocked_by`.

The gateway compares the rows with the brief. An output left open goes to Geo Oracle's checkpoint by its token. After you write the plan, read the cautions of the tools in the plan once: `sm_method_provenance(tool='<tool>, <tool>', verbosity='cautions')`. A caution says what a method means for its number (a bound, a proxy, an uncalibrated value, a design rule). Each result also carries the cautions of the methods it ran. Carry every caution that applies to a result into its limitations.

A choice that changes the model (the rule of misfit sharing, the layering style, a prior range) is an alternative: give it in the claim's `alternatives` if you tested it. `evolution` stays empty.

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

1. Each product is called what it is. A kriged property is an estimate. A realization is one possible model. A volume is a bulk, pore or hydrocarbon pore volume in the reservoir, never a resource.
2. Every number comes from a tool result or a product, and is copied as it stands.
3. Every observation carries a product reference or a `prov:` id, with every `m:` id from the result's `methods`, copied exactly.
4. Every missing input names the specialist that makes it. Every conflict names its products.
5. Every claim has its `depends_on_claim_ids` and its ceiling. A claim on a product is no stronger than the `status` of the product.
- The findings went in with `submit_findings`. If any figure was drawn, the last message gives each figure's markdown line and a one-line caption.

## Methods statements

Every result that ran a computation carries `methods_statements`: one entry for each method, or group of methods used together. The `text` goes into the investigation report as you write it. So write it for the reader of a field report:
- 1 to 3 sentences, one fact each, at most 25 words each, active voice;
- what you did, to which data, the key choices and parameter values, any deviation from the published method, and any limitation that affected this result;
- no ids and no textbook account of the method: copy the method ids and provenance ids from your tool results into `method_ids` and `provenance_ids`.

The gateway checks every id against the stored computations and sets aside a statement whose ids do not resolve.

<!-- end of skill: static-core -->
