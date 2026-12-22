# load\_package\_example\_metadata

scikitplot.cython.load\_package\_example\_metadata(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cython/_templates_api.py#L953)
:   Load package example metadata from `package.meta.json`.

    Parameters:
    :   **name**str
        :   Package example name.

    Returns:
    :   dict[str, Any]
        :   Metadata dictionary.

    Raises:
    :   FileNotFoundError
        :   If metadata file does not exist.

        ValueError
        :   If metadata is invalid.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]