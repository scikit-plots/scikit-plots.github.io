# scorer\_backend\_info

scikitplot.corpus.scorer\_backend\_info()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_metrics/_scorer.py#L391)
:   Report which base class corpus scorers use in this process.

    Returns:
    :   ScorerBackendInfo

    Return type:
    :   [*ScorerBackendInfo*](scikitplot.corpus.ScorerBackendInfo.html#scikitplot.corpus.ScorerBackendInfo "scikitplot.corpus._metrics._scorer.ScorerBackendInfo")

    **Examples**

    ```
    >>> scorer_backend_info().base in {"sklearn", "vendored"}
    True

    ```