---
name: structural-data-qc
description: How to read upstream products and their sidecars (domain, pick uncertainty, scope, validity, provenance), the time-versus-depth rule, supplied structural tables and their conventions. Load before reading any product or table.
---

# Structural data QC

## Products you receive

| Product | From | Sidecar facts to read | Use |
|---|---|---|---|
| `fault_set` | seismic_interpretation (`seismic_publish_structure`) | domain; `pick_uncertainty`; `depth_conversion`; each fault's dip, dip azimuth, strike, length, z range, confidence | Orientations, stability, Andersonian check; a time-domain set without a time-depth table has no dips: ask for a depth version |
| `horizon` | seismic_interpretation | domain, z unit, grid decimation, `pick_uncertainty` | Surface attributes (depth only); closures (depth only) |
| `vshale_log` | wells_petrophysics (`petro_vshale`) | method, endpoints, depth columns (md_m, tvdss_m) | Fault seal; use `tvdss_m` unless the well is vertical |
| `pressure_profile`, `well_header` | wells_petrophysics | reference datum, method | Pp for the stress tensor; well positions |
| `stress_field` | regional_geology | scope (regional), `resolution` (distance to the nearest indicator), the transfer template, `shmax.mean_azimuth_deg`, `circular_sd_deg`, `regime_counts` | SHmax azimuth and regime; the spread sets the azimuth range; the transfer status sets the ceiling |
| `structural_elements` | regional_geology | scope, dataset | Expected regional structural grain, not mapped faults in the study area |

`sg_read_product` returns the sidecar and a preview. Read it before every use: the domain and the uncertainty decide what you may conclude. A product with no stated domain is flagged, and cannot feed closures or stress analyses.

Read a supplied document (a PDF, Word or text report or data sheet) with `sg_read_document`, page by page. Cite the page.

## Time and depth

- Dips, closures, spill points, stresses and seal need depth. Those tools refuse a time-domain horizon or fault set. Report the refusal, and request `seismic_interpretation: depth versions of H1 and the fault set — seismic_time_to_depth then seismic_publish_structure — closures and stability need depth`.
- Apparent geometry in time is still evidence of relationships (which fault offsets which horizon). You may state it as such, labelled time-domain.

## Supplied tables (`sg_register_table`)

**Layout**: the tool reads comma, tab or semicolon tables. It finds a header below a metadata block (well, datum, units) or on a `#` line. It lists the lines above the header, and the `#` comment lines, in `result.comment_lines`. Read them: they can give the datum, the units and the depth reference.

- `structural_measurements`: `dip_deg`, `dip_azimuth_deg` (the direction of dip, degrees from north; strike + 90), optional type, x, y, z_m, location, source. The tool recognises column aliases (dip, dipdir, azimuth). Otherwise, give a `columns` mapping.
- `fracture_picks`: `depth_m`, `dip_deg`, `dip_azimuth_deg`, optional set, aperture, type, well.
- `section_line`: x, y points.
- Record in `description` what the measurements are and how they were taken. Outcrop, core and image-log measurements carry different biases. Do not average sets from one domain with another's.

## Pick uncertainty

The seismic sidecar states it (one sample interval by default). The tools run throw and closure ranges within it. A conclusion finer than the uncertainty is not supported.

## Petrel

`sg_export_petrel` writes a trap_geometry as the closure outline (IRAP lines at the spill depth), the mapped surface (IRAP grid) and the crests (points). It writes a structural_model as its modelled surface, and a fault_network as map traces, not fault planes. Depths are written negative downward unless you pass `z_sign="positive_down"`. Give the import note's link first.

To read a file from Petrel, use `sg_import_petrel`. A surface (IRAP grid, ZMAP+ grid or points) becomes a horizon product on a survey grid: pass the seismic volume, map or horizon product as `survey`. Outlines come from IRAP lines. The user states the CRS, the z sign and the domain. If the user does not give a value, the tool proposes one and publishes nothing: ask the user to confirm it, then call again. Never pass a value that you guessed. The product is marked as imported.

<!-- end of skill: structural-data-qc -->
