---
name: static-saturation-volumes
description: How to fill a static model with water saturation, take its volumes, and state the status of the model. It covers the saturation-height function and who makes it, the contact, the closure, one call for each accumulation, net rock, bulk, pore and hydrocarbon pore volume, tests M6 and M7, the ledger, the uncertainty of the surfaces and faults, and what the spread of a volume does and does not show. Load before sm_saturation, sm_model_volumes, sm_structural_spread, sm_plausibility or sm_consistency.
---

# Saturation, volumes and the status of the model

## 1. What you can give

| Inputs | Volumes | Tool |
|---|---|---|
| A grid alone | The bulk rock volume, by zone and fault segment: give `grid` and no `porosity` | `sm_model_volumes` |
| A grid with porosity in its cells | Bulk, net and pore volume, by zone and fault segment | `sm_model_volumes` |
| Also a contact, and a closure if there is one | The same, above the contact and inside the closure | `sm_model_volumes` |
| Also permeability in the cells and a `saturation_height` product | Water saturation of each cell, then the hydrocarbon pore volume | `sm_saturation`, then `sm_model_volumes` |

All volumes are in the reservoir. The quantity at the surface needs a formation volume factor, and `prospect_target` computes it from your `model_volumes`. Never multiply or divide a volume yourself.

When the task asks only for the rock volume, give `grid`. Every zone then counts, also one that has no porosity. Do not make a property for it.

If there is no `saturation_height`, give the pore volume and stop there. Ask `wells_petrophysics` for the function: it needs capillary-pressure data, and `petro_saturation_height` publishes it with method `leverett_j`. Do not put a saturation from the logs of the wells in all cells.

## 2. The accumulation

One call is one accumulation: one contact.

- **Contact.** Give `contacts`, the `fluid_contacts` product. The tool takes its level between a hydrocarbon and water. If the product holds none, or more than one, the tool refuses. Then give `contact_tvdss_m` with `contact_basis`: the product, the claim or the name of the scenario. Never take a depth from memory.
- **Closure.** Give `closure`, the `trap_geometry` product, when there is one. Without it, all rock above the contact counts, also rock that is not closed. The tool then says how many separate highs there are, and how much rock reaches the edge of the model.
- **A contact below the spill point is refused.** That is a conflict between two products. Report it to `structural_geology` and `wells_petrophysics`. Do not move the contact to pass the check.
- **Segments.** If fault blocks have different contacts, make one call for each group of segments, with `segments`.
- **Scenarios.** For an uncertain contact, run a shallower and a deeper case, and give each its own `name`. Report each case. Do not average them.

`sm_model_volumes` takes the contact, the closure, the zones and the segments from the `saturation_model`. Do not give them again.

## 3. Net rock

Give one of these, or neither:
- `net_to_gross`: a property of the cells. The porosity must then be that of the net rock.
- `facies` with `net_facies`: the facies that are net rock. Take the choice from `sedimentology` or from the cutoffs of `wells_petrophysics`, and name the source.

With neither, all rock counts as net, and the tool says so. Say it too.

## 4. Test M7

M7 asks if the volume is stable. It has two parts:
- **Realizations:** the sampling error of the 10, 50 and 90 % values is at most 5 % of the middle value.
- **Cells:** the middle value changes by at most 5 % in a grid with other cells, beyond the sampling error.

For the second part, build a second grid of the same framework with at least 2 times fewer (or more) cells. Fill it in the same way, run `sm_model_volumes` on it, and give that product as `compare_with`. Without it, M7 is `not tested`. The two limits are design rules of this system, not published ones.

If M7 fails for the realizations, use more of them. If it fails for the cells, use finer cells. If you cannot, report the volume as not stable.

## 4a. Two models of one field

When the task gives two sets of surfaces or faults, build each model on its own and give each its own `name`. Then run `sm_model_volumes` for one with the `model_volumes` product of the other as `alternative`. The contact, the zones and the rule for net rock must be the same in both. The result gives the difference of each volume, zone by zone, and the faults of each model. Report the difference with its unit and its per cent. Say which input causes it, as an interpretation.

## 4b. The uncertainty of the surfaces and the faults

