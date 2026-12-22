# ParagraphChunkerConfig

class scikitplot.corpus.ParagraphChunkerConfig(*min\_length=0*, *max\_length=None*, *overlap=0*, *strip\_whitespace=True*, *include\_offsets=True*, *merge\_short=False*, *multilang\_config=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_chunkers/_paragraph.py#L80)
:   Configuration for [`ParagraphChunker`](scikitplot.corpus.ParagraphChunker.html#scikitplot.corpus.ParagraphChunker "scikitplot.corpus.ParagraphChunker").

    Parameters:
    :   **min\_length**int
        :   Minimum character length to retain a paragraph.

        **max\_length**int or None
        :   Maximum character length. Paragraphs exceeding this are split
            at sentence boundaries (`[.!?]`). `None` disables the limit.

        **overlap**int
        :   Number of preceding paragraphs prepended as context.

        **strip\_whitespace**bool
        :   Strip leading/trailing whitespace from each paragraph.

        **include\_offsets**bool
        :   Compute and store character offsets.

        **merge\_short**bool
        :   Merge consecutive short paragraphs (below *min\_length*) into
            one block instead of discarding them.

    Parameters:
    :   * **min\_length** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **max\_length** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") *|* *None*)
        * **overlap** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **strip\_whitespace** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **include\_offsets** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **merge\_short** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **multilang\_config** ([*MultilangConfig*](scikitplot.corpus.MultilangConfig.html#scikitplot.corpus.MultilangConfig "scikitplot.corpus._chunkers._multilang_mixin.MultilangConfig") *|* *None*)

    include\_offsets: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    max\_length: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    merge\_short: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    min\_length: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    multilang\_config: [MultilangConfig](scikitplot.corpus.MultilangConfig.html#scikitplot.corpus.MultilangConfig "scikitplot.corpus._chunkers._multilang_mixin.MultilangConfig") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    overlap: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    strip\_whitespace: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

## Gallery examples

![](../../_images/sphx_glr_plot_corpus_fluent_corpus_script_thumb.png)

[Configure Corpus with FluentCorpus](../../auto_examples/corpus/plot_corpus_fluent_corpus_script.html)

Configure Corpus with FluentCorpus![](../../_images/sphx_glr_plot_corpus_fluent_hamlet_retrieval_script_thumb.png)

[Build and Search a Hamlet Corpus, Step by Step](../../auto_examples/corpus/plot_corpus_fluent_hamlet_retrieval_script.html)

Build and Search a Hamlet Corpus, Step by Step