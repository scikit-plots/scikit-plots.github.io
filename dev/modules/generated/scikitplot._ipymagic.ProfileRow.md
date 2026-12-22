# ProfileRow

class scikitplot.\_ipymagic.ProfileRow(*ncalls*, *primitive\_calls*, *tottime*, *cumtime*, *file*, *line*, *function*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)
:   One function of a profile.

    Parameters:
    :   **ncalls**int
        :   Calls, recursive ones included.

        **primitive\_calls**int
        :   Calls that were not recursive.

        **tottime**float
        :   Seconds in the function itself.

        **cumtime**float
        :   Seconds in the function and everything it called.

        **file**str
        :   Source file (`"~"` for built-ins).

        **line**int
        :   First line.

        **function**str
        :   Function name.

    Parameters:
    :   * **ncalls** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **primitive\_calls** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **tottime** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **cumtime** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **file** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **line** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **function** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    cumtime: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)

    file: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)

    function: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)

    line: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)

    property location: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   `file:line(function)`, as [`pstats`](https://docs.python.org/3/library/pstats.html#module-pstats "(in Python v3.15)") writes it.

        Type:
        :   Where the function is

    ncalls: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)

    primitive\_calls: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L165)
    :   Return the row as plain data.

        Returns:
        :   dict
            :   Every field.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    tottime: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_ipymagic/_results.py#L127)