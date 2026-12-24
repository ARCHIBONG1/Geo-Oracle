---
name: structural-fault-seal
description: Juxtaposition, shale gouge ratio, shale smear factor and calibrated column heights from a petrophysics Vsh log and a sourced throw; thresholds, calibrations and what the seal conclusion depends on. It also covers the seal over a whole fault surface from a static model. Load before sg_fault_seal or sg_fault_attributes.
---

# Fault seal

## Which tool

| You have | Use | It gives |
|---|---|---|
| A Vsh log at one well and one throw | `sg_fault_seal` | One profile of the seal at one place on the fault |
| A `fault_walls` product of static_modelling | `sg_fault_attributes` | The seal at each point of each fault, and an Allan diagram |

If a static model with Vsh exists, use `sg_fault_attributes`: the beds and the throw change along the fault there. If the model has no `fault_walls`, request it from static_modelling (`sm_fault_walls`). Do not wait for a static model when the question is about one place: `sg_fault_seal` answers it.

## Inputs of `sg_fault_seal`

- A `vshale_log` product from wells_petrophysics at a well near the fault, read with `sg_read_product` (method, endpoints, depth columns). Use `tvdss_m`.
- A throw at the interval of interest, with its source. Cite the source in `depends_on`. The source is one of these:
  - a seismic throw measurement;
  - a throw profile (`sg_throw_profile`: `max_throw_own_m`, the fault's own maximum away from the junctions with other faults; null with a reason in `own_throw` when no segment qualifies);
  - a stated offset.
- The interval on the fault (top and base) must lie inside the log, and the log must reach `top - throw`. Otherwise, the tool refuses, and tells you the log's range.

## What `sg_fault_seal` computes

- **Juxtaposition**: at each point on the fault, the footwall lithology against the hanging-wall lithology displaced by the throw. The tool classes a bed as sand below the Vsh cutoff, and as shale at or above it (`vsh_cutoff`, default 0.5; state it). The same cutoff defines the shale beds of the SSF, so a bed is classed alike in both. Sand-sand windows are where juxtaposition alone does not seal.
- **SGR** (Yielding et al. 1997): the Vsh-weighted thickness of the beds that slipped past each point, over the throw, in percent. SGR is undefined where the slipped interval leaves the log. The gouge is taken to seal above a threshold (15-20 % in mixed clastics, about 20 % for oil: Bretan et al. 2003). Set it with `sgr_threshold_pct` (default 20), and cite the calibration you use.
- **SSF** (Lindsay et al. 1993): throw over shale-bed thickness, per shale bed.
  - The tool measures beds between the cutoff crossings.
  - It uses only the beds of the interval that slipped past the analysed part of the fault.
  - Smears may become incomplete above about 7 (Yielding et al. 1997 see no seal above about 6).
- **Column height** (Bretan et al. 2003): the across-fault pressure difference from the lowest SGR in a sand-sand window. The tool converts it to a column with the fluid densities you give (water and hydrocarbon or CO2, from wells_petrophysics or stated). Burial depth selects the calibration constant. With `depth_column` `md_m`, give `md_datum_elevation_m` and `water_depth_m` (offshore) or `ground_elevation_m` (onshore). Otherwise give `max_burial_below_surface_m`, or the tool refuses. Below `sgr_threshold_pct`, the column is 0, so the column and the threshold test agree.

## What `sg_fault_attributes` computes

- The equations are those of `sg_fault_seal`. The beds come from the cells of the static model on each wall, not from one log.
- **SGR** is the mean of the two walls. `sgr_half_range_pct` is half their difference. If the difference is large, the beds change across the fault: say so.
- **Reservoir against reservoir** (`reservoir_against_reservoir_m2`) is the area where juxtaposition alone does not seal. `below_threshold_m2` is the part of it where the gouge is not taken to seal.
- **`deepest_contact_held_m`**, for each pair of zones: the deepest contact that the gouge holds, and its weakest point. The cap rock and the spill point can hold less. Compare it with the closure from `sg_closure_spill`.
- `reservoirs_meet_without_sgr_m2` is the area where reservoir lies against reservoir and no ratio exists, for example at the end of a fault with almost no throw. These places can leak, and `deepest_contact_held_m` does not count them. Name them with every column that you report.
- `without_sgr` is the part of the surface with no ratio: a bed without Vsh slipped past it, or the throw is below 0.5 m.
- A `stability` product adds the slip tendency, as one value for each fault. For a value at each point, give `tensors`: the files of `sg_stress_tensor` above and below the faults. The stress lies on a straight line between those depths, which is an assumption. Give one or the other.
- The flag `FAULT_WINDOW` names the pairs of zones where the gouge is not taken to seal.

## Pitfalls

- A cell spreads a thin shale through its layer, and a kriged Vsh is smoother than the rock. Both hide thin shales and thin sands. Do not read a bed thinner than a layer from the result.
- The result is no stronger than the static model below it. Give the status of that model (`model_status`).

- The SGR of `sg_fault_seal` uses the footwall column from one well. It does not capture lateral facies changes along the fault: say so in `limitations`.
- A threshold or calibration borrowed from another basin is an assumption. Name its source.
- CO2 densities are much lower than oil at shallow depths, and column heights change accordingly. Cite the density's source.
- Above SGR 40 %, the tool flags the column (`calibration_flag`) and gives `column_at_calibration_limit_m`. That column is an upper bound, not a measured capacity: observed oil columns stop near 3 bar of buoyancy pressure there. Report it as an upper bound.
- The column calibration comes from oil and gas traps on normal faults. For CO2 or hydrogen, give `fluid` (hydrogen is about 7-17 kg/m3). For these fluids, and for reverse or strike-slip faults, the column is outside the calibration. Report it as such, with `calibration_scope`.

## Reporting

- `[measurement, derived]`: "F1 at 1200-1500 m, throw 30 m: SGR 18-91 % (median 40); sand-sand windows 22 % of the interval; lowest SGR in sand-sand 18 % (below the 20 % threshold); supportable column 0 m by Bretan et al. (2003)", `prov:` id, product `fault_seal`, depends on the vshale_log and the throw's source.
- `sg_fault_seal` draws the seal profile itself, and `sg_fault_attributes` draws the Allan diagrams (`result.figures`).

<!-- end of skill: structural-fault-seal -->
