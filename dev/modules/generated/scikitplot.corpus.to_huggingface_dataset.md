# to\_huggingface\_dataset

scikitplot.corpus.to\_huggingface\_dataset(*documents*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_adapters.py#L385)
:   Convert documents to a HuggingFace `Dataset`.

    Parameters:
    :   **documents**Sequence[CorpusDocument]
        :   Source documents.

    Returns:
    :   datasets.Dataset or dict[str, list]
        :   HuggingFace Dataset. Falls back to a column-dict if
            `datasets` is not installed.

    Parameters:
    :   **documents** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)

    Return type:
    :   [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")

    **Notes**

    **User note:** Directly usable for fine-tuning or upload:

    ```
    ds = to_huggingface_dataset(docs)
    ds.push_to_hub("my-org/my-corpus")

    ```

## Gallery examples

![](../../_images/sphx_glr_plot_corpus_who_per_file_script_thumb.png)

[Build a Multi-Source WHO Corpus](../../auto_examples/corpus/plot_corpus_who_per_file_script.html)

Build a Multi-Source WHO Corpus