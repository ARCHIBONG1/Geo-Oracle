---
name: risk-materiality
description: The four flip tests (play status, maturity, threshold straddle, scenario comparison) and the sensitivity read. Which to use for which conclusion, what the classes mean, and the report and its refusal. Load before ru_flip_play, ru_flip_maturity, ru_straddle, ru_compare_scenarios, ru_sensitivity_read or ru_materiality_report.
---

# Materiality

## Which test for which conclusion

| Conclusion | Test | Inputs | Alternatives |
|---|---|---|---|
| a play's status or capping element | `ru_flip_play` | `element_status_matrix`, the play, the element | the plausible statuses on the play scale (the ones the discriminating evidence could reach) |
| a candidate's maturity | `ru_flip_maturity` | `prospect_definition`, the readiness test the uncertainty feeds | pass, fail, not tested as the alternatives plausibly reach |
| a threshold decision (fault stability at a pressure, a column against a capacity, a closure across realizations) | `ru_straddle` | realization values or a range from a product; the threshold with its source | — |
| alternative fills, contacts or models | `ru_compare_scenarios` | `scenario_set`; the recorded outcome per scenario | — |
| a volume range | `ru_sensitivity_read` | `volume_ranges`; a geological threshold if the decision context has one | — |

Every test takes the entry id it is for, as `ru_merge` wrote it (`U-` and six characters, made from the text of the entry, so the same uncertainty keeps its id when the register is built again). It returns a `test_record` with its provenance id. Pass that record to `ru_materiality_report` as the tool returned it. The report reads the class from the stored test, so a changed class, an unknown provenance id, or a test for an entry that is not in the register is refused.

## Reading the result

- A flip is a change in a categorical conclusion:
  - the play's status or its capping element;
  - the maturity;
  - both sides of a threshold occupied;
  - a different maturity or status between scenarios.
- A range that changes with nothing categorical is contributing. A volume without a geological threshold is contributing at most: there is no commercial threshold in this system.
- If every case lies on the failing side of a threshold, that is not a straddle. It is a settled failure, class `settled_failure`. Report it beside the material entries as decisive. It takes no reduction action on its range, because no narrowing can change it. `ru_reduction_plan` lists it with its open questions, the threshold's source and the basis of the inputs. Those are what to check.
- The flip tools run the owners' rules. The base case they compute is the owner's own result. `ru_flip_maturity` refuses a `prospect_definition` whose recorded tests it cannot rebuild. Report that refusal as a fault of the product, and ask for `pt_readiness` to be run again. Do not give the entry a class from another test in its place.
- In `ru_flip_play`, every critical element at the play's status caps the play (`capping_elements`). The conclusion changes when the status changes, or when an element that did not cap the play before caps it now. When one of several tied elements is raised and the others still cap the play, that is a tie (`tie: true`), not a flip. Give `discoveries` as the play specialist gave them: a list, or `{play: [wells]}`.
- `ru_straddle` needs its threshold and the source of the threshold. For a `volume_ranges` product, `ru_sensitivity_read` reads the whole stored range against the threshold, not only p10, p50 and p90.

## The volume of a static model

- For a pore volume against a geological threshold, give the `model_volumes` product to `ru_straddle` with `field` `pore_m3` or `hydrocarbon_pore_m3`, and the threshold in m3 with its source.
- A `volume_ranges` product can rest on a static model: `volume_basis` says so. `ru_sensitivity_read` reads it in the same way.
- The spread of a model holds its framework, its contact, its variogram and its distributions fixed. If a threshold lies outside the spread, that does not settle the conclusion. Test the contact or the surface as an alternative case before you call the uncertainty immaterial.

## Plausible alternatives

The alternatives are the statuses or outcomes that the discriminating evidence could reach, not every value on the scale. Examples:
- for well containment unknown, "inferred" (an integrity record) and "demonstrated" (a tested well);
- for a validity record untested, "pass" and "fail".

Say in the findings which alternatives were tested and why.

## The report (`ru_materiality_report`)

The report gives every entry's class from its tests. An entry with no test is undetermined. Give its reason in `untested_reasons` (`{entry id: reason}`), and also in the findings. An undetermined entry without a reason fails U4. The tool refuses a material class without a provenance id. The tool draws the register with its materiality classes and one flip diagram of its tests in `result.figures`. Publish them.

## Reporting

Give flip results as `measurements` with the tool's `prov:` id. Give materiality as `claims` of classification inference, supported when computed.

<!-- end of skill: risk-materiality -->
