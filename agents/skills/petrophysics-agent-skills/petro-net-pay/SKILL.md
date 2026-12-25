---
name: petro-net-pay
description: Net reservoir, net pay and zone summaries. It covers the cutoff sources, the integrated evaluation with bad-hole exclusion, the seeded uncertainty percentiles and the sensitivity ranking. It also covers zone summaries for prospect, play and risk work. Load before petro_net_pay.
---

# Net pay and zone summaries

## The tool

`petro_net_pay(well, tops, parameter_set, vshale_method, porosity_method, saturation_model, zones, exclude_bad_hole=True, exclude_coal=True, uncertainty_runs=300)`:
- **What it computes**: it recomputes shale volume, porosity and saturation from the parameter set, with the same equations as the single-property tools. Then it applies the cutoffs zone by zone.
- **Background job**: if the call has uncertainty runs, the tool runs in the background. If it returns `running`, collect the result with `get_petro_job_result`.
- **The product**: it saves a `zone_summary` file (`outputs.zone_summary`). Other specialists use this product.
- **Figure**: it draws the composite log of the curves it summarised (VSH, PHIE, BVW, with the zone tops) into `result.figures`.

## Before running

1. **Methods chosen and justified** with the single-property tools (skills `petro-shale-volume`, `petro-porosity`, `petro-saturation`), on the same zones.
2. **One parameter set** that holds every parameter those methods need, plus the three cutoffs:
   - `vsh_cutoff`, `phi_cutoff` and `sw_cutoff` come from core or test data (`core`, `test`) or from the task (`task`). Or declare them provisional (`assumption` with a range).
   - Never use an unstated "standard" cutoff. The cutoffs often move net pay more than any other choice.
   - Endpoints or parameters that differ by zone need one call per zone: `zones=[<zone>]` with that zone's set.
3. **Ranges (`low`, `high`)** on every uncertain parameter (a, m, n, Rw, matrix density, endpoints, temperature gradient, cutoffs). The uncertainty then covers them.
4. **A trajectory**, so that the thicknesses are also true vertical (TVT), not only along-hole. TVT here is the TVD thickness, not corrected for bed dip.

## Deriving cutoffs

A cutoff stands for a flow or storage criterion of this reservoir (Worthington & Cosentino 2005). No single value is standard. Derive the porosity cutoff from core when core exists:
1. Get a permeability threshold with its source: for example from tests, from the field's development plan or from the task. Register it as `k_cutoff_md`. If no source gives one, register an assumed threshold for the reservoir fluid with a wide low and high, source `assumption`, and say why you chose it. The cutoff and the net pay are then conditional on it (two-tier rule).
2. Run `petro_permeability(method="core_transform", parameter_set=<the set with k_cutoff_md>)`. The result gives `cutoff_derivation` and `register_as.phi_cutoff`.
   - Source: `assumption` when `k_cutoff_md` is an assumption, otherwise `core`. The reference names the `k_cutoff_md` source.
   - `low` and `high` come from the transform's band. When `k_cutoff_md` has low and high, the cutoff low uses its low on the P90 line. The cutoff high uses its high on the P10 line.
3. Register that entry. Then the cutoff's range enters the uncertainty runs.
- A cutoff outside the core porosity range is an extrapolation (warned). Say so.
- An assumed threshold gives an assumed cutoff: keep the source `assumption`.
- Vsh and Sw cutoffs have no tool derivation. Source them from core, tests or the task, or register them as assumptions with ranges.

## What it reports per zone

| Field | Meaning |
|---|---|
| `gross_md_m` / `_tvt_m` | Zone thickness |
| `net_reservoir_*` | VSH at or below its cutoff and PHIE at or above its cutoff |
| `net_pay_*` | Net reservoir with SW at or below its cutoff |
| `net_to_gross` | Net reservoir / gross (MD) |
| `excluded_md_m` | Bad hole (washout, high density correction) or missing data (including no RT): counted in gross, never in net |
| `low_shale_md_m`, `low_shale_phie_avg` | Rock that passes the shale cutoff alone, before the porosity cutoff, and its average PHIE |
| `coal_left_out_md_m` | Samples that read as coal and pass both reservoir cutoffs. The tool leaves them out of net |
| `pay_in_tested_water_md_m` | Pay inside an interval that a registered `well_tests` row proves water-bearing |
| `pay_in_water_gradient_md_m` | Pay inside a water pressure gradient. No probe is shown in these beds, so the pay is open |
| `pay_beside_coal_md_m` | Pay within 0.6 m of a coal, where the logs read part of the coal. A coal in washed-out hole is not in this value: its samples are bad hole. Look for it in the cuttings |
| `reservoir_*_avg`, `pay_*_avg` | MD-thickness-weighted PHIE and shale volume; pore-volume-weighted Sw |
| `hydrocarbon_column_m` | Sum of PHIE (1 - SW) over pay (TVT when available): the hydrocarbon thickness |
| `sw_basis` | `effective`, or `total` for Waxman-Smits: then SW is SwT, the Sw cutoff applies to SwT, Sw averages are PHIT-weighted, and the column is the sum of PHIT (1 - SwT) |

