# get\_tokenizer

scikitplot.corpus.get\_tokenizer(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L801)
:   Retrieve a registered tokenizer by name.

    Parameters:
    :   **name**str
        :   Registry key.

    Returns:
    :   TokenizerProtocol
        :   The registered tokenizer.

    Raises:
    :   KeyError
        :   If *name* has not been registered.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [*TokenizerProtocol*](scikitplot.corpus.TokenizerProtocol.html#scikitplot.corpus.TokenizerProtocol "scikitplot.corpus._chunkers._custom_tokenizer.TokenizerProtocol")