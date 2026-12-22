# PackageBuildResult

class scikitplot.cython.PackageBuildResult(*package\_name=''*, *key=''*, *build\_dir=<factory>*, *results=<factory>*, *used\_cache=False*, *created\_utc=None*, *fingerprint=None*, *meta=<factory>*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_result.py#L191)
:   Result of compiling/importing a *package* of extension modules.

    A “package build” compiles multiple Cython extension modules in a single
    build directory under one Python package name (e.g., `mypkg.mod1`,
    `mypkg.mod2`). This supports workflows where a logical unit is split across
    several `.pyx` modules, and/or a package has multiple extension entrypoints.

    Parameters:
    :   **package\_name**str
        :   Python package name (e.g., `"mypkg"`).

        **key**str
        :   Deterministic cache key for this package build configuration.

        **build\_dir**pathlib.Path
        :   Cache/build directory containing the package directory and artifacts.

        **results**Sequence[BuildResult]
        :   Per-module build results, in deterministic module-name order.

        **used\_cache**bool
        :   Whether an existing artifact set was reused without recompilation.

        **created\_utc**str or None
        :   ISO 8601 UTC timestamp (`...Z`) if available.

        **fingerprint**Mapping[str, Any] or None
        :   Runtime fingerprint used for caching (Python/Cython/NumPy/platform).

        **meta**Mapping[str, Any]
        :   The full metadata dictionary persisted in `meta.json` for this entry.

    Parameters:
    :   * **package\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **key** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **build\_dir** ([*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
        * **results** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*BuildResult*](scikitplot.cython.BuildResult.html#scikitplot.cython.BuildResult "scikitplot.cython._result.BuildResult")*]*)
        * **used\_cache** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **created\_utc** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **fingerprint** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]* *|* *None*)
        * **meta** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)

    property annotation\_html: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")]
    :   Absolute paths of the Cython annotation reports, one per module.

        Returns:
        :   Mapping[str, pathlib.Path]
            :   Full module name (`"mypkg.mod1"`) to the `.html` file Cython
                wrote for it, in module name order; empty when the package was
                built without `annotate=True`. `results[i].annotation_html`
                gives the same path for one module.

        **Notes**

        **User.** `meta["annotation_html"]` holds the same mapping with paths
        relative to `build_dir`, and `meta["annotate_html"]` the first of
        them.

    build\_dir: [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")
    :   !! processed by numpydoc !!

    created\_utc: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   !! processed by numpydoc !!

    fingerprint: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   !! processed by numpydoc !!

    key: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   !! processed by numpydoc !!

    meta: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]
    :   !! processed by numpydoc !!

    property modules: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[ModuleType](https://docs.python.org/3/library/types.html#types.ModuleType "(in Python v3.15)")]
    :   Loaded modules in the same order as `results`.

        Returns:
        :   Sequence[types.ModuleType]
            :   Loaded extension modules.

    package\_name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   !! processed by numpydoc !!

    results: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[BuildResult](scikitplot.cython.BuildResult.html#scikitplot.cython.BuildResult "scikitplot.cython._result.BuildResult")]
    :   !! processed by numpydoc !!

    used\_cache: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")
    :   !! processed by numpydoc !!