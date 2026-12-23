---
name: static-data-qc
description: How to check the products that a 3D static model would be built from. It covers the call to sm_inventory and how to read its stages and conflicts, what to look for in each sidecar (domain, coordinate system, depth datum, units, status, validity, limitations), the checks that the tool does not do, and supplied files that are not products. Load before the first sm_inventory or sm_read_product.
---

# Checking the inputs of a static model

## 1. One inventory for one area

Call `sm_inventory(refs=[...])` with every product reference of the brief. Give them all in one call: the tool compares the products with one another, so a call for each product finds no conflict. Copy each reference exactly as the brief gives it (`@<agent>/products/<file>`).

If the brief covers two areas that do not touch, make one call for each area.

If a reference is refused, the file does not exist or the reference is wrong. Report it with its text. Do not guess another file name. Then call again without it, so that the other products are still checked.

## 2. Read the result

- `stages`: for each stage, `inputs`:
  - `built`: a product of this stage is among the references, and `built` names it;
  - `inputs_present`: each input has at least one product that can supply it;
  - `inputs_missing`: see `missing`. `given_but_not_usable` lists products of the correct kind that cannot supply the stage. The conflicts say why;
  - `waits_for_earlier_stage`: its own inputs are present, but `waits_for` names the stage that must come first.
- `built_by`: the tool that builds the stage.
- `conflicts`: each has a `kind`, a sentence and the products:

| Kind | Meaning | What to do |
|---|---|---|
| `domain` | A surface, closure or fault product is in time, or states no domain | Ask `seismic_interpretation` for the depth version, then `structural_geology` for the surface |
| `crs` | The products state different coordinate systems | Report both names; ask the producers to confirm |
| `crs_unstated` | A surface or well product states no coordinate system | Ask the producer; do not assume that it is the same as the others |
| `wells_without_position` | No product places these wells | Ask `wells_petrophysics` for the `well_header` |
| `position` | A `well_header` has no x and y | Ask `wells_petrophysics`, and name the well |
| `curves`, `empty` | A log product without a curve, or a table without rows | Ask the producer to publish it again |
| `failed_test` | The product failed a test in its own ledger | Report the test; the ceiling applies |
| `status` | The producer did not support the product | Report the status; what rests on it inherits it |
| `provenance` | The product has no provenance id | Do not quote a number from it |
| `not_a_product` | A supplied file, not a published product | See section 4 |

- `products`: what each sidecar states. `usable` is false when the product cannot supply its stage, or when no stage uses its kind.
- `surfaces_given` and `surfaces_named_by_the_zones`: two lists of names for you to compare.

**Read a product only with `sm_read_product`.** It gives the parts of the product in `values`. It names each part that is too long in `not_shown`: read that part alone with `field=<its name>`. Your sandbox holds no product file. It cannot reach the tool server or a download link of `sm_export`. Do not search the sandbox for a product, and do not try network addresses. If `sm_read_product` does not give a fact, the fact is missing: write it in `missing_data`.

## 3. What the tool does not check

The tool reads what the products state. You must look at these yourself with `sm_read_product`, and report what you find:

- **Datums.** Zones are in TVDSS, positive down. A surface can be below another datum, with a z that is negative down. Compare `depth_datum`, `z_tvdss` and `depth_reference`. If a product does not state its datum, write it in `unknowns`.
- **Property curves.** `correlation_logs` lists its curves and units. Say which of them are properties for a model (porosity, saturation, permeability, shale volume), and which are raw logs. A raw log is not a property.
- **Depths of facies.** A `facies_log` can be in core depth. If its `depth_reference` is not the log depth, a depth shift is necessary. Ask `wells_petrophysics` for the `core_depth_shift`.
- **Names.** The same well or surface can have two names. The tool ignores only case, spaces, hyphens, underscores and slashes in the names of wells.
- **Coverage.** The inventory does not measure whether the surfaces cover the wells. `sm_build_framework` does: it names the wells outside the mapped area.
- **Age of a product.** If the brief gives two versions of one product, ask which one stands. The person's own version outranks the other.

## 4. Supplied files

A model is built from products: published ones, by reference, or finished ones that a person supplies as files, by path. A file that states its product kind is a finished product. A raw file states none, and it carries no domain, datum or checks that another specialist has made. If the brief or the person gives a raw file, name the specialist that must publish it first:

- SEG-Y volumes, picks and fault sticks: `seismic_interpretation`;
- LAS logs, deviation surveys, well tops, core and pressure tables: `wells_petrophysics`;
- core descriptions: `sedimentology`.

If the file is a document (a report, a data sheet), read it with `sm_read_document`. What it says about zones, contacts or datums is an observation with the document and the page as its source. It supplies no stage.

An uploaded file is brought in with `sm_import_upload`, with the path exactly as the task gives it.

<!-- end of skill: static-data-qc -->
