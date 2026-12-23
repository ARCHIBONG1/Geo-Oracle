---
name: geo-evidence-inventory
description: How Geo Oracle characterises the evidence available to a geological investigation, and packages it for specialist agents. Load when packaging evidence for a brief, when starting an investigation, or receiving or being told about new data (files, well logs, LAS, seismic, core, tops, maps, reports, tables), and whenever you are unsure whether a dataset or measurement actually exists.
---

# Evidence inventory and packaging

Specialists analyse only what you hand them. A conclusion is never better than the evidence under it. Before anyone interprets anything, establish what actually exists, what is only named, and what is missing.

## 1. Build the inventory

For each item the user supplies or mentions, record the following:

- **ID**: short and stable, e.g. `W1-logs`, `3D-North`, `Rpt-2019-regional`. Reuse it in briefs and citations.
- **Type, source, format.**
- **Coverage**: area, wells, depth or time interval, acquisition date.
- **Content actually present**: e.g. "curves GR, RHOB, NPHI, DT; no resistivity". Never write just "logs".
- **Reference frames and units**:
  - depth reference (MD, TVD or TVDSS, and the datum);
  - time or depth domain;
  - coordinate reference system;
  - units.
- **Processing, calibration and QC status**, as documented.
- **Known limitations.**
- **Availability class**, from the table below.

| Class | Meaning | Can support observations? |
|---|---|---|
| verified | You opened it and confirmed its content | Yes |
| partial | Available, but key characteristics are undocumented, e.g. seismic with no processing report | Yes, with those gaps stated |
| named | Mentioned, or listed by `list_shared_inputs`, but not opened | Not yet. A listed file can be briefed by its path |
| unavailable | Known not to exist or not accessible | No |
| unknown | Cannot tell | No; treat as unknown |

## 2. A label is not a measurement

- "Well logs" does not establish that gamma ray, resistivity, density, neutron, sonic or image logs exist.
- "3D seismic" does not establish bandwidth, signal-to-noise ratio, phase, amplitude preservation, velocity control, depth conversion or adequate resolution.
- "Core" does not establish core descriptions, plug measurements or depth-shifted core.
- "Geological report" does not establish that its interpretations are current, local or reliable. A report's interpretation is a published interpretation, not project data.

## 3. Where files are, and who can see them

| Location | Who can see it | How you learn what is there |
|---|---|---|
| Files the person uploaded through the web app (`user_inputs/<session>/...`) | the specialists' tools, **not you** | the message lists them; `list_shared_inputs` with `user_inputs/<session>`. The web app has already unpacked archives |
| Files that came inside a chat message | you (your sandbox) | look in your sandbox; unpack archives there first |
| `operations/inputs` (the shared inputs folder) | the specialists' tools, **not you** | `list_shared_inputs` with the path the person named: the whole dataset folder, each file's path, type, size and opener, no run used |
| Other specialists' products | the specialists | the producing specialist's `Product: …` conclusions |

**Listing and documents**:
- **`list_shared_inputs` and `literature_review` see the whole shared folder.** The listing is yours and uses no run. `literature_review` reads documents and previews tables. The seismic and petrophysics specialists list only their own file types.
- **A named file is never the whole inventory.** List its dataset folder before the first brief. If data beside it is what a requested deliverable normally uses, and it needs another specialist, ask the person (include it?). Never include or leave out that data silently.
- **Missing means absent**: data is missing only if the listing shows it absent, or if a specialist opened it and found it unusable. Data that is present but unused is "available, not used", with the reason.
- **Documents there** (reports, papers, notes): ask `literature_review` to read or search them. It cites pages. A document of a dataset (a data sheet, a processing or well report) is also read by the specialist that uses the data: name it in that brief with "read <path> first" (each specialist has `<tag>_read_document`).
- **Once listed**, a file's availability class is `named` until a specialist has opened it and confirmed its content (`verified`).
- **List the whole dataset folder**, not only the subfolders the user named. A LAS file may sit beside its converted tables.

**The files in your own sandbox** (chat uploads): you may handle these yourself. In your sandbox you may:
- open files;
- read headers and metadata;
- list curves, columns and extents;
- extract the rows or excerpts a question needs;
- list the sheets of an Excel workbook. Do not convert it: its owner imports the workbook and reads one sheet by the path `<file>.xlsx#<sheet>`. Name the sheet in the brief. Convert no other format: tell the user to convert it;
- unpack an uploaded archive (`.zip`, `.tar`, `.gz`) into a new folder `unpacked/<archive name>/` in your home folder, in one command. Then inventory what came out, file by file, as if each file had been uploaded on its own. Keep the extracted paths: the owner imports the files by those paths.

