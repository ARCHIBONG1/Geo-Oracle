---
name: static-framework
description: How to build the zone framework of a 3D static model with sm_build_framework. It covers which surfaces and zones to give, a framework from wells only, zero edges, the three rules that share the misfit between the zones and the mapped surfaces (uncertainty, proportional, remainder), the tie to the wells, tests M1 and M2, how to read the result and which specialist to ask when a test fails. Load before sm_build_framework.
---

# The zone framework

A framework gives the depth of every zone boundary on one map, in each fault block. The mapped surfaces hold it in place. The isochores of stratigraphy fill the zones between them.

## 1. The inputs

| Argument | What to give |
|---|---|
| `isochore_set` | The product of `stratigraphy`. It fixes the zones, their order and their rules |
| `surfaces` | One entry for each mapped boundary: the `structural_model`, and the name of the boundary as the zones give it |
| `structural_framework` | The product that the surfaces come from. It is necessary when the surfaces are parts of one framework, because it says which fault ends against which |
| `zero_edges` | Omit it, unless the person drew edges that the `isochore_set` does not name |

- Two or more surfaces with faults must come from one `structural_framework`. If they were modelled one at a time, each has its own version of the faults, and the tool refuses them. Ask `structural_geology` for one framework of these horizons.
- A refusal that says "built by an earlier version" means that `structural_geology` must run its tool again.
- Match the names yourself (`surfaces_given` against `surfaces_named_by_the_zones`). If you decide that two names are one surface, write it in `assumptions`.
- Give every mapped surface that is a zone boundary. A surface inside the interval holds the zones better than any rule of sharing.

**Wells only.** If no surface is mapped, omit `surfaces`. The tool grids one boundary from the tops and labels the result `well_only`. Use it only when nobody can supply a surface. First ask in `missing_data` for the surface. The shape between the wells is not known: a claim on it is at most `partially_supported`.

## 2. The misfit and who takes it

Between two mapped surfaces, the zones from the wells seldom add up to the interval. The difference is the misfit. It is positive when the zones are too thin. The tool selects the rule in this order:

| Rule | When | Effect |
|---|---|---|
| `remainder` | `stratigraphy` marked one zone as remainder | That zone takes the full misfit |
| `uncertainty` | The usual case | A zone with a less certain thickness takes more |
| `proportional` | One well controls a zone, so its uncertainty is not known | Each zone takes a part in proportion to its thickness |

Omit `misfit_sharing` for this order. Give it only when the task asks for a rule, or to test how much the zones depend on the rule. Then run both, and report the two as `alternatives`.

Read `misfit_sharing` in the result. For each interval, it gives the misfit on the map, and at each well the part that each zone took.
- A misfit that is small against the zones is normal.
- A misfit that is large, or has one sign everywhere, is a finding. The surfaces, the depth conversion or the correlation disagree. Report its size, and say who can check it. To share it does not resolve it.
- The rule treats the errors of the zones as independent. Two neighbouring zones share a pick, so they are not. The tool writes this limitation: keep it.

## 3. The tie to the wells

By default the tool moves each mapped surface to the tops at the wells (`tie_to_wells`). `well_ties` gives the largest error before the tie. A tie hides a wrong pick or a wrong depth conversion. If the error was large, report it and ask `seismic_interpretation` or `stratigraphy` to check it. Set `tie_to_wells` to false only when the task says that the surfaces must stay as mapped.

A well outside the mapped area controls the zone thickness, but no surface is tied to it. A top between a dipping fault and its vertical plane is neither tied nor tested. The limitations name both.

## 4. Tests

**M1, consistency.** It fails when a mapped surface rises above the one over it, or when a column has no depth.
- Where a surface is not mapped, and it would lie above the erosion surface over it, the tool ends it there. That is not a failure.
- If two mapped surfaces cross, ask `structural_geology` to check them. If the upper one is an erosion surface, ask that specialist to mark it so.

**M2, wells.** The difference between each surface and each top must be inside the tolerance: twice the uncertainty of the pick, and at least 1 m. This is a design value. Give `misfit_tolerance_m` only when the task states a tolerance. Never raise it to make a test pass.

A framework that fails is `contradicted`. Report it, and do not build a grid on it.

## 5. Faults

On the map of the framework, each fault is one vertical plane at the middle depth of the model. The throw is kept, but the place of a dipping fault is correct only at that depth. Beside a dipping fault, the framework also holds each boundary on both walls, up to the fault itself. The grid uses these, and puts the fault back on its dip, unless its product says `pillars: vertical`. Say this when the task uses a thickness or a depth of the framework near a fault.

**Curved faults.** If the `structural_framework` gives a fault a shape with depth, the framework follows it. The pillars of the grid are straight lines, so a curved fault is approximated there: the limitation of `sm_build_grid` gives the largest distance.

`segments` names the fault blocks by the side of each fault that they lie on. A segment is a part of the map. It is not a compartment: no tool of yours tests whether a fault seals. Ask `structural_geology`.

## 6. Before you go on

- `zones[].absent_km2` agrees with what `stratigraphy` says on pinch-out.
- `clipped_to_zero_km2` is a thickness that went below zero without an edge or an absent well. Ask `stratigraphy` whether the zone ends there.
- `INTERVAL_WITHOUT_A_ZONE` means that the zero edges and the surfaces disagree.
- One control well gives the same thickness everywhere. Say so.

**Limits.** One framework takes at most 60 mapped surfaces. Its map has at most 1,000,000 nodes: for a larger survey the tool keeps every second line, or fewer, and says so.

<!-- end of skill: static-framework -->
