# Match

class scikitplot.levenshtein.Match(*choice*, *distance*, *similarity*, *index*, *backend='python'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/levenshtein/_core.py#L56)
:   One ranked fuzzy-match result with actual backend provenance.

    Parameters:
    :   * **choice** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **distance** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **similarity** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **index** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **backend** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    backend: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'python'

    choice: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/levenshtein/_core.py#L56)

    distance: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/levenshtein/_core.py#L56)

    index: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/levenshtein/_core.py#L56)

    similarity: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/levenshtein/_core.py#L56)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/levenshtein/_core.py#L66)
    :   Return scalar match metadata; `choice` is preserved as-is.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]