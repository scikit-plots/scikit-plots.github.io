# query\_tokens

scikitplot.corpus.query\_tokens(*query*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_routing.py#L90)
:   Return the words a routing rule matches against.

    Parameters:
    :   **query**str
        :   The query text.

    Returns:
    :   tuple of str
        :   Lowercase `[a-z0-9]+('[a-z]+)?` tokens, in order.

    Raises:
    :   TypeError
        :   If `query` is not a string.

    Parameters:
    :   **query** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), …]

    **Examples**

    ```
    >>> query_tokens("Isn't it in Section 2?")
    ("isn't", 'it', 'in', 'section', '2')

    ```