# WorkflowView

class scikitplot.agent.WorkflowView(*goal*, *node*, *channels*, *visits*, *last=None*, *branches=<factory>*, *finished=False*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L435)
:   Where a run stands in its workflow, rebuilt from the recorded steps.

    Parameters:
    :   **goal**str
        :   The run’s goal.

        **node**str or None
        :   The node the run is at; `None` once it finished.

        **channels**mapping
        :   Every channel’s current value (a read-only copy).

        **visits**mapping of str to int
        :   How many times each node has been entered.

        **last**StepSummary or None
        :   The most recent step.

        **branches**mapping of str to StepSummary
        :   The branches of the most recent fan-out, by branch name.

        **finished**bool
        :   Whether a [`Finish`](scikitplot.agent.Finish.html#scikitplot.agent.Finish "scikitplot.agent.Finish") node’s answer was accepted.

    Parameters:
    :   * **goal** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **node** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **channels** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)
        * **visits** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]*)
        * **last** ([*StepSummary*](scikitplot.agent.StepSummary.html#scikitplot.agent.StepSummary "scikitplot.agent._workflow.StepSummary") *|* *None*)
        * **branches** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*StepSummary*](scikitplot.agent.StepSummary.html#scikitplot.agent.StepSummary "scikitplot.agent._workflow.StepSummary")*]*)
        * **finished** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))

    branches: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [StepSummary](scikitplot.agent.StepSummary.html#scikitplot.agent.StepSummary "scikitplot.agent._workflow.StepSummary")][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L435)

    channels: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L435)

    digest()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L468)
    :   Return the digest of this position: node, channels and visit counts.

        Returns:
        :   str
            :   64 hexadecimal digits; equal for equal positions.

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    finished: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    goal: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L435)

    last: [StepSummary](scikitplot.agent.StepSummary.html#scikitplot.agent.StepSummary "scikitplot.agent._workflow.StepSummary") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    node: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L435)

    visits: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_workflow.py#L435)