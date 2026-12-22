---
name: petro-nmr-image
description: DLIS array logs. It covers choosing a DLIS frame, NMR porosity volumes and permeability (SDR, Timur-Coates), borehole images, candidate beds, fractures and breakouts, orientation, and the confirmation by a person. Load before petro_nmr, petro_image or petro_confirm_picks.
---

# NMR and borehole images

## Load a DLIS file

A DLIS file holds one or more frames. Each frame has its own depth step and channels.
1. Call `petro_load_well(path=<file>.dlis)`. If the file has several frames, the tool refuses and lists them with their channels.
2. Call it again with `frame=<name>`. Load each frame that you need.
3. Keep both outputs. `outputs.well` holds the curves with one value at each depth. `outputs.arrays` holds the T2 distributions and images.
4. Read the file's remarks and parameters in the reply. They can state the mud type, the depth reference, the cutoffs and the tool's orientation.

## NMR: `petro_nmr`

**Which input:**
- With a T2 distribution, give `arrays`. The tool calculates total and effective porosity, clay-bound water, capillary-bound water and free fluid.
- Without a distribution, give `curves` with the log's own volumes. The cutoff is then the logging company's cutoff. Find it in the file's parameters and state it.

**The cutoff.** The defaults are 33 ms in sandstone and 92 ms in carbonate. They are assumptions. Rock with iron-rich clay, fine grains or vugs can need a very different value. If core NMR or a report gives a value, use `t2_cutoff_ms` and `cutoff_source`. If not, report `free_fluid_median_if_cutoff_changes` with the result.

**Permeability:**
- SDR uses the log-mean T2. Hydrocarbon changes T2, so do not rely on SDR in a gas or light-oil zone.
- Timur-Coates uses the ratio of free fluid to bound water. It depends on the cutoff.
- With core permeability, give `core`. Report the factor, the scatter and the number of plugs.
- Without core, the result is an estimate (`proposed`), never `supported`.
- Neither equation includes fractures or connected vugs.

**Checks.** Compare NMR total porosity with density porosity. NMR reads lower in gas, because gas has few hydrogen atoms. It also reads lower when the T2 is too short for the tool. Compare the two permeabilities with each other, and with tests where they exist.

## Images: `petro_image`

1. Start with `method="display"` and look at what the image covers. One figure shows at most 12 m.
2. Use `method="planes"` for candidate beds and fractures. Use `method="breakouts"` for candidate breakouts. `breakouts` needs `mud`: take it from the file's remarks or a report. Synthetic-based mud is `oil`.
3. Show the figure to the person. Ask which ids are real and what each one is.
4. Call `petro_confirm_picks` with those ids and the person's own words.

**Candidates are not results.** Do not count them as fractures. Do not calculate a fracture density or a mean dip from them. Do not pass them to another specialist. If no person can answer in this task, return the figure and the number of candidates, put the confirmation in `next_actions`, and set `scientific_status: partially_completed`.

**What the software can say.** It can say that a plane crosses the hole, its dip against the hole, and that the plane is a boundary, a thin conductive line or a thin resistive line. It cannot say that a plane is a fracture, that a fracture is open, or that a fracture is natural. In water-based mud a conductive line can be an open fracture or a clay-filled one. In oil-based mud an open fracture can read resistive, as a cemented one does.

**No candidate is not evidence of absence.** A plane near parallel to the hole, a plane weaker than the noise and a part of the wall between the pads all stay unseen.

## Orientation

The azimuths of an image start at a point on the tool. To give a compass direction, you need the tool's own orientation.
- Set `azimuth_reference` to `north` or `highside` only if the file or a report states it. Quote that source in `reference_source`.
- If the well has a curve for the azimuth of the reference pad or the relative bearing, give it as `orientation_curve`.
- `north` is accepted only in a hole within 5 degrees of vertical. In an inclined hole use `highside` with a trajectory.
- **If the orientation is unknown**, give no strike, dip azimuth or stress direction. Say that the image is not oriented, and name the missing inclinometry log in `missing_data`. Do not take a direction from a regional trend and assign it to the image.

## Breakouts and stress

Breakouts are two broad zones on opposite sides of the hole. They point along the least horizontal stress in a near-vertical hole. The greatest horizontal stress is at right angles to them.
- The result carries a World Stress Map rank from A to E. Report it with the direction. Ranks D and E do not support a stress direction on their own.
- Keyseats, washouts and tool drag can look like breakouts. Compare with the caliper.
- A hole without breakouts does not show that the stress is low.

## Reporting

Give the frame, channel, interval, hole diameter and its source, the azimuth reference, and the provenance id. Say who confirmed the picks. State whether each dip is true, or measured against the hole.

<!-- end of skill: petro-nmr-image -->
