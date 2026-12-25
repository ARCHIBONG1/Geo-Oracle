---
name: seismic-2d-lines
description: 2D seismic lines. It covers loading a 2D SEG-Y line, what one line can and cannot show, mis-ties where lines cross, one shift per line, and mapping a horizon from several lines. Load when the seismic is a 2D line or a set of lines, and before seismic_line_ties and seismic_map_lines.
---

# 2D seismic lines

## Load the lines

1. Call `seismic_scan_segy` on each file. The reply gives `survey`: `2D line` or `3D grid`.
2. For a 2D line, call `seismic_ingest_segy(survey="2d")`. Give `crs`, the domain and the z unit from the file or the user.
3. The trace number comes from the CDP field (byte 21). If the scan shows another field, set `trace_byte`.
4. Check the line in the reply: its name, trace range, length and direction. If the file name and the text header disagree on the name, set `line_name` and report it.

A loaded line has one inline, number 1. Its crosslines are the trace numbers. Use `inline: 1` in each section tool.

If a line has no usable X/Y, you can read it as a section, but it has no crossings, no wells and no place on a map. Ask the `user` for its navigation file, and put the item in `missing_data`.

## What one line can show

- Reflections, terminations, seismic facies, trace attributes, events and a well tie. Use the same procedure as for an inline of a volume.
- **The dip is apparent.** The true dip is the same or steeper. Do not report a dip azimuth, a strike or a thickness normal to the bed from one line.
- **Out-of-plane energy.** A reflection can come from beside the line. Migration of a 2D line does not correct that. A steep or crossing event that no other line shows can be of this kind.
- **A fault is one stick.** Record it with `seismic_fault_sticks`: one stick for each fault, on that line. Do not join faults of two lines into one fault without a stated reason. If you do so, put the correlation in `assumptions`.
- **A high on one line is not a closure.** Closure needs a map from lines in two directions.

Tools that need an area refuse a line. The message names the alternative.

## Tie the lines

Run `seismic_line_ties` before you compare picks between lines.
- Give a `z_range` with strong, flat reflections around the target. Do not use the full trace.
- If one line ties a well, name it in `fixed_lines`. Its shift stays zero.
- If a 3D survey covers part of the lines, give the 3D volume as `survey_3d`. Do not cut sections from it. The survey stays fixed, and `against_survey` gives the shift and the phase of each line.
- If nothing is fixed, the shifts only bring the lines to each other. Do not compare such a map with a well or a 3D survey.
- Read each crossing: the shift, the phase, and the correlation before and after. A low correlation means that the crossing is not used.
- `shift_to_subtract` gives one value for each line. If `fit_is_tested` is false, no closed loop of crossings exists. Then the fit cannot show an error.
- If the phase differs by more than 45 degrees, a peak on one line is not the same event as a peak on the other. Check the polarity and the processing of the two lines.

A mis-tie that differs between crossings of the same line is not a constant shift. Different migration velocities or a wrong position can cause it. Report it in `limitations`, and do not remove it by hand.

## Map a horizon from the lines

1. Track the same horizon on each line with `seismic_track_horizon`. Start each new line from the pick at a crossing, corrected with the shift of the tie.
2. Call `seismic_map_lines(horizons=[...], ties=<outputs.ties>)`.
3. Read `left_out_line_check`: the error on each line when that line is left out. This is the best measure of the map between lines.
4. Convert it with `seismic_time_to_depth`, test it with `seismic_closure`, and publish it with `seismic_publish_structure(volume=<the map>, horizons=[<the map>])`.

**What the map cannot show.** Between the lines the map is an interpolation. It holds no fault, and it can miss a closure, a channel or a saddle that no line crosses. When a closure lies between lines, or its spill point does, say so with the distance to the nearest line. Set `confidence` accordingly.

## Deliver

- State the number of lines, their spacing and directions, and the largest mis-tie before and after the shifts.
- State the left-out-line error with each depth or closure.
- If a 3D survey covers part of the lines, state the shift and the phase of each line against it, and the range of the shift along the line.
- The person can open each line in the web app's Viewer. The crossing lines are marked there, and a click opens the other line.

<!-- end of skill: seismic-2d-lines -->
