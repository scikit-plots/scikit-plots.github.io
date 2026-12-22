# SpawnedServer

class scikitplot.mlflow.SpawnedServer(*\_process*, *\_command*, *\_started\_at*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_server.py#L311)
:   Spawned MLflow server process state.

    Attributes:
    :   [`process`](#scikitplot.mlflow.SpawnedServer.process "scikitplot.mlflow.SpawnedServer.process")subprocess.Popen
        :   The underlying server process.

        [`command`](#scikitplot.mlflow.SpawnedServer.command "scikitplot.mlflow.SpawnedServer.command")list[str]
        :   The command used to launch the server.

    Parameters:
    :   * **\_process** ([*Popen*](https://docs.python.org/3/library/subprocess.html#subprocess.Popen "(in Python v3.15)"))
        * **\_command** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]*)
        * **\_started\_at** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))

    property command: [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]
    :   The command used to launch the server.

    property process: [Popen](https://docs.python.org/3/library/subprocess.html#subprocess.Popen "(in Python v3.15)")
    :   The underlying server process.

    read\_all\_output()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_server.py#L343)
    :   Read all remaining captured stdout (best-effort).

        Returns:
        :   str
            :   Captured output text, or an empty string.

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    property started\_at: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")
    :   Timestamp (time.time()) when the server was started.

    terminate()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_server.py#L359)
    :   Terminate the spawned process deterministically.

        Returns:
        :   None

        Return type:
        :   None

        **Notes**

        Cross-platform strict teardown:
        - POSIX: terminates the whole process group (start\_new\_session=True).
        - Windows: attempts CTRL\_BREAK\_EVENT for process group, then terminate/kill.