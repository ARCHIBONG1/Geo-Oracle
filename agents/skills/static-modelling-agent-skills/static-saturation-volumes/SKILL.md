---
name: static-saturation-volumes
description: How to fill a static model with water saturation, take its volumes, and state the status of the model. It covers the saturation-height function and who makes it, the contact, the closure, one call for each accumulation, net rock, bulk, pore and hydrocarbon pore volume, tests M6 and M7, the ledger, and what the spread of a volume does and does not show. Load before sm_saturation, sm_model_volumes or sm_consistency.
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

## 5. M6 and the ledger

No tool tests M6. Compare the facies and the trends of the model with the `depositional_model` yourself. Write what agrees and what does not as an interpretation. In the ledger, M6 stays `not tested`.

Run `sm_consistency` last, with every product of the model. It joins the tests and gives the `status`:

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
- **What the spread is not.** It is the spread of the simulated properties. The framework, the contact, the variogram and the distribution are held fixed. The full uncertainty is larger. Say so each time.
- The result of M7, also when it is `not tested`.
- Each limitation that the tool gives and that touches the volume.

A task for CO2 or hydrogen storage needs the pore volume. The saturation-height function here is that of a hydrocarbon in water. Do not use it for another fluid.

For Petrel, `sm_export_petrel` writes the first five realizations of a `saturation_model` with the keyword SWAT. Cells outside the accumulation hold 1, which is water.

<!-- end of skill: static-saturation-volumes -->
