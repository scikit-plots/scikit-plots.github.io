# Getting started[#](#getting-started "Link to this heading")

```
import scikitplot.visualkeras as visualkeras

image = visualkeras.layered_view(model)  # a PIL.Image.Image
image.save("model.png")  # or: visualkeras.layered_view(model, to_file="model.png")

```

Every view returns a [`PIL.Image.Image`](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image "(in Pillow (PIL Fork) v13.0.0)"). Display it with
`image.show()`, or in Matplotlib with `plt.imshow(image)` and
`plt.axis("off")`.

Choose the view by what the diagram must show:

* `layered_view`: one box per layer, sized by its output shape; best for
  sequential and convolutional models.
* `graph_view`: neurons and their connections; best for small dense
  networks and branching models.
* `functional_view`: a layered diagram that follows the model’s graph,
  for models with branches, merges and several inputs or outputs.
* `lenet_view`: feature maps as stacked planes, in the style of classic
  CNN figures.
* `show`: one entry point for all of them, chosen by `mode`.

Each view takes an options object (`LayeredOptions`,
`GraphOptions`, `FunctionalOptions`, `LenetOptions`) or a
named `preset` from `LAYERED_PRESETS` and its siblings; keyword
arguments given in the call override both.