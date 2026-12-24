---
name: static-grid-upscaling
description: How to build the corner-point grid of a static model and put the well logs into its cells. It covers the choice of cell size, orientation, layers and layering style, faults on cell faces, bulk volume, the averages for porosity, saturation, permeability and facies, tests M1 and M2 on the cells, and the export of the grid to Petrel as GRDECL, EGRID and ROFF. Load before sm_build_grid, sm_upscale_wells or sm_export_petrel.
---

# The grid, and the logs in its cells

## 1. The grid

`sm_build_grid` takes one `model_framework`. Build on a framework that passed M1 and M2.

**Cell size (`cell_i_m`, `cell_j_m`).** The task gives it, or you decide it and give your reason. Consider:
- the distance between wells: many cells between two wells, so that wells do not share a cell;
- the size of the smallest body or fault block that the task needs to see;
- the use: a flow simulation needs fewer cells than a volume.

**Direction (`i_azimuth_deg`).** Omit it for the direction of the survey lines. If most faults have one strike, give that strike. The cells beside the faults are then more regular. Copy the strike from a structural product.

**Pillars (`pillars`).** Omit it. The pillars then lean along each fault, and the fault keeps its place at every depth. Use `vertical` only when the task asks for vertical pillars, or when M1 fails on folded columns.

**Layers.** Give one entry for each zone: `layers` (a number) or `layer_thickness_m`.
- A thin layer keeps thin beds. The layer must be thicker than the sample step of the logs.
- Thin layers in every zone make many cells. Use them in the reservoir, and one or two layers in a seal.

| `style` | Layers | Use |
|---|---|---|
| `proportional` | Follow the top and the base of the zone. Their number is the same everywhere | Conformable zones |
| `parallel_to_base` | Follow the base. The top cuts them | A zone that erosion cut |
| `parallel_to_top` | Follow the top. The base cuts them | A zone that laps onto its base |

Omit `style` to use the rule that `stratigraphy` gave for the zone. If a zone states no rule, the tool uses `proportional` and says so. Ask `stratigraphy`.

**The limit.** The server sets the largest number of cells in one grid (`STATIC_MAX_CELLS`). A larger one is refused, with the number of cells that it would have. Use larger cells or fewer layers. Say in `limitations` what the task asked for, because the server's owner can raise the limit.

## 2. Read the grid result

- `checks` is M1 on the cells: no folded column, no cell upside down, and each zone's volume within 1 % of the framework's. If it fails, use smaller cells, or turn the grid along the main faults.
- `bulk_volumes` is rock volume for each zone. It has no porosity, no saturation and no contact in it. Never call it a resource or a capacity.
- `faults.steps` gives the step of each boundary at each fault, hanging wall minus footwall. Compare it with the throw that `structural_geology` gives. Report both if they disagree.
- A fault without cell faces is not in the grid. The limitation names it.
- `faults.lean` tells how well the pillars follow the faults. If `on_the_fault_at_every_depth` is less than `pillars_beside_faults`, some pillars leave the fault, by up to `largest_distance_to_fault_m`. This happens where several faults cross. Copy that limitation. Compare `mean_distance_to_fault_m` with `mean_distance_if_vertical_m`: if they are nearly the same, say that the faults are almost vertical walls in this grid.
- With `vertical` pillars, volumes and contacts near a dipping fault carry an error above and below the middle depth.

A `model_grid` is a geometry. No cell has a property.

## 3. The logs in the cells

`sm_upscale_wells` gives one value for each cell that a well crosses. It fills no cell between the wells. Never describe its table as a property model. To estimate a property between the wells, load `static-geostatistics`.

- `logs`: one `correlation_logs` product for each well. It places the well, so facies also need it.
- `facies`: the `facies_log` products. Each cell gets its most frequent facies, and `facies_part` tells how much of the cell it is. A low part means that the layer is too thick for the facies.

| Curve | Average | Reason |
|---|---|---|
| Porosity, shale volume, net flag | arithmetic | It adds up by volume |
| Water saturation | arithmetic, weighted by its porosity | Water adds up by pore volume. The tool selects the weight from the product (`curve_info`) |
| `PERM` | the tool gives all three averages | Arithmetic is flow along the layers, and harmonic is flow across them. `average` says which one is named `PERM` |

- If the tool cannot tell which porosity a saturation is a fraction of, it refuses. Ask `wells_petrophysics`. Do not guess `PHIE` or `PHIT`.
- Do not upscale a raw log as a property. A resistivity or a gamma ray has no volume average that the model can use.
- `min_coverage` is the part of the hole in a cell that must have data. For a weighted curve, the curve that weights it must have data there also. If you change it, give the reason.

**M2 on the cells.** Each boundary of the grid must meet the top, within the pick tolerance or half a layer. The mean of each curve in each zone must be within 2 % of the mean of its log. Both are design values. If a boundary fails, use smaller cells. With thick layers, half a layer is a weak test: the result says so, and thinner layers make the test stricter. If a mean fails, the log has gaps: read the flag.

## 4. For Petrel

`sm_export_petrel` writes one product for each call. Give the link of its import note first.

| Product | Files |
|---|---|
| `model_framework` | One IRAP grid for each boundary |
| `model_grid` | `.grdecl` (exact) and `.egrid` and `.roff` (positions rounded to 32-bit), a `-properties.grdecl` with ZONE and SEGMENT, and a table of the zone names |
| `property_model` | One GRDECL property for the exported grid |
| `upscaled_wells` | Points with attributes |

Tell the person to use the GRDECL file first. The grid files state no coordinate system: the note tells the person which one to set.

<!-- end of skill: static-grid-upscaling -->
