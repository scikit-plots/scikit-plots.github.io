# CodeAwareFilter

class scikitplot.corpus.CodeAwareFilter(*prose=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_base.py#L749)
:   Keep code and timed text that are not blank; filter the rest as prose.

    The default filter of every reader. A document is kept when it holds a
    non-whitespace character and either its `section_type` is
    [`SectionType.CODE`](scikitplot.corpus.SectionType.html#scikitplot.corpus.SectionType.CODE "scikitplot.corpus.SectionType.CODE") (a block of source code, a notebook code cell
    or its output) or it carries a `timecode_start` (a subtitle cue, a
    transcript segment of audio or video): in code a short block is content,
    and in timed media a short cue (“Yes.”, “Okay.”) is part of what was
    said, which [`DefaultFilter`](scikitplot.corpus.DefaultFilter.html#scikitplot.corpus.DefaultFilter "scikitplot.corpus.DefaultFilter")’s word count would drop. Any other
    document is judged by *prose*. The rule follows the document, not the
    reader, so code or subtitles read from inside an archive are kept the
    same way.

    Parameters:
    :   **prose**FilterBase or None, optional
        :   The filter for documents that are not code. `None` (default):
            [`DefaultFilter`](scikitplot.corpus.DefaultFilter.html#scikitplot.corpus.DefaultFilter "scikitplot.corpus.DefaultFilter") with its defaults.

    Parameters:
    :   **prose** ([*FilterBase*](scikitplot.corpus.FilterBase.html#scikitplot.corpus.FilterBase "scikitplot.corpus._base.FilterBase"))

    **Examples**

    ```
    >>> f = CodeAwareFilter()
    >>> f.include(CorpusDocument.create("f.py", 0, "}", section_type=SectionType.CODE))
    True
    >>> f.include(CorpusDocument.create("f.txt", 0, "}"))
    False
    >>> f.include(
    ...     CorpusDocument.create(
    ...         "talk.srt", 0, "Yes.", timecode_start=1.0, timecode_end=1.5
    ...     )
    ... )
    True

    ```

    include(*doc*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_base.py#L793)
    :   Return `True` when *doc* is non-blank code or timed text, or prose *prose* keeps.

        Parameters:
        :   **doc** ([*CorpusDocument*](scikitplot.corpus.CorpusDocument.html#scikitplot.corpus.CorpusDocument "scikitplot.corpus._schema.CorpusDocument"))

        Return type:
        :   [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")

    prose: [FilterBase](scikitplot.corpus.FilterBase.html#scikitplot.corpus.FilterBase "scikitplot.corpus._base.FilterBase")