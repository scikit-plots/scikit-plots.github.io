# get\_workflow\_path

scikitplot.cython.get\_workflow\_path(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cython/_templates_api.py#L827)
:   Resolve a workflow name to its on-disk folder path.

    Parameters:
    :   **name**str
        :   Workflow folder name.

    Returns:
    :   pathlib.Path
        :   Workflow directory path.

    Raises:
    :   FileNotFoundError
        :   If the workflow does not exist.

    Parameters:
    :   **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")