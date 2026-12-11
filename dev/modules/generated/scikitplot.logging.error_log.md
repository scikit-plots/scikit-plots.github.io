# error\_log[#](#error-log "Link to this heading")

scikitplot.logging.error\_log(**error\_msg**, **\*args**, **level=40**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/logging/_logging.py#L1514)[#](#scikitplot.logging.error_log "Link to this definition")
:   Log an error-like message at a specified level.

    Parameters:
    :   ****error\_msg****str
        :   Message template.

        ****\*args****Any
        :   Message formatting args.

        ****level****int or str, optional
        :   Log level used for the message. Default is ERROR.

        ****\*\*kwargs****Any
        :   Passed to the underlying logger.

    Raises:
    :   ValueError
        :   If `level` is not a logging level.

    Parameters:
    :   * ****args**** (**any**)
        * ****level**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") **|** [**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****kwargs**** (**any**)

    Return type:
    :   None

    Examples

    Try it in your browser!
    ```
    >>> from scikitplot.logging import error_log, WARNING
    >>> error_log("could not read %s", "data.csv", level=WARNING)

    ```
    Go BackOpen In Tab