# bridge\_chunker

scikitplot.corpus.bridge\_chunker(*chunker*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_chunker_bridge.py#L525)
:   Wrap *chunker* in a bridge if it is a new-style chunker.

    Parameters:
    :   **chunker**object
        :   Either a `ChunkerBase` subclass (returned as-is) or a
            new-style chunker (wrapped in the appropriate bridge).

    Returns:
    :   ChunkerBridge or object
        :   The bridged chunker, or the original if no bridge is needed.

    Parameters:
    :   **chunker** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

    Return type:
    :   [*ChunkerBridge*](scikitplot.corpus.ChunkerBridge.html#scikitplot.corpus.ChunkerBridge "scikitplot.corpus._chunkers._chunker_bridge.ChunkerBridge") | [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")

    **Examples**

    ```
    >>> from scikitplot.corpus._chunkers import SentenceChunker
    >>> bridged = bridge_chunker(SentenceChunker())
    >>> hasattr(bridged, "strategy")
    True
    >>> [
    ...     chunk.text
    ...     for chunk in bridged.chunk("Hello world. Goodbye.", metadata={}).chunks
    ... ]
    ['Hello world.', 'Goodbye.']

    ```