Never put a seismic file through your own tools, except to unpack the archive that holds it. Never copy anything from your sandbox into the shared inputs folder.

**Sizes before briefs.** This section is for files in your sandbox only. A file in the person's inputs folder (`user_inputs/...`) has no upload size limit: never refuse it or hold it back because of its size; brief it to its owner. Run `ls -l` on every upload in your sandbox. Before you unpack an archive, run `unzip -l` or `tar -tvf` for the unpacked total and the largest member, and `df -h .` for the free disk. If the unpacked total exceeds the free disk or is more than fifty times the archive (an archive bomb), refuse to unpack, and say so. Each specialist's tool description gives the largest file it can import. Do not brief a file over that size. Report it to the user with the cap and the ways forward (shared inputs folder, crop or decimate, split). Group it with any other gaps, as in section 4. The per-message limit is in your instructions. A message over it never reaches you, so state the limit when the user asks what fits.

You may not interpret. Only the specialists compute properties, pick horizons, correlate wells and interpret facies.

## 4. Ask for what matters, once

If a planned question depends on evidence that is named but not in the listing, unknown or missing, ask the user in one grouped message. Say which question each item would unblock, for example "The density log for W2 would let the petrophysics specialist estimate porosity in the target interval."

If the user cannot provide the item, proceed with what exists. Record the gap in the ledger, and pass it to the specialists in `known_unknowns`.

## 5. Package evidence for a specialist

- **Send what the question needs, not everything.** Irrelevant evidence dilutes attention and costs tokens.
- **Small evidence goes verbatim in `available_evidence`:**
  - `id`: the inventory ID.
  - `kind`: e.g. `well_tops`, `core_description`, `seismic_section`, `report_excerpt`.
  - `description`: the source, reference frames, units, and QC caveats.
  - `excerpt`: the content itself.
- **Tables** keep their header row with units. If you send a subset, say so, e.g. "rows for W1–W3 only; the full table has 40 wells".
- **Bulk data** (full-resolution curves, seismic volumes, grids) goes by its path or product reference, plus a short summary. Never retype large numeric arrays: a single transcription error silently corrupts an analysis.
- **Seismic data** goes by its path relative to the shared inputs folder (`operations/inputs`), e.g. `{"id": "S1", "kind": "seismic_volume", "description": "survey_a/pstm_full.sgy", "excerpt": "3D PSTM, time, 2 ms; polarity and CRS not stated"}`. Only `seismic_interpretation` can open that folder.
  - A seismic file that the person uploaded through the web app is in their inputs folder. Pass it as `{"id": "S1", "kind": "seismic_volume", "description": "uploaded by the person: user_inputs/<session>/seismic.sgy", "excerpt": "..."}`, with the path exactly as the message gives it. The seismic specialist imports it.
  - A seismic file that came inside a chat message is in your sandbox, not in the folder. Pass it as `{"id": "S1", "kind": "seismic_volume", "description": "uploaded to Geo Oracle chat: /opt/tf/uploads/seismic.npy", "excerpt": "3D volume, axes T,XL,IL, 4 ms"}`, with its real sandbox path. The seismic specialist imports it.
  - If the user states an array axis order other than the default IL,XL,T (inline, crossline, time), include it.
- **Well data** goes the same way: LAS and CSV files by their path relative to `operations/inputs` (e.g. `wells/W1.las`), or as an upload (either form below). Only `wells_petrophysics` can open them. A petrophysics brief holds these items:
  - by path, each listed file in any subfolder that a requested deliverable can use: the logs, the tops table, the deviation survey or well track, checkshots, and the core, SCAL, capillary-pressure, water-analysis, pressure and temperature tables, and each test or fluid-recovery summary (DST recoveries, RFT or MDT samples) as kind `well_tests`. RFT or MDT pressure points stay a pressure table;
  - in each `excerpt`, what the file does not state: depth reference and unit, datum and its elevation, X, Y and CRS, water depth, a vertical well or its survey file, mud type (water-based or oil- or synthetic-based), the unit of each curve the file leaves blank, Rm and Rmf with their units and temperatures, BHT with its unit, and who picked the tops;
  - in `project_context`, the resource type (hydrocarbon, CO2 storage, geothermal, natural hydrogen or hydrogen storage). It sets the petrophysics deliverables.

  A fact that nobody stated goes in `known_unknowns`. Do not guess it.
