# NormalizerProtocol

class scikitplot.corpus.NormalizerProtocol(*\*args*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_types.py#L835)
:   Structural interface every text normaliser must satisfy.

    normalize(*text*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_types.py#L839)
    :   Apply normalisation to *text*.

        Parameters:
        :   **text**str
            :   Raw input text.

        Returns:
        :   str
            :   Normalised text.

        Parameters:
        :   **text** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    normalize\_batch(*texts*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_types.py#L854)
    :   Apply normalisation to a list of texts.

        Parameters:
        :   **texts**list[str]
            :   Input texts.

        Returns:
        :   list[str]
            :   Normalised texts.

        Parameters:
        :   **texts** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)

        Return type:
        :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]