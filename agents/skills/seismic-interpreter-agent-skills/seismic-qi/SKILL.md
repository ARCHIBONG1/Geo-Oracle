---
name: seismic-qi
description: Quantitative interpretation and amplitude analysis. It covers the prerequisites for trusting amplitudes, the wavelet, synthetic and well tie, AVO classes, coloured inversion, the DHI criteria screen and 4D differences. It also covers tuning, and the strict limits on fluid and lithology claims from post-stack data. Load for well ties, for the datum shift of a depth conversion (datum_shift_ms), and for any question about amplitude anomalies, DHIs, fluids, lithology or reservoir quality.
---

# Amplitude and quantitative interpretation

## Prerequisites: check them before any amplitude statement

1. **Gain.** Look at the `seismic_qc` amplitude check: is POSSIBLE_GAIN_OR_AGC or CLIPPING flagged? Does the task or textual header mention AGC? If amplitudes may be gained, relative amplitude statements are unreliable. Say so, and cap every amplitude-based claim at `proposed`.
2. **Polarity.** Stated, or `unknown`? Without polarity, you cannot read "high-impedance" or "low-impedance" from the sign of the amplitude.
3. **Phase.** From `seismic_qc`, modulo 180°. Non-zero phase shifts the peak away from the interface, and mixes peaks and troughs.
4. **Tuning.** From `seismic_resolution_limits`. For beds near or below tuning thickness, amplitude depends on thickness, and may brighten with no change in rock or fluid.
5. **Noise.** The SNR at the target. Below about 2, isolated amplitude anomalies may be noise.

Whenever you discuss amplitude, record the status of all five in `limitations`.

## Inputs from other specialists

| Tool | Needs | Usually from |
|---|---|---|
| `seismic_synthetic` | well logs (depth_m, rhob_g_cc, vp_m_s or dt_us_ft) and a time-depth table for the well: the petrophysics products `elastic_logs` and `time_depth` (references `@petrophysics-agent/products/...`) | wells_petrophysics |
| `seismic_well_tie` | the synthetic, the well location (inline/crossline via `seismic_convert_coordinates`) | as above |
| `seismic_avo`, AVO part of `seismic_dhi_screen` | near and far stacks on the same grid and scaling, with their representative angles | data provider |
| `seismic_4d_difference` | base and monitor surveys on the same grid | data provider |

Register a supplied time-depth table with `seismic_register_table` (kind time_depth). Pass well logs as a CSV file from the shared folder, or as the `elastic_logs` reference. Never assume angles, logs or a time-depth relation. If they are missing, write the `missing_data` entry (examples below).

## Procedures

