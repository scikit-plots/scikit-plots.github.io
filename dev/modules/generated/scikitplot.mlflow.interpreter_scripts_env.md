# interpreter\_scripts\_env[#](#interpreter-scripts-env "Link to this heading")

scikitplot.mlflow.interpreter\_scripts\_env(**env=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/mlflow/_server.py#L66)[#](#scikitplot.mlflow.interpreter_scripts_env "Link to this definition")
:   Return a copy of **env** with this interpreter’s scripts folder first on `PATH`.

    Parameters:
    :   ****env****Mapping[str, str] or None, default=None
        :   Environment to copy; `None` copies [`os.environ`](https://docs.python.org/3/library/os.html#os.environ "(in Python v3.15)"). Not modified.

    Returns:
    :   dict[str, str]
        :   The copy. Its `PATH` starts with the folders where `pip` installed
            this interpreter’s console scripts (`bin`, or `Scripts` on
            Windows), each one only if it exists and is not on `PATH` already.

    Parameters:
    :   ****env**** ([**Mapping**](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**]** **|** **None**)

    Return type:
    :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]

    Notes

    ****User notes.**** This is what activating a virtual environment does to
    `PATH`, for one child process only. [`spawn_server`](scikitplot.mlflow.spawn_server.html#scikitplot.mlflow.spawn_server "scikitplot.mlflow.spawn_server") applies it
    itself for MLflow releases before 2.8.0, which start `gunicorn` (or
    `waitress-serve` on Windows) from `PATH`: without it a managed server
    fails when the environment is not activated, as in many IDEs and Jupyter
    kernels. Use it for your own subprocesses the same way, for example
    `subprocess.run(cmd, env=interpreter_scripts_env())`.

    ****Developer notes.**** Idempotent: a folder already on `PATH` is not
    added again, and nothing is removed or reordered. Only folders of the
    running interpreter are added, the same trust as [`sys.executable`](https://docs.python.org/3/library/sys.html#sys.executable "(in Python v3.15)")
    itself. On Windows the existing `PATH` key keeps its spelling
    (`Path`) and folders are compared case-insensitively
    ([`os.path.normcase`](https://docs.python.org/3/library/os.path.html#os.path.normcase "(in Python v3.15)")).

    Examples

    Try it in your browser!
    ```
    >>> from scikitplot.mlflow import interpreter_scripts_env
    >>> env = interpreter_scripts_env({"PATH": "/usr/bin"})
    >>> env["PATH"].endswith("/usr/bin")
    True
    >>> interpreter_scripts_env(env) == env
    True

    ```
    Go BackOpen In Tab