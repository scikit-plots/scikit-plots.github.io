# transcribe\_whisper[#](#transcribe-whisper "Link to this heading")

scikitplot.corpus.transcribe\_whisper(**media\_path**, **model\_size**, **language**, **\***, **component**, **logger**, **strict=False**, **faster\_model\_kwargs=None**, **faster\_transcribe\_kwargs=None**, **include\_confidence=False**, **report=None**, **policy=None**, **custom\_backends=()**, **capability\_registry=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/corpus/_readers/_whisper.py#L407)[#](#scikitplot.corpus.transcribe_whisper "Link to this definition")
:   Transcribe media with a shared, policy-driven ASR backend chain.

    Preflight and execution are built from the same candidate factory. Runtime
    failures therefore cannot silently change the order/readiness contract that
    [`plan_whisper_backends`](scikitplot.corpus.plan_whisper_backends.html#scikitplot.corpus.plan_whisper_backends "scikitplot.corpus.plan_whisper_backends") reports.

    Parameters:
    :   * ****media\_path**** (**Path**)
        * ****model\_size**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****language**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****component**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****logger**** (**Any**)
        * ****strict**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****faster\_model\_kwargs**** ([**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** **Any****]** **|** **None**)
        * ****faster\_transcribe\_kwargs**** ([**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** **Any****]** **|** **None**)
        * ****include\_confidence**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****report**** (**Callable****[****[**[**BackendOutcome**](scikitplot.corpus.BackendOutcome.html#scikitplot.corpus.BackendOutcome "scikitplot.corpus.BackendOutcome")**[**[**list**](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")**[**[**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** **Any****]****]****]****]****,** **None****]** **|** **None**)
        * ****policy**** ([**BackendPolicy**](scikitplot.corpus.BackendPolicy.html#scikitplot.corpus.BackendPolicy "scikitplot.corpus.BackendPolicy") **|** [**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **Mapping****[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** **Any****]** **|** **None**)
        * ****custom\_backends**** (**Sequence****[**[**ASRBackend**](scikitplot.corpus.ASRBackend.html#scikitplot.corpus.ASRBackend "scikitplot.corpus.ASRBackend")**]**)
        * ****capability\_registry**** ([**CapabilityRegistry**](scikitplot.corpus.CapabilityRegistry.html#scikitplot.corpus.CapabilityRegistry "scikitplot.corpus.CapabilityRegistry") **|** **None**)

    Return type:
    :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), Any]]