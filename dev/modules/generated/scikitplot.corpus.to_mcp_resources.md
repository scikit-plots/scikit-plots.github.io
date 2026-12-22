# to\_mcp\_resources

scikitplot.corpus.to\_mcp\_resources(*documents*, *\**, *uri\_prefix='corpus://'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_adapters.py#L271)
:   Convert documents to MCP `resources/read` response format.

    Parameters:
    :   **documents**Sequence[CorpusDocument]
        :   Source documents.

        **uri\_prefix**str, optional
        :   URI prefix for resource identifiers.

    Returns:
    :   list[dict[str, Any]]
        :   MCP-compatible resource objects with `uri`, `name`,
            `mimeType`, `text`, and `metadata` keys.

    Parameters:
    :   * **documents** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)
        * **uri\_prefix** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]]

    **Notes**

    **User note:** These resources can be served by any MCP server
    implementation. The URI scheme `corpus://{doc_id}` provides
    unique addressability for each chunk.

    **References**

    [1]

    Model Context Protocol specification,
    <https://modelcontextprotocol.io/>

## Gallery examples

![](../../_images/sphx_glr_plot_corpus_who_per_file_script_thumb.png)

[Build a Multi-Source WHO Corpus](../../auto_examples/corpus/plot_corpus_who_per_file_script.html)

Build a Multi-Source WHO Corpus