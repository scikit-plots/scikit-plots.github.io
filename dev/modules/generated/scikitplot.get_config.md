# get\_config

scikitplot.get\_config()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/config/_config.py#L116)
:   Retrieve current values for configuration set by [`set_config`](scikitplot.set_config.html#scikitplot.set_config "scikitplot.set_config").

    Returns:
    :   **config**dict
        :   Keys are parameter names that can be passed to [`set_config`](scikitplot.set_config.html#scikitplot.set_config "scikitplot.set_config").

    > **See also**
    > [`config_context`](scikitplot.config_context.html#scikitplot.config_context "scikitplot.config_context")
    :   Context manager for global scikit-plots configuration.

    [`set_config`](scikitplot.set_config.html#scikitplot.set_config "scikitplot.set_config")
    :   Set global scikit-plots configuration.

    **Examples**

    ```
    >>> import scikitplot
    >>> config = scikitplot.get_config()
    >>> config.keys()
    dict_keys([...])

    ```