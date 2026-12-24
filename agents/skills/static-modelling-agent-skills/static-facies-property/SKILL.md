---
name: static-facies-property
description: How to make realizations of the facies and of a property such as porosity or permeability in a static model. It covers when a realization is better than one kriged estimate, facies with a natural order and facies without one, channels and lobes of given sizes, proportions by zone or by layer, a property inside each facies, the number of realizations, the limits of the property, tests M3 and M4, and what the spread of the realizations does and does not show. It also covers the chance of each facies, seismic bodies in the grid and facies that follow a seismic attribute. Load before sm_simulate_facies, sm_facies_probability, sm_bodies_to_cells, sm_simulate_bodies or sm_simulate.
---

# Realizations of facies and properties

A realization is one possible model. It honours the wells, their distribution and the variogram, and it is as rough as the rock. A set of realizations shows how much the part between the wells can vary. No single one is the best model.

Load `static-geostatistics` first: the same rules for data, ranges and priors apply here.

## 1. Which tool

| Question | Tool |
|---|---|
| The most likely value in each cell, or a map of the mean | `sm_property_model` |
| The spread of a mean, connected rock, or the high and low values | `sm_simulate` |
| Which rock is where between the wells | `sm_simulate_facies` |
| How sure the facies is at each place, or one map of the most likely facies | `sm_facies_probability` |
| Facies that a seismic volume shows as bodies | `sm_bodies_to_cells`, then `sm_simulate_facies` with `bodies` |
| The same, when a product gives the shape, sizes and direction of the bodies | `sm_simulate_bodies` |
| A property that differs much between facies | One of the two facies tools, then `sm_simulate` inside it |

Look at `by_facies` in `sm_data_analysis`. If the means of the facies are close to each other, simulate the property without facies. If they are far apart, use the facies.

## 2. The facies

1. Run `sm_upscale_wells` with the `facies_log` products.
2. Run `sm_variogram` with curve `facies`. Give a prior range where the tool asks for one.
3. Run `sm_simulate_facies` with that `variogram_set`.

**Order.** Some facies follow each other: channel, crevasse, floodplain. If a product of `sedimentology` shows such an order, give it in `facies_order` with its `order_basis`. Then only neighbours in the list touch in the model. If no product shows an order, omit it: any two facies can then touch. The numbers in a `facies_scheme` are codes. They are not an order.

**Proportions.** `zone` uses one proportion for each facies in the whole zone. Use `by_layer` when `facies_proportions` in `sm_data_analysis` changes steadily with depth in most wells.

**These bodies have a size, not a shape.** `sm_simulate_facies` does not draw channels or lobes. Do not describe a depositional form from it.

### The chance of each facies

`sm_facies_probability` takes the `variogram_set` of curve `facies`. It gives the chance of each facies in each cell, without random numbers.
- Use it to show where the wells say something on the facies and where they do not. `below_0.6_percent_of_the_volume` is the part where no facies is clearly the most likely.
- **The most likely facies is not a model of the rock.** It shows too little of the rare facies. Compare `mean_chance` with `part_where_it_is_the_most_likely`. Never take a volume, a net part or connected rock from it: use the realizations.
- M5 estimates each well without its own facies. It rarely shows a range that is too short, so a pass does not prove the range. If the limitations say that the other wells tell no more than the proportions, say that the map between the wells holds little information.

### Facies that follow the seismic

Use the seismic once: the attribute or the bodies, not both.
- **An attribute.** Give the `cell_attribute` as `secondary` to `sm_variogram` with curve `facies`. The rules of `static-geostatistics`, section 4, apply. Use `proportions` `zone`.
- **Bodies.** Run `sm_bodies_to_cells` on a `body_set` in depth. Then give `bodies`, `body_facies` and `body_basis` to `sm_simulate_facies`. The basis is a product that says which facies the bodies are: the shape on the seismic does not say it. If no product says it, ask `sedimentology` or `seismic_interpretation`.
- The bodies are the same in every realization, so the spread does not hold their error. Say so.
- `BODIES_AGAINST_WELLS` means that the wells in the bodies hold another facies. Report it. Do not change the name of the facies to make it agree.

### Channels and lobes

`sm_simulate_bodies` places whole channels and lobes. It needs `upscaled_wells` with facies, and no variogram.

1. Look for the sizes in the products: a `depositional_model` or a `body_set`, or a table that the person gave. If no product gives the shape, the sizes and the direction, ask for them in `missing_data` and use `sm_simulate_facies`. Never use a typical size of your own.
2. Give one entry in `bodies` for each facies that is a body. Put first the body that cuts the others. Give each size as [lowest, most frequent, highest], and the product in `basis`.
3. Leave exactly one facies out: it is the rock around the bodies. If more are left, give them as bodies too, or ask for a facies log that groups them.

- A `channel` crosses the whole zone. A `lobe` ends inside it and needs `length_m`.
- `azimuth_deg` is the direction of the length. Give `azimuth_spread_deg` when the product gives a range of directions.
- Each well cell keeps its facies. If the tool says that no body fits a well, the sizes, the direction or the order do not agree with that well. Compare them with their basis. Do not change a size only to make the tool run.
- If the tool says that the grid cannot show the bodies, the cells are too large. Build a grid with smaller cells, or use `sm_simulate_facies`.
- Report the sizes as given by their basis, not as a result. The bodies go through the faults and are not the bodies that a seismic volume shows: for those, use `sm_bodies_to_cells`.

## 3. The property

1. Run `sm_variogram` with `for_simulation` true. Add `by_facies` true to use the facies.
2. Run `sm_simulate` with that `variogram_set`, and with the `facies_realizations` in `facies` if you used `by_facies`.

- `by_facies` needs enough cells of each facies. If the tool finds too few pairs, give a prior for the zone.
- `lowest` and `highest`: without them, no cell goes beyond the values of the wells. Give them only when a product states the limits of the rock, and name the product.
- `realizations`: 20 show the middle of the spread. The 10 % and 90 % values need 100 or more. Use the same number for the facies and the property.
- The tool refuses a call that is too large, and says what to change. Do not split one set into several calls with different seeds to pass the limit.

A saturation is refused, as in `sm_variogram`: it depends on the height above the contact, and `sm_saturation` computes it.

## 4. Tests M3 and M4

- **M3:** the realizations have the distribution, or the proportions, of the wells.
- **M4:** the realizations have the variogram of the model. For channels and lobes, two cells differ in facies as often as in the model.

The tool compares the average of the realizations with fields drawn from the model. The limits allow for chance. The tests are lenient: a pass does not prove that the variogram is right.

A failure means that the wells do not agree with the model. Read `largest_difference`. Look for a trend, for mixed facies, or for a prior range that is wrong. Change one thing, for a reason that a product gives. If it fails again, report the failure.

## 5. What to report

- Give the number of realizations with every spread, and the result of M3 and M4.
- `mean_of_the_zone` gives the lowest and highest mean and the 10, 50 and 90 % points. Write "10 % of the realizations are below", not P10 or P90 alone: two conventions exist.
- The spread is that of the model. The variogram, the proportions and the framework stay fixed, so the full uncertainty is larger. Say so each time. Do not give the spread as the uncertainty of the reservoir.
- A mean of a zone is not a pore volume and not a resource. For a volume, load `static-saturation-volumes`.
- A claim takes the `status` of its product, and never a higher one.
- `sm_export_petrel` writes the first five realizations. The person must import the grid first.

<!-- end of skill: static-facies-property -->
