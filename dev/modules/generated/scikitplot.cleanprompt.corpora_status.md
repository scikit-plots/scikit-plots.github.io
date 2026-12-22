# corpora\_status

scikitplot.cleanprompt.corpora\_status()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_nltk.py#L582)
:   Report whether NLTK’s data packages are present.

    Returns:
    :   dict
        :   `{"available": bool, "missing": [...], "install_hint": str}`. When
            NLTK itself is absent, `available` is `False` and `missing` lists
            every package.

    Return type:
    :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    **Notes**

    **Developer notes.** Used by `doctor`. Importing NLTK here is acceptable
    because the caller has already decided to ask about NLTK specifically; it
    is never called during `import scikitplot.cleanprompt`.