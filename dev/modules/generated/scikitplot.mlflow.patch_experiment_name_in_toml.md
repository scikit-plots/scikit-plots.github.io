# patch\_experiment\_name\_in\_toml

scikitplot.mlflow.patch\_experiment\_name\_in\_toml(*path*, *\**, *experiment\_name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_workflow.py#L184)
:   Patch `experiment_name = ...` in a TOML config deterministically.

    Parameters:
    :   **path**pathlib.Path
        :   TOML config path.

        **experiment\_name**str
        :   New experiment name.

    Raises:
    :   ValueError
        :   If the TOML file does not contain an experiment\_name assignment.

    Parameters:
    :   * **path** ([*Path*](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
        * **experiment\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   None