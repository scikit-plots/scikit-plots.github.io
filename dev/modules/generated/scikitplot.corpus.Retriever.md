# Retriever

class scikitplot.corpus.Retriever[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_retrievers.py#L123)
:   Base class for an independent evidence path.

    **Notes**

    Subclasses implement [`retrieve`](#scikitplot.corpus.Retriever.retrieve "scikitplot.corpus.Retriever.retrieve") and declare [`leg`](#scikitplot.corpus.Retriever.leg "scikitplot.corpus.Retriever.leg"). Every leg
    returns a [`LegResult`](scikitplot.corpus.LegResult.html#scikitplot.corpus.LegResult "scikitplot.corpus.LegResult") rather than a bare list, so a leg that could not
    run says so instead of returning an empty list indistinguishable from a
    genuine zero-hit answer.

    leg: [LegKind](scikitplot.corpus.LegKind.html#scikitplot.corpus.LegKind "scikitplot.corpus._retrieval.LegKind") = 'lexical'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_retrieval.py#L)
    :   Which evidence path this retriever represents.

    retrieve(*query*, *config*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_retrievers.py#L137)
    :   Run this leg.

        Parameters:
        :   * **query** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * **config** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
            * **kwargs** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

        Return type:
        :   [*LegResult*](scikitplot.corpus.LegResult.html#scikitplot.corpus.LegResult "scikitplot.corpus._retrievers.LegResult")