# CacheGCResult

class scikitplot.cython.CacheGCResult(*cache\_root=<factory>*, *deleted\_keys=<factory>*, *skipped\_pinned\_keys=<factory>*, *skipped\_missing\_keys=<factory>*, *skipped\_active\_keys=<factory>*, *freed\_bytes=0*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_result.py#L336)
:   Result of a cache garbage-collection operation.

    Parameters:
    :   **cache\_root**pathlib.Path
        :   Cache root directory.

        **deleted\_keys**Sequence[str]
        :   Cache keys deleted (hex digests).

        **skipped\_pinned\_keys**Sequence[str]
        :   Cache keys preserved because they are pinned.

        **skipped\_missing\_keys**Sequence[str]
        :   Cache keys requested for deletion but missing on disk.

        **skipped\_active\_keys**Sequence[str]
        :   Cache keys preserved because a build lock was held (an active build) or
            the entry became pinned during the GC transaction.

        **freed\_bytes**int
        :   Estimated bytes freed (best effort, computed pre-delete).

    Parameters:
    :   * **cache\_root** ([*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
        * **deleted\_keys** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **skipped\_pinned\_keys** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **skipped\_missing\_keys** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **skipped\_active\_keys** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **freed\_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

    cache\_root: [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")
    :   !! processed by numpydoc !!

    deleted\_keys: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]
    :   !! processed by numpydoc !!

    freed\_bytes: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   !! processed by numpydoc !!

    skipped\_active\_keys: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]
    :   !! processed by numpydoc !!

    skipped\_missing\_keys: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]
    :   !! processed by numpydoc !!

    skipped\_pinned\_keys: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]
    :   !! processed by numpydoc !!