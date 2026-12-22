# FunctionStemmer

class scikitplot.corpus.FunctionStemmer(*fn*, *name='custom'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L498)
:   Wrap any `Callable[[str], str]` as a [`StemmerProtocol`](scikitplot.corpus.StemmerProtocol.html#scikitplot.corpus.StemmerProtocol "scikitplot.corpus.StemmerProtocol").

    Parameters:
    :   **fn**Callable[[str], str]
        :   Stemming function; takes a single word, returns its stem.

        **name**str, optional
        :   Human-readable name.

    Parameters:
    :   * **fn** (*Callable**[**[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]**,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    **Examples**

    ```
    >>> st = FunctionStemmer(lambda w: w[:4] if len(w) > 4 else w)
    >>> st.stem("running")
    'runn'

    ```

    stem(*word*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L527)
    :   Stem *word*.

        Parameters:
        :   **word**str
            :   Input word.

        Returns:
        :   str
            :   Stemmed form.

        Parameters:
        :   **word** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")