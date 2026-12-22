# StemmerProtocol

class scikitplot.corpus.StemmerProtocol(*\*args*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L285)
:   Structural protocol for word stemmers.

    **Examples**

    ```
    >>> class MyStemmer:
    ...     def stem(self, word: str) -> str:
    ...         return word.rstrip("ing")
    >>> isinstance(MyStemmer(), StemmerProtocol)
    True

    ```

    stem(*word*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L298)
    :   Return the stem of *word*.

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