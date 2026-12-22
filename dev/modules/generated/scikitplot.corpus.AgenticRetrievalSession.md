# AgenticRetrievalSession

class scikitplot.corpus.AgenticRetrievalSession(*query*, *budgets=<factory>*, *steps=<factory>*, *evidence\_ids=<factory>*, *errors=<factory>*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L440)
:   Ephemeral state for one investigation.

    **Notes**

    **Developer.** Not persisted, no storage backend, and **not** a fourth role
    alongside document storage, vector store and graph store. Ephemerality is
    what lets durable agent memory be deferred honestly rather than half-built.

    Parameters:
    :   * **query** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **budgets** ([*BudgetPolicy*](scikitplot.corpus.BudgetPolicy.html#scikitplot.corpus.BudgetPolicy "scikitplot.corpus._agentic.BudgetPolicy"))
        * **steps** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **evidence\_ids** ([*set*](https://docs.python.org/3/builtins/stdtypes.html#set "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **errors** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")*[*[*ErrorRecord*](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")*]*)

    budgets: [BudgetPolicy](scikitplot.corpus.BudgetPolicy.html#scikitplot.corpus.BudgetPolicy "scikitplot.corpus._agentic.BudgetPolicy")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L440)

    errors: [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[ErrorRecord](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")][[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L440)

    evidence\_ids: [set](https://docs.python.org/3/builtins/stdtypes.html#set "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L440)

    query: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L440)

    record(*step*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L457)
    :   Append a step to the trace.

        Parameters:
        :   **step** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   None

    steps: [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L440)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_agentic.py#L461)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]