## Uncertainty

- **`percentiles`**: the 10th, 50th and 90th percentiles of each metric over the seeded runs. The tool draws each ranged parameter independently from a triangular distribution: low, high, and the value as the mode (moved into the range if it lies outside). The runs are reproducible: the same call gives the same numbers. Without a trajectory, `uncertainty.unavailable` lists the TVT metrics: they are not computed, not zero.
- **`drivers_by_hydrocarbon_column`**: the parameters, ranked by how far each one moves the hydrocarbon column over its own low-to-high range. The other parameters stay at their values. The first one or two are the parameters to measure next. For example, m and n point to SCAL, and Rw points to a water sample. Put that in `recommended_followups`.
- **Reporting**: say "10th percentile", "50th percentile" and "90th percentile". Never say bare P10/P90, because the industries use them in opposite senses. If the ranges are asymmetric, the base case (central values) and the 50th percentile differ. Report both.
- **What it does not capture**: uncertainty from model choice (for example, Archie against Simandoux) or from depth errors. Run the alternative model separately, and state the difference.

## Checks before reporting

- **Unexpected pay near a contact or in a washout**: check `petro_qc_logs`. The tool never counts pay inside excluded intervals. But look at pay just outside them.
- **Pay depends on a cutoff**: the result's `uncertainty.sensitivity_low_high` gives net pay, net reservoir and hydrocarbon column at each ranged cutoff's low and high. The `zone_summary` product holds every ranged parameter. If a zone's net pay changes a lot between a cutoff's low and high, say that the result is cutoff-sensitive.
- **Bad-hole screen**: `bad_hole_curves_missing` lists CALI, BS or DRHO when they are absent. Then the screen did not run in full: report those net values as unscreened.
- **Pay against tests**: a test outranks a computed Sw. If `pay_in_tested_water_md_m` is present, do not report that thickness as pay. Find the cause: a clean bed in proven water must give Sw near 1, so check Rw, m, n and the Sw cutoff. `pay_in_water_gradient_md_m` is not proof: look for the pressure points, a show or a sample in those beds before you accept or reject the pay. Register the test summary (`well_tests`) before the net pay run, so that the tool can compare.
- **Coal**: coal has a low density, a high neutron porosity and a high resistivity. Thus it reads as very porous pay. The default screen is RHOB at or below 1.9 g/cm3 with NPHI at or above 0.35 (Lange 2003: low-ash coal reads below 1.75, high-ash coal below 2.0). If a report states its own density limit for coal, register it as `coal_rhob` with that source. `coal_screen` gives the rule used, or says that the screen did not run. Then compare the result with the cuttings and the mud log. A chalk, a diatomite or a loose oil sand can read as coal: if they show no coal there, run again with `exclude_coal=False` and say why.
- **Tight sand**: `reservoir_phie_avg` averages only the rock above the porosity cutoff. Thus it is higher than the average of all the sand. If `net_reservoir_md_m` is much less than `low_shale_md_m`, report both thicknesses and both averages. Net 0 there means tight rock, not that the zone has no sand.
- **Fluid contacts**: a contact read from where pay ends is an `interpretation`. Three kinds of evidence support it: pressures (gradient intersection), tests, or a saturation change that coincides with a density-neutron and resistivity change. With the saturation change alone, it is only `partially_supported`.

## Reporting

- **Measurements**: give one per zone, with the provenance id. For example: "SAND_B: net pay 21.9 m TVT (22.0 m MD), average porosity 0.25 and Sw 0.25 (Simandoux), hydrocarbon column 4.0 m (10th-90th percentile 3.9-4.1 m over 200 seeded runs)".
- **Cutoffs**: put them in `assumptions`, with their sources.
- **Conclusions**: copy `result.products[].conclusion_line` (`Product: zone_summary — @petrophysics-agent/products/<file>`) exactly, so that Geo Oracle can forward it to prospect, play or risk work.
- **Downstream consumers need ranges, not single numbers**: give the percentiles.

<!-- end of skill: petro-net-pay -->
