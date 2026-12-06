# GraphOptions[#](#graphoptions "Link to this heading")

class scikitplot.visualkeras.GraphOptions(**to\_file=None**, **color\_map=None**, **node\_size=50**, **background\_fill='white'**, **padding=10**, **layer\_spacing=250**, **node\_spacing=10**, **connector\_fill='gray'**, **connector\_width=1**, **ellipsize\_after=10**, **inout\_as\_tensor=True**, **show\_neurons=True**, **styles=None**, **image\_fit='contain'**, **circular\_crop=True**, **layered\_groups=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/externals/_visualkeras/options.py#L204)[#](#scikitplot.visualkeras.GraphOptions "Link to this definition")
:   Typed configuration bundle for `visualkeras.graph_view`.

    The fields correspond directly to the parameters documented on
    `visualkeras.graph_view`. Use this object when you want to preserve a
    consistent graph layout, connector style, node presentation, and image or
    grouping behavior across multiple renders.

    `GraphOptions` works well when topology diagrams should share the same
    spacing, node sizing, connector styling, and image treatment across several
    models. It is especially useful in projects that generate many related
    figures and want a stable visual language.

    Like the other options classes, this object is only a structured container
    for renderer arguments. It uses the same precedence model as the renderer
    itself when combined with presets and explicit keyword overrides.

    Parameters:
    :   * ****to\_file**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****color\_map**** ([**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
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
        * ****styles**** ([**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**type**](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")**,** [**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)
        * ****image\_fit**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****circular\_crop**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****layered\_groups**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]** **|** **None**)

    background\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'white'[#](#scikitplot.visualkeras.GraphOptions.background_fill "Link to this definition")

    circular\_crop: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.GraphOptions.circular_crop "Link to this definition")

    color\_map: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.GraphOptions.color_map "Link to this definition")

    connector\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'gray'[#](#scikitplot.visualkeras.GraphOptions.connector_fill "Link to this definition")

    connector\_width: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 1[#](#scikitplot.visualkeras.GraphOptions.connector_width "Link to this definition")

    ellipsize\_after: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10[#](#scikitplot.visualkeras.GraphOptions.ellipsize_after "Link to this definition")

    image\_fit: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'contain'[#](#scikitplot.visualkeras.GraphOptions.image_fit "Link to this definition")

    inout\_as\_tensor: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.GraphOptions.inout_as_tensor "Link to this definition")

    layer\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 250[#](#scikitplot.visualkeras.GraphOptions.layer_spacing "Link to this definition")

    layered\_groups: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.GraphOptions.layered_groups "Link to this definition")

    node\_size: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 50[#](#scikitplot.visualkeras.GraphOptions.node_size "Link to this definition")

    node\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10[#](#scikitplot.visualkeras.GraphOptions.node_spacing "Link to this definition")

    padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10[#](#scikitplot.visualkeras.GraphOptions.padding "Link to this definition")

    show\_neurons: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.visualkeras.GraphOptions.show_neurons "Link to this definition")

    styles: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.GraphOptions.styles "Link to this definition")

    to\_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.visualkeras.GraphOptions.to_file "Link to this definition")

    to\_kwargs()[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/externals/_visualkeras/options.py#L239)[#](#scikitplot.visualkeras.GraphOptions.to_kwargs "Link to this definition")
    :   Return the options object as a plain keyword-argument mapping.

        Return type:
        :   [**Dict**](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]