1. **Wavelet and tie.** `seismic_extract_wavelet` (statistical; phase assumed) → `seismic_synthetic` → `seismic_well_tie`.
   - **Tie procedure with petrophysics products**, in this order:
     1. Locate each well: `seismic_convert_coordinates(well_header=<ref>)` reads the product's X/Y and CRS, and returns the inline/crossline. Both wells must land inside the survey. If not, the well and survey CRS differ: stop and report it. A well header without X/Y is a `missing_data` item for wells_petrophysics.
        - If the well is deviated, pass `well_track` and `time_depth` to `seismic_well_tie`. For `well_track`, use the well's `correlation_logs` product, or a CSV with x, y and tvdss_m for one well. The tool then takes the trace along the well path. It re-times the path by the tie shift. Report `first_pass` and the final tie. Do not tie a deviated well at one vertical trace. Do not use a tie at the surface location as a control at depth.
     2. Seabed check: `seismic_trace_events(water_depth_m=<from the well header or the task>)` at each well. `offset_ms` near 0 means that the seismic datum is sea level. A consistent offset at both wells is the datum correction.
        - Do the check only when the expected seabed time is inside the volume's z range. If the volume starts below the seabed, the first strong event is not the seabed. Then check the datum with a tied marker.
        - If `implied_velocity_outside_sea_water` is true, the offset is a datum offset or the event is not the seabed. Check the datum with a tied marker. If the reading says that the event is not the seabed, `offset_ms` is None. Do not use it as a datum correction.
        - If the seismic datum is sea level, the seabed is at about 2 × water depth / 1,480 m/s (for example, 100 m of water gives about 135 ms).
        - The difference between the seabed pick and the well time-depth's seabed time is a datum offset. Report it as a measurement, so that Geo Oracle can have wells_petrophysics correct the time-depth (`td_time_shift_ms`) before the tie.
     3. Datum of the well relation: a table that gives depth 0 at a non-zero time has two possible meanings. Its time zero can be above the depth datum (for example the rig floor), or the table can already be in the seismic's time. Decide with the seabed or a tied marker: if the table's time there agrees with the seismic, the shift is 0; if the seismic is earlier by about that time, the shift is minus that time. The time-to-depth tools ask you to state the shift (`datum_shift_ms`). If the checks show another offset, do one of these, and report it:
        - ask Geo Oracle to have wells_petrophysics re-reference it (`td_time_shift_ms`);
        - or proceed with `max_shift_ms` of 100, so that the tie can find the offset.
     4. Synthetic and tie. Tie first in a window of 400 to 600 ms around the markers of interest. A long window across a table with few control points understates the tie. A best shift at the edge of the search range is not a tie. On a long window, read `best_window`: it ties only above `chance_p95_corrected`, and then only over that interval. Do not re-time the whole well from it. Read `shift_at_search_edge` and `alternative_shifts`. A shift at the edge means: widen the search and rerun. Two alternatives within a few hundredths of correlation mean that the shift is ambiguous.
     5. Markers against events: run `seismic_trace_events(markers_table=<tops_time ref>)`, and report which events sit at the markers.
     6. Depth conversion from the calibration well: `seismic_time_to_depth(method="table", table=<its time_depth ref>, datum_shift_ms=<from step 3>)`. `velocity_model.datum_shift_applied_ms` states the shift. Report it.
     7. Cross-well check: `seismic_depth_function_check(time_depth=<calibration well's ref>, markers=<check well's tops_time ref>)` gives the residuals per marker and their summary. Residuals that share a sign point at a datum offset between the wells. Consider that offset before any velocity conclusion.
     8. **Ties that disagree.** Two wells can give different bulk shifts or phases. Do this:
        - A bulk shift belongs to the well's time-depth table, not to the survey. Correct each table at its own well.
        - Make ONE depth conversion, from the best-calibrated table. Then run `seismic_depth_residual_correction` with all the wells. Report the residual at each well.
        - Do not publish one depth map for each well's shift.
        - Report the other well's shift and phase too. Do not discard them.
        - Choose the table by its control. Read `time_depth_source.control_stations`, `control_stations_basis` and `method` in the conversion result. When the basis is an estimate from the bends of the table, do not report the number as a count of checkshots. A table with many checkshot stations and a sonic calibration is better than a table with a few stations and linear interpolation.
        - Take the phase from the tie whose phase is constrained. If a phase curve is flat, or the phase trades off with the shift, report it. Do not use that phase to change the wavelet phase. A stated zero-phase wavelet and one well-constrained tie outweigh it.
        - If you cannot make the residual correction, use the single best table. Report the residual at the other well. Do not make scenarios.
   - **Reporting a tie**: give the correlation, phase, shift, window and seabed check, each as a measurement with its provenance. Give the cross-well residuals the same way. `predictability` is the fraction of the seismic energy that the shifted, rotated and scaled synthetic explains (White & Simm 2003). With one scale factor, it equals R². Report a correlation below 0.6 as a weak tie, with the reasons tried (datum, window, phase), not as no tie.
   - **Publish the tie figures, always, for every well.** The wavelet, synthetic and well-tie results each carry a `*_figure_markdown` line (`wavelet_figure_markdown`, `synthetic_figure_markdown`, `well_tie_figure_markdown`). Open your reply with all of them, captioned. List them in `figures`, supporting the tie's claims. A person must be able to see the synthetic beside the seismic, to catch a wrong tie. You cannot see them yourself. So state in words what the numbers behind them say, and name the checks the reader should make:
     - the matched synthetic's main events against the seismic's in the overlay (the correlation measures this);
     - the correlation-against-shift curve: one clear peak is a constrained shift. A peak in the shaded search edge means: widen the search and rerun. Several similar peaks mean that cycle skipping is possible;
     - the correlation-against-phase curve: a flat curve means that the phase is poorly constrained;
     - the tie applies no stretch or squeeze, and none should be applied: White & Simm (2003) call stretching a synthetic to beautify a tie bad practice.
   - **With petrophysics products**: pass the `elastic_logs` and `time_depth` references as they are. Both give depth below the same seismic reference datum, as their sidecars state. Check that datum against the survey's.
   - **A bulk shift of more than a sample or two** after a checkshot-calibrated time-depth points at a datum mismatch or wrong checkshot times. Raise it with wells_petrophysics. Do not shift silently.
   - **No `elastic_logs` product in the task?** You cannot make a tie from markers and events by eye. Do these three things:
     - do the seabed check and `seismic_trace_events` at the well (marker times from the `tops_time` product);
     - publish nothing as a tie;
     - put `wells_petrophysics: elastic_logs product (vs_source none is enough) — needed for the synthetic` in `missing_data`.
   - **`seismic_trace_events`** gives the first strong event (the seabed) and the strongest events at the well. It matches marker times to their nearest peak and nearest trough.
     - Use it for the datum check (only when the expected seabed time is inside the volume's z range), and to report which events sit at the markers. It is context for the tie, not a substitute for the synthetic.
     - Marker times are in the well time frame. Give the tie's shift as `tie_shift_ms`. The tool adds it.
     - With the tie's synthetic, shift and phase, it also gives the event that the synthetic predicts at each marker. It also gives the seismic event to seed a horizon on (`markers[].seed`; `synthetic_reflections` without markers). The tool rotates the synthetic by the tie phase first, so the seed polarity follows the tie. If a row has `seed_ambiguous`, confirm the seed on the tie figure.
     - For a deviated well, also give `well_track` and `time_depth`. Seed each horizon at its row's `seed_inline` and `seed_crossline` (the well path at the marker), never at the surface location. If a row has `seed_position_beyond_track`, the track does not reach that marker: get a longer track, or confirm that seed on a section.
     - `first_strong_event` is the seabed criterion, not a horizon pick. If there is a stronger event beside it, it names that event.
   - The tie measures the bulk shift and constant phase, and `phase_range_deg` / `phase_uncertainty_deg`: the phases whose correlation stays within 0.01 of the best.
     - Two ties differ in phase only beyond that range.
     - A phase is relative to the synthetic's wavelet. So ties with different wavelets also differ by the wavelets' phase.
     - Phase near 0 means that the data are consistent with the synthetic's polarity convention (positive reflection coefficient = peak). Near 180 means reversed. Near ±90 means that the data are not zero-phase.
   - If `next_best_correlation_60deg_away` is close to the best, phase and shift trade off (a time shift looks like a phase rotation). Report both, and constrain the shift with checkshots before you rely on the phase.
   - Each alternative shift has its own phase. A shift with a compensating phase can be a real alternative tie. Report it with its phase.
   - A tie fixes nothing if its correlation is below 0.6 or not above `chance_correlation_p95`. Report the window length.
2. **AVO.** `seismic_avo` with a horizon at the reflector gives intercept (A), gradient (B) and class maps. The class rules and near-zero limit are in the result: quote them. Classes depend on stack scaling. If near and far are not balanced together, class II vs III is unreliable. Quote `polarity_assumed`. A far angle above 30 degrees biases the gradient. Use a map that extends well beyond the target: a crop of a few traces shows no class of a prospect, and a horizon on it can be another reflector.
3. **Coloured inversion.** `seismic_coloured_inversion` gives relative impedance. Compare values laterally (low relative impedance = softer than the surroundings). The default exponent assumes white reflectivity: say so, or use a value derived from supplied impedance logs. The input must be zero-phase (tie first).
4. **DHI screen.** Run `seismic_dhi_screen` on the candidate top horizon, with near/far stacks when available. For the strongest anomaly, it reports these criteria: amplitude strength, conformance to structure (edge level), flat spot (z, fraction of the anomaly, agreement with the edge level), frequency shadow and AVO class. It gives each criterion as `met`, `not_met` or `indeterminate`, with the measurement.
   - A flat spot that matches the conformance edge level is the strongest seismic criterion. Still check for multiples and processing flats.
   - A map under 100 cells has no background, so the screen gives no answer. Do not crop the volume to the target before the screen.
   - `not_met` is informative too: report it, and do not drop it.
5. **4D.** `seismic_4d_difference`: first read the background NRMS (repeatability). Only changes well above it are interpretable. Read the time-shift and PRED (`pred_percent`) maps beside NRMS. A static shift raises NRMS but not PRED (Kragh & Christie 2002). For a slow-down that grows with depth, read the time-strain volume and the interval time-strain map. They use 100 ms windows. State the repeat noise floor before you state a detection threshold. The change regions are measurements. "gas-water contact rose" is an interpretation that needs production data.
6. **Figures.** These tools draw a figure into `result.figures`: `seismic_avo` (with a horizon) its class map, `seismic_dhi_screen` its horizon amplitude map, and `seismic_4d_difference` its NRMS map. Publish them with the result they illustrate.

## Rules for amplitude claims

- The screen's criteria are **measurements** and **observations**. One criterion alone never supports a fluid claim. All criteria from the same volume are one line of evidence.
- A statement like "gas-charged sand" is at best a **hypothesis**, `proposed`, until well data or independent QI supports it (a tie plus AVO consistent with rock physics from wells_petrophysics).
- Always give the alternatives: a lithology contrast (tight carbonate, coal, volcanic or cemented layer), tuning, a processing or gain artefact, a multiple, or a residual-moveout effect.

## Not available

No tool serves fluid factor and rock-physics templates, three-term or prestack AVO (gathers), model-based or absolute inversion, or attenuation (Q) estimation. Without the inputs above, write `missing_data` entries such as:
- `wells_petrophysics: DT, RHOB and VSHALE logs with checkshot for W1 — CSV depth_m,vp_m_s,rhob_g_cc and twt_ms,depth_m — needed for a synthetic tie that fixes polarity and phase`;
- `user: near and far angle stacks over the prospect with their angle ranges — SEG-Y — needed for AVO class`.

## Reporting

- Amplitude values are **measurements**, with provenance.
- A DHI criterion being met is an **observation**.
- "Consistent with hydrocarbons" is an **interpretation**, with alternatives.
- A fluid or lithology prediction is a **hypothesis**. Its `limitations` include the prerequisites above and the missing independent data.

<!-- end of skill: seismic-qi -->
