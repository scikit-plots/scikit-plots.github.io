# get\_compiler

scikitplot.cython.get\_compiler(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_custom_compiler.py#L481)
:   Retrieve a registered custom compiler by name.

    Parameters:
    :   **name**str
        :   Compiler name.

    Returns:
    :   CustomCompilerProtocol
        :   The registered compiler callable.

    Raises:
    :   KeyError
        :   If no compiler with that name is registered.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [*CustomCompilerProtocol*](scikitplot.cython.CustomCompilerProtocol.html#scikitplot.cython.CustomCompilerProtocol "scikitplot.cython._custom_compiler.CustomCompilerProtocol")