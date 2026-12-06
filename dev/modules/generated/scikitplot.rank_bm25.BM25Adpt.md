# BM25Adpt[#](#bm25adpt "Link to this heading")

class scikitplot.rank\_bm25.BM25Adpt(**corpus**, **tokenizer=None**, **b=0.3**, **k1\_min=0.001**, **k1\_max=10.0**, **k1\_fallback=0.001**, **doc\_ids=None**, **workers=None**, **backend='auto'**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L2104)[#](#scikitplot.rank_bm25.BM25Adpt "Link to this definition")
:   BM25-Adpt: `k1` and term weight estimated per term by information gain.

    Parameters:
    :   ****corpus, tokenizer, doc\_ids, workers, backend****
        :   As for [`BM25`](scikitplot.rank_bm25.BM25.html#scikitplot.rank_bm25.BM25 "scikitplot.rank_bm25.BM25").

        ****b****float, optional
        :   Length-normalisation strength, in `[0, 1]`. The default is the
            value the variant was evaluated with.

        ****k1\_min, k1\_max****float, optional
        :   Interval the per-term fit searches, `0 < k1_min < k1_max`.

        ****k1\_fallback****float, optional
        :   `k1` of a term whose fit is undefined, `> 0`.

    Attributes:
    :   [`term_k1`](#scikitplot.rank_bm25.BM25Adpt.term_k1 "scikitplot.rank_bm25.BM25Adpt.term_k1")mapping of str to float
        :   Mapping of str to float: The estimated `k1` of every term (read-only).

        ****idf****dict of str to float
        :   The information gain `G_1` of every term, used in place of an idf.

    > **See also**
    > [`BM25T`](scikitplot.rank_bm25.BM25T.html#scikitplot.rank_bm25.BM25T "scikitplot.rank_bm25.BM25T")
    :   Estimates `k1` with a log-logistic model instead.

    Notes

    ****User.**** There is no `k1` to tune: each term gets the `k1` whose
    saturation curve best matches how much information its repeated
    occurrences carry in this collection. A term that no document holds at
    `c' >= 1.5` has nothing to fit and takes `k1_fallback`; in a natural
    vocabulary that is most terms. `G_1` is negative where
    `(df_2 + 0.5) (N + 1) < (df + 1) (df + 0.5)`: for a never-repeated term
    in a very small corpus, or one held by nearly every document. It is used
    as defined, not floored, so such a match lowers a score:
    [`get_top_ids`](#scikitplot.rank_bm25.BM25Adpt.get_top_ids "scikitplot.rank_bm25.BM25Adpt.get_top_ids") still returns only documents holding a query term,
    while [`get_top_n`](#scikitplot.rank_bm25.BM25Adpt.get_top_n "scikitplot.rank_bm25.BM25Adpt.get_top_n"), which ranks every document, then places those
    matches below documents that hold no query term.

    ****Developer.**** The estimator, the points the definition leaves open and how
    they are settled are in `scikitplot.rank_bm25._adaptive`. Changing
    any of them changes scores, so it bumps [`RECIPE_ID`](#scikitplot.rank_bm25.BM25Adpt.RECIPE_ID "scikitplot.rank_bm25.BM25Adpt.RECIPE_ID").

    References

    [1]

    Lv, Y. and Zhai, C. “Adaptive term frequency normalization for
    BM25”, CIKM 2011.

    [2]

    Trotman, A., Puurula, A. and Burgess, B. “Improvements to BM25 and
    language models examined”, ADCS 2014.

    Examples

    Try it in your browser!
    ```
    >>> from scikitplot.rank_bm25 import BM25Adpt
    >>> corpus = [
    ...     ["wind", "wind", "wind", "rain"],
    ...     ["wind", "sun"],
    ...     ["snow"],
    ...     ["sun", "sun"],
    ...     ["rain"],
    ...     ["fog"],
    ...     ["hail"],
    ...     ["frost"],
    ... ]
    >>> index = BM25Adpt(corpus, doc_ids=list("abcdefgh"))
    >>> [doc_id for doc_id, _ in index.get_top_ids(["wind"], n=2)]
    ['a', 'b']
    >>> round(index.idf["wind"], 4)  # G_1, the information gain
    0.848

    ```

    In a corpus of a handful of documents `G_1` is negative for a term that
    never repeats, so a match lowers the score:

    ```
    >>> BM25Adpt([["x"], ["y"], ["z"]]).idf["x"] < 0
    True
    >>> index.recipe.identifier
    'bm25adpt-information-gain/1'

    ```
    Go BackOpen In Tab

    RECIPE\_ID: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'bm25adpt-information-gain/1'[#](#scikitplot.rank_bm25.BM25Adpt.RECIPE_ID "Link to this definition")
    :   The scoring formula this class implements. Subclasses override it; the
        class name is not the recipe, because “BM25Okapi” implies a standard the
        implementation makes specific choices within.

    property analyzer: [Analyzer](scikitplot.rank_bm25.Analyzer.html#scikitplot.rank_bm25.Analyzer "scikitplot.rank_bm25._identity.Analyzer") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[#](#scikitplot.rank_bm25.BM25Adpt.analyzer "Link to this definition")
    :   The declared analyzer, or `None` when tokens were supplied directly.

    property backend: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[#](#scikitplot.rank_bm25.BM25Adpt.backend "Link to this definition")
    :   `"numpy"`, `"numba"` or `"reference"`.

        Notes

        ****User.**** Every backend returns the same values, bit for bit; only the
        time differs. That is why the backend is not part of [`identity`](#scikitplot.rank_bm25.BM25Adpt.identity "scikitplot.rank_bm25.BM25Adpt.identity").

        Type:
        :   The backend this index scores with

    candidate\_count(**query**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L1094)[#](#scikitplot.rank_bm25.BM25Adpt.candidate_count "Link to this definition")
    :   Number of documents that contain at least one query term.

        Parameters:
        :   ****query****sequence of str
            :   Query tokens.

        Returns:
        :   int
            :   Documents the sparse path will score.

        Notes

        ****User.**** This is what a query actually costs. `get_scores` returns one
        value per document in the corpus whatever the query, which is a
        diagnostic rather than a retrieval path.

    property doc\_freqs[#](#scikitplot.rank_bm25.BM25Adpt.doc_freqs "Link to this definition")
    :   Each document’s term counts, in row order.

        Notes

        ****Developer.**** An index loaded from a `bm25-index/2` generation does
        not hold these dicts: they are rebuilt from the persisted arrays the
        first time a path that needs them runs (the reference backend,
        [`get_batch_scores`](#scikitplot.rank_bm25.BM25Adpt.get_batch_scores "scikitplot.rank_bm25.BM25Adpt.get_batch_scores")), and never otherwise.

        Type:
        :   List of [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")

    property doc\_ids[#](#scikitplot.rank_bm25.BM25Adpt.doc_ids "Link to this definition")
    :   Row identities, in row order.

        Type:
        :   Tuple of [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") or None

    get\_batch\_scores(**query**, **doc\_ids**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L837)[#](#scikitplot.rank_bm25.BM25Adpt.get_batch_scores "Link to this definition")
    :   Score the documents at the row positions `doc_ids` against `query`.

        Parameters:
        :   ****query****sequence of str
            :   Query tokens.

            ****doc\_ids****iterable of int
            :   Row positions (not stable identities) to score: a list, a tuple,
                an array or any iterable, read once.

        Returns:
        :   list of float
            :   One score per requested position, in the order given.

        Raises:
        :   TypeError
            :   If `query` is a string or holds a non-string token. This path used
                to skip the check, so a bare string was scored one character at a
                time – the defect the check exists to prevent.

    get\_scores(**query**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L786)[#](#scikitplot.rank_bm25.BM25Adpt.get_scores "Link to this definition")
    :   Score every document in the corpus against `query`.

        Parameters:
        :   ****query****sequence of str
            :   Query tokens.

        Returns:
        :   numpy.ndarray
            :   One score per document, in row order.

        Raises:
        :   TypeError
            :   If `query` is a string or holds a non-string token.

        Notes

        ****Developer.**** Every scoring path – this one, [`get_batch_scores`](#scikitplot.rank_bm25.BM25Adpt.get_batch_scores "scikitplot.rank_bm25.BM25Adpt.get_batch_scores")
        and the sparse path behind [`get_top_ids`](#scikitplot.rank_bm25.BM25Adpt.get_top_ids "scikitplot.rank_bm25.BM25Adpt.get_top_ids") – evaluates the one
        recipe formula, `_term_contribution`, term by term in query
        order, so all three produce the same floating-point values.

    get\_top\_ids(**query**, **n=5**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L1026)[#](#scikitplot.rank_bm25.BM25Adpt.get_top_ids "Link to this definition")
    :   Return the `n` best `(doc_id, score)` pairs.

        Parameters:
        :   ****query****sequence of str
            :   Query tokens.

            ****n****int, optional
            :   Maximum number of hits.

        Returns:
        :   list of tuple
            :   `(doc_id, score)` in descending score, ties in row order.

        Raises:
        :   ValueError
            :   If the index holds no identities, or `n` is not a valid count.

        Notes

        ****User.**** This is the binding to prefer. [`get_top_n`](#scikitplot.rank_bm25.BM25Adpt.get_top_n "scikitplot.rank_bm25.BM25Adpt.get_top_n") maps row
        offsets into a sequence you pass at query time, which is only correct
        while that sequence is in the same order as the corpus the index was
        built from – a precondition nothing can check for you.

    get\_top\_n(**query**, **documents**, **n=5**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L1593)[#](#scikitplot.rank_bm25.BM25Adpt.get_top_n "Link to this definition")
    :   Return the `n` best entries of `documents`, by row position.

        Parameters:
        :   ****query****sequence of str
            :   Query tokens.

            ****documents****sequence
            :   One entry per indexed document, in corpus order.

            ****n****int, optional
            :   Maximum number of entries.

        Returns:
        :   list
            :   Entries of `documents`, best first, ties in row order.

        Raises:
        :   ValueError
            :   If `documents` does not have one entry per indexed document, or
                `n` is not a valid count.

            TypeError
            :   If `query` is a string or holds a non-string token.

        > **See also**
        > [`get_top_ids`](#scikitplot.rank_bm25.BM25Adpt.get_top_ids "scikitplot.rank_bm25.BM25Adpt.get_top_ids")
        :   Bind hits to the identities the index holds instead.

        Notes

        ****User.**** Correct only while `documents` is in the order of the corpus
        the index was built from; the length is checked, the order cannot be.
        Prefer [`get_top_ids`](#scikitplot.rank_bm25.BM25Adpt.get_top_ids "scikitplot.rank_bm25.BM25Adpt.get_top_ids").

    property identity: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[#](#scikitplot.rank_bm25.BM25Adpt.identity "Link to this definition")
    :   recipe, analyzer and parameters.

        Notes

        ****User.**** Two indexes sharing this value were built the same way. It does
        not cover the documents: that is what the corpus records, and folding it
        in here would make a re-tokenisation and a new document look like the
        same kind of change.

        Type:
        :   Digest of what produced this index

    classmethod load(**directory**, **\***, **mmap\_mode=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L1453)[#](#scikitplot.rank_bm25.BM25Adpt.load "Link to this definition")
    :   Load a published index, or a generation directory directly.

        Parameters:
        :   ****directory****str or path-like
            :   Index root, or a generation directory.

            ****mmap\_mode****{None, “r”}, optional
            :   `"r"` memory-maps the arrays of a `bm25-index/2` generation
                read-only instead of reading them into memory.

        Returns:
        :   BM25
            :   The reloaded index, ready to query.

        Raises:
        :   TypeError
            :   If called on [`BM25`](scikitplot.rank_bm25.BM25.html#scikitplot.rank_bm25.BM25 "scikitplot.rank_bm25.BM25") itself, which has no formula.

            ValueError
            :   If the root has no readable pointer, or its pointer does not name
                a `generation-<sha256>` folder in the root (a root with no
                pointer is refused rather than guessed at); a published
                generation’s `index.json` does not hash to its folder’s name;
                a required key is missing; the statistics contradict the postings
                (`corpus_size`, `doc_len`, `avgdl`, `doc_ids`, or an
                invalid postings layout); the generation was written under
                another schema; its recipe is not this class’s recipe (another
                scorer, or an earlier version of this one’s formula); a parameter
                is missing, unknown or outside its domain; or the recorded
                `identity` does not match the recipe, analyzer and parameters
                the generation declares.

        Notes

        ****User.**** Load with the class that built the index. An index written by
        an earlier version of the formula (an earlier recipe version) is
        refused, not rescored with the current one: rebuild it from the corpus.

        ****Developer.**** Every check runs before the engine is rebuilt, so a
        wrong artifact fails here with a message naming the cause, never later
        inside the formula. `identity` is recomputed from what the generation
        declares and must equal the recorded value, so edited metadata is
        refused; the arrays are covered separately by their SHA-256 digests.
        A generation loaded through its root (or by its published folder
        name) is verified end to end: the folder name is the digest of
        `index.json`, which records the digest of every array. Every load,
        including a renamed copy, also checks that the statistics agree with
        the postings, at a cost linear in the number of postings.

    property parameters: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[#](#scikitplot.rank_bm25.BM25Adpt.parameters "Link to this definition")
    :   The scoring parameters that belong to this index’s identity.

    prepare()[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L1004)[#](#scikitplot.rank_bm25.BM25Adpt.prepare "Link to this definition")
    :   Build the scoring engine now, and compile the compiled backend if used.

        Returns:
        :   BM25
            :   `self`, so `BM25Okapi(corpus).prepare()` reads naturally.

        Notes

        ****User.**** Optional. Without it the first query pays both costs. Call it
        at service start-up, before declaring the service ready, so the first
        request is not the slow one – compiling the Numba kernel takes
        seconds once per process.

    property recipe: [Recipe](scikitplot.rank_bm25.Recipe.html#scikitplot.rank_bm25.Recipe "scikitplot.rank_bm25._identity.Recipe")[#](#scikitplot.rank_bm25.BM25Adpt.recipe "Link to this definition")
    :   The named, versioned scoring formula this index used.

    save(**directory**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/9d6bf273/scikitplot/rank_bm25/_rank_bm25.py#L1364)[#](#scikitplot.rank_bm25.BM25Adpt.save "Link to this definition")
    :   Publish this index as a generation behind a pointer.

        Parameters:
        :   ****directory****str or path-like
            :   Index root. Created if absent.

        Returns:
        :   pathlib.Path
            :   The generation directory written.

        Raises:
        :   OSError
            :   If the generation or the pointer could not be written. Nothing is
                published in that case, and any previously published generation
                stays current: the pointer is replaced atomically.

        Notes

        ****User.**** A saved index reloads without the corpus: the statistics are
        what get published, not the documents.

        ****Developer.**** Same shape as the corpus artifact and the Annoy bundle:
        candidate, verify by reloading, then move the pointer. The three carry
        their own implementation rather than a shared one, which is the cost of
        each submodule standing alone; the shape is deliberately identical so a
        reader of one recognises the others.

    property term\_k1[#](#scikitplot.rank_bm25.BM25Adpt.term_k1 "Link to this definition")
    :   The estimated `k1` of every term (read-only).

        Type:
        :   Mapping of str to float