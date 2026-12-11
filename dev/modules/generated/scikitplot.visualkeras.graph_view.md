# graph\_view[#](#graph-view "Link to this heading")

scikitplot.visualkeras.graph\_view(**model**, **to\_file=None**, **color\_map=None**, **node\_size=50**, **background\_fill='white'**, **padding=10**, **layer\_spacing=250**, **node\_spacing=10**, **connector\_fill='gray'**, **connector\_width=1**, **ellipsize\_after=10**, **inout\_as\_tensor=True**, **show\_neurons=True**, **styles=None**, **image\_fit='contain'**, **circular\_crop=True**, **layered\_groups=None**, **\***, **options=None**, **preset=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/externals/_visualkeras/graph.py#L63)[#](#scikitplot.visualkeras.graph_view "Link to this definition")
:   Render a Keras model as a graph-style architecture diagram.

    This renderer emphasizes connectivity rather than tensor volume. It is a
    good fit for models with branching, merges, skip connections, or other
    topologies where the main question is how layers connect rather than how
    tensor shapes evolve from left to right.

    Parameters:
    :   ****model****Any
        :   Keras model instance to visualize.

            Graph view works across sequential, functional, and many subclassed
            models. It is usually the clearest choice when the architecture has
            multiple paths or when you need a compact topology-first diagram.

        ****to\_file****str, optional
        :   Path to save the rendered image. The image format is inferred from the
            file extension.

            The rendered `PIL.Image` is returned whether or not this value is
            supplied. Use this when you want to save the figure and continue
            working with the in-memory image in the same call.

        ****color\_map****dict, optional
        :   Mapping from layer class to broad style values such as `fill` and
            `outline`.

            This is the simplest way to assign consistent colors by layer type. It
            works well for high-level styling rules, while `styles` is better
            when you need per-layer overrides or image-based customization.

        ****node\_size****int, default=50
        :   Default node diameter or box size in pixels.

            Increase this for presentation-sized figures or when layer labels need
            more room. Smaller values produce denser diagrams and are often useful
            for large networks.

        ****background\_fill****Any, default=’white’
        :   Background color for the final image.

            This accepts any Pillow-compatible color value. Choose a background
            that keeps nodes, connectors, and annotation text easy to distinguish.

        ****padding****int, default=10
        :   Outer padding around the full diagram in pixels.

            This affects the margin between the rendered graph and the image edges.
            Increase it when group boxes, larger nodes, or custom overlays feel too
            close to the boundary.

        ****layer\_spacing****int, default=250
        :   Horizontal spacing between layer columns.

            This is the main control for how spread out the graph feels from input
            to output. Larger values improve readability in complex graphs, while
            smaller values keep the figure compact.

        ****node\_spacing****int, default=10
        :   Vertical spacing between nodes within the same column.

            Use this to separate dense stacks of nodes or to compress layers when a
            model has many nodes per rank. It works together with `node_size` to
            define the overall vertical density of the diagram.

        ****connector\_fill****Any, default=’gray’
        :   Color used for connector lines between nodes.

            Neutral connector colors are usually easier to read because the nodes
            themselves already carry most of the semantic styling.

        ****connector\_width****int, default=1
        :   Line width used for connectors.

            Thicker connectors can improve readability in exported figures or when
            the graph contains long cross-column edges.

        ****ellipsize\_after****int, default=10
        :   Maximum number of neuron markers to draw before collapsing the remainder
            into ellipsis markers.

            This keeps large dense layers from dominating the diagram. Lower values
            trade detail for compactness, while higher values preserve more of the
            true node count at the cost of visual density.

        ****inout\_as\_tensor****bool, default=True
        :   If `True`, represent each input or output tensor as a single node. If
            `False`, flatten tensor shapes into scalar-like node counts when
            possible.

            Tensor mode is usually better for topology diagrams. Expanded mode is
            more literal, but it can grow quickly for layers with larger shapes.

        ****show\_neurons****bool, default=True
        :   If `True`, draw individual neuron markers for supported layers. If
            `False`, represent each layer as a single node or box.

            Turning this off produces a more abstract graph and is often helpful
            for large models or diagrams intended for documentation rather than
            low-level inspection.

        ****styles****mapping, optional
        :   Fine-grained style overrides keyed by layer name or layer class.

            Use this when `color_map` is too coarse. Graph styles can override
            values such as `fill`, `outline`, `node_size`, `connector_fill`,
            `connector_width`, `box_scale`, embedded images, and related node
            presentation details.

        ****image\_fit****{‘contain’, ‘cover’, ‘fill’, ‘match\_aspect’}, default=’contain’
        :   Default fit mode for images attached through `styles`.

            This controls how per-layer images are resized inside graph nodes. Use
            `contain` when preserving the full image is important and `cover`
            when full node coverage is more important than edge cropping.

        ****circular\_crop****bool, default=True
        :   If `True`, crop node images to a circle where supported.

            Circular crops often produce cleaner node icons in graph view. Disable
            this when you need the full rectangular image or when square logos read
            better in your figure.

        ****layered\_groups****sequence of dict, optional
        :   Group definitions used to draw labeled background regions behind sets of
            nodes.

            Groups are useful for highlighting architectural stages or conceptual
            blocks such as encoder, bottleneck, and decoder sections. They provide
            structure without altering the graph layout itself.

        ****options****GraphOptions or mapping, optional
        :   Configuration bundle applied after `preset` and before explicit
            keyword arguments.

            Use this when you want to reuse a graph style across multiple models or
            keep application code more readable than a long keyword-argument call.

        ****preset****str, optional
        :   Name of a preset from `visualkeras.GRAPH_PRESETS`. Graph mode
            currently provides `default`, `compact`, and `presentation`.

            Presets are intended as starting points. They can be combined with
            `options` and explicit overrides when you want a curated base style
            without giving up control.

    Returns:
    :   PIL.Image.Image
        :   Rendered graph diagram.

    Parameters:
    :   * ****to\_file**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****color\_map**** ([**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)"))
        * ****node\_size**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****background\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****layer\_spacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****node\_spacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****connector\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****connector\_width**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****ellipsize\_after**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****inout\_as\_tensor**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****show\_neurons**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****styles**** ([**Mapping**](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****image\_fit**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****circular\_crop**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****layered\_groups**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****options**** ([**GraphOptions**](scikitplot.visualkeras.GraphOptions.html#scikitplot.visualkeras.GraphOptions "scikitplot.externals._visualkeras.options.GraphOptions") **|** [**Mapping**](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]** **|** **None**)
        * ****preset**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

    Return type:
    :   <module ‘PIL.Image’ from ‘/home/circleci/.pyenv/versions/3.12.16/lib/python3.12/site-packages/PIL/Image.py’>

    Notes

    Configuration precedence is `preset` followed by `options` followed by
    explicit keyword arguments.

    Full documentation:
    <https://visualkeras.readthedocs.io/en/latest/api/graph.html>

## Gallery examples[#](#gallery-examples "Link to this heading")

![](../../_images/sphx_glr_plot_dl_ann_dense_thumb.png)

[visualkeras: Spam Dense example](../../auto_examples/visualkeras/plot_dl_ann_dense.html)

visualkeras: Spam Dense example