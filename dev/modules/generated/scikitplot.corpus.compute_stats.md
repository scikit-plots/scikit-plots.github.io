# compute\_stats

scikitplot.corpus.compute\_stats(*docs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_metadata/_metadata.py#L359)
:   Compute aggregate statistics over a document collection.

    Parameters:
    :   **docs**sequence of CorpusDocument
        :   Documents to analyse. May be empty.

    Returns:
    :   CorpusStats
        :   Frozen statistics object.

    Parameters:
    :   **docs** (*Sequence**[*[*CorpusDocument*](scikitplot.corpus.CorpusDocument.html#scikitplot.corpus.CorpusDocument "scikitplot.corpus.CorpusDocument")*]*)

    Return type:
    :   [CorpusStats](scikitplot.corpus.CorpusStats.html#scikitplot.corpus.CorpusStats "scikitplot.corpus.CorpusStats")

    **Notes**

    This is a pure function: same input → same output, no I/O, no
    mutation. Safe to call from multiple threads concurrently.

    Median is computed without NumPy using a sort-based O(n log n)
    algorithm so that this module has zero optional dependencies.

    **Examples**

    ```
    >>> stats = compute_stats(docs)
    >>> print(stats.summary())
    CorpusStats
      Documents  : 487
      Tokens     : 42,310 total (mean 86.9, ...)

    ```