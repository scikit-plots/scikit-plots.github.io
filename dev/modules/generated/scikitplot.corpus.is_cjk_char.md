# is\_cjk\_char

scikitplot.corpus.is\_cjk\_char(*ch*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_custom_tokenizer.py#L1353)
:   Return `True` if *ch* is a CJK / Japanese / Korean character.

    Parameters:
    :   **ch**str
        :   Single character.

    Returns:
    :   bool
        :   `True` for CJK ideographs, hiragana, katakana, hangul.

    Parameters:
    :   **ch** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")

    **Examples**

    ```
    >>> is_cjk_char("字")
    True
    >>> is_cjk_char("A")
    False
    >>> is_cjk_char("あ")
    True

    ```