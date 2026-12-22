# get\_config

scikitplot.config.get\_config()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/config/_config.py#L116)
:   Retrieve current values for configuration set by [`set_config`](scikitplot.config.set_config.html#scikitplot.config.set_config "scikitplot.config.set_config").

    Returns:
    :   **config**dict
        :   Keys are parameter names that can be passed to [`set_config`](scikitplot.config.set_config.html#scikitplot.config.set_config "scikitplot.config.set_config").

    > **See also**
    > [`config_context`](scikitplot.config.config_context.html#scikitplot.config.config_context "scikitplot.config.config_context")
    :   Context manager for global scikit-plots configuration.

    [`set_config`](scikitplot.config.set_config.html#scikitplot.config.set_config "scikitplot.config.set_config")
    :   Set global scikit-plots configuration.

    **Examples**

    ```
    >>> import scikitplot
    >>> config = scikitplot.get_config()
    >>> config.keys()
    dict_keys([...])

    ```