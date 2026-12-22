# nltk\_to\_iso

scikitplot.corpus.nltk\_to\_iso(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_language_data.py#L1254)
:   Resolve a canonical NLTK language name to its primary ISO 639-1 code.

    Parameters:
    :   **name**str
        :   NLTK-style language name (e.g. `"english"`).

    Returns:
    :   str
        :   ISO 639-1 two-letter code, or *name* if not found.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    **Examples**

    ```
    >>> nltk_to_iso("english")
    'en'
    >>> nltk_to_iso("arabic")
    'ar'

    ```