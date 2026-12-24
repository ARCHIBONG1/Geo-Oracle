---
name: static-visualisation
description: How to show one place in a static model with sm_render. It covers when a figure of your own is necessary, the choice of a layer or a section, one realization or the summary of them all, the chance of one facies, equal colours for two models, the wells on the figure, what the figure cannot prove, and what the person can open in the 3D view. Load before sm_render.
---

# Figures of a static model

Each tool that builds a part of the model draws its own figures. Use those first. `sm_render` is for a place that they do not show.

## 1. When to use it

- The task asks for a certain layer, a section or a well.
- A claim rests on one place, for example a thin zone beside a fault.
- Two models must be compared at the same place.

Do not draw many slices to look for something. Three figures are usually enough for one question.

## 2. The choices

| Argument | What to give |
|---|---|
| `product` | A property, a saturation, facies, the chance of facies, an attribute or bodies in the cells, or the `model_grid` for its zones |
| `slice` | `layer` for a map. `column_i` or `column_j` for a section |
| `number` | The layer or column, from 1. For a section through a well, take its `i` or `j` from the `upscaled_wells` |
| `realization` | Omit it for the mean, or the most frequent facies. Give it to show how rough one model is |
| `facies` | The chance of this facies, from a facies product |
| `lowest`, `highest` | The same two values in each figure that you compare. Without them, two figures can show one colour for two values |
| `wells` | The `upscaled_wells`. The figure draws the wells that cross the slice |

A refusal that says "has no value" gives the numbers of the slices with a value.

## 3. How to read it

- A layer follows the beds. It is not a depth slice, so its depth changes over the map.
- The depth scale of a section is stretched. Do not read a dip or a shape from it.
- The mean of realizations is smoother than the rock. One realization is one possible model: never call it the result.
- What you see in a figure is not a measurement. Take each number from the tool that computed it.
- A figure does not test the model. For that, use `sm_consistency`.

## 4. What to report

Give the figure with its caption: the product, the slice, and "mean" or the number of the realization. Copy its limitations.

The person can open the same product in the 3D view of the Viewer, together with the grid, the faults and the seismic. Tell them so when the shape in space matters.

<!-- end of skill: static-visualisation -->
