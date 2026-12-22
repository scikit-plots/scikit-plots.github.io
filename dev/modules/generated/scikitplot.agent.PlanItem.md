# PlanItem

class scikitplot.agent.PlanItem(*id*, *text*, *status=PlanStatus.PENDING*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_plan.py#L77)
:   One item of a plan.

    Parameters:
    :   **id**str
        :   Stable identity: 1-64 characters of letters, digits, `_`, `.`,
            `-`, starting with a letter or digit.

        **text**str
        :   What the item is, non-empty, at most 500 characters.

        **status**PlanStatus or str, default=”pending”

    Parameters:
    :   * **id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **text** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **status** ([*PlanStatus*](scikitplot.agent.PlanStatus.html#scikitplot.agent.PlanStatus "scikitplot.agent._plan.PlanStatus"))

    **Examples**

    ```
    >>> PlanItem("search", "find the chunker docs", "in_progress").status.value
    'in_progress'

    ```

    classmethod from\_dict(*data*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_plan.py#L117)
    :   Rebuild an item written by [`to_dict`](#scikitplot.agent.PlanItem.to_dict "scikitplot.agent.PlanItem.to_dict").

        Parameters:
        :   **data** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)

        Return type:
        :   [*PlanItem*](#scikitplot.agent.PlanItem "scikitplot.agent._plan.PlanItem")

    id: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_plan.py#L77)

    status: [PlanStatus](scikitplot.agent.PlanStatus.html#scikitplot.agent.PlanStatus "scikitplot.agent._plan.PlanStatus") = 'pending'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_plan.py#L)

    text: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_plan.py#L77)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_plan.py#L113)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]