---
name: petro-permeability
description: Permeability. It covers core porosity-permeability transforms with 10th-90th percentile bands, flow units (RQI/FZI), Timur's estimate, extrapolation limits and the no-calibration rule. Load before petro_permeability.
---

# Permeability

## Rule

**No core, no transform.** Permeability from logs is always a transform calibrated on core. For permeability from an NMR log, see `petro-nmr-image`. The tool refuses `core_transform` without core permeability. Timur's estimate needs a sourced `swirr`. Without core, the tool flags it `UNCALIBRATED`.

## Core transform

`petro_permeability(method="core_transform", core=<calibrated core table>, well=<well with PHIE>)`:
- **The fit**: log10 k = intercept + slope x porosity on the calibrated plugs. Always run `petro_core_calibrate` first.
- **Curves written**: `PERM` (50th percentile) with `PERM_P10` and `PERM_P90` (10th/90th percentiles, from the residual scatter). Report the band, not just the median, because permeability uncertainty is large.
- **`fit.r2`, `sd_log10`**: sd_log10 of about 0.3 means a factor of about 2.6 between the 10th and 90th percentiles.
- **`extrapolated_fraction`**: the fraction of samples with a PHIE whose porosity lies outside the core porosity range. There the transform is extrapolated. Say so for those intervals.
- **Porosity cutoff**: with `k_cutoff_md` (a sourced permeability threshold) in `parameter_set`, the tool inverts the transform to a porosity cutoff (`cutoff_derivation`, `register_as.phi_cutoff`). Its source is `assumption` when `k_cutoff_md` is an assumption, otherwise `core`. Its reference names the `k_cutoff_md` source. See `petro-net-pay`, "Deriving cutoffs".
- **One transform per rock type**: a sandstone transform does not apply to a limestone. If rock types differ, fit per zone or facies: give a core table restricted to it. State which transform applies where.

## Flow units

`flow_units: N` groups the core plugs by flow-zone indicator (FZI = RQI / phi_z, with RQI = 0.0314 sqrt(k/phi) and phi_z = phi/(1 - phi)). Units are ordered 1 (poorest) to N.
- **Report**: each unit's FZI and its median porosity and permeability.
- **Use**: units explain scatter in the poro-perm plot. A mix of units is a common cause of a poor fit.
- **Limits**: to map units onto the log, you need a link (for example electrofacies or lithology). Propose it as a follow-up. The tool does not guess it. The tool refuses when the distinct plugs are fewer than the units.

## Timur

k = 0.136 phi^4.4 / Swirr^2 (percent units). It is valid only above the transition zone, where the formation is at irreducible saturation.
- **Swirr**: from SCAL or capillary pressure (source `scal`), never assumed silently.
- **Without core**: report the result as an estimate (`proposed`), never `supported`.
- **With core**: the result includes `vs_core_log10` bias and RMS. Report them.

## Figure

`petro_permeability(method="core_transform")` draws the core porosity-permeability crossplot into `result.figures`. The plot shows the plugs, the transform and its band, and the well's log porosity range. The range shows where the logs extrapolate. `petro_render(kind="poro_perm", core=<calibrated core table>, well=...)` draws the same plot for another well or core table.

## Reporting

- **Measurements**: give each with the provenance id. For example: "Permeability (core transform on 118 calibrated plugs, R2 0.97) median 290 md in SAND_B (10th-90th percentile band 200-460 md)".
- **Limitations**: extrapolated intervals, transform scope, and plug-scale versus log-scale support.

<!-- end of skill: petro-permeability -->
