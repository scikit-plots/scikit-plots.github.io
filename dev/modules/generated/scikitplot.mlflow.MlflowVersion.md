# MlflowVersion

class scikitplot.mlflow.MlflowVersion(*raw=''*, *major=0*, *minor=0*, *patch=0*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/mlflow/_utils.py#L28)
:   Parsed MLflow version.

    Parameters:
    :   **raw**str
        :   Raw version string from package metadata.

        **major**int
        :   Major component.

        **minor**int
        :   Minor component.

        **patch**int
        :   Patch component.

    Parameters:
    :   * **raw** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **major** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **minor** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **patch** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

    **Notes**

    This parser is intentionally conservative: it extracts the first three numeric
    components from the version string. Pre-release/build metadata is ignored for
    compatibility checks.

    major: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    minor: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    patch: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    raw: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = ''

    property triple: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")]
    :   Return (major, minor, patch).