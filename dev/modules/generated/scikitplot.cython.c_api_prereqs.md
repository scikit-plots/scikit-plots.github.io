# c\_api\_prereqs

scikitplot.cython.c\_api\_prereqs()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_custom_compiler.py#L650)
:   Check prerequisites own custom C-API.

    Validates Cython (for `.pyx` transpilation), NumPy (for
    `numpy/arrayobject.h`), and setuptools (for the build extension
    infrastructure).

    Returns:
    :   dict[str, Any]
        :   Keys: `cython`, `numpy`, `setuptools`.

    Return type:
    :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    **Notes**

    **Master user note**: use [`collect_c_api_sources`](scikitplot.cython.collect_c_api_sources.html#scikitplot.cython.collect_c_api_sources "scikitplot.cython.collect_c_api_sources") to glob C
    source trees. Pass the result as `extra_sources` to
    [`scikitplot.cython.compile_and_load`](scikitplot.cython.compile_and_load.html#scikitplot.cython.compile_and_load "scikitplot.cython.compile_and_load").

    **Examples**

    ```
    >>> result = c_api_prereqs()
    >>> all(k in result for k in ("cython", "numpy", "setuptools"))
    True

    ```