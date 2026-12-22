# numpy\_include

scikitplot.cython.numpy\_include()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cython/_custom_compiler.py#L720)
:   Return the NumPy C-API include directory, or `None` if not installed.

    Returns:
    :   pathlib.Path or None
        :   Absolute path to `numpy/core/include`, or `None` when NumPy
            is not importable.

    Return type:
    :   [*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)") | None

    **Notes**

    **User note**: this is equivalent to passing
    `numpy_support=True` to the public API, but gives you an explicit
    path you can inspect or pass to a custom compiler.

    **Examples**

    ```
    >>> p = numpy_include()
    >>> p is None or p.is_dir()
    True

    ```