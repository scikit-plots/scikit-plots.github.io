# scikitplot.rank\_bm25[#](#module-scikitplot.rank_bm25 "Link to this heading")

Various BM25 algorithms for document ranking.

A collection of algorithms for querying a set of documents and returning the ones most relevant to the query.
The most common use case for these algorithms is, as you might have guessed, to create search engines.

The algorithms implemented are:

* Okapi BM25 ([`BM25Okapi`](../modules/generated/scikitplot.rank_bm25.BM25Okapi.html#scikitplot.rank_bm25.BM25Okapi "scikitplot.rank_bm25.BM25Okapi"))
* BM25L ([`BM25L`](../modules/generated/scikitplot.rank_bm25.BM25L.html#scikitplot.rank_bm25.BM25L "scikitplot.rank_bm25.BM25L"))
* BM25+ ([`BM25Plus`](../modules/generated/scikitplot.rank_bm25.BM25Plus.html#scikitplot.rank_bm25.BM25Plus "scikitplot.rank_bm25.BM25Plus"))
* BM25-Adpt ([`BM25Adpt`](../modules/generated/scikitplot.rank_bm25.BM25Adpt.html#scikitplot.rank_bm25.BM25Adpt "scikitplot.rank_bm25.BM25Adpt")), `k1` estimated per term by information gain
* BM25T ([`BM25T`](../modules/generated/scikitplot.rank_bm25.BM25T.html#scikitplot.rank_bm25.BM25T "scikitplot.rank_bm25.BM25T")), `k1` estimated per term by a log-logistic model
* BM25 with the idf `log(N / df)` ([`BM25Atire`](../modules/generated/scikitplot.rank_bm25.BM25Atire.html#scikitplot.rank_bm25.BM25Atire "scikitplot.rank_bm25.BM25Atire"), alias
  [`BM25NonNegIdf`](../modules/generated/scikitplot.rank_bm25.BM25NonNegIdf.html#scikitplot.rank_bm25.BM25NonNegIdf "scikitplot.rank_bm25.BM25NonNegIdf"))
* BM25 with the smoothed idf `log(1 + (N - df + 0.5) / (df + 0.5))`
  ([`BM25Lucene`](../modules/generated/scikitplot.rank_bm25.BM25Lucene.html#scikitplot.rank_bm25.BM25Lucene "scikitplot.rank_bm25.BM25Lucene"), alias [`BM25SmoothIdf`](../modules/generated/scikitplot.rank_bm25.BM25SmoothIdf.html#scikitplot.rank_bm25.BM25SmoothIdf "scikitplot.rank_bm25.BM25SmoothIdf"))

> **See also**
> * [dorianbrown/rank\_bm25](https://github.com/dorianbrown/rank_bm25)

Examples

Try it in your browser!

Build an index over tokenised documents:

```
>>> from scikitplot.rank_bm25 import BM25Okapi
>>> corpus = [
...     "Hello there good man!",
...     "It is quite windy in London",
...     "How is the weather today?",
... ]
>>> tokenized_corpus = [doc.split(" ") for doc in corpus]
>>> bm25 = BM25Okapi(tokenized_corpus)
>>> bm25.corpus_size
3

```

Score every document, which is a diagnostic rather than a retrieval path:

```
>>> tokenized_query = "windy London".split(" ")
>>> scores = bm25.get_scores(tokenized_query)
>>> [round(float(score), 4) for score in scores]
[0.0, 0.9373, 0.0]

```

Retrieve the best documents. `get_top_n` maps row offsets into the sequence
you pass, so it is correct only while that sequence is in corpus order:

```
>>> bm25.get_top_n(tokenized_query, corpus, n=1)
['It is quite windy in London']

```

Prefer binding results to identities the index holds, which has no such
precondition:

```
>>> bm25 = BM25Okapi(tokenized_corpus, doc_ids=["greeting", "weather", "question"])
>>> [doc_id for doc_id, _score in bm25.get_top_ids(tokenized_query, n=1)]
['weather']

```

The scoring formula is named and versioned rather than implied by the class:

```
>>> bm25.recipe.identifier
'okapi-epsilon-floor/2'

```

BM25-Adpt and BM25T have no `k1` to tune; each term’s `k1` is estimated
from the collection:

```
>>> from scikitplot.rank_bm25 import BM25T
>>> adaptive = BM25T(tokenized_corpus, doc_ids=["greeting", "weather", "question"])
>>> [doc_id for doc_id, _score in adaptive.get_top_ids(tokenized_query, n=1)]
['weather']
>>> sorted(adaptive.parameters)
['b']

```
Go BackOpen In Tab

****User guide.**** See the [BM25 lexical ranking](../user_guide/rank_bm25/index.html#id1) section for further details.

## Identities for a lexical build[#](#rank-bm25-ref-identities-for-a-lexical-build "Link to this heading")

|  |  |
| --- | --- |
| [`RECIPES`](../modules/generated/scikitplot.rank_bm25.RECIPES.html#scikitplot.rank_bm25.RECIPES "scikitplot.rank_bm25.RECIPES") |  |
| [`Analyzer`](../modules/generated/scikitplot.rank_bm25.Analyzer.html#scikitplot.rank_bm25.Analyzer "scikitplot.rank_bm25.Analyzer") | How text becomes tokens, declared so a build can record it. |
| [`Recipe`](../modules/generated/scikitplot.rank_bm25.Recipe.html#scikitplot.rank_bm25.Recipe "scikitplot.rank_bm25.Recipe") | A named, versioned scoring formula. |
| [`lexical_identity`](../modules/generated/scikitplot.rank_bm25.lexical_identity.html#scikitplot.rank_bm25.lexical_identity "scikitplot.rank_bm25.lexical_identity") | Return the identity of a lexical build. |

## BM25 Variations[#](#bm25-variations "Link to this heading")

|  |  |
| --- | --- |
| [`BM25`](../modules/generated/scikitplot.rank_bm25.BM25.html#scikitplot.rank_bm25.BM25 "scikitplot.rank_bm25.BM25") | Base class of the BM25 scorers: indexing, scoring paths and persistence. |
| [`BM25Okapi`](../modules/generated/scikitplot.rank_bm25.BM25Okapi.html#scikitplot.rank_bm25.BM25Okapi "scikitplot.rank_bm25.BM25Okapi") | Okapi BM25 with an epsilon floor on negative IDFs (ATIRE-style IDF). |
| [`BM25L`](../modules/generated/scikitplot.rank_bm25.BM25L.html#scikitplot.rank_bm25.BM25L "scikitplot.rank_bm25.BM25L") | BM25L: a `delta` added to the length-normalised term frequency. |
| [`BM25Plus`](../modules/generated/scikitplot.rank_bm25.BM25Plus.html#scikitplot.rank_bm25.BM25Plus "scikitplot.rank_bm25.BM25Plus") | BM25+: a `delta` lower bound on every term's contribution. |
| [`BM25Adpt`](../modules/generated/scikitplot.rank_bm25.BM25Adpt.html#scikitplot.rank_bm25.BM25Adpt "scikitplot.rank_bm25.BM25Adpt") | BM25-Adpt: `k1` and term weight estimated per term by information gain. |
| [`BM25T`](../modules/generated/scikitplot.rank_bm25.BM25T.html#scikitplot.rank_bm25.BM25T "scikitplot.rank_bm25.BM25T") | BM25T: `k1` estimated per term from a log-logistic model of its counts. |
| [`BM25Atire`](../modules/generated/scikitplot.rank_bm25.BM25Atire.html#scikitplot.rank_bm25.BM25Atire "scikitplot.rank_bm25.BM25Atire") | BM25 with the idf `log(N / df)`, never negative. |
| [`BM25Lucene`](../modules/generated/scikitplot.rank_bm25.BM25Lucene.html#scikitplot.rank_bm25.BM25Lucene "scikitplot.rank_bm25.BM25Lucene") | BM25 with a smoothed, always positive idf. |
| [`BM25NonNegIdf`](../modules/generated/scikitplot.rank_bm25.BM25NonNegIdf.html#scikitplot.rank_bm25.BM25NonNegIdf "scikitplot.rank_bm25.BM25NonNegIdf") |  |
| [`BM25SmoothIdf`](../modules/generated/scikitplot.rank_bm25.BM25SmoothIdf.html#scikitplot.rank_bm25.BM25SmoothIdf "scikitplot.rank_bm25.BM25SmoothIdf") |  |

## Score calibration[#](#score-calibration "Link to this heading")

|  |  |
| --- | --- |
| [`CALIBRATION_METHODS`](../modules/generated/scikitplot.rank_bm25.CALIBRATION_METHODS.html#scikitplot.rank_bm25.CALIBRATION_METHODS "scikitplot.rank_bm25.CALIBRATION_METHODS") | Built-in immutable sequence. |
| [`ScoreCalibrator`](../modules/generated/scikitplot.rank_bm25.ScoreCalibrator.html#scikitplot.rank_bm25.ScoreCalibrator "scikitplot.rank_bm25.ScoreCalibrator") | Monotone map from BM25 scores to probabilities of relevance. |

## Validation[#](#validation "Link to this heading")

|  |  |
| --- | --- |
| [`require_count`](../modules/generated/scikitplot.rank_bm25.require_count.html#scikitplot.rank_bm25.require_count "scikitplot.rank_bm25.require_count") | Return `value` as a non-negative count within its declared maximum. |
| [`require_index`](../modules/generated/scikitplot.rank_bm25.require_index.html#scikitplot.rank_bm25.require_index "scikitplot.rank_bm25.require_index") | Return `value` as a position valid in `[0, count)`. |