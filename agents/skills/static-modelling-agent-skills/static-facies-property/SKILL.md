---
name: static-facies-property
description: How to make realizations of the facies and of a property such as porosity or permeability in a static model. It covers when a realization is better than one kriged estimate, facies with a natural order and facies without one, proportions by zone or by layer, a property inside each facies, the number of realizations, the limits of the property, tests M3 and M4, and what the spread of the realizations does and does not show. Load before sm_simulate_facies or sm_simulate.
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
| A property that differs much between facies | `sm_simulate_facies`, then `sm_simulate` inside it |

Look at `by_facies` in `sm_data_analysis`. If the means of the facies are close to each other, simulate the property without facies. If they are far apart, use the facies.

## 2. The facies

1. Run `sm_upscale_wells` with the `facies_log` products.
2. Run `sm_variogram` with curve `facies`. Give a prior range where the tool asks for one.
3. Run `sm_simulate_facies` with that `variogram_set`.

**Order.** Some facies follow each other: channel, crevasse, floodplain. If a product of `sedimentology` shows such an order, give it in `facies_order` with its `order_basis`. Then only neighbours in the list touch in the model. If no product shows an order, omit it: any two facies can then touch. The numbers in a `facies_scheme` are codes. They are not an order.

**Proportions.** `zone` uses one proportion for each facies in the whole zone. Use `by_layer` when `facies_proportions` in `sm_data_analysis` changes steadily with depth in most wells.

**The bodies have a size, not a shape.** The model does not draw channels or lobes. Do not describe a depositional form from it.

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
- **M4:** the realizations have the variogram of the model.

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
