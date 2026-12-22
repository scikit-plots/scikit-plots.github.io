# EnvSnapshot

class scikitplot.mlflow.EnvSnapshot(*\_data*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_env.py#L26)
:   Full snapshot of process environment for strict restoration.

    Attributes:
    :   [`data`](#scikitplot.mlflow.EnvSnapshot.data "scikitplot.mlflow.EnvSnapshot.data")dict[str, str]
        :   A copy of the full environment mapping.

    Parameters:
    :   **\_data** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)

    **Notes**

    Restoration clears the current environment first to remove any session-added keys.

    classmethod capture()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_env.py#L48)
    :   Capture the current process environment mapping.

        Returns:
        :   EnvSnapshot
            :   Captured environment snapshot.

        Return type:
        :   Self

    property data: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]
    :   A copy of the full environment mapping.

    restore()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_env.py#L60)
    :   Restore the environment exactly to the captured snapshot.

        Returns:
        :   None

        Return type:
        :   None