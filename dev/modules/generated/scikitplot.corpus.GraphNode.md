# GraphNode

class scikitplot.corpus.GraphNode(*node\_id*, *kind*, *label=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_graph.py#L153)
:   One node in the derived graph.

    Parameters:
    :   * **node\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **kind** ([*NodeKind*](scikitplot.corpus.NodeKind.html#scikitplot.corpus.NodeKind "scikitplot.corpus._graph.NodeKind"))
        * **label** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

    kind: [NodeKind](scikitplot.corpus.NodeKind.html#scikitplot.corpus.NodeKind "scikitplot.corpus._graph.NodeKind")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_graph.py#L153)

    label: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    node\_id: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_graph.py#L153)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_graph.py#L161)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]