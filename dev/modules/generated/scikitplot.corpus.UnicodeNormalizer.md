# UnicodeNormalizer[#](#unicodenormalizer "Link to this heading")

class scikitplot.corpus.UnicodeNormalizer(**form='NFC'**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/corpus/_normalizers/_normalizer.py#L259)[#](#scikitplot.corpus.UnicodeNormalizer "Link to this definition")
:   Apply Unicode normalisation (NFC, NFD, NFKC, or NFKD).

    Parameters:
    :   ****form****{"NFC", "NFD", "NFKC", "NFKD"}, optional
        :   Unicode normalisation form. `NFKC` is recommended for NLP
            (decomposes ligatures, expands compatibility characters).
            Default: `\"NFC\"`.

    Parameters:
    :   ****form**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Examples

    Try it in your browser!
    ```
    >>> from scikitplot.corpus._normalizers import UnicodeNormalizer
    >>> norm = UnicodeNormalizer(form="NFKC")
    >>> from scikitplot.corpus._schema import CorpusDocument
    >>> doc = CorpusDocument.create("f.txt", 0, "ﬁle")  # fi ligature
    >>> norm.normalize_doc(doc).normalized_text
    'file'

    ```
    Go BackOpen In Tab

    normalize\_doc(**doc**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/corpus/_normalizers/_normalizer.py#L226)[#](#scikitplot.corpus.UnicodeNormalizer.normalize_doc "Link to this definition")
    :   Apply [`normalize_text`](scikitplot.corpus.normalize_text.html#scikitplot.corpus.normalize_text "scikitplot.corpus.normalize_text") to the document.

        Parameters:
        :   ****doc****CorpusDocument
            :   Input document.

        Returns:
        :   CorpusDocument
            :   New instance with `normalized_text` updated. `text` is never
                modified.

        Parameters:
        :   ****doc**** ([**CorpusDocument**](scikitplot.corpus.CorpusDocument.html#scikitplot.corpus.CorpusDocument "scikitplot.corpus.CorpusDocument"))

        Return type:
        :   [CorpusDocument](scikitplot.corpus.CorpusDocument.html#scikitplot.corpus.CorpusDocument "scikitplot.corpus.CorpusDocument")

    normalize\_text(**text**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/corpus/_normalizers/_normalizer.py#L290)[#](#scikitplot.corpus.UnicodeNormalizer.normalize_text "Link to this definition")
    :   Apply Unicode normalisation to the text.

        Parameters:
        :   ****text****str
            :   The text to normalise.

        Returns:
        :   str

        Parameters:
        :   ****text**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

## Gallery examples[#](#gallery-examples "Link to this heading")

![](../../_images/sphx_glr_plot_corpus_who_per_file_script_thumb.png)

[Build a Multi-Source WHO Corpus](../../auto_examples/corpus/plot_corpus_who_per_file_script.html)

Build a Multi-Source WHO Corpus