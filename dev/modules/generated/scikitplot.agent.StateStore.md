# StateStore

class scikitplot.agent.StateStore[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_store.py#L37)
:   Saves and loads run states. Subclasses implement both methods.

    has(*run\_id*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_store.py#L48)
    :   Whether a state of `run_id` is kept.

        Parameters:
        :   **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")

    load(*run\_id*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_store.py#L44)
    :   Return the latest state of `run_id`; raise `KeyError` if none.

        Parameters:
        :   **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [*RunState*](scikitplot.agent.RunState.html#scikitplot.agent.RunState "scikitplot.agent._state.RunState")

    save(*state*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_store.py#L40)
    :   Keep `state` as the latest state of its run.

        Parameters:
        :   **state** ([*RunState*](scikitplot.agent.RunState.html#scikitplot.agent.RunState "scikitplot.agent._state.RunState"))

        Return type:
        :   None