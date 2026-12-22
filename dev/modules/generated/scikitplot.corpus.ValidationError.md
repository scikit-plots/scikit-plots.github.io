# ValidationError

class scikitplot.corpus.ValidationError(*field*, *message*, *value=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L998)
:   A single validation failure raised during corpus processing.

    Parameters:
    :   **field**str
        :   The name of the field or attribute that failed validation.

        **message**str
        :   Human-readable description of the failure.

        **value**Any
        :   The offending value (stored as-is for diagnostics).

    Parameters:
    :   * **field** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **message** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **value** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

    field: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L998)

    message: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L998)

    value: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = None