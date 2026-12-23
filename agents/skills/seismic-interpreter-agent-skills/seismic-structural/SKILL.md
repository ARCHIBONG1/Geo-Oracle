---
name: seismic-structural
description: Structural interpretation from seismic - horizon tracking, faults and throw, structure and isochron maps, closure and spill point, time-to-depth conversion. Load for questions about faults, traps, deformation, structure maps or depth.
---

# Structural interpretation

## Tools

| Task | Tool | Key outputs |
|---|---|---|
| Choose a horizon seed | `seismic_list_events` | peaks/troughs with sub-sample z, amplitude, strength relative to the trace |
| Track a horizon | `seismic_track_horizon` (job) | horizon map, coverage, correlation quality, why tracking stopped |
| Grid supplied picks | `seismic_horizon_map` operation `from_picks` | horizon map from a horizon_picks table |
| Describe a structure map | `seismic_horizon_map` operation `structure` | shallowest and deepest points with locations, tile means, gradient |
| Isochron | `seismic_horizon_map` operation `isochron` | thickness map (ms in time) |
| Faults and the fault volume (the standard chain in one call) | `seismic_interpret_faults` (job) | labelled (0 = no fault, 1 = F1, 2 = F2, ...) or binary fault volume, fault set, likelihood volume, `qc`, per fault: extent, strike, apparent dip, `support`; figure |
| The same chain step by step | `seismic_fault_likelihood` (job) -> `seismic_extract_faults` -> `seismic_binarize_volume` with the fault set | likelihood volume; fault set; 0/1 or labelled volume, threshold and its source |
| Throw | `seismic_fault_throw` | throw along the fault, downthrown side, cycle-skip check, horizon offsets |
| Distance from a well to each feature | `seismic_feature_distance` | per fault or body: lateral and 3D metres, closest voxel, whether the well passes through it |
| Faults when likelihood is poor; channels, karst, geobodies | `seismic_segment_volume` (see `seismic-attribute-interpretation`) | labelled or binary volume, body catalogue, extraction figure |
| 3D view of faults and horizons | `seismic_render_3d` | inline image plus interactive link (see `seismic-visualisation`) |
| Closure | `seismic_closure` | crest, spill point and type, column height, area |
| Depth | `seismic_time_to_depth` | depth map or depth volume with the stated velocity model |
| Correct a depth map to two or more wells | `seismic_depth_residual_correction` | corrected map, correction grid, low and high maps, per well: error, tie and leave-one-out residual |
| Fault set from fault sticks; merge, split or delete faults | `seismic_fault_sticks`, `seismic_edit_faults` | a fault set that every fault tool reads |
| Sections, attributes | `seismic_describe_section`, edge and dip attributes | breaks, continuity, dip |
| Figures | The map tools draw their maps themselves; `seismic_render_section` with `horizons`, `faults` and `wells`; `seismic_render_map` with `closures` | `result.figures`; section overlay positions in `result.overlays` |

**Verdict** (`seismic_track_horizon`, `seismic_interpret_faults`). Read `result.verdict`. Do `verdict.next`. Report a doubtful or failed result with its reasons, never as a finding.

## Horizon procedure

