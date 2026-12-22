# PackageCacheEntry

class scikitplot.cython.PackageCacheEntry(*key=''*, *build\_dir=PosixPath('.')*, *package\_name=''*, *modules=()*, *artifacts=()*, *created\_utc=None*, *fingerprint=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_cache.py#L178)
:   A compiled *package* cache entry (multi-module build).

    Parameters:
    :   **key**str
        :   Cache key (hex digest).

        **build\_dir**pathlib.Path
        :   Directory containing the package directory and artifacts.

        **package\_name**str
        :   Python package name (e.g., `"mypkg"`).

        **modules**tuple[str, …]
        :   Full dotted module names included in the package build.

        **artifacts**tuple[pathlib.Path, …]
        :   Artifact paths for modules in the same order as `modules`.

        **created\_utc**str or None
        :   ISO timestamp (UTC) if available.

        **fingerprint**Mapping[str, Any] or None
        :   Runtime fingerprint used when building this artifact (if available).

    Parameters:
    :   * **key** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **build\_dir** ([*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
        * **package\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **modules** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* *...**]*)
        * **artifacts** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")*,* *...**]*)
        * **created\_utc** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **fingerprint** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]* *|* *None*)

    artifacts: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"), ...]
    :   !! processed by numpydoc !!

    build\_dir: [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")
    :   !! processed by numpydoc !!

    created\_utc: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   !! processed by numpydoc !!

    fingerprint: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   !! processed by numpydoc !!

    key: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   !! processed by numpydoc !!

    modules: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), ...]
    :   !! processed by numpydoc !!

    package\_name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   !! processed by numpydoc !!