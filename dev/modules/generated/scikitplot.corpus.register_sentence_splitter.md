# register\_sentence\_splitter

scikitplot.corpus.register\_sentence\_splitter(*name*, *splitter*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L822)
:   Register a named [`SentenceSplitterProtocol`](scikitplot.corpus.SentenceSplitterProtocol.html#scikitplot.corpus.SentenceSplitterProtocol "scikitplot.corpus.SentenceSplitterProtocol") implementation.

    Parameters:
    :   **name**str
        :   Registry key.

        **splitter**SentenceSplitterProtocol
        :   Sentence splitter instance.

    Parameters:
    :   * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **splitter** ([*SentenceSplitterProtocol*](scikitplot.corpus.SentenceSplitterProtocol.html#scikitplot.corpus.SentenceSplitterProtocol "scikitplot.corpus._chunkers._custom_tokenizer.SentenceSplitterProtocol"))

    Return type:
    :   None

    **Examples**

    ```
    >>> register_sentence_splitter(
    ...     "pysbd_en", FunctionSentenceSplitter(lambda t: t.split(". "))
    ... )

    ```