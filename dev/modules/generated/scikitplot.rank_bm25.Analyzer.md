# Analyzer[#](#analyzer "Link to this heading")

class scikitplot.rank\_bm25.Analyzer(**name**, **version='1'**, **language=None**, **stopwords=frozenset({})**, **stemmer=None**, **lowercase=True**, **normalization='NFKC'**, **strip\_accents=False**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/rank_bm25/_identity.py#L73)[#](#scikitplot.rank_bm25.Analyzer "Link to this definition")
:   How text becomes tokens, declared so a build can record it.

    Parameters:
    :   ****name****str
        :   Analyzer name, e.g. `"whitespace"`.

        ****version****str, optional
        :   Version of this analyzer’s behaviour. Bump it whenever the tokens it
            produces change, so an index built with the old behaviour is visibly a
            different build rather than silently the same one.

        ****language****str or None, optional
        :   Language tag the analysis assumes, when it assumes one.

        ****stopwords****frozenset of str, optional
        :   Tokens removed after splitting.

        ****stemmer****str or None, optional
        :   Name of the stemmer applied, if any. A name rather than a callable: a
            callable has no identity that survives the process.

        ****lowercase****bool, optional
        :   Whether text is case-folded before splitting: Unicode full case
            folding (`str.casefold`), so sharp s (U+00DF) and `"ss"` give one
            token and Greek final sigma folds to sigma. With `language` `"tr"`
            or `"az"` (any region, e.g. `"tr-TR"`) the Turkic mappings apply
            instead: `I` folds to dotless i (U+0131) and I with dot above
            (U+0130) to `i`.

        ****normalization****{“NFKC”, “NFC”} or None, optional
        :   Unicode normalization applied before and after folding. `"NFKC"`
            also unifies compatibility forms (full-width Latin letters become
            ASCII); `"NFC"` only composes; `None` applies none.

        ****strip\_accents****bool, optional
        :   Whether non-spacing marks are removed after canonical decomposition,
            for accent-insensitive matching: e with acute is `e`, and without a
            Turkic `language` a capital I with dot above folds to plain `i`,
            so the Turkish and English spellings of a name meet.

    Parameters:
    :   * ****name**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****version**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****language**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****stopwords**** ([**frozenset**](https://docs.python.org/3/builtins/stdtypes.html#frozenset "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**]**)
        * ****stemmer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****lowercase**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****normalization**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****strip\_accents**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))

    Notes

    ****User.**** Two indexes built with analyzers that share a fingerprint hold
    comparable frequencies. Two that do not, do not – whatever their class
    names say. `str.lower` is not folding: it leaves sharp s unchanged and
    turns I with dot above into `i` plus a combining dot (U+0307), so it
    cannot match `"istanbul"`. Text that mixes Turkish and other casing
    conventions matches across both only with `strip_accents=True`, which
    also removes the distinctions accents carry (s with cedilla is `s`).

    ****Developer.**** [`fold`](#scikitplot.rank_bm25.Analyzer.fold "scikitplot.rank_bm25.Analyzer.fold") is normalize, fold, then normalize again
    (and NFC after stripping when `normalization` is `None`); applied
    twice it gives the result of once, for every code point and every
    combination of options, on the Unicode data of Python 3.8 and 3.13. The
    Unicode data version is the running Python’s, so a character newer than
    it folds as itself; the fingerprint does not include that version.

    property fingerprint: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[#](#scikitplot.rank_bm25.Analyzer.fingerprint "Link to this definition")
    :   Full SHA-256 digest of the declared behaviour.

        Returns:
        :   str
            :   A 64-character hex digest, stable across processes because every
                part is a declared string and sets are sorted before hashing.

    fold(**text**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/rank_bm25/_identity.py#L227)[#](#scikitplot.rank_bm25.Analyzer.fold "Link to this definition")
    :   Normalize, case-fold and strip accents from `text` as declared.

        Parameters:
        :   ****text****str
            :   Text to fold.

        Returns:
        :   str
            :   The folded text; `fold(fold(text)) == fold(text)`.

        Parameters:
        :   ****text**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

        Examples

        Try it in your browser!
        ```
        >>> from scikitplot.rank_bm25 import Analyzer
        >>> Analyzer("words").fold("Straße ＡＢＣ")
        'strasse abc'
        >>> Analyzer("words", language="tr").fold("İstanbul ISPARTA")
        'istanbul ısparta'
        >>> Analyzer("words", strip_accents=True).fold(
        ...     "Café İstanbul ISTANBUL"
        ... )
        'cafe istanbul istanbul'

        ```
        Go BackOpen In Tab

    language: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.rank_bm25.Analyzer.language "Link to this definition")

    lowercase: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True[#](#scikitplot.rank_bm25.Analyzer.lowercase "Link to this definition")

    name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/rank_bm25/_identity.py#L73)[#](#scikitplot.rank_bm25.Analyzer.name "Link to this definition")

    normalization: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = 'NFKC'[#](#scikitplot.rank_bm25.Analyzer.normalization "Link to this definition")

    stemmer: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None[#](#scikitplot.rank_bm25.Analyzer.stemmer "Link to this definition")

    stopwords: [frozenset](https://docs.python.org/3/builtins/stdtypes.html#frozenset "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")] = frozenset({})[#](#scikitplot.rank_bm25.Analyzer.stopwords "Link to this definition")

    strip\_accents: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False[#](#scikitplot.rank_bm25.Analyzer.strip_accents "Link to this definition")

    tokenize(**text**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/rank_bm25/_identity.py#L273)[#](#scikitplot.rank_bm25.Analyzer.tokenize "Link to this definition")
    :   Split `text` into tokens, applying what this analyzer declares.

        Parameters:
        :   ****text****str
            :   Text to analyse.

        Returns:
        :   list of str
            :   Tokens, in order.

        Parameters:
        :   ****text**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]

        Notes

        ****Developer.**** The declaration drives the behaviour rather than
        describing it from a distance. A declared field that did not affect the
        tokens would make the fingerprint a claim about nothing.

        `stemmer` is recorded but not applied here: this module carries no
        stemming implementation, and pretending to apply one would be worse than
        declaring that a build used it.

    version: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = '1'[#](#scikitplot.rank_bm25.Analyzer.version "Link to this definition")