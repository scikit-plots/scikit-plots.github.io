# lenet\_view[#](#lenet-view "Link to this heading")

scikitplot.visualkeras.lenet\_view(**model**, **to\_file=None**, **min\_xy=20**, **max\_xy=220**, **scale\_xy=4.0**, **type\_ignore=None**, **index\_ignore=None**, **color\_map=None**, **background\_fill='black'**, **padding=20**, **layer\_spacing=40**, **map\_spacing=4**, **max\_visual\_channels=12**, **connector\_fill='gray'**, **connector\_width=1**, **patch\_fill='#7db7ff'**, **patch\_outline='black'**, **patch\_scale=1.0**, **patch\_alpha\_on\_image=140**, **seed=None**, **draw\_connections=True**, **draw\_patches=True**, **font=None**, **font\_color='white'**, **top\_label\_callable=None**, **bottom\_label\_callable=None**, **top\_label=True**, **bottom\_label=True**, **top\_label\_padding=6**, **bottom\_label\_padding=6**, **styles=None**, **\***, **options=None**, **preset=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/externals/_visualkeras/lenet.py#L904)[#](#scikitplot.visualkeras.lenet_view "Link to this definition")
:   Render a Keras model using a LeNet-style feature-map diagram.

    This renderer emphasizes stacked feature maps and left-to-right progression.
    It is especially useful for CNN-focused figures, publication graphics, and
    teaching material that should resemble classic LeNet-style architecture
    diagrams.

    Parameters:
    :   ****model****Any
        :   Keras model instance to visualize.

            LeNet view works best for sequential or mostly sequential models where
            channel progression and stage-by-stage feature-map flow are the main
            story.

        ****to\_file****str, optional
        :   Path to save the rendered image. The image format is inferred from the
            file extension.

            The rendered `PIL.Image` is returned whether or not this value is
            supplied. Use this when you want to save the figure and keep working
            with the in-memory image.

        ****min\_xy****int, default=20
        :   Minimum rendered width and height for a feature-map face in pixels.

            This prevents small feature maps from becoming visually insignificant in
            diagrams that also contain much larger spatial layers.

        ****max\_xy****int, default=220
        :   Maximum rendered width and height for a feature-map face in pixels.

            Use this to keep very large early feature maps from dominating the
            overall composition.

        ****scale\_xy****float, default=4.0
        :   Multiplier applied to feature-map width and height before clamping.

            This is one of the main controls for the overall apparent scale of the
            stacks in the figure.

        ****type\_ignore****sequence of type, optional
        :   Layer classes to exclude from rendering.

            This is useful for hiding utility layers that add noise to the diagram
            without changing the main architectural story.

        ****index\_ignore****sequence of int, optional
        :   Layer indices to exclude from rendering.

            Use this when you need precise control over individual layers rather
            than excluding every instance of a class.

        ****color\_map****mapping, optional
        :   Mapping from layer class to broad style values such as `fill` and
            `outline`.

            This is the quickest way to define a consistent color language by layer
            type. Use `styles` when you need per-layer overrides.

        ****background\_fill****Any, default=’black’
        :   Background color for the final image.

            Dark backgrounds often work well in LeNet mode because they increase
            contrast with the stacked feature maps and connectors.

        ****padding****int, default=20
        :   Outer padding around the full diagram in pixels.

            Increase this when labels or wide stacks feel too close to the image
            boundary.

        ****layer\_spacing****int, default=40
        :   Horizontal spacing between successive stacks.

            This is the main control for how compact or open the left-to-right flow
            feels.

        ****map\_spacing****int, default=4
        :   Offset between visible feature maps within a stack.

            Larger values emphasize the layered stack effect. Smaller values create
            a tighter and more compact look.

        ****max\_visual\_channels****int, default=12
        :   Maximum number of feature maps to draw for a single layer.

            This keeps high-channel layers readable. Additional channels are still
            represented conceptually, but they are not all drawn individually.

        ****connector\_fill****Any, default=’gray’
        :   Color used for connections between stacks.

            Neutral connector colors are usually best because the stack fills and
            labels already carry most of the semantic styling.

        ****connector\_width****int, default=1
        :   Line width used for connections between stacks.

            Increase this for large exported figures or diagrams intended for
            presentation screens.

        ****patch\_fill****Any, default=’#7db7ff’
        :   Default fill color used for receptive-field or projection patches.

            Patches help explain how one stack maps into the next. Choose a color
            that remains visible against both the stack fill and the background.

        ****patch\_outline****Any, default=’black’
        :   Outline color used for receptive-field or projection patches.

            A clear outline helps patches remain visible even when the fill color is
            partially transparent.

        ****patch\_scale****float, default=1.0
        :   Relative size multiplier applied to connector patches.

            Increase this when patches should read more prominently. Reduce it when
            they distract from the stacks themselves.

        ****patch\_alpha\_on\_image****int, default=140
        :   Alpha value used when a patch is drawn over an embedded face image.

            Lower values let the underlying image remain more visible. Higher values
            make the patch read more strongly.

        ****seed****int, optional
        :   Seed used for deterministic placement of randomized patch elements.

            Set this when you want repeated renders to remain visually consistent.

        ****draw\_connections****bool, default=True
        :   If `True`, draw connections between successive stacks.

            Disable this when you want a cleaner figure that focuses only on the
            stacks and labels.

        ****draw\_patches****bool, default=True
        :   If `True`, draw receptive-field and projection patches where
            applicable.

            Patches are often useful in explanatory figures, but turning them off
            can simplify the diagram considerably.

        ****font****PIL.ImageFont.ImageFont, optional
        :   Font used for top and bottom labels.

            A custom font is useful when the figure needs to match an existing
            document or slide style.

        ****font\_color****Any, default=’white’
        :   Text color used for labels.

            This should contrast clearly with `background_fill` and remain legible
            against the rendered stacks.

        ****top\_label\_callable****callable, optional
        :   Callable receiving `(layer, render_shape)` and returning the label to
            place above a stack.

            This is the main hook for custom top annotations such as tensor sizes or
            stage identifiers.

        ****bottom\_label\_callable****callable, optional
        :   Callable receiving `(layer, render_shape)` and returning the label to
            place below a stack.

            This is often used for layer names or layer types while the top label
            communicates tensor shape.

        ****top\_label****bool, default=True
        :   If `True`, render top labels.

            Disable this when the figure should stay compact or when only one label
            position is needed.

        ****bottom\_label****bool, default=True
        :   If `True`, render bottom labels.

            This is often paired with `top_label` to split different kinds of
            information across two lines of annotation.

        ****top\_label\_padding****int, default=6
        :   Vertical padding between a stack and its top label.

            Increase this when multiline labels or large fonts feel cramped.

        ****bottom\_label\_padding****int, default=6
        :   Vertical padding between a stack and its bottom label.

            Increase this when bottom labels collide with other elements or need
            more breathing room.

        ****styles****mapping, optional
        :   Fine-grained per-layer style overrides keyed by layer name or layer
            class.

            Use this for embedded images, per-layer patch settings, stack spacing
            overrides, and other local adjustments that are too specific for
            `color_map`. Supported keys include `face_image`,
            `face_image_fit`, `face_image_alpha`, and `face_image_inset`.

        ****options****LenetOptions or mapping, optional
        :   Configuration bundle applied after `preset` and before explicit
            keyword arguments.

            Use this when you want to reuse a LeNet-style configuration across
            multiple models or examples.

        ****preset****str, optional
        :   Name of a preset from `visualkeras.LENET_PRESETS`. LeNet mode
            currently provides `default`, `compact`, and `presentation`.

            Presets are intended as convenient starting points rather than fixed
            modes. They can be refined further with `options` and explicit
            overrides.

    Returns:
    :   PIL.Image.Image
        :   Rendered LeNet-style diagram.

    Parameters:
    :   * ****model**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****to\_file**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****min\_xy**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****max\_xy**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****scale\_xy**** ([**float**](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * ****type\_ignore**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**]** **|** **None**)
        * ****index\_ignore**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")**]** **|** **None**)
        * ****color\_map**** ([**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****background\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****layer\_spacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****map\_spacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****max\_visual\_channels**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****connector\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****connector\_width**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****patch\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****patch\_outline**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****patch\_scale**** ([**float**](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * ****patch\_alpha\_on\_image**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****seed**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") **|** **None**)
        * ****draw\_connections**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****draw\_patches**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****font**** ([**ImageFont**](https://pillow.readthedocs.io/en/stable/reference/ImageFont.html#PIL.ImageFont.ImageFont "(in Pillow (PIL Fork) v13.0.0)") **|** **None**)
        * ****font\_color**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****top\_label\_callable**** ([**Callable**](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")**[****[**[**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**,** **RenderShape****]****,** [**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None****]** **|** **None**)
        * ****bottom\_label\_callable**** ([**Callable**](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")**[****[**[**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**,** **RenderShape****]****,** [**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None****]** **|** **None**)
        * ****top\_label**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****bottom\_label**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****top\_label\_padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****bottom\_label\_padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****styles**** ([**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****options**** ([**LenetOptions**](scikitplot.visualkeras.LenetOptions.html#scikitplot.visualkeras.LenetOptions "scikitplot.externals._visualkeras.options.LenetOptions") **|** [**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]** **|** **None**)
        * ****preset**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

    Return type:
    :   [**Image**](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image "(in Pillow (PIL Fork) v13.0.0)")

    Notes

    Configuration precedence is `preset` followed by `options` followed by
    explicit keyword arguments.

    Full documentation:
    <https://visualkeras.readthedocs.io/en/latest/api/lenet_style.html>