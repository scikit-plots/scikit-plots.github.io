# Python API[#](#python-api "Link to this heading")

The stable surface is what [`scikitplot.visualkeras`](../../apis/scikitplot.visualkeras.html#module-scikitplot.visualkeras "scikitplot.visualkeras") exports: the views
(`layered_view`, `graph_view`, `functional_view`, `lenet_view`,
`show`), their options classes (`LayeredOptions`, `GraphOptions`,
`FunctionalOptions`, `LenetOptions`), the preset tables
(`LAYERED_PRESETS`, `GRAPH_PRESETS`, `FUNCTIONAL_PRESETS`,
`LENET_PRESETS`, `LAYERED_TEXT_CALLABLES`) and `SpacingDummyLayer`.

The drawing code is upstream visualkeras, vendored in
`scikitplot.externals._visualkeras`; its other modules are internal and
follow upstream between releases.