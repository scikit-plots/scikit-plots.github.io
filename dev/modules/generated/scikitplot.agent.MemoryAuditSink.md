# MemoryAuditSink

class scikitplot.agent.MemoryAuditSink[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_audit.py#L105)
:   Keep records in a list, `records`.

    **Examples**

    ```
    >>> from scikitplot.agent import MemoryAuditSink
    >>> MemoryAuditSink().records
    []

    ```

    digest\_at(*run\_id*, *seq*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_audit.py#L127)
    :   Return the digest of record `seq` of `run_id`.

        Parameters:
        :   * **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * **seq** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | None

    head(*run\_id*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_audit.py#L123)
    :   Return the last record of `run_id`, as `{"seq", "digest"}`.

        Parameters:
        :   **run\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] | None

    write(*record*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_audit.py#L119)
    :   Append a copy of `record`.

        Parameters:
        :   **record** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)

        Return type:
        :   None