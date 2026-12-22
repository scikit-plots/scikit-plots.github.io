# MetricComparison

class scikitplot.corpus.MetricComparison(*metric*, *candidate*, *baseline*, *delta*, *wins*, *ties*, *losses*, *n\_pairs*, *p\_value*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)
:   One metric of an [`EvaluationComparison`](scikitplot.corpus.EvaluationComparison.html#scikitplot.corpus.EvaluationComparison "scikitplot.corpus.EvaluationComparison").

    Parameters:
    :   **metric**str
        :   Metric name.

        **candidate, baseline**float
        :   Means over the paired queries.

        **delta**float
        :   `candidate - baseline`.

        **wins, ties, losses**int
        :   Queries where the candidate is higher, equal, lower.

        **n\_pairs**int
        :   Queries where both values are defined.

        **p\_value**float
        :   Two-sided paired sign-flip randomisation p-value; `NaN` without pairs.

    Parameters:
    :   * **metric** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **candidate** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **baseline** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **delta** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **wins** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **ties** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **losses** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **n\_pairs** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **p\_value** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))

    baseline: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    candidate: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    delta: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    losses: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    metric: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    n\_pairs: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    p\_value: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    ties: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L225)
    :   Return a JSON-compatible mapping (`NaN` stays a float).

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    wins: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_metrics/_evaluate.py#L194)