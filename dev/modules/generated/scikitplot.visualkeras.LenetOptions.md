# LenetOptions[#](#lenetoptions "Link to this heading")

class scikitplot.visualkeras.LenetOptions(**to\_file=None**, **min\_xy=20**, **max\_xy=220**, **scale\_xy=4.0**, **type\_ignore=None**, **index\_ignore=None**, **color\_map=None**, **background\_fill='black'**, **padding=20**, **layer\_spacing=40**, **map\_spacing=4**, **max\_visual\_channels=12**, **connector\_fill='gray'**, **connector\_width=1**, **patch\_fill='#7db7ff'**, **patch\_outline='black'**, **patch\_scale=1.0**, **patch\_alpha\_on\_image=140**, **seed=None**, **draw\_connections=True**, **draw\_patches=True**, **font=None**, **font\_color='white'**, **top\_label\_padding=6**, **bottom\_label\_padding=6**, **top\_label=True**, **bottom\_label=True**, **styles=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/externals/_visualkeras/options.py#L312)[#](#scikitplot.visualkeras.LenetOptions "Link to this definition")
:   Typed configuration bundle for `visualkeras.lenet_view`.

    The fields correspond directly to the parameters documented on
    `visualkeras.lenet_view`. Use this object when you want to preserve a
    consistent LeNet-style layout, connector behavior, patch styling, label
    spacing, and per-layer overrides across multiple renders.

    `LenetOptions` is most helpful when publication-oriented LeNet-style
    figures should share the same stack spacing, label treatment, patch
    appearance, and embedded-image behavior across several examples.

    As with the other options classes, this dataclass does not change renderer
    semantics. It provides a clearer, reusable way to package a LeNet-style
    configuration before passing it to `lenet_view` or `show`.

    Parameters:
    :   * ****to\_file**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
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
        * ****font**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****font\_color**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****top\_label\_padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****bottom\_label\_padding**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****top\_label**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****bottom\_label**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****styles**** ([**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)

    background\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'black'[#](#scikitplot.visualkeras.LenetOptions.background_fill "Link to this definition")

    bottom\_label: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.LenetOptions.bottom_label "Link to this definition")

    bottom\_label\_padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 6[#](#scikitplot.visualkeras.LenetOptions.bottom_label_padding "Link to this definition")

    color\_map: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.color_map "Link to this definition")

    connector\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'gray'[#](#scikitplot.visualkeras.LenetOptions.connector_fill "Link to this definition")

    connector\_width: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 1[#](#scikitplot.visualkeras.LenetOptions.connector_width "Link to this definition")

    draw\_connections: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.LenetOptions.draw_connections "Link to this definition")

    draw\_patches: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.LenetOptions.draw_patches "Link to this definition")

    font: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.font "Link to this definition")

    font\_color: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'white'[#](#scikitplot.visualkeras.LenetOptions.font_color "Link to this definition")

    index\_ignore: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.index_ignore "Link to this definition")

    layer\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 40[#](#scikitplot.visualkeras.LenetOptions.layer_spacing "Link to this definition")

    map\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 4[#](#scikitplot.visualkeras.LenetOptions.map_spacing "Link to this definition")

    max\_visual\_channels: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 12[#](#scikitplot.visualkeras.LenetOptions.max_visual_channels "Link to this definition")

    max\_xy: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 220[#](#scikitplot.visualkeras.LenetOptions.max_xy "Link to this definition")

    min\_xy: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20[#](#scikitplot.visualkeras.LenetOptions.min_xy "Link to this definition")

    padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20[#](#scikitplot.visualkeras.LenetOptions.padding "Link to this definition")

    patch\_alpha\_on\_image: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 140[#](#scikitplot.visualkeras.LenetOptions.patch_alpha_on_image "Link to this definition")

    patch\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = '#7db7ff'[#](#scikitplot.visualkeras.LenetOptions.patch_fill "Link to this definition")

    patch\_outline: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'black'[#](#scikitplot.visualkeras.LenetOptions.patch_outline "Link to this definition")

    patch\_scale: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") = 1.0[#](#scikitplot.visualkeras.LenetOptions.patch_scale "Link to this definition")

    scale\_xy: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") = 4.0[#](#scikitplot.visualkeras.LenetOptions.scale_xy "Link to this definition")

    seed: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.seed "Link to this definition")

    styles: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.styles "Link to this definition")

    to\_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.to_file "Link to this definition")

    to\_kwargs()[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/externals/_visualkeras/options.py#L358)[#](#scikitplot.visualkeras.LenetOptions.to_kwargs "Link to this definition")
    :   Return the options object as a plain keyword-argument mapping.

        Return type:
        :   [**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    top\_label: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.LenetOptions.top_label "Link to this definition")

    top\_label\_padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 6[#](#scikitplot.visualkeras.LenetOptions.top_label_padding "Link to this definition")

    type\_ignore: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.LenetOptions.type_ignore "Link to this definition")