# Suggestion

class scikitplot.cleanprompt.Suggestion(*text*, *count*, *reason*, *first\_offset*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_diagnostics.py#L178)
:   A candidate the active detectors did not claim.

    Parameters:
    :   **text**str
        :   The candidate surface, exactly as it appears.

        **count**int
        :   How many times it occurs.

        **reason**str
        :   Why it is being offered.

        **first\_offset**int
        :   Where it first appears, so a caller can highlight it.

    Parameters:
    :   * **text** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **count** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **reason** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **first\_offset** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

    **Notes**

    **Developer notes.** A suggestion is never redacted automatically. It is
    offered for a person to accept, and accepting it adds the term to the
    literal detector, which is exact. That keeps the guess on the human side of
    the boundary, where it belongs.

    as\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_diagnostics.py#L207)
    :   Return a JSON-safe dictionary.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    count: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_diagnostics.py#L178)

    first\_offset: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_diagnostics.py#L178)

    reason: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_diagnostics.py#L178)

    text: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_diagnostics.py#L178)