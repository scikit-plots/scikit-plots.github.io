# generate\_markdown\_files

scikitplot.\_externals.\_sphinx\_ext.\_sphinx\_ai\_assistant.generate\_markdown\_files(*app*, *exception*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/_externals/_sphinx_ext/_sphinx_ai_assistant/__init__.py#L4978)
:   Post-build hook: generate `.md` companions for every `.html` file.

    Registered with Sphinx’s `build-finished` event in `setup`.
    Processing is parallelised via [`concurrent.futures.ProcessPoolExecutor`](https://docs.python.org/3/library/concurrent.futures.html#concurrent.futures.ProcessPoolExecutor "(in Python v3.15)").

    Parameters:
    :   **app**sphinx.application.Sphinx
        :   The active Sphinx application instance.

        **exception**Exception or None
        :   Any exception raised during the build; when not `None` this hook
            exits immediately without generating files.

    Returns:
    :   None

    Raises:
    :   None
        :   All per-file errors are logged as warnings; the hook never raises.

    Parameters:
    :   * **app** (*Sphinx*)
        * **exception** ([*Exception*](https://docs.python.org/3/builtins/exceptions.html#Exception "(in Python v3.15)") *|* *None*)

    Return type:
    :   None