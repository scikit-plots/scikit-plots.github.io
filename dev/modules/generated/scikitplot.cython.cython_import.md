# cython\_import

scikitplot.cython.cython\_import(*pyx\_path*, *\**, *module\_name=None*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_public.py#L670)
:   Compile/import a Cython module from a `.pyx` file and return the loaded module.

    Parameters:
    :   * **pyx\_path** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* [*PathLike*](https://docs.python.org/3/library/os.html#os.PathLike "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]* *|* [*PathLike*](https://docs.python.org/3/library/os.html#os.PathLike "(in Python v3.15)")*[*[*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes "(in Python v3.15)")*]* *|* [*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes "(in Python v3.15)"))
        * **module\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **kwargs** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

    Return type:
    :   [*ModuleType*](https://docs.python.org/3/library/types.html#types.ModuleType "(in Python v3.15)")