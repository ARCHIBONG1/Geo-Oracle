---
name: static-geostatistics
description: How to estimate a property such as porosity or permeability in every cell of a static model from the wells. It covers the statistics of the well data, declustering, trends, when a variogram can be fitted and when a prior range is needed, the direction of the longer range, the choice of kriging, test M5 (each well estimated without its own data), what a kriged model cannot show, permeability as a logarithm, and a property that follows a seismic attribute or another property. Load before sm_data_analysis, sm_attribute_to_cells, sm_variogram or sm_property_model.
---

# A property between the wells

The order is: `sm_upscale_wells`, `sm_data_analysis`, `sm_variogram`, `sm_property_model`. Do each property separately.

## 1. Look at the data first

`sm_data_analysis` gives the statistics of each zone in the cells that the wells cross. Read these points before you fit anything:
- `mean_by_well`. If one well is very different, find out why before you use it.
- `trend_by_layer`. If the mean changes steadily with depth, the zone can hold two units. Tell `stratigraphy`.
- `by_facies`. If the property differs much between facies, one estimate for the zone mixes them. Say so, or simulate the property inside each facies (skill `static-facies-property`).
- `mean_over_declustering_cell_sizes`. A wide range means that the position of the wells affects the mean.

`wells_prefer` makes wells that stand close together count less. Give it only when a product or the task says that the wells were placed to find high or low values. If nothing says so, omit it.

## 2. The variogram

A variogram says how alike two cells are at a distance. `sm_variogram` makes one for each zone, along the layers and across them.

**The tool fits a range only when the wells show it.** These are design values:
- three or more distances, each with 30 pairs of cells from 10 different pairs of wells;
- a range that is not longer than the largest distance used.

Expect a fit along the layers with about 20 wells or more in a zone. With fewer wells, the tool usually refuses and asks for a prior.

**A prior range.** If the tool refuses, find the range in a product. The `depositional_model` of `sedimentology` is the first place. Read it with `sm_read_product`: `values.bodies` holds analogue bodies with their thickness, width, length and source. If `not_shown` names a part, read it with `field`. The next place is an upstream finding of the brief that gives a size with its source. Give in `priors`:

| Field | What it is |
|---|---|
| `zone` | Omit it to use the prior for every zone |
| `range_m` | The distance along the layers where two cells are no longer alike |
| `minor_range_m`, `azimuth_deg` | The shorter range, and the direction of the longer one, clockwise from north. Give both or none |
| `vertical_range_m` | The distance up and down where two cells are no longer alike. Give it with `range_m` in the same call, from the thickness of the same body. The tool uses it only in a zone where the wells do not show one |
| `basis` | The product or source that gives the ranges. The tool refuses a prior without it |

- With several rows for one body type, use the values of one row that you name in `basis`. Never average rows yourself. Then test the smallest and the largest row, and give the results in `alternatives`.
- Never invent a range, and never take one from your own knowledge. If no product or finding gives one, stop. Write `missing_data`: `sedimentology: size and direction of the sand bodies, from an analogue table — depositional_model with bodies — the wells do not show a range`.
- If one zone has no usable size, do not lose the other zones. Call the tool with `zones` for the zones that have one. Report the zone left out in `limitations`, and its size in `missing_data`. Thinner layers can also give a vertical range.
- A body has a width and a length, and a range is not the same thing. Say in `assumptions` how you went from one to the other.
- A prior is an assumption. Say so with every number that rests on it. Run a second prior, for example half the range, if the answer depends on it. Give the result in `alternatives`.

**Direction.** Use `azimuth_deg` only when a product gives a direction. The tool then fits a range along it and one across it. If the wells do not show both, it uses one range and says so.

**Shape.** Keep `spherical` unless `misfit_by_shape` is clearly lower for another shape.

## 3. The estimate

`sm_property_model` takes the `variogram_set` and gives each cell an estimate and a kriging variance.

| `method` | Use |
|---|---|
| `ordinary` | The default |
| `simple` | The mean of the zone is well known, and much of the zone is far from the wells |
| `trend` | The property changes steadily across the map, and a product explains it. It needs 6 wells. Beyond the wells the trend goes on without data: say so |

**M5.** The tool estimates each well from the other wells. M5 passes when the errors have no bias and their size agrees with the kriging variance. It needs 5 wells.
- If M5 fails, read which part failed. A bias suggests a trend or mixed facies. Errors larger than the variance says suggest a range that is too long.
- Do not change a prior again and again until M5 passes. Change it one time, for a reason that a product gives. If it fails again, report the failure.
- M5 `not tested` is not a pass.

**What the model is.**
- It is a smooth estimate. High and low values between the wells are less extreme than in the rock. Do not use it for connected volumes or for flow. Use realizations for these (skill `static-facies-property`).
- `beyond_the_range_of_every_well_percent` is the part of the volume that has only a mean. If it is large, say that the wells do not control that part.
- `volume_weighted` is the mean of the cells by rock volume. It is not a pore volume and not a resource.
- Wells on both sides of a fault are used together. If `structural_geology` says that the fault moved during deposition, that is wrong for this zone: say so.

**Permeability.** The tool estimates its logarithm. Each value is then a median, and the arithmetic mean is higher. Say so when you quote it.

**Saturation.** The tool refuses it. Saturation follows the height above the contact: use `sm_saturation` (skill `static-saturation-volumes`).

## 4. A property that follows a second one

A second property that is known in every cell can guide the first one between the wells. There are two kinds:
- a seismic attribute. `seismic_interpretation` publishes it as `attribute_volume`, in depth. Put it in the cells with `sm_attribute_to_cells`;
- another property that you simulated, such as porosity for permeability. Give its `property_realizations`. Each realization then follows its own porosity.

Call `sm_variogram` with `for_simulation` and `secondary`, then `sm_simulate`. The kriging tool does not take a secondary.

- **There must be a reason.** The `meaning` of the attribute says which property it can show, and with which sign. If the correlation at the wells has the other sign, do not use it: report the conflict to `seismic_interpretation`.
- **The tool tests the correlation.** Cells of one well are alike, so many cells can be few independent data. The tool counts the independent data, and refuses a correlation that chance can explain. It needs 5 wells. The level of 5 % is a design value.
- **Do not search.** If you try many attributes, one of them fits by chance. Test the one that has a reason. Report each attribute that you tried.
- **Few wells.** You can give `secondary_correlation` with `correlation_basis`, from a rock-physics study or a product. It is an assumption. Never give one from your own knowledge.
- **The prior range** is now that of the part that the secondary does not explain. That part usually has a shorter range than the property.
- **The mean of the zone stays that of the wells.** If the result says that the wells lie where the secondary is not typical, the mean of the model can be wrong. Report the direction.
- **Thin layers.** The seismic does not resolve layers below its resolution. Then the attribute gives a trend over several layers, and not the detail.
- Always run the same model without the secondary. Report both. If the volume changes much, say that it rests on the attribute.

**Facies, and a property in each facies.** With curve `facies`, `secondary` takes a `cell_attribute`: the proportions then follow it from cell to cell. With `by_facies`, the property follows the secondary in each facies on its own. A facies whose wells show no relation is modelled without it, and the result names it. `secondary_correlation` cannot serve each facies on its own.

## 5. What to report

- A claim on a property model takes the `status` of its product, and never a higher one. Name M5 and the source of each range in it.
- Give the figure of the variogram and the figure of the model.
- `sm_export_petrel` writes a `property_model` as a GRDECL property. The person must import the grid first.

<!-- end of skill: static-geostatistics -->
