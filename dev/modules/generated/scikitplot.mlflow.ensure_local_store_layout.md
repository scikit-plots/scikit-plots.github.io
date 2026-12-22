# ensure\_local\_store\_layout

scikitplot.mlflow.ensure\_local\_store\_layout(*\**, *backend\_store\_uri*, *default\_artifact\_root*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_project.py#L473)
:   Ensure local backend/artifact directories exist.

    Parameters:
    :   **backend\_store\_uri**str or None
        :   Backend store URI or path.

        **default\_artifact\_root**str or None
        :   Default artifact root URI or path.

    Returns:
    :   None

    Parameters:
    :   * **backend\_store\_uri** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **default\_artifact\_root** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

    Return type:
    :   None

    **Notes**

    This function only creates directories for local filesystem locations.
    Remote stores (s3://, gs://, dbfs:/, http(s)://) are not touched.