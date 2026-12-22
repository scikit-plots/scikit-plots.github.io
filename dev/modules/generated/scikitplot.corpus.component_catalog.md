# component\_catalog

scikitplot.corpus.component\_catalog()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_catalog.py#L360)
:   Build a snapshot of every registered component.

    Returns:
    :   ComponentCatalog

    Return type:
    :   [*ComponentCatalog*](scikitplot.corpus.ComponentCatalog.html#scikitplot.corpus.ComponentCatalog "scikitplot.corpus._catalog.ComponentCatalog")

    **Notes**

    Never raises. A registry that cannot be imported contributes nothing rather
    than failing the whole catalog, so a partially-installed environment can
    still ask what it has – but it is recorded as broken rather than as empty,
    and [`ComponentCatalog.discovery_failures`](scikitplot.corpus.ComponentCatalog.html#scikitplot.corpus.ComponentCatalog.discovery_failures "scikitplot.corpus.ComponentCatalog.discovery_failures") returns it. A source that
    could not be consulted is not an answer about components.

    **Examples**

    ```
    >>> catalog = component_catalog()
    >>> "index" in catalog.categories()
    True

    ```