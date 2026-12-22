---
name: strat-data-qc
description: How to read correlation_logs and well_tops products and their sidecars, and the depth rule (TVDSS, deviated wells). It also covers how to register biostratigraphic events, dated samples, operator tops, markers and chemostratigraphy, and the sample-type rules for biostratigraphy. Load before reading any product or table.
---

# Stratigraphic data QC

## Products you receive

| Product | From | Sidecar facts to read | Use |
|---|---|---|---|
| `correlation_logs` | wells_petrophysics (`petro_publish_correlation_logs`) | well, curves and units, step, `deviated`, trajectory basis, datum and elevation, MD and TVDSS ranges, QC note | All correlation; depth conversion for every table |
| `well_tops` | wells_petrophysics | `tag` reported, `source`, count | The reported ledger |
| `horizon` and well ties | seismic_interpretation | domain, pick uncertainty | Rank-3 ties: give the depth horizon products to `stg_rank_ties(horizons=...)`, which samples them at the wells (a time-domain product is refused) |
| `chronostrat_chart` | regional_geology | time scale, sources, gaps | C7 |
| `fault_network` | structural_geology | abutments, throws | Gap versus fault (`stg_gap_vs_fault`): the product must carry the faults' traces and throws (one with topology only is refused) |

`stg_read_product` returns the sidecar and a preview. For other products (horizon, chart, fault network) it gives the sidecar's values in `sidecar` (domain, depth datum, pick uncertainty, time scale), and for a fault network or fault set a `fault_summary` (faults with a trace, a throw, a dip, a depth). A supplied report (PDF, Word or text) is read with `stg_read_document`: cite it by page, and register its tables with `stg_register_table`. If `stg_list_data` lists a well file (LAS), you cannot open it here. Ask `wells_petrophysics: correlation_logs and well_tops for <well> — petro_publish_correlation_logs — correlation`.

## Depth

- Correlate in TVDSS. A deviated well can lack a trajectory-based TVDSS (sidecar `trajectory` "vertical (datum offset only)" with `deviated` true). Then `wells_petrophysics` must run `petro_trajectory` first. Say so.
- `stg_register_table` converts every table's MD to TVDSS with the wells' logs (`logs=`). A row for a well without logs stays MD-only, and the tool flags it.
- `stg_convert_depth` does the same MD-to-TVDSS conversion for a depth that reaches you outside a registered table: a quoted top, a core depth, a sample. Never convert by hand.
- A depth outside the logged interval has no TVDSS here. `stg_convert_depth`, `stg_build_panel` and `stg_age_model` refuse it. `stg_register_table` leaves the row's TVDSS empty and names the row in `flags`; the table's `tvdss_available` is then false. TVDSS to MD is refused only at a depth that the well crosses more than once or runs flat through. `stg_dtw_pair` then gives `md_b` null and says why. Ask `wells_petrophysics` for a trajectory-based value.
- Report picks with both MD and TVDSS. The products carry both.

## Tables (`stg_register_table`)

**Layout**: the tool reads comma, tab or semicolon tables. It finds a header below a metadata block (well, datum, units) or on a `#` line. It lists the lines above the header, and the `#` comment lines, in `result.comment_lines`. Read them: they can give the datum, the units and the depth reference.

| Kind | Columns | Rules |
|---|---|---|
| `biostrat_events` | well, md_m, taxon, event (FO, LO, ACME, FCO, LCO), sample_type (cuttings, core, sidewall, outcrop), confidence | A first occurrence from cuttings is never a datum (caving); it is kept as rank-5 support and flagged. A last occurrence above a younger datum suggests reworking: report it |
| `biostrat_occurrences` | well, md_m, taxa (several in a cell, separated by `;`; a bracket at the end of an entry is its abundance), sample, sample type | For a list of samples with the taxa in each. The tool derives each taxon's last occurrence (shallowest sample) and first occurrence (deepest sample) in each well. `result.table` is a `biostrat_events` table: give it to the tools that ask for one. An event at the top or the base of the sampling, from one sample only, or from a sample noted as reworked, caved or doubtful (`sample_note`), is not usable as a datum. The events have no age: match the taxa to a zonation or datum list and cite it |
| `age_dates` | well, md_m, method, age_ma, error_ma, time_scale | Rank 1; the time scale must be stated |
| `reported_tops` | well, top, md_m, source | Reported ledger (a report's tops when no well_tops product exists) |
| `marker_table` | well, md_m, marker | Rank 4 |
| `chemostrat_data` | well, md_m, variable, value | Registered and converted to TVDSS only: no tool reads it yet. Cite it as an observation |

`error_ma` is one standard deviation (1 sigma). If the laboratory gives 2-sigma errors, name the column `uncertainty_2sigma_ma`: the tool halves it into `error_ma`.

In `description`, say who produced the data and how. It travels into the products.

## Reporting

- Reported tops: `[data, upstream_specialist or project_data]`, with the product reference.
- Events and markers: `[observation, project_data]`.
- Ages: `[measurement, project_data]`.

## Petrel

`stg_export_petrel` writes correlated_tops or a zonation as a Petrel well tops file, with each surface once per well, by MD and TVDSS. It writes isopach_trends as points with the thickness as Z. It writes isochore_set the same way, with one file for each zone, and zero_edges as lines. The wells must already exist in Petrel with the same names. Give the import note's link first.

To read well tops from Petrel, use `stg_import_petrel`. It makes a correlated_tops product with the basis `imported from Petrel`. Treat these tops as a hypothesis to test on the panel, not as a correlation. The user states the z sign and the depth unit. If the user does not give a value, the tool proposes one and publishes nothing: ask the user to confirm it, then call again. Never pass a value that you guessed.

<!-- end of skill: strat-data-qc -->
