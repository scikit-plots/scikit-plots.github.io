# MemoryStore

class scikitplot.agent.MemoryStore[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_store.py#L63)
:   Keep states in memory, as their JSON text (so a load is a real round trip).

    **Examples**

    ```
    >>> from scikitplot.agent import MemoryStore
    >>> MemoryStore().run_ids()
    ()

    ```

    has(*run\_id*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_store.py#L86)
    :   Whether a state of `run_id` is kept.

        Parameters:
        :   **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")

    load(*run\_id*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_store.py#L81)
    :   Return the latest state of `run_id`.

        Parameters:
        :   **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [*RunState*](scikitplot.agent.RunState.html#scikitplot.agent.RunState "scikitplot.agent._state.RunState")

    run\_ids()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_store.py#L90)
    :   Return the ids of the runs kept, sorted.

        Return type:
        :   [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), …]

    save(*state*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/agent/_store.py#L77)
    :   Keep `state` as the latest state of its run.

        Parameters:
        :   **state** ([*RunState*](scikitplot.agent.RunState.html#scikitplot.agent.RunState "scikitplot.agent._state.RunState"))

        Return type:
        :   None