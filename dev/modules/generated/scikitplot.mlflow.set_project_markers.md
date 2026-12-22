# set\_project\_markers

scikitplot.mlflow.set\_project\_markers(*markers*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_project.py#L241)
:   Set the module default markers.

    Parameters:
    :   **markers**sequence[str] or None
        :   New default markers. If None, resets to [`DEFAULT_PROJECT_MARKERS`](scikitplot.mlflow.DEFAULT_PROJECT_MARKERS.html#scikitplot.mlflow.DEFAULT_PROJECT_MARKERS "scikitplot.mlflow.DEFAULT_PROJECT_MARKERS").

    Parameters:
    :   **markers** ([*Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]* *|* *None*)

    Return type:
    :   None

    **Notes**

    This affects only calls that do not pass `markers=` and do not override via config/env.
    Prefer the context manager [`project_markers`](scikitplot.mlflow.project_markers.html#scikitplot.mlflow.project_markers "scikitplot.mlflow.project_markers") in automation pipelines and tests.