1. Choose the event at a well, crest or clear location with `seismic_list_events`. Take the event kind (peak or trough) and z from its result, never from memory.
   Use the time that a top has in the supplied time-depth table only to choose the window. Choose the event in that window from seismic_list_events and, at a tied well, from the synthetic: a top is an interface, and its peak or trough can lie half a period away. State the identity as placed by table, within one cycle, and report the tracked time at each well beside the table time. Where a fault crosses the map, seed both sides.
   **At a tied well, the synthetic chooses the event.** Run `seismic_trace_events` at the well with these inputs:
   - the synthetic and the tie's shift and phase (`synthetic`, `tie_shift_ms`, `tie_phase_deg`);
   - the horizon's marker (`markers`: its top, or the synthetic's reflection at the target level). Without markers, `synthetic_reflections` matches each strong reflection.
   Seed on `markers[].seed`: the seismic event of the polarity that the synthetic shows at the marker. For a deviated well, give `well_track` and `time_depth`, and seed at the row's `seed_inline`, `seed_crossline`, never at the surface location. Do not seed on the nearest event, and never on `first_strong_event` (the seabed criterion).
   **No tie** (no synthetic, or it failed) does not stop horizon work. Run `seismic_trace_events` at the well with `markers_table` (the well's tops_time product). Seed on each marker's `nearest_event_ms` and `event_polarity`. With no well, seed on a strong, continuous reflector. Track, convert to depth, and state in limitations: "untied: event from the top's time; loop not confirmed".
   **Tied or untied.** Every new horizon is untied. To tie it, give the tracker `well_ties`: the `provenance_id` of the `seismic_trace_events` run with the synthetic, and the marker. While `result.well_tie` says untied, the horizon's name, depth and closures are at most `partially_supported`. That a continuous reflection exists can be `supported`. If a tie comes later, track again with it.
2. Before tracking across a faulted area, extract the faults (`seismic_interpret_faults`). Pass the fault set to the tracker as `faults`: it stops at each fault plane, so put at least one seed in each fault block. **Each block's seed takes its time from that block**, never the well's time copied across:
   - run `seismic_fault_throw` for the fault between the well's block and the next;
   - `throw_status: measured`: add the throw to the event's time on the far side (sign from `downthrown_side`);
   - `not_measured`: match the reflector package (fault step 5). If nothing matches, report the block as not tracked;
   - confirm with `seismic_list_events` at the far seed.
   When a source states the event's time in another block (a second well, a prognosis, a map), give it in `control_times`. On `HORIZON_OFF_CONTROL`, seed that block. Such a seed does not test that time.
3. Run `seismic_track_horizon` with `horizon_name`. Check `coverage`, `correlation_p10` and `rejected_candidates`:
   - `result.qc`: `measured.coverage`, `signal.correlation_p10`, and `stability` (the same tracking with the stopping threshold x0.9 and x1.1, and `z_margin` x2 on a band-limited run: the share of cells within one sample). Report it.
   - State coverage gaps.
   - `HORIZON_ROUTE_CONFLICT`: two tracking routes disagree by a loop. Check a section at each place in `result.qc.routes`, then seed the right event.
   - `low_correlation` stops mean that the event changes character. A lower `min_correlation` can take the tracker onto another loop: say so if you use it.
   - `window_edge` stops: the horizon reached the edge of `z_band` (`z_margin` about the seeds). At the volume's top or base (`HORIZON_VOLUME_EDGE`), report the area as not mapped.
   - `result.qc.faults` (with `faults` given): `cycle_skip_suspected` means that the block beyond is on the wrong loop. Retrack with that block's seed at the throw-corrected time, or report it as untracked. Never deliver or convert such a horizon. The tools mark it `cycle_skip_faults`. Across a fault in `cycle_skip_unchecked_faults` the horizon is not confirmed. `package_mismatch`: the step agrees with the offset, but the reflectors around it do not match.
4. A polarity change along a horizon (for example a soft gas sand becoming a weak hard brine sand) stops a peak or trough tracker. Seed and track the opposite event beyond the change. Report where the change sits, as a candidate fluid or lithology boundary (`seismic-qi`).

## Fault procedure

1. Run `seismic_interpret_faults` on the seismic amplitude volume. Crop it with `z_range` to the interval with reflectors: quiet intervals carry no fault information. On a long window, give the minimum vertical extent in milliseconds (`min_z_extent_ms`). `method` is `deep_learning` (default: a trained 3D network gives the fault probability) or `classical` (correlation likelihood on filtered amplitudes). `result.method`: what ran. `output` is `labels` (default) or `binary`. It also writes the fault set and the likelihood volume.
   - Read `result.qc` first.
     - `classical`: if reflectors dip beyond `max_dip_samples`, the tool has recomputed the likelihood at the suggested value. `qc.rerun` holds both passes: report both.
     - If its notes say that few measured voxels reach the threshold, the input may not be reflection amplitudes, or the interval holds no faults at this scale. Check the input's lineage (`seismic_describe_volume`) before you change any threshold.
   - If the verdict is doubtful, or sections show sharp breaks where no fault is drawn, run the other `method` as a cross-check. **Deliver one fault set**, the one the sections support. Say why, and give the other's result in one sentence.
   - **Candidates** (`result.candidates`, `outputs.candidates`; `deep_learning` only): pieces no drawn fault explains. Some are faults; others are edges of channels or broken reflectors. Describe a section through each, and report its position and z range. Never count one as a fault.
   - The likelihood shows every lateral discontinuity (faults, channel edges, chaotic facies); faults are only the steep planes it supports over a large depth range. Never call a discontinuity a fault only because it is bright.
   - Each fault carries `support`: `measured`, or `mostly_interpolated` when under a fifth of its surface rests on measured likelihood. Report a mostly interpolated fault as weakly supported.
   - **Cross-check.** `qc.cross_check` compares the drawn faults with semblance computed on the same window. It gives each fault's share in the low-semblance tail, the tail share that the faults capture, and the tall low-coherence pieces no fault touches.
     - A fault weakly expressed in semblance needs a section before you report it.
     - An unexplained tall piece is a candidate fault, a channel edge or chaotic facies: describe a section through it.
     - The seismic is the same: agreement is not confirmation.
   - **Persistence.** The tool also looks for the faults at the eight settings around the one asked for (threshold and `min_z_extent` each x0.8 and x1.25). It draws only faults found at two thirds of them (`min_persistence`). Each fault carries `found_at` (for example `9/9`). `result.persistence` gives the count at every setting, and lists the less persistent faults. Report the drawn faults with that table. If a count changes across settings, report it as unstable: **never change settings, or keep a subset of faults, to reach a number anyone expects**, the person included. A setting-sensitive plane (`setting_sensitive`) that is not parallel to a survey axis and that lies at a step of a tracked horizon is reported as found, setting-sensitive. One that is parallel to a survey axis stays a candidate.
   - Report each fault's `apparent_dip` (traces per sample; step 6 gives the true dip) and z range.
   - **Segments.** If no plane is drawn (or, classical method, the planes miss the ridges), the tool returns steep likelihood segments (`result.extraction.path`). A segment is not a fitted plane; one fault can be several. Segments are doubtful: horizons are not checked against them, and bodies do not exclude them unless `faults.exclude` is true. `footprint_parallel` segments follow a survey axis: they can be acquisition footprint; say so.
   - "No faults found at this threshold" is not "no faults". Report `threshold_used` and the qc notes. If few faults are found, or a horizon steps, run `seismic_fault_candidates_from_horizons` on two or more tracked horizons: it finds candidate fault segments from the map steps.
2. **Step by step**: only for a step the single tool does not expose (`method: "map"` for vertical faults in legacy workflows, keeping chosen faults with `fault_ids` and a stated `selection_reason`, `fault_geometry: "voxels"`). Run `seismic_fault_likelihood` on the seismic, then `seismic_extract_faults` on the likelihood, then `seismic_binarize_volume` on that likelihood with the fault set.
   `override_reason` exists only for an input that the user explicitly asked for. Put the reason in `limitations`.
3. Before interpreting, describe at least one inline and one crossline with `seismic_describe_section`. `result.sections_to_inspect` names the pair through the largest fault. Confirm each fault that matters where `sharpest_lateral_breaks` sit at its position. A fault on one inline only is a candidate.
4. Measure **well-to-feature distances**, and never read them from extents. Run `seismic_feature_distance` on the fault volume and on the body volume, with the well header (X/Y), its track when the well is deviated, and the time-depth table (so that the 3D distance is in metres).
5. Run `seismic_fault_throw` with horizons tracked on both sides where possible. Correlation throw and horizon throw should agree. If `possible_cycle_skip_fraction` is high, the correlation throw may be off by one period, and only the horizon throw counts.
   - `throw_status: not_measured` is no evidence of a small or absent throw, and none against the fault. Report the search reach from the warning. Never lower a fault's status for it.
   - Then compare the reflector package (the sequence of strong and weak reflectors) on both sides on sections, at several depths. Throw can grow with depth and is zero at the fault's tip.
   - "No resolvable throw" needs a search that could find a large throw, and matching packages at every depth compared.
6. **Delivery**: show `result.faults_figure_markdown`. Give the volume to the user with `seismic_export_volume` (in their axis order if they supplied an array). A horizon or depth map goes the same way, as csv (inline, crossline, x, y, value) or npy, never SEG-Y.
   - **Strike and dip.** The fault tools report `apparent_dip` in index units. The true orientation comes from `seismic_publish_structure` with a time-depth table (or a depth volume). Its reply's `fault_orientations` gives each fault's `strike_deg`, `dip_deg` and `dip_azimuth_deg`. Report those, with the table as the source. "apparent grid-index dip" is the answer only when no table exists.
7. Alternatives to consider every time: channel edge, chaotic facies boundary, acquisition footprint (aligned with inline or crossline, regular spacing), migration artefact near steep dip, velocity pull-up or push-down.
8. **Fault sticks and edits.** If the user gives fault sticks, run `seismic_fault_sticks` with the volume that they were picked on. Report those faults as interpretations. To merge, split or delete faults, run `seismic_edit_faults` and give `reason`: the section evidence for the edit. Never edit faults to reach an expected number.

## Closure and depth

1. `seismic_closure` on a structure map gives four-way closures only.
   - `saddle`: the closure spills into a neighbouring culmination; the spill point location is part of the answer.
   - `open_basin`: the closure spills at a saddle into a low that reaches the edge of the mapped data. Held by relief, it has a real spill point (`spill_note`).
   - `data_edge`: the closure reaches the edge of the mapped data. The true closure may be larger or fault-bounded: report minimum values.
   - The tool does not compute fault-dependent closure. If a fault bounds the structure, state this as a limitation.
2. A closure in time always carries the velocity warning. Convert with `seismic_time_to_depth`, using a supplied time-depth table or a stated velocity model. Then run `seismic_closure` on the depth map. Report both and whether the closure survives conversion.
3. The velocity model is an input: name its source (task, well W1 checkshot, wells_petrophysics finding). A constant or linear velocity is an **assumption** unless supplied.
   - **A depth map asked for is produced.** With one well's time-depth table (checkshots, `wells_petrophysics` `time_depth`):
     - track the horizon (`seismic_track_horizon`, seeded at the well from `seismic_list_events`);
     - convert it with `seismic_time_to_depth` (`method: table`, `datum_shift_ms` as `seismic-qi` decides it);
     - deliver the map with its uncertainty stated.
     The table is exact at the well; the lateral velocity variation is unknown, so depths away from it carry that error. Never withhold it.
4. **Two or more wells.** Run `seismic_depth_residual_correction` on the depth map. Give each marker depth as TVDSS (`marker_datum: tvdss`, the default) or below the map's datum (`below_srd`). The tool refuses `tvdss` on a map without a stated SRD: then give `below_srd` and state the map datum. The corrected map ties the wells; report `leave_one_out_rms_m` as the depth error between them. Outside the wells (`fraction_inside_well_hull`) the error is larger: read `correction_beyond_well_errors_m`. If the reply warns that the correction goes beyond the well errors, run again with `method: inverse_distance`. With two wells, depths away from their line are not tied to the wells: say so. The leave-one-out spread is zero at the wells and grows away from them. `low` and `high` are a range, not a bound. Run `seismic_closure` on `map`, `low` and `high`. Ties that disagree between wells: one depth conversion, as `seismic-qi` says.
5. Closure is not a hydrocarbon column. A spill point bounds the trap. The fluid contact needs other evidence (see `seismic-qi`).
6. **Closure uncertainty.** `seismic_closure` recomputes each closure (`result.qc`) on five realisations of the map, perturbed by its pick uncertainty (default: the map's measured pick noise). It gives `found_in` and the range of the closure's cells and column. If a closure is not found in every realisation, it is a pick-noise candidate until a denser pick or a well confirms it. Report the column range.

## Publishing for structural_geology

Publish the horizons of one volume and one fault set in a single `seismic_publish_structure` call, with `horizon_names` (each map's event). The fault-or-loop-jump check runs only then. structural_geology's tools refuse a time-domain product, so convert first where depth is needed. A depth below a non-zero SRD is not TVDSS: a depth horizon product then also has a `z_tvdss` column, and a depth fault set `trace_z_tvdss` and `z_range_tvdss`. State the `depth_datum` of each depth product in `conclusions` and in the brief. If a task feeds a structural model, a closure with faults, fault stability or fault seal, it is incomplete until these are published.

## Classification

- Tracked horizon values, map extremes, throw, closure numbers and depths are **measurements**.
- "Fault F1 is a normal fault downthrown to the east" and "a four-way closed trap" are **interpretations**.
- Trap validity (seal, charge, timing) is outside seismic geometry: an **inference** at most.

## Uncertainty to report

- Horizon: tracking quality, coverage gaps and their causes, event choice (peak/trough) and phase.
- Faults: position ±1 trace and the lateral resolution. Throw in time is apparent; below tuning thickness it is unresolved.
- Depth: name the velocity model and its source. Below the table's end (`below_table`), report the low and high maps. For a low and a high case, register two time-depth tables from the stated residual range (`seismic_register_table`). Give each one the SRD of the source table in `srd_elevation_m_above_msl`, and check `depth_datum` in each reply. Or use `constant_velocity` or `linear_velocity` with two values. Run `seismic_time_to_depth` and `seismic_closure` for each case, and report its spill and column.
- Time data: geometry, dips and closures are apparent until converted.
- Structural claims usually need an independent line (well dips) to be `supported`.

<!-- end of skill: seismic-structural -->
