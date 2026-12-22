# FunctionLemmatizer

class scikitplot.corpus.FunctionLemmatizer(*fn*, *name='custom'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L546)
:   Wrap any `Callable[[str, Optional[str]], str]` as a [`LemmatizerProtocol`](scikitplot.corpus.LemmatizerProtocol.html#scikitplot.corpus.LemmatizerProtocol "scikitplot.corpus.LemmatizerProtocol").

    Parameters:
    :   **fn**Callable[[str], str] or Callable[[str, Optional[str]], str]
        :   Lemmatization function. May accept an optional `pos` argument.
            If the function accepts only one argument the `pos` parameter is
            silently dropped.

        **name**str, optional
        :   Human-readable name.

    Parameters:
    :   * **fn** (*Callable**[**...**,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    **Examples**

    ```
    >>> lm = FunctionLemmatizer(lambda w: w.lower(), pos=None)
    >>> lm.lemmatize("Running", pos="v")
    'running'

    ```

    lemmatize(*word*, *pos=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L599)
    :   Lemmatize *word* with optional POS hint.

        Parameters:
        :   **word**str
            :   Input word.

            **pos**str, optional
            :   Part-of-speech tag.

        Returns:
        :   str
            :   Lemma form.

        Parameters:
        :   * **word** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * **pos** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")