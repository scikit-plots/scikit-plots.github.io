# get\_stemmer

scikitplot.corpus.get\_stemmer(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L875)
:   Retrieve a registered stemmer by name.

    Parameters:
    :   **name**str
        :   Registry key.

    Returns:
    :   StemmerProtocol
        :   The registered stemmer.

    Raises:
    :   KeyError
        :   If *name* has not been registered.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [*StemmerProtocol*](scikitplot.corpus.StemmerProtocol.html#scikitplot.corpus.StemmerProtocol "scikitplot.corpus._chunkers._custom_tokenizer.StemmerProtocol")