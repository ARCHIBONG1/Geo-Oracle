---
name: sed-data-qc
description: How to register core and cuttings descriptions, analyses, analogue tables and photo indexes. It also covers the depth rule (core depth shift before comparison with curves), and how to read petrophysics, stratigraphy, regional and seismic products. Load before reading any product or registering any table.
---

# Sedimentological data QC

## Products you receive

| Product | From | Sidecar facts to read | Use |
|---|---|---|---|
| `correlation_logs` | wells_petrophysics | curves, deviation, depth ranges | Curves beside the graphic log (`sed_render`); no electrofacies tool yet |
| `core_depth_shift` | wells_petrophysics (`petro_core_calibrate`) | shift_m, correlation, method | `sed_apply_depth_shift` on every driller's-depth table of that well |
| `dip_picks` | wells_petrophysics (`petro_publish_table`) | type, quality, structural dip removed or not | No sedimentology tool reads it yet (no palaeocurrent tool): cite it, do not compute from it |
| `stratigraphic_framework`, `correlated_tops` | stratigraphy | admitted panel, surfaces, ledger | Key surfaces for the Walther exclusion (`sed_transitions_all(key_surfaces_product=...)` reads the correlated_tops picks); S4 |
| `regional_framework` | regional_geology | setting, transfer | S4 |
| horizon extractions | seismic_interpretation | domain, attribute | No tool yet |

Read every product's sidecar with `sed_read_product` before you use it. It returns every scalar sidecar value (status, datum, tag) in `sidecar_values`. `sed_apply_depth_shift` returns the shift's `uncertainty_band_m` and its `rival`: carry them into `limitations`. The depth reference, the shift, the domain and the provenance come from there, not from the file name. If `sed_list_data` lists a well file or seismic volume, you cannot open it here. Ask the owner for the product.

## Depth

- Core and photograph depths are driller's depths, unless the table says otherwise.
- Before any comparison with curves, picks or the framework's surfaces, apply the well's `core_depth_shift` (`sed_apply_depth_shift`).
- If the well has no shift, ask `wells_petrophysics: core depth shift for <well> — petro_core_calibrate on the core porosity — compare core with curves`, and compare nothing.
- Register each table with its `depth_reference` (driller, log, unknown). The tools carry it through to the products and figures. The `facies_log` gives it per row, and its sidecar says `mixed` when the rows differ.
- `sed_transitions`, `sed_transitions_all` and `sed_render` refuse key surfaces or a curve against a well whose intervals are not at log depth.

## Tables (`sed_register_table`)

**Layout**: the tool reads comma, tab or semicolon tables. It finds a header below a metadata block (well, datum, units) or on a `#` line. It lists the lines above the header, and the `#` comment lines, in `result.comment_lines`. Read them: they can give the datum, the units and the depth reference.

| Kind | Columns | Notes |
|---|---|---|
| `core_description` | well, top_m, base_m, lithology; grain_size, sorting, structures, contacts, bioturbation_index (0-6, or a range such as 3-4), colour, fossils, notes, accessories, shows | The describer's words are kept; the vocabulary is standardised afterwards. Accessories are read for features; shows are kept, not coded. A row with md_m and no top_m or base_m is a point sample |
| `cuttings_description` | well, top_m, base_m, lithology; grain_size, percent, notes | Cuttings mix intervals: structures are unreliable, lithology proportions usable |
| `grain_size_data` | well, depth_m, phi5 ... phi95 | Registered only; no statistics tool yet. If the file has no well column, give the well in the `well` argument |
| `point_count_data`, `xrd_data` | well, depth_m, quartz/feldspar/lithics or mineral/percent | Registered only; no composition tool yet |
| `analogue_table` | system, body_type, thickness_m, width_m, length_m, source, n | Always `[analogue]` |
| `photo_index` | file, well, top_m, base_m, lighting, scale_bar_mm | Images without a scale cannot support size statements; `sed_render(kind='core_photos')` draws them in depth order (shift to log depth to draw them beside the graphic log) |

In `description`, say who described or analysed the rock, and how. It travels into the products. If a core report or a data sheet (PDF, Word, text) comes with the table, read it with `sed_read_document` before you register the table: it can give the depth reference, the describer and the conventions. `sed_list_data` does not list PDF or Word documents, and it lists a text document as a table. Take the path from the brief or the inputs listing that the orchestrator gives: `sed_read_document` opens the document by that path.

## Reporting

- Descriptions: `[observation, project_data]`, with the table's provenance id.
- Analyses: `[measurement, project_data]`.
- Products read: `[data, upstream_specialist]`.

## Petrel

`sed_export_petrel` writes a facies_log as one discrete LAS per well and one code table (code, facies) for all the wells. The LAS gives the depths as MD. If the log's depth reference is not stated, say so: a driller's depth needs the core depth shift first. Give the import note's link first.

To read a discrete facies log from Petrel, use `sed_import_petrel` with the LAS and its `code_table` (code, name). Each run of one code becomes one interval of the facies_log. The product is marked as imported. Check the depth reference before you compare it with core.

<!-- end of skill: sed-data-qc -->
