# SourceProtocol

class scikitplot.corpus.SourceProtocol(*\*args*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L870)
:   Structural interface every document source must satisfy.

    load()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L874)
    :   Load and return all available documents.

        Returns:
        :   list[CorpusDocument]

        Return type:
        :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[CorpusDocument](scikitplot.corpus.CorpusDocument.html#scikitplot.corpus.CorpusDocument "scikitplot.corpus.CorpusDocument")]

    stream()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L883)
    :   Yield documents one at a time without loading all into memory.

        Yields:
        :   CorpusDocument

        Return type:
        :   Iterator[[CorpusDocument](scikitplot.corpus.CorpusDocument.html#scikitplot.corpus.CorpusDocument "scikitplot.corpus.CorpusDocument")]