# get\_logger

scikitplot.cleanprompt.get\_logger(*name=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_logging.py#L136)
:   Return a logger under this submodule’s namespace.

    Parameters:
    :   **name**str, optional
        :   A module’s `__name__`. The submodule prefix is stripped so that
            `scikitplot.cleanprompt._engine` logs under `…cleanprompt._engine`
            rather than being nested twice.

    Returns:
    :   logging.Logger
        :   The logger.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

    Return type:
    :   [*Logger*](scikitplot.logging.Logger.html#scikitplot.logging.Logger "logging.Logger")

    **Examples**

    ```
    >>> get_logger("scikitplot.cleanprompt._engine").name
    'scikitplot.cleanprompt._engine'
    >>> get_logger().name
    'scikitplot.cleanprompt'

    ```

## Gallery examples

![](../../_images/sphx_glr_plot_cleanprompt_guard_agents_script_thumb.png)

[Cleanprompt as a Gate: Any Model, Any Agent, Nothing Private Leaves](../../auto_examples/cleanprompt/plot_cleanprompt_guard_agents_script.html)

Cleanprompt as a Gate: Any Model, Any Agent, Nothing Private Leaves