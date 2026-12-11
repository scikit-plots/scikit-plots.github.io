# show[#](#show "Link to this heading")

scikitplot.visualkeras.show(**model**, **\***, **mode='layered'**, **preset=None**, **options=None**, **\*\*overrides**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/externals/_visualkeras/show.py#L64)[#](#scikitplot.visualkeras.show "Link to this definition")
:   Render a model visualization using a selected renderer.

    Parameters:
    :   ****model****
        :   Keras/TensorFlow model instance.

        ****mode****
        :   Which renderer to use. One of: `"layered"`, `"graph"`, `"functional"`, `"lenet"`.

        ****preset****
        :   Optional preset name for the selected renderer.

        ****options****
        :   Options bundle (e.g. [`LayeredOptions`](scikitplot.visualkeras.LayeredOptions.html#scikitplot.visualkeras.LayeredOptions "scikitplot.visualkeras.LayeredOptions"), [`GraphOptions`](scikitplot.visualkeras.GraphOptions.html#scikitplot.visualkeras.GraphOptions "scikitplot.visualkeras.GraphOptions"), [`FunctionalOptions`](scikitplot.visualkeras.FunctionalOptions.html#scikitplot.visualkeras.FunctionalOptions "scikitplot.visualkeras.FunctionalOptions"),
            [`LenetOptions`](scikitplot.visualkeras.LenetOptions.html#scikitplot.visualkeras.LenetOptions "scikitplot.visualkeras.LenetOptions")) or a plain mapping of keyword arguments. These values apply after presets
            and before explicit overrides.

        ****\*\*overrides****
        :   Keyword arguments forwarded directly to the selected renderer.

    Returns:
    :   PIL.Image.Image
        :   Rendered visualization.

    Parameters:
    :   * ****model**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * ****mode**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****preset**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****options**** ([**LayeredOptions**](scikitplot.visualkeras.LayeredOptions.html#scikitplot.visualkeras.LayeredOptions "scikitplot.externals._visualkeras.options.LayeredOptions") **|** [**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]** **|** **None** **|** [**GraphOptions**](scikitplot.visualkeras.GraphOptions.html#scikitplot.visualkeras.GraphOptions "scikitplot.externals._visualkeras.options.GraphOptions") **|** [**FunctionalOptions**](scikitplot.visualkeras.FunctionalOptions.html#scikitplot.visualkeras.FunctionalOptions "scikitplot.externals._visualkeras.options.FunctionalOptions") **|** [**LenetOptions**](scikitplot.visualkeras.LenetOptions.html#scikitplot.visualkeras.LenetOptions "scikitplot.externals._visualkeras.options.LenetOptions"))
        * ****overrides**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

    Return type:
    :   [**Image**](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image "(in Pillow (PIL Fork) v13.0.0)")