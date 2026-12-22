# RunSummary

class scikitplot.agent.RunSummary(*run\_id*, *goal*, *parent*, *status*, *stop\_reason*, *decisions*, *tool\_calls*, *outcomes*, *denials*, *approvals\_requested*, *approvals\_granted*, *approvals\_refused*, *subruns*, *plan\_changes*, *tokens*, *cost*, *wall\_seconds*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)
:   What one run did, read from its audit records.

    Parameters:
    :   **run\_id**str


        **goal**str


        **parent**str or None
        :   The parent run’s id, for a sub-run.

        **status, stop\_reason**str or None
        :   From the run’s last `run_ended` record; `None` while it has not
            ended.

        **decisions**int


        **tool\_calls**int
        :   Calls started, retries included.

        **outcomes**dict of str to int
        :   Steps by outcome (`executed`, `failed`, `denied`, …).

        **denials**dict of str to int
        :   Denied and failed steps by error code.

        **approvals\_requested, approvals\_granted, approvals\_refused**int


        **subruns**int


        **plan\_changes**int
        :   Decisions that carried a plan.

        **tokens**int or None


        **cost**float or None
        :   From the `run_ended` record.

        **wall\_seconds**float
        :   Last record time minus first.

    Parameters:
    :   * **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **goal** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **parent** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **status** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **stop\_reason** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **decisions** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **tool\_calls** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **outcomes** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]*)
        * **denials** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]*)
        * **approvals\_requested** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **approvals\_granted** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **approvals\_refused** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **subruns** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **plan\_changes** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **tokens** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") *|* *None*)
        * **cost** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") *|* *None*)
        * **wall\_seconds** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))

    approvals\_granted: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    approvals\_refused: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    approvals\_requested: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    cost: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    decisions: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    denials: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    goal: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    outcomes: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    parent: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    plan\_changes: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    run\_id: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    status: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    stop\_reason: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    subruns: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L92)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    tokens: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    tool\_calls: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)

    wall\_seconds: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_evaluate.py#L42)