# HierarchyReport

class scikitplot.corpus.HierarchyReport(*errors=<factory>*, *checked=0*, *max\_depth\_seen=0*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_hierarchy.py#L71)
:   Outcome of validating a document hierarchy.

    Parameters:
    :   **errors**list of ErrorRecord
        :   One record per violation found.

        **checked**int
        :   Number of documents examined.

        **max\_depth\_seen**int
        :   Deepest ancestor chain encountered.

    Parameters:
    :   * **errors** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")*[*[*ErrorRecord*](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")*]*)
        * **checked** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **max\_depth\_seen** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

    checked: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    errors: [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[ErrorRecord](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_hierarchy.py#L71)

    max\_depth\_seen: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    property ok: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")
    :   Whether the hierarchy is free of violations.

    raise\_if\_invalid()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_hierarchy.py#L94)
    :   Raise if any violation was found.

        Raises:
        :   ValueError
            :   Naming every violation.

        Return type:
        :   None

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_hierarchy.py#L106)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]