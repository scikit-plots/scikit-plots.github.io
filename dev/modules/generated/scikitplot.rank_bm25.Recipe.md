# Recipe

class scikitplot.rank\_bm25.Recipe(*name*, *version*, *notes=''*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/rank_bm25/_identity.py#L311)
:   A named, versioned scoring formula.

    Parameters:
    :   **name**str
        :   Recipe name.

        **version**str
        :   Version of the formula. Any change to the arithmetic bumps it.

        **notes**str
        :   What this recipe does that a reader should not assume, in one sentence.

    Parameters:
    :   * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **version** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **notes** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    property fingerprint: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   Full SHA-256 digest of the recipe identity.

    property identifier: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   `"name/version"`, the string a build records.

    name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/rank_bm25/_identity.py#L311)

    notes: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = ''

    version: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/rank_bm25/_identity.py#L311)