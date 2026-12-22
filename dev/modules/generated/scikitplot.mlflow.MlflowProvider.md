# MlflowProvider

class scikitplot.mlflow.MlflowProvider(*module*, *version=None*, *client\_factory=None*, *artifact\_downloader=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_custom.py#L31)
:   A customizable provider for MLflow-like libraries.

    This class acts as an abstraction layer to support inconsistent MLflow
    versions, internal wrappers, or alternative tracking libraries that
    mimic the MLflow API. By defining a custom provider, you can override
    how modules are imported, clients are instantiated, and artifacts are downloaded.

    Parameters:
    :   **module**Any
        :   The custom MLflow-like module object (can be a mock or wrapper).

        **version**str or None, default=None
        :   A static version string to bypass dynamic package resolution.

        **client\_factory**Callable[[str, str | None], Any] or None, default=None
        :   A callable taking (tracking\_uri, registry\_uri) and returning an MLflow client.

        **artifact\_downloader**Callable[…, str] or None, default=None
        :   A callable mimicking `mlflow.artifacts.download_artifacts`.

    Parameters:
    :   * **module** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **version** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **client\_factory** ([*Callable*](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")*[**[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None**]**,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]* *|* *None*)
        * **artifact\_downloader** ([*Callable*](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")*[**[**...**]**,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]* *|* *None*)

    artifact\_downloader: [Callable](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")[[...], [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    client\_factory: [Callable](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")[[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")], [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    get\_artifact\_downloader(*client*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_custom.py#L71)
    :   Resolve the artifact download callable.

        Parameters:
        :   **client** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

        Return type:
        :   [*Callable*](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")[[…], [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]

    get\_client(*tracking\_uri*, *registry\_uri=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_custom.py#L58)
    :   Instantiate the MLflow-like client.

        Parameters:
        :   * **tracking\_uri** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * **registry\_uri** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

        Return type:
        :   [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")

    module: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/mlflow/_custom.py#L31)

    version: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None