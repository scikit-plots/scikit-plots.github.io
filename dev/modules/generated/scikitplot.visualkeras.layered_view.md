# layered\_view[#](#layered-view "Link to this heading")

scikitplot.visualkeras.layered\_view(**model**, **to\_file=None**, **min\_z=20**, **min\_xy=20**, **max\_z=400**, **max\_xy=2000**, **scale\_z=1.5**, **scale\_xy=4**, **type\_ignore=None**, **index\_ignore=None**, **color\_map=None**, **one\_dim\_orientation='z'**, **index\_2D=[]**, **background\_fill='white'**, **draw\_volume=True**, **draw\_reversed=False**, **padding=10**, **text\_callable=None**, **text\_vspacing=4**, **spacing=10**, **draw\_funnel=True**, **shade\_step=10**, **legend=False**, **legend\_text\_spacing\_offset=15**, **font=None**, **font\_color='black'**, **show\_dimension=False**, **sizing\_mode='accurate'**, **dimension\_caps=None**, **relative\_base\_size=20**, **connector\_fill='gray'**, **connector\_width=1**, **image\_fit='fill'**, **image\_axis='z'**, **layered\_groups=None**, **logo\_groups=None**, **logos\_legend=False**, **styles=None**, **\***, **options=None**, **preset=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/externals/_visualkeras/layered.py#L270)[#](#scikitplot.visualkeras.layered_view "Link to this definition")
:   Render a Keras model as a layered architecture diagram.

    This renderer is best suited to sequential or effectively linear models
    where layer order and tensor shape progression are the main story.

    Parameters:
    :   ****model****Any
        :   Keras model instance to visualize.

            Layered view works best when the model can be understood as a left to
            right sequence of transformations. It is usually the clearest choice
            for CNN style architectures and other models where tensor size changes
            are part of the explanation.

        ****to\_file****str, optional
        :   Path to save the rendered image. The image format is inferred from the
            file extension.

            The rendered `PIL.Image` is returned whether or not this value is
            provided. Use this when you want the renderer to both write an image to
            disk and keep the in-memory result for further processing.

        ****min\_z****int, default=20
        :   Minimum rendered depth in pixels for a layer box.

            This lower bound is applied after scaling. It prevents layers with very
            small channel counts from collapsing into thin slivers that are hard to
            see or compare.

        ****min\_xy****int, default=20
        :   Minimum rendered width and height in pixels for a layer box.

            This is especially useful when a model mixes small tensors with much
            larger ones. A reasonable minimum keeps every layer visible without
            letting a few large layers define the entire layout.

        ****max\_z****int, default=400
        :   Maximum rendered depth in pixels for a layer box.

            Use this to keep channel-heavy layers from dominating the visual depth
            of the diagram. It is most useful for deep convolutional stacks where
            late layers would otherwise become excessively thick.

        ****max\_xy****int, default=2000
        :   Maximum rendered width and height in pixels for a layer box.

            This cap protects the layout from becoming impractically large when the
            model contains very large spatial dimensions or long sequences. It acts
            as a safety rail after scaling has been applied.

        ****scale\_z****float, default=1.5
        :   Multiplier applied to the depth dimension before clamping.

            Increase this value when channel depth should read more strongly in the
            diagram. Reduce it when depth cues feel exaggerated or when channel rich
            layers overshadow the rest of the architecture.

        ****scale\_xy****float, default=4
        :   Multiplier applied to the width and height dimensions before clamping.

            This is one of the main controls for the overall apparent size of the
            rendered layers. Lower values usually make crowded diagrams easier to
            fit, while higher values make individual layers easier to inspect.

        ****type\_ignore****list, optional
        :   Sequence of layer classes to exclude from rendering.

            This is the simplest way to hide utility or low-information layers such
            as dropout, padding, or normalization layers without modifying the
            model itself. Every instance of a matching class is skipped.

        ****index\_ignore****list, optional
        :   Sequence of layer indices to exclude from rendering.

            Use this when you want precise control over individual layers rather
            than entire layer types. Indices refer to positions in the model’s
            layer list before rendering-time filtering is applied.

        ****color\_map****dict, optional
        :   Mapping from layer class to style values such as `fill` and
            `outline`.

            This provides broad styling by layer type and is the quickest way to
            create a consistent color language across the diagram. It is best suited
            to coarse styling rules, while `styles` is better for fine-grained
            per-layer overrides.

        ****one\_dim\_orientation****{‘x’, ‘y’, ‘z’}, default=’z’
        :   Axis used when rendering one dimensional layers such as dense or
            flattened outputs.

            Dense and flattened layers do not naturally have both width and height,
            so this setting controls how they are represented visually. Changing it
            can make mixed CNN and MLP models much easier to read.

        ****index\_2D****list, optional
        :   Layer indices that should be forced into flat 2D rendering even when
            `draw_volume` is enabled.

            This is useful when most of the model benefits from 3D boxes but a few
            layers read better as flat blocks. Common cases include classifier heads
            and summary style terminal layers.

        ****background\_fill****Any, default=’white’
        :   Background color for the final image.

            This value accepts any Pillow-compatible color form, including named
            colors and RGBA tuples. Darker backgrounds often pair well with bright
            fills, while neutral backgrounds keep the focus on shape and layout.

        ****draw\_volume****bool, default=True
        :   If `True`, render boxes with 3D depth cues. If `False`, render flat
            2D rectangles.

            The volumetric mode is usually the signature layered-view look. Flat
            mode is simpler and often preferable for documentation, compact figures,
            or models where depth would add noise rather than clarity.

        ****draw\_reversed****bool, default=False
        :   Reverse the 3D viewing direction when `draw_volume` is enabled.

            This changes which faces of a 3D layer box are visible. It can be
            helpful for decoder style networks or for diagrams where the default
            perspective makes the flow feel visually backward.

        ****padding****int, default=10
        :   Outer padding around the full diagram in pixels.

            Increase this when legends, labels, or grouped overlays are too close
            to the image boundary. Padding affects the whole canvas rather than
            spacing between individual layers.

        ****text\_callable****callable, optional
        :   Callable receiving `(layer_index, layer)` and returning
            `(text, above)` to annotate a layer. Built-in helpers are available in
            `visualkeras.options.LAYERED_TEXT_CALLABLES`.

            This is the main hook for custom per-layer text. Use it when you want
            labels such as layer names, tensor shapes, block roles, or any other
            model-specific notes placed above or below each rendered box.

        ****text\_vspacing****int, default=4
        :   Vertical spacing between lines produced by `text_callable`.

            Increase this for multiline labels that feel cramped. Smaller values
            help conserve vertical space when you are already using generous
            padding or wide layer spacing.

        ****spacing****int, default=10
        :   Horizontal spacing between consecutive rendered layers.

            This is the main control for how tightly packed the diagram feels.
            Increasing it can make grouped stages and labels easier to follow, while
            smaller values produce more compact figures.

        ****draw\_funnel****bool, default=True
        :   If `True`, draw tapered transitions between consecutive layers.

            Funnels emphasize size changes between adjacent layers. They can be
            visually helpful in CNN diagrams, but turning them off produces a
            cleaner and more schematic look.

        ****shade\_step****int, default=10
        :   Amount of shading variation used for 3D faces.

            Larger values create stronger contrast between faces and make the depth
            effect more pronounced. Smaller values produce a flatter and more subtle
            appearance.

        ****legend****bool, default=False
        :   If `True`, add a legend describing rendered layer types and colors.

            A legend is useful when the diagram uses custom colors or contains many
            repeated layer classes. For small internal diagrams it may be unnecessary,
            but for external readers it often improves readability.

        ****legend\_text\_spacing\_offset****int, default=15
        :   Extra width reserved for legend labels.

            Increase this when legend text is clipped or when long layer names need
            more room. This setting affects legend layout only.

        ****font****PIL.ImageFont.ImageFont, optional
        :   Font used for legend and annotation text. If omitted, the default PIL
            font is used.

            Use a custom font when you need the figure to match a publication or
            presentation style. The font choice can have a noticeable effect on the
            final layout, especially when legends or custom labels are enabled.

        ****font\_color****Any, default=’black’
        :   Text color used for legends and annotations.

            This should contrast clearly with `background_fill` and any other
            styling applied to the figure. In practice, it is often adjusted together
            with `font` and `legend` settings.

        ****show\_dimension****bool, default=False
        :   If `True` and `legend` is enabled, include output dimensions in the
            legend entries.

            This adds shape information to the legend without requiring custom text
            on every layer. It is useful when you want to preserve a clean diagram
            while still exposing the underlying tensor sizes.

        ****sizing\_mode****{‘accurate’, ‘balanced’, ‘capped’, ‘logarithmic’, ‘relative’}, default=’accurate’
        :   Strategy used to convert tensor dimensions into rendered sizes.

            `accurate` stays closest to the underlying tensor dimensions after
            scaling and clamping. `balanced` reduces extreme differences so the
            whole figure remains readable. `capped` respects `dimension_caps` to
            constrain large dimensions. `logarithmic` compresses very large ranges.
            `relative` scales layers directly from their dimensions using
            `relative_base_size`.

        ****dimension\_caps****dict, optional
        :   Custom caps used by `capped` mode. Supported keys are `channels`,
            `sequence`, and `general`.

            This is useful when a small number of very large layers distort the
            overall layout. By capping specific dimension groups, you can keep the
            diagram readable while still preserving meaningful differences.

        ****relative\_base\_size****int, default=20
        :   Base pixel unit used by `relative` sizing mode.

            In `relative` mode, visual size is driven directly by the actual
            tensor dimensions. This value defines the pixel size associated with a
            dimension of one and therefore controls the overall scale of the figure.

        ****connector\_fill****Any, default=’gray’
        :   Color used for connector and transition elements.

            This should usually complement rather than compete with the layer fills.
            Neutral colors tend to work best when the boxes themselves already carry
            most of the semantic styling.

        ****connector\_width****int, default=1
        :   Line width used for connector and transition elements.

            Increase this for presentation sized figures or when connectors are hard
            to distinguish at your chosen output resolution.

        ****image\_fit****str, default=’fill’
        :   Default fit mode for images injected through `styles`. Individual
            style entries can override this.

            This controls how images are resized within the layer face they occupy.
            Choose a mode based on whether you prefer full coverage, preserved aspect
            ratio, or exact fill behavior.

        ****image\_axis****{‘x’, ‘y’, ‘z’}, default=’z’
        :   Default axis used when rendering per-layer images in 3D mode.

            This matters when images are applied to volumetric boxes. It determines
            which face or orientation should be treated as the primary image plane
            unless a per-layer override is supplied through `styles`.

        ****layered\_groups****sequence of dict, optional
        :   Group definitions used to draw labeled background regions behind sets of
            layers.

            Groups are useful for separating architectural stages such as feature
            extraction, bottlenecks, and classifier heads. They add visual structure
            without changing the rendered layers themselves.

        ****logo\_groups****sequence of dict, optional
        :   Logo placement definitions used to add icons or other overlays to
            selected layers.

            This is mainly intended for annotated presentation graphics and other
            highly styled diagrams. It is less common than `layered_groups` but can
            be useful when you want compact visual markers on specific layers.

        ****logos\_legend****bool or dict, default=False
        :   If truthy, render a legend describing entries supplied through
            `logo_groups`.

            A simple boolean enables the default legend behavior. A mapping allows
            more control over how the legend is rendered when logo overlays are part
            of the figure.

        ****styles****mapping, optional
        :   Fine-grained per-layer style overrides keyed by layer name or layer
            class.

            This is the most flexible styling mechanism in layered mode. Use it for
            per-layer images, detailed text and outline overrides, or any case where
            `color_map` is too coarse. See the layered API reference for supported
            style keys and examples.

        ****options****LayeredOptions or mapping, optional
        :   Configuration bundle applied after `preset` and before explicit keyword
            arguments.

            This is the preferred way to reuse a consistent layered style across
            multiple models. It also keeps larger examples and application code much
            easier to read than passing many keyword arguments inline.

        ****preset****str, optional
        :   Name of a preset from `visualkeras.LAYERED_PRESETS`. Layered mode
            currently provides `default`, `compact`, `flat`, and `presentation`.

            Presets are useful starting points rather than strict modes. They can be
            combined with `options` and explicit overrides when you want the
            convenience of a predefined style without giving up control.

    Returns:
    :   PIL.Image.Image
        :   Rendered layered diagram.

    Parameters:
    :   * ****to\_file**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****min\_z**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****min\_xy**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****max\_z**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****max\_xy**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****scale\_z**** ([**float**](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * ****scale\_xy**** ([**float**](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * ****type\_ignore**** ([**list**](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)"))
        * ****index\_ignore**** ([**list**](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)"))
        * ****color\_map**** ([**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)"))
        * ****one\_dim\_orientation**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****index\_2D**** ([**list**](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)"))
        * ****background\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****draw\_volume**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****draw\_reversed**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****text\_callable**** ([**Callable**](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")**[****[**[**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")**,** **Layer****]****,** [**tuple**](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")**]**)
        * ****text\_vspacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****spacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****draw\_funnel**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****legend**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****font**** (**<module 'PIL.ImageFont' from '/home/circleci/.pyenv/versions/3.12.16/lib/python3.12/site-packages/PIL/ImageFont.py'>**)
        * ****font\_color**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****sizing\_mode**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****dimension\_caps**** ([**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)"))
        * ****relative\_base\_size**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****connector\_fill**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****connector\_width**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****image\_fit**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****image\_axis**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****layered\_groups**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****logo\_groups**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****logos\_legend**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") **|** [**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]**)
        * ****styles**** ([**Mapping**](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****options**** ([**LayeredOptions**](scikitplot.visualkeras.LayeredOptions.html#scikitplot.visualkeras.LayeredOptions "scikitplot.externals._visualkeras.options.LayeredOptions") **|** [**Mapping**](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]** **|** **None**)
        * ****preset**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

    Return type:
    :   <module ‘PIL.Image’ from ‘/home/circleci/.pyenv/versions/3.12.16/lib/python3.12/site-packages/PIL/Image.py’>

    Notes

    Configuration precedence is `preset` followed by `options` followed by
    explicit keyword arguments.

    Full documentation:
    <https://visualkeras.readthedocs.io/en/latest/api/layered.html>

## Gallery examples[#](#gallery-examples "Link to this heading")

![](../../_images/sphx_glr_plot_dl_ann_conv_dense_thumb.png)

[Visualkeras: Spam Classification Conv1D Dense Example](../../auto_examples/visualkeras/plot_dl_ann_conv_dense.html)

Visualkeras: Spam Classification Conv1D Dense Example![](../../_images/sphx_glr_plot_dl_ann_dense_thumb.png)

[visualkeras: Spam Dense example](../../auto_examples/visualkeras/plot_dl_ann_dense.html)

visualkeras: Spam Dense example![](../../_images/sphx_glr_plot_dl_cnn_autoencoder_thumb.png)

[visualkeras: autoencoder example](../../auto_examples/visualkeras/plot_dl_cnn_autoencoder.html)

visualkeras: autoencoder example![](../../_images/sphx_glr_plot_dl_cnn_custom_vgg16_thumb.png)

[visualkeras: custom vgg16 example](../../auto_examples/visualkeras/plot_dl_cnn_custom_vgg16.html)

visualkeras: custom vgg16 example![](../../_images/sphx_glr_plot_dl_cnn_custom_vgg16_show_dimension_thumb.png)

[visualkeras: custom vgg16 show dimension example](../../auto_examples/visualkeras/plot_dl_cnn_custom_vgg16_show_dimension.html)

visualkeras: custom vgg16 show dimension example![](../../_images/sphx_glr_plot_dl_cnn_efficientnetv2_thumb.png)

[visualkeras: EfficientNetV2 example](../../auto_examples/visualkeras/plot_dl_cnn_efficientnetv2.html)

visualkeras: EfficientNetV2 example![](../../_images/sphx_glr_plot_dl_cnn_resnetv2_thumb.png)

[visualkeras: ResNetV2 example](../../auto_examples/visualkeras/plot_dl_cnn_resnetv2.html)

visualkeras: ResNetV2 example![](../../_images/sphx_glr_plot_dl_cnn_vgg_thumb.png)

[visualkeras: custom VGG example](../../auto_examples/visualkeras/plot_dl_cnn_vgg.html)

visualkeras: custom VGG example