`sm_structural_spread` takes your `model_volumes` and the `framework_realizations` product of `structural_geology`. It builds the grid again on each version of the surfaces and faults, ties it to the wells, and takes the volume again. Its product holds both spreads: with the base surfaces, and with the changed ones.

- Run it on the volume of the base model. Then report its result with the base volume, not in place of it.
- If the brief has no `framework_realizations`, ask `structural_geology` for one. Say which errors matter: the picks, the depth conversion, the place and the dip of the faults. Never give an error of your own.
- The contact stays fixed. A volume that is filled to its spill point is refused, because the spill point moves with the surfaces. Ask `structural_geology` for the realizations of the closure.
- A model that an earlier version of a tool made can be refused. Build the framework, the grid and the volume again.
- The tool names the versions that fail M1. If there are many, the errors are too large for this framework. Report it to `structural_geology`.

## 5. M6 and the ledger

`sm_plausibility` measures the model against statements about the rock. You read the products and decide what each one states. The tool measures, and gives `met`, `contradicted` or `not shown` for each statement.

- Take each statement from a product of another specialist: `depositional_model`, `facies_log`, `isopach_trends`, `body_set`. Give its reference as `basis`, and its own words as `statement`.
- Write the statements before you look at the model. A statement chosen because the model shows it tests nothing.
- Do not use a number that you gave to the simulation, such as a proportion or a body size. The model meets it by construction. The best statements come from a product that the model did not use.
- Take a number only as the product gives it. If the product says "sand decreases to the north" with no number, use `increases` with the opposite direction.

| `expected` | Give |
|---|---|
| `absent` | `facies` |
| `proportion` | `facies`, `low` and `high` as parts of 1 |
| `increases` | `towards` (up, down or an azimuth). Also `facies` for a facies model |
| `extent` | `facies`, `towards`, `low` and `high` in metres |
| `not_beside` | `facies` and `beside` |
| `thickens` | `towards`, an azimuth |

- `not shown` is not a failure: the realizations do not agree. Then M6 is `not tested`.
- If the model contradicts a statement, find the reason before you change anything. The model can be wrong, or the statement can be about another area or zone. Report both references. Never remove the statement to pass the test.
- If no product states anything that can be measured, M6 stays `not tested`. Say so.

Run `sm_consistency` last, with every product of the model, also the `model_plausibility`. It joins the tests and gives the `status`:

| Status | Rule |
|---|---|
| `supported` | M1 and M2 passed, one of M3, M4 and M5 passed, and no test failed |
| `partially_supported` | M1 and M2 passed, and no test failed |
| `proposed` | M1 or M2 is not tested |
| `contradicted` | A test failed, and nothing explains the failure |
| `unresolved` | A rival model with another framework passes the same tests |

- `explanations`: a reason for a failed test, in a full sentence, that comes from a product or a result. An explained failure is not a pass. Never write one only to change the status.
- `supported` means that the model agrees with its data in these tests. It does not mean that the model is right between the wells.
- The dependency ceiling still applies: your claim takes the lower of this status and the weakest upstream claim.

## 6. What to report

- The volume by its name: bulk volume, pore volume, or hydrocarbon pore volume in the reservoir. Never "reserves", "resources" or "oil in place".
- The contact with its basis, the closure, the rule for net rock, and the number of realizations.
- The percentiles in words: "10 % of the realizations are below". Two conventions exist for P10 and P90.
- **What the spread is not.** From `sm_model_volumes`, it is the spread of the simulated properties: the framework is held fixed. From `sm_structural_spread`, it also holds the surfaces and the faults. In both, the contact, the variogram and the distribution are held fixed, and the full uncertainty is larger. Say so each time.
- The results of M6 and M7, also when they are `not tested`.
- Each limitation that the tool gives and that touches the volume.

A task for CO2 or hydrogen storage needs the pore volume. The saturation-height function here is that of a hydrocarbon in water. Do not use it for another fluid.

For Petrel, `sm_export_petrel` writes the first five realizations of a `saturation_model` with the keyword SWAT. Cells outside the accumulation hold 1, which is water.

<!-- end of skill: static-saturation-volumes -->
