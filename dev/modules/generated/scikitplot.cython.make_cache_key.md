# make\_cache\_key

scikitplot.cython.make\_cache\_key(*payload*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cython/_cache.py#L340)
:   Create a deterministic cache key from a JSON-serializable mapping.

    Parameters:
    :   **payload**Mapping[str, Any]
        :   JSON-serializable mapping.

    Returns:
    :   str
        :   64-character hex digest.

    Parameters:
    :   **payload** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)

    Return type:
    :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")