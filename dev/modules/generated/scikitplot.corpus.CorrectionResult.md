# CorrectionResult

class scikitplot.corpus.CorrectionResult(*query*, *verdict*, *rounds*, *hits*, *stop\_reason*, *errors=()*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L322)
:   The returned hits, the verdict, and every round.

    Iterating it yields the hits, so it is read like a search response.

    Parameters:
    :   **query**str
        :   The query as given.

        **verdict**CorrectionVerdict
        :   What the retrieval came to.

        **rounds**tuple of CorrectionRound
        :   Every round run, in order.

        **hits**tuple
        :   The accepted round’s hits; the fused ambiguous rounds’ hits for
            `partial`; none for `abstained`.

        **stop\_reason**str
        :   `"accepted"`, `"max_rounds"`, `"no_rewrite"` (the rewrite
            proposed no new query), `"deadline"` or `"rewrite_failed"`.

        **errors**tuple of ErrorRecord, default=()
        :   Every error: a round whose search failed or whose response was not
            complete, a grader or rewrite that failed, a fusion that could not
            run, the deadline.

    Parameters:
    :   * **query** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **verdict** ([*CorrectionVerdict*](scikitplot.corpus.CorrectionVerdict.html#scikitplot.corpus.CorrectionVerdict "scikitplot.corpus._correction.CorrectionVerdict"))
        * **rounds** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*CorrectionRound*](scikitplot.corpus.CorrectionRound.html#scikitplot.corpus.CorrectionRound "scikitplot.corpus._correction.CorrectionRound")*,* *...**]*)
        * **hits** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*,* *...**]*)
        * **stop\_reason** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **errors** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*ErrorRecord*](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")*,* *...**]*)

    error\_records()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L386)
    :   Return the errors, as a search response does.

        Return type:
        :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[*ErrorRecord*](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")]

    errors: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[ErrorRecord](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord"), ...] = ()

    hits: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"), ...][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L322)

    query: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L322)

    rounds: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[CorrectionRound](scikitplot.corpus.CorrectionRound.html#scikitplot.corpus.CorrectionRound "scikitplot.corpus._correction.CorrectionRound"), ...][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L322)

    property status: [RetrievalStatus](scikitplot.corpus.RetrievalStatus.html#scikitplot.corpus.RetrievalStatus "scikitplot.corpus._retrieval.RetrievalStatus")
    :   Return the status a search response would have.

        Returns:
        :   RetrievalStatus
            :   `cancelled` when every round was cancelled (no hit is then
                returned: a cancelled round is not graded); `degraded` when any
                error was recorded (every incomplete round response records
                one); otherwise `success` with hits and `empty` without.

    stop\_reason: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L322)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L390)
    :   Return a JSON-compatible mapping.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    verdict: [CorrectionVerdict](scikitplot.corpus.CorrectionVerdict.html#scikitplot.corpus.CorrectionVerdict "scikitplot.corpus._correction.CorrectionVerdict")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_correction.py#L322)