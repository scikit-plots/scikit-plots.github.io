# ASRRequest

class scikitplot.corpus.ASRRequest(*media\_path*, *model\_size*, *language*, *component*, *include\_confidence=False*, *allow\_network=True*, *allow\_download=True*, *policy\_name='resilient'*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_readers/_whisper.py#L56)
:   Stable immutable request passed to user-provided ASR backends.

    `allow_network` and `allow_download` communicate orchestration policy to
    trusted custom backends; they are requirements, not suggestions, when a
    backend declares itself `offline_capable`. `policy_name` is provenance
    for diagnostics and backend-specific tuning, not an authorization token.

    Parameters:
    :   * **media\_path** (*Path*)
        * **model\_size** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **language** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **component** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **include\_confidence** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **allow\_network** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **allow\_download** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **policy\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    allow\_download: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    allow\_network: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    component: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_readers/_whisper.py#L56)

    include\_confidence: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    language: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_readers/_whisper.py#L56)

    media\_path: Path[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_readers/_whisper.py#L56)

    model\_size: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/corpus/_readers/_whisper.py#L56)

    policy\_name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'resilient'

## Gallery examples

![](../../_images/sphx_glr_plot_corpus_backend_policy_script_thumb.png)

[Customize Corpus backends and readiness policies](../../auto_examples/corpus/plot_corpus_backend_policy_script.html)

Customize Corpus backends and readiness policies