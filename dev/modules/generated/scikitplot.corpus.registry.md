# registry

scikitplot.corpus.registry = ComponentRegistry(chunkers=0, filters=0, readers=0, normalizers=0)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_registry/_registry.py#L)
:   Central look-up table for corpus pipeline components.

    Stores class references (not instances) for four component types:
    chunkers, filters, readers, and normalizers. Callers retrieve a class
    and instantiate it with their own parameters.

    **Notes**

    The module-level `registry` singleton is pre-populated with all
    built-in components via `register_builtins`. Third-party
    packages can register additional components after import.

    **Examples**

    ```
    >>> from scikitplot.corpus._registry import registry
    >>> registry.register_builtins()
    >>> chunker = registry.build_chunker("paragraph", min_length=20)
    >>> type(chunker).__name__, chunker.config.min_length
    ('ParagraphChunker', 20)

    ```