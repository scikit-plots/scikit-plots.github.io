# log\_level\_from\_env

scikitplot.cleanprompt.log\_level\_from\_env(*default='warning'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_logging.py#L334)
:   Return the log level named by the environment, or `default`.

    Parameters:
    :   **default**str, default=’warning’
        :   Used when no variable is set or the value is not a level.

    Returns:
    :   str
        :   A lower-case level name.

    Parameters:
    :   **default** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    **Notes**

    **Developer notes.** An unrecognised value falls back rather than raising.
    These variables are commonly set once for a whole shell, and refusing to
    run because an inherited value is misspelt would be obstructive.

    **Examples**

    ```
    >>> log_level_from_env("info")
    'info'

    ```