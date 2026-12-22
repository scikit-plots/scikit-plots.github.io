# FixedWindowChunkerConfig

class scikitplot.corpus.FixedWindowChunkerConfig(*window\_size=512*, *step\_size=256*, *unit=WindowUnit.CHARS*, *min\_length=10*, *include\_offsets=True*, *strip\_whitespace=True*, *multilang\_config=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_fixed_window.py#L96)
:   Configuration for [`FixedWindowChunker`](scikitplot.corpus.FixedWindowChunker.html#scikitplot.corpus.FixedWindowChunker "scikitplot.corpus.FixedWindowChunker").

    Parameters:
    :   **window\_size**int
        :   Size of each chunk in *unit* units.

        **step\_size**int
        :   Stride between consecutive chunk starts. `step_size == window_size`
            gives non-overlapping chunks. `step_size < window_size` gives
            sliding-window overlap.

        **unit**WindowUnit
        :   Measurement unit: `CHARS` (default) or `TOKENS`.

        **min\_length**int
        :   Minimum character length to keep the last (possibly partial) chunk.

        **include\_offsets**bool
        :   Compute and store character offsets.

        **strip\_whitespace**bool
        :   Strip leading/trailing whitespace from each chunk.

    Parameters:
    :   * **window\_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **step\_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **unit** ([*WindowUnit*](scikitplot.corpus.WindowUnit.html#scikitplot.corpus.WindowUnit "scikitplot.corpus._chunkers._fixed_window.WindowUnit"))
        * **min\_length** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **include\_offsets** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **strip\_whitespace** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **multilang\_config** ([*MultilangConfig*](scikitplot.corpus.MultilangConfig.html#scikitplot.corpus.MultilangConfig "scikitplot.corpus._chunkers._multilang_mixin.MultilangConfig") *|* *None*)

    include\_offsets: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    min\_length: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10

    multilang\_config: [MultilangConfig](scikitplot.corpus.MultilangConfig.html#scikitplot.corpus.MultilangConfig "scikitplot.corpus._chunkers._multilang_mixin.MultilangConfig") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    step\_size: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 256

    strip\_whitespace: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    unit: [WindowUnit](scikitplot.corpus.WindowUnit.html#scikitplot.corpus.WindowUnit "scikitplot.corpus._chunkers._fixed_window.WindowUnit") = 'chars'[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_chunkers/_fixed_window.py#L)

    window\_size: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 512

## Gallery examples

![](../../_images/sphx_glr_plot_corpus_knowledge_script_thumb.png)

[Compare Corpus Chunking Strategies on OCR Text](../../auto_examples/corpus/plot_corpus_knowledge_script.html)

Compare Corpus Chunking Strategies on OCR Text