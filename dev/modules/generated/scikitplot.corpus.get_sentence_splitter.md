# get\_sentence\_splitter

scikitplot.corpus.get\_sentence\_splitter(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L841)
:   Retrieve a registered sentence splitter by name.

    Parameters:
    :   **name**str
        :   Registry key.

    Returns:
    :   SentenceSplitterProtocol
        :   The registered splitter.

    Raises:
    :   KeyError
        :   If *name* has not been registered.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [*SentenceSplitterProtocol*](scikitplot.corpus.SentenceSplitterProtocol.html#scikitplot.corpus.SentenceSplitterProtocol "scikitplot.corpus._chunkers._custom_tokenizer.SentenceSplitterProtocol")