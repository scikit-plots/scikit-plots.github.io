# register\_stemmer

scikitplot.corpus.register\_stemmer(*name*, *stemmer*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L862)
:   Register a named [`StemmerProtocol`](scikitplot.corpus.StemmerProtocol.html#scikitplot.corpus.StemmerProtocol "scikitplot.corpus.StemmerProtocol") implementation.

    Parameters:
    :   **name**str
        :   Registry key.

        **stemmer**StemmerProtocol
        :   Stemmer instance.

    Parameters:
    :   * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **stemmer** ([*StemmerProtocol*](scikitplot.corpus.StemmerProtocol.html#scikitplot.corpus.StemmerProtocol "scikitplot.corpus._chunkers._custom_tokenizer.StemmerProtocol"))

    Return type:
    :   None