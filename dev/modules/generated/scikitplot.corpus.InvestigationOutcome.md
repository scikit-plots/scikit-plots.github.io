# InvestigationOutcome

class scikitplot.corpus.InvestigationOutcome(*status*, *stop\_reason*, *hits=()*, *signals=None*, *session=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_agentic.py#L472)
:   The result of a bounded investigation.

    Parameters:
    :   * **status** ([*InvestigationStatus*](scikitplot.corpus.InvestigationStatus.html#scikitplot.corpus.InvestigationStatus "scikitplot.corpus._agentic.InvestigationStatus"))
        * **stop\_reason** ([*StopReason*](scikitplot.corpus.StopReason.html#scikitplot.corpus.StopReason "scikitplot.corpus._agentic.StopReason"))
        * **hits** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*,* *...**]*)
        * **signals** ([*SufficiencySignals*](scikitplot.corpus.SufficiencySignals.html#scikitplot.corpus.SufficiencySignals "scikitplot.corpus._agentic.SufficiencySignals") *|* *None*)
        * **session** ([*AgenticRetrievalSession*](scikitplot.corpus.AgenticRetrievalSession.html#scikitplot.corpus.AgenticRetrievalSession "scikitplot.corpus._agentic.AgenticRetrievalSession") *|* *None*)

    hits: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"), ...] = ()

    session: [AgenticRetrievalSession](scikitplot.corpus.AgenticRetrievalSession.html#scikitplot.corpus.AgenticRetrievalSession "scikitplot.corpus._agentic.AgenticRetrievalSession") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    signals: [SufficiencySignals](scikitplot.corpus.SufficiencySignals.html#scikitplot.corpus.SufficiencySignals "scikitplot.corpus._agentic.SufficiencySignals") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    status: [InvestigationStatus](scikitplot.corpus.InvestigationStatus.html#scikitplot.corpus.InvestigationStatus "scikitplot.corpus._agentic.InvestigationStatus")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_agentic.py#L472)

    stop\_reason: [StopReason](scikitplot.corpus.StopReason.html#scikitplot.corpus.StopReason "scikitplot.corpus._agentic.StopReason")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_agentic.py#L472)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_agentic.py#L482)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]