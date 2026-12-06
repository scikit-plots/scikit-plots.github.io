# scikitplot.visualkeras[#](#module-scikitplot.visualkeras "Link to this heading")

Architecture diagrams of Keras models.

[`scikitplot.visualkeras`](#module-scikitplot.visualkeras "scikitplot.visualkeras") draws a Keras model as a diagram and returns
it as a [`PIL.Image.Image`](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image "(in Pillow (PIL Fork) v13.0.0)"):

* [`layered_view`](../modules/generated/scikitplot.visualkeras.layered_view.html#scikitplot.visualkeras.layered_view "scikitplot.visualkeras.layered_view"): one box per layer, sized by its output shape;
* [`graph_view`](../modules/generated/scikitplot.visualkeras.graph_view.html#scikitplot.visualkeras.graph_view "scikitplot.visualkeras.graph_view"): neurons and connections, for small dense networks;
* [`functional_view`](../modules/generated/scikitplot.visualkeras.functional_view.html#scikitplot.visualkeras.functional_view "scikitplot.visualkeras.functional_view"): a graph-aware layered diagram for branching models;
* [`lenet_view`](../modules/generated/scikitplot.visualkeras.lenet_view.html#scikitplot.visualkeras.lenet_view "scikitplot.visualkeras.lenet_view"): feature maps drawn as stacked planes;
* [`show`](../modules/generated/scikitplot.visualkeras.show.html#scikitplot.visualkeras.show "scikitplot.visualkeras.show"): one entry point for every view, by `mode`.

Each view takes an options object ([`LayeredOptions`](../modules/generated/scikitplot.visualkeras.LayeredOptions.html#scikitplot.visualkeras.LayeredOptions "scikitplot.visualkeras.LayeredOptions"),
[`GraphOptions`](../modules/generated/scikitplot.visualkeras.GraphOptions.html#scikitplot.visualkeras.GraphOptions "scikitplot.visualkeras.GraphOptions"), [`FunctionalOptions`](../modules/generated/scikitplot.visualkeras.FunctionalOptions.html#scikitplot.visualkeras.FunctionalOptions "scikitplot.visualkeras.FunctionalOptions"), [`LenetOptions`](../modules/generated/scikitplot.visualkeras.LenetOptions.html#scikitplot.visualkeras.LenetOptions "scikitplot.visualkeras.LenetOptions")) or
a named preset, and `to_file` saves the image. [`SpacingDummyLayer`](../modules/generated/scikitplot.visualkeras.SpacingDummyLayer.html#scikitplot.visualkeras.SpacingDummyLayer "scikitplot.visualkeras.SpacingDummyLayer")
adds a visual gap between layers.

Notes

****User notes.**** Pillow, NumPy and aggdraw are required; a Keras model needs
Keras or TensorFlow. Display the returned image with `image.show()`, or in
Matplotlib with `plt.imshow(image)`.

****Developer notes.**** The drawing code is upstream visualkeras, vendored
unchanged apart from package-relative imports, `from __future__ import
annotations`, the repository’s text rules and the patches under
`tools/submodules/patches/visualkeras/` (one per upstream file, or a
folder of numbered parts for a large one). Refresh it with `make
visualkeras` in `tools/`; `scikitplot/externals/_visualkeras/
vendor.lock.json` records the commit. This module only re-exports it.

****User guide.**** See the [Keras architecture visualization](../user_guide/visualkeras/index.html#visualkeras-index) section for further details.

## Views[#](#views "Link to this heading")

|  |  |
| --- | --- |
| [`layered_view`](../modules/generated/scikitplot.visualkeras.layered_view.html#scikitplot.visualkeras.layered_view "scikitplot.visualkeras.layered_view") | Render a Keras model as a layered architecture diagram. |
| [`graph_view`](../modules/generated/scikitplot.visualkeras.graph_view.html#scikitplot.visualkeras.graph_view "scikitplot.visualkeras.graph_view") | Render a Keras model as a graph-style architecture diagram. |
| [`functional_view`](../modules/generated/scikitplot.visualkeras.functional_view.html#scikitplot.visualkeras.functional_view "scikitplot.visualkeras.functional_view") | Render a functional model using a graph-aware layered layout. |
| [`lenet_view`](../modules/generated/scikitplot.visualkeras.lenet_view.html#scikitplot.visualkeras.lenet_view "scikitplot.visualkeras.lenet_view") | Render a Keras model using a LeNet-style feature-map diagram. |
| [`show`](../modules/generated/scikitplot.visualkeras.show.html#scikitplot.visualkeras.show "scikitplot.visualkeras.show") | Render a model visualization using a selected renderer. |

## Options[#](#options "Link to this heading")

|  |  |
| --- | --- |
| [`LayeredOptions`](../modules/generated/scikitplot.visualkeras.LayeredOptions.html#scikitplot.visualkeras.LayeredOptions "scikitplot.visualkeras.LayeredOptions") | Typed configuration bundle for `visualkeras.layered_view`. |
| [`GraphOptions`](../modules/generated/scikitplot.visualkeras.GraphOptions.html#scikitplot.visualkeras.GraphOptions "scikitplot.visualkeras.GraphOptions") | Typed configuration bundle for `visualkeras.graph_view`. |
| [`FunctionalOptions`](../modules/generated/scikitplot.visualkeras.FunctionalOptions.html#scikitplot.visualkeras.FunctionalOptions "scikitplot.visualkeras.FunctionalOptions") | Typed configuration bundle for `visualkeras.functional_view`. |
| [`LenetOptions`](../modules/generated/scikitplot.visualkeras.LenetOptions.html#scikitplot.visualkeras.LenetOptions "scikitplot.visualkeras.LenetOptions") | Typed configuration bundle for `visualkeras.lenet_view`. |

## Presets[#](#presets "Link to this heading")

|  |  |
| --- | --- |
| [`LAYERED_PRESETS`](../modules/generated/scikitplot.visualkeras.LAYERED_PRESETS.html#scikitplot.visualkeras.LAYERED_PRESETS "scikitplot.visualkeras.LAYERED_PRESETS") |  |
| [`GRAPH_PRESETS`](../modules/generated/scikitplot.visualkeras.GRAPH_PRESETS.html#scikitplot.visualkeras.GRAPH_PRESETS "scikitplot.visualkeras.GRAPH_PRESETS") |  |
| [`FUNCTIONAL_PRESETS`](../modules/generated/scikitplot.visualkeras.FUNCTIONAL_PRESETS.html#scikitplot.visualkeras.FUNCTIONAL_PRESETS "scikitplot.visualkeras.FUNCTIONAL_PRESETS") |  |
| [`LENET_PRESETS`](../modules/generated/scikitplot.visualkeras.LENET_PRESETS.html#scikitplot.visualkeras.LENET_PRESETS "scikitplot.visualkeras.LENET_PRESETS") |  |
| [`LAYERED_TEXT_CALLABLES`](../modules/generated/scikitplot.visualkeras.LAYERED_TEXT_CALLABLES.html#scikitplot.visualkeras.LAYERED_TEXT_CALLABLES "scikitplot.visualkeras.LAYERED_TEXT_CALLABLES") |  |

## Visualization Helper[#](#visualization-helper "Link to this heading")

|  |  |
| --- | --- |
| [`SpacingDummyLayer`](../modules/generated/scikitplot.visualkeras.SpacingDummyLayer.html#scikitplot.visualkeras.SpacingDummyLayer "scikitplot.visualkeras.SpacingDummyLayer") | Placeholder layer used only to create visual gaps in a diagram. |