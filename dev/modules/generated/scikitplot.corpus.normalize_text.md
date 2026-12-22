# normalize\_text

scikitplot.corpus.normalize\_text(*text*, *\**, *config=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_normalizers/_text_normalizer.py#L273)
:   Normalise *text* according to *config*.

    Parameters:
    :   **text**str
        :   Raw text to normalise.

        **config**TextNormalizerConfig or None, optional
        :   Configuration. `None` uses defaults.

    Returns:
    :   str or None
        :   Normalised text, or `None` if the result is shorter than
            `config.min_length`.

    Parameters:
    :   * **text** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **config** ([*TextNormalizerConfig*](scikitplot.corpus.TextNormalizerConfig.html#scikitplot.corpus.TextNormalizerConfig "scikitplot.corpus._normalizers._text_normalizer.TextNormalizerConfig") *|* *None*)

    Return type:
    :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | None

    **Examples**

    ```
    >>> normalize_text("The  ﬁrst  compu-\\nter  was huge.")
    'The first computer was huge.'

    ```