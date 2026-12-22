# StorageConfig

class scikitplot.corpus.StorageConfig(*backend=StorageBackend.MEMORY*, *collection\_name='corpus'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L561)
:   Abstract base configuration for storage backend implementations.

    Parameters:
    :   **backend**StorageBackend
        :   Target storage system.

        **collection\_name**str
        :   Name of the collection / table / index to write to.

    Parameters:
    :   * **backend** ([*StorageBackend*](scikitplot.corpus.StorageBackend.html#scikitplot.corpus.StorageBackend "scikitplot.corpus._types.StorageBackend"))
        * **collection\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    backend: [StorageBackend](scikitplot.corpus.StorageBackend.html#scikitplot.corpus.StorageBackend "scikitplot.corpus._types.StorageBackend") = 'memory'[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_types.py#L)

    collection\_name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'corpus'