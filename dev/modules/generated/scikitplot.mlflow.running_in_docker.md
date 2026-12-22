# running\_in\_docker

scikitplot.mlflow.running\_in\_docker()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_container.py#L19)
:   Detect whether the current process is running in a Docker container.

    Returns:
    :   bool
        :   True if the file `/.dockerenv` exists, else False.

    Return type:
    :   [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")

    **Notes**

    This check is intentionally strict and deterministic:
    - It relies only on `/.dockerenv` (common in Docker containers).
    - It does not attempt cgroup inference or other heuristics.