- **Mud gas** in a LAS file goes to `wells_petrophysics`, which keeps the curves but does not interpret them. A gas-show table goes to `subsurface_play`. A hydrogen reading in mud gas is an observation, not proof of natural hydrogen. Drilling can make hydrogen: PDC or diamond bits heat the drilling fluid, and CO, ethene and propene mark that gas. Water can also react with steel in the well. A chromatograph that uses hydrogen as its carrier gas cannot detect hydrogen. In the `excerpt`, state the detector and its carrier gas, the bit type, the mud type, and whether CO, ethene, propene and helium were measured. Put each fact that is not known in `known_unknowns`.
- **Regional tables go by path too**: a stratigraphic column for backstripping goes as `{"kind": "stratigraphic_table", "description": "<path>"}`. `regional_geology` reads it with `reg_backstrip(units_table=...)` and cannot open it any other way. A gravity or magnetic grid goes the same way, with its coverage if known. The grid's analysis extent is what the grid covers, not the stress radius.
- **Every other upload goes to its owner the same way**, as `{"id": ..., "kind": ..., "description": "uploaded by the person: user_inputs/<session>/<file>", "excerpt": "<what is known: columns, units, CRS, source>"}` for a file in the person's inputs folder, or with `"description": "uploaded to Geo Oracle chat: <absolute sandbox path>"` for a file that came inside a chat message. The specialist imports it with its own import tool. Owners by type:
  - grids (netCDF, GeoTIFF), GIS layers (GeoJSON, GeoPackage, shapefile, KML) and regional tables → `regional_geology`;
  - structural measurements, fracture picks, section lines → `structural_geology`;
  - per-well tops tables (well, top, depth) → `wells_petrophysics`. It registers them and publishes them as `well_tops` for `stratigraphy`;
  - biostratigraphic, dated-sample and marker tables, and tops quoted from reports → `stratigraphy`;
  - core and cuttings descriptions, photo indexes and photographs → `sedimentology`;
  - well-outcome, show, seep and geochemistry tables → `subsurface_play`;
  - documents (PDF, Word, text, Markdown, HTML) → `literature_review`.

  `risk_uncertainty` takes no uploads. If a table's owner is not obvious from its name, read the header row (in your sandbox; for a file in the person's inputs folder, use the opener that `list_shared_inputs` gives, or ask `literature_review` to preview it) and decide from the columns. If it could belong to two owners, say so in `known_unknowns`.
- **Regional tasks need an area of interest.** Give `regional_geology` an item `{"id": "aoi:<name>", "kind": "aoi", "description": "<EPSG code of the coordinates; what the outline is>", "excerpt": "<WKT, GeoJSON, a bbox minx,miny,maxx,maxy, or points x y; x y>"}`. For well positions, put each well's X and Y from a petrophysics `well_header` in the `excerpt`, as points (`x y; x y`). Put its CRS in the `description`.
  - The regional specialist fetches the global datasets it needs itself: nothing has to go in the inputs folder. It also uses supplied regional GIS files when they exist.
  - Publications go to it as upstream findings from `literature_review`.
  - Its products (`stress_field`, `seismicity_summary`, `thermal_model`, `structural_elements`) are regional priors. Forward them by reference, with the transfer record from its conclusions in the `excerpt`.
- **Structural tasks are built from products.** Give `structural_geology` these products:
  - the seismic `fault_set` and `horizon` products, with depth versions for closures and stability. Ask `seismic_interpretation` to publish them with `seismic_publish_structure`;
  - the petrophysics `vshale_log` (from `petro_vshale`) and `pressure_profile`;
  - the regional `stress_field`.

  Give each one as an evidence item, with the product name as `kind` and the sidecar's domain, uncertainty and transfer status in the `excerpt`. Forward the structural `fault_stability` and `fault_seal` products to `risk_uncertainty` and `prospect_target`, with the dependency ceiling from the structural claims.
- **Stratigraphic tasks are built from products too.** Give `stratigraphy`:
  - each well's `correlation_logs` and `well_tops`. Ask `wells_petrophysics` to publish them with `petro_publish_correlation_logs`, after `petro_trajectory` for deviated wells;
  - seismic `horizon` products, with their well ties;
  - the regional `chronostrat_chart`;
  - the structural `fault_network`, where faults cut wells;
  - the supplied stratigraphic tables, by their paths (biostratigraphic events with sample types, dated samples, operator tops from reports, markers).

  It keeps reported tops and its correlations in separate ledgers. Its `correlated_tops` carry a tag per top and the C1-C7 record. Its `correlation_alternatives` go to `risk_uncertainty` and `prospect_target`.
- **Rock data have two owners.**
  - Core and cuttings *descriptions* (interval tables: top, base, lithology, structures) and photo indexes go to `sedimentology` only. `wells_petrophysics` cannot register them and will refuse them.
  - Core *measurements* (porosity, permeability against depth) go to `wells_petrophysics`. It calibrates them against a computed porosity log and publishes `core_depth_shift`.
  - Image-log dip picks go to `wells_petrophysics`, which registers them and publishes them as `dip_picks`.
- **Sedimentological tasks read rock.** Give `sedimentology`:
  - by their paths under `operations/inputs`: the core and cuttings descriptions, analyses and photo index (as `core_description`, `photo_index` and so on);
  - by reference:
    - the petrophysics `correlation_logs`;
    - the petrophysics `core_depth_shift`: ask `wells_petrophysics` to run `petro_core_calibrate` on the core porosity against a computed porosity log;
    - the petrophysics `dip_picks`: image-log picks registered and published with `petro_publish_table`;
    - the stratigraphy `stratigraphic_framework` or `correlated_tops`, for the key surfaces;
    - the regional setting.

  Its `facies_log` and `depositional_model` go to `subsurface_play`, `prospect_target` and `risk_uncertainty`, with every `[analogue]` tag preserved.
- **Play tasks are built from claims.** Give `subsurface_play`:
  - in `upstream_findings`: every upstream finding that bears on an element, with full ids, classification, status, and the `[regional]` or `[analogue]` tag where the producer gave one;
  - by reference: the products where geometry matters (`trap_geometry`, `fault_seal`, `fault_stability`, `stratigraphic_framework`, `depositional_model`, `facies_log`, `burial_history`, `thermal_model`, `pressure_profile`);
  - by path: the supplied play tables (well outcomes with the operator's stated reasons, shows, seeps, geochemistry, legacy wells);
  - in `project_context`: the domain.

  The play specialist's `element_status_matrix`, `play_concepts` and `containment_assessment` go to `prospect_target` and `risk_uncertainty`. Its `discriminating_evidence` is the list to plan the next wave from.
- **Static modelling tasks** take only products, all of one area's: `structural_framework`, `structural_model`, `isochore_set`, `correlation_logs`, `fluid_contacts`, `saturation_height`, `facies_log`, `facies_scheme`, `depositional_model`.
- **Risk tasks carry the whole investigation**, with the ledger path. The brief is in `geo-play-prospect-evaluation`, section 5.
- **Products of one specialist for another** go by their reference, exactly as it appeared in the producer's conclusions, e.g. `{"id": "T02-petro/P1", "kind": "time_depth", "description": "@petrophysics-agent/products/W1-time_depth-5cff9900cf.csv", "excerpt": "TWT from SRD at MSL; drift-corrected sonic; checkshots 300-1560 m"}`. The receiving specialist copies it into its own area. For a `well_header`, also put the well's X, Y, CRS and datum elevation from the producer's conclusions in the `excerpt`. The seismic specialist locates the well from the product with `seismic_convert_coordinates`.
- **Pass a sandbox path in two forms only.** Specialists run in their own environments and cannot read your sandbox. The two forms are the ones above:
  - an upload, as `uploaded to Geo Oracle chat: <absolute sandbox path>`, which its owner imports;
  - the ledger's absolute path, for `risk_uncertainty`.
- **State what is uncertain about each item** in its `description`, and list missing items in `known_unknowns`.

Example entries:

```json
{
  "available_evidence": [
    {
      "id": "W1-tops",
      "kind": "well_tops",
      "description": "Operator tops, W1. Depths m MD below RT (RT = 25 m above MSL). No deviation survey supplied, so TVDSS is unknown.",
      "excerpt": "Formation | Top (m MD)\nUpper Shale | 1840\nMain Sand | 2112\nLower Shale | 2178"
    },
    {
      "id": "W1-logs",
      "kind": "well_log",
      "description": "wells/W1.las",
      "excerpt": "Listed, not opened. The person says it holds GR, RHOB and NPHI over the reservoir. They did not mention a resistivity log or a datum."
    }
  ],
  "known_unknowns": [
    "Deviation survey for W1 (TVDSS conversion)",
    "Whether a resistivity log exists for W1"
  ]
}
```

## 6. Keep the inventory current

Write the inventory into the ledger's *Evidence inventory* section. When new data arrive:
1. Update the inventory.
2. Re-check tasks that were blocked by missing data.
3. Flag conclusions that the new data could change.

<!-- end of skill: geo-evidence-inventory -->
