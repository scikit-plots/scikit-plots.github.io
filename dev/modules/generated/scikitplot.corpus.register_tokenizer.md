# register\_tokenizer

scikitplot.corpus.register\_tokenizer(*name*, *tokenizer*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L782)
:   Register a named [`TokenizerProtocol`](scikitplot.corpus.TokenizerProtocol.html#scikitplot.corpus.TokenizerProtocol "scikitplot.corpus.TokenizerProtocol") implementation.

    Parameters:
    :   **name**str
        :   Registry key.

        **tokenizer**TokenizerProtocol
        :   Tokenizer instance.

    Parameters:
    :   * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **tokenizer** ([*TokenizerProtocol*](scikitplot.corpus.TokenizerProtocol.html#scikitplot.corpus.TokenizerProtocol "scikitplot.corpus._chunkers._custom_tokenizer.TokenizerProtocol"))

    Return type:
    :   None

    **Examples**

    ```
    >>> register_tokenizer("jieba", FunctionTokenizer(lambda t: t.split()))
    >>> get_tokenizer("jieba").tokenize("hello world")
    ['hello', 'world']

    ```