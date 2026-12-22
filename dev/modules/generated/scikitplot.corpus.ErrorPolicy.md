# ErrorPolicy

class scikitplot.corpus.ErrorPolicy(*\*values*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_schema.py#L224)
:   Per-document error handling *behaviour* for [`PipelineGuard`](scikitplot.corpus.PipelineGuard.html#scikitplot.corpus.PipelineGuard "scikitplot.corpus.PipelineGuard").

    > **See also**
    > [`scikitplot.corpus._diagnostics.ErrorRecord`](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus._diagnostics.ErrorRecord")
    :   what `COLLECT` and `FALLBACK` produce.

    **Notes**

    **User-focused.** Choose what should happen to a document that fails:

    | value | behaviour |
    | --- | --- |
    | `raise` | propagate immediately (default, strictest) |
    | `skip` | discard and continue, no record kept |
    | `retry` | retry up to `max_retries`, then `collect` |
    | `collect` | discard and continue, keeping an `ErrorRecord` |
    | `fallback` | degrade to a declared alternative, keeping a record |

    **Developer-focused.** This enum controls *behaviour only*. Logging is
    orthogonal and is configured through the standard [`logging`](https://docs.python.org/3/library/logging.html#module-logging "(in Python v3.15)") module.

    A former `LOG` member was deleted (ADR-R02-001, ADR-C22). It took the
    *same* dispatch branch as `SKIP` and differed only in whether a
    `logger.warning` fired, so it encoded a logging decision as a behaviour
    value – the conflation finding F-R02-01 recorded. Callers who want “skip,
    and tell me” should use `COLLECT`, which keeps a structured record rather
    than only a log line.

    `RETRY`’s terminal state is `COLLECT`, not the former `LOG`: exhausted
    retries used to vanish from the caller’s view except as a log line.

    **Examples**

    ```
    >>> ErrorPolicy.SKIP == "skip"
    True
    >>> ErrorPolicy.COLLECT == "collect"
    True

    ```

    COLLECT = 'collect'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_schema.py#L)
    :   Discard and continue, recording a structured [`ErrorRecord`](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus.ErrorRecord").

        This is the policy to choose when a caller wants to know *what* failed
        without stopping the run – the case `SKIP` cannot express and the former
        `LOG` expressed only as unstructured text.

    FALLBACK = 'fallback'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_schema.py#L)
    :   Degrade to a declared alternative and record that the degradation happened.

        A `FALLBACK` that produces no [`ErrorRecord`](scikitplot.corpus.ErrorRecord.html#scikitplot.corpus.ErrorRecord "scikitplot.corpus.ErrorRecord") is invalid: an
        unobservable fallback is the “plausible success after altered execution”
        shape this codebase has repeatedly been bitten by.

    RAISE = 'raise'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_schema.py#L)
    :   Propagate exceptions immediately (default, strictest).

    RETRY = 'retry'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_schema.py#L)
    :   Retry transient failures up to `max_retries` times, then `COLLECT`.

    SKIP = 'skip'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_schema.py#L)
    :   Discard failing documents and continue, keeping no record.

    capitalize(*/*)
    :   Return a capitalized version of the string.

        More specifically, make the first character have upper case and the rest lower
        case.

    casefold(*/*)
    :   Return a version of the string suitable for caseless comparisons.

    center(*width*, *fillchar=' '*, */*)
    :   Return a centered string of length width.

        Padding is done using the specified fill character (default is a space).

    count(*sub*[, *start*[, *end*]]) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Return the number of non-overlapping occurrences of substring sub in
        string S[start:end]. Optional arguments start and end are
        interpreted as in slice notation.

    encode(*/*, *encoding='utf-8'*, *errors='strict'*)
    :   Encode the string using the codec registered for encoding.

        encoding
        :   The encoding in which to encode the string.

        errors
        :   The error handling scheme to use for encoding errors.
            The default is ‘strict’ meaning that encoding errors raise a
            UnicodeEncodeError. Other possible values are ‘ignore’, ‘replace’ and
            ‘xmlcharrefreplace’ as well as any other name registered with
            codecs.register\_error that can handle UnicodeEncodeErrors.

    endswith(*suffix*[, *start*[, *end*]]) → [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")
    :   Return True if S ends with the specified suffix, False otherwise.
        With optional start, test S beginning at that position.
        With optional end, stop comparing S at that position.
        suffix can also be a tuple of strings to try.

    expandtabs(*/*, *tabsize=8*)
    :   Return a copy where all tab characters are expanded using spaces.

        If tabsize is not given, a tab size of 8 characters is assumed.

    find(*sub*[, *start*[, *end*]]) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Return the lowest index in S where substring sub is found,
        such that sub is contained within S[start:end]. Optional
        arguments start and end are interpreted as in slice notation.

        Return -1 on failure.

    format(*\*args*, *\*\*kwargs*) → [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   Return a formatted version of S, using substitutions from args and kwargs.
        The substitutions are identified by braces (‘{’ and ‘}’).

    format\_map(*mapping*) → [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")
    :   Return a formatted version of S, using substitutions from mapping.
        The substitutions are identified by braces (‘{’ and ‘}’).

    index(*sub*[, *start*[, *end*]]) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Return the lowest index in S where substring sub is found,
        such that sub is contained within S[start:end]. Optional
        arguments start and end are interpreted as in slice notation.

        Raises ValueError when the substring is not found.

    isalnum(*/*)
    :   Return True if the string is an alpha-numeric string, False otherwise.

        A string is alpha-numeric if all characters in the string are alpha-numeric and
        there is at least one character in the string.

    isalpha(*/*)
    :   Return True if the string is an alphabetic string, False otherwise.

        A string is alphabetic if all characters in the string are alphabetic and there
        is at least one character in the string.

    isascii(*/*)
    :   Return True if all characters in the string are ASCII, False otherwise.

        ASCII characters have code points in the range U+0000-U+007F.
        Empty string is ASCII too.

    isdecimal(*/*)
    :   Return True if the string is a decimal string, False otherwise.

        A string is a decimal string if all characters in the string are decimal and
        there is at least one character in the string.

    isdigit(*/*)
    :   Return True if the string is a digit string, False otherwise.

        A string is a digit string if all characters in the string are digits and there
        is at least one character in the string.

    isidentifier(*/*)
    :   Return True if the string is a valid Python identifier, False otherwise.

        Call keyword.iskeyword(s) to test whether string s is a reserved identifier,
        such as “def” or “class”.

    islower(*/*)
    :   Return True if the string is a lowercase string, False otherwise.

        A string is lowercase if all cased characters in the string are lowercase and
        there is at least one cased character in the string.

    isnumeric(*/*)
    :   Return True if the string is a numeric string, False otherwise.

        A string is numeric if all characters in the string are numeric and there is at
        least one character in the string.

    isprintable(*/*)
    :   Return True if all characters in the string are printable, False otherwise.

        A character is printable if repr() may use it in its output.

    isspace(*/*)
    :   Return True if the string is a whitespace string, False otherwise.

        A string is whitespace if all characters in the string are whitespace and there
        is at least one character in the string.

    istitle(*/*)
    :   Return True if the string is a title-cased string, False otherwise.

        In a title-cased string, upper- and title-case characters may only
        follow uncased characters and lowercase characters only cased ones.

    isupper(*/*)
    :   Return True if the string is an uppercase string, False otherwise.

        A string is uppercase if all cased characters in the string are uppercase and
        there is at least one cased character in the string.

    join(*iterable*, */*)
    :   Concatenate any number of strings.

        The string whose method is called is inserted in between each given string.
        The result is returned as a new string.

        Example: ‘.’.join([‘ab’, ‘pq’, ‘rs’]) -> ‘ab.pq.rs’

    ljust(*width*, *fillchar=' '*, */*)
    :   Return a left-justified string of length width.

        Padding is done using the specified fill character (default is a space).

    lower(*/*)
    :   Return a copy of the string converted to lowercase.

    lstrip(*chars=None*, */*)
    :   Return a copy of the string with leading whitespace removed.

        If chars is given and not None, remove characters in chars instead.

    partition(*sep*, */*)
    :   Partition the string into three parts using the given separator.

        This will search for the separator in the string. If the separator is found,
        returns a 3-tuple containing the part before the separator, the separator
        itself, and the part after it.

        If the separator is not found, returns a 3-tuple containing the original string
        and two empty strings.

    removeprefix(*prefix*, */*)
    :   Return a str with the given prefix string removed if present.

        If the string starts with the prefix string, return string[len(prefix):].
        Otherwise, return a copy of the original string.

    removesuffix(*suffix*, */*)
    :   Return a str with the given suffix string removed if present.

        If the string ends with the suffix string and that suffix is not empty,
        return string[:-len(suffix)]. Otherwise, return a copy of the original
        string.

    replace(*old*, *new*, *count=-1*, */*)
    :   Return a copy with all occurrences of substring old replaced by new.

        > count
        > :   Maximum number of occurrences to replace.
        >     -1 (the default value) means replace all occurrences.

        If the optional argument count is given, only the first count occurrences are
        replaced.

    rfind(*sub*[, *start*[, *end*]]) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Return the highest index in S where substring sub is found,
        such that sub is contained within S[start:end]. Optional
        arguments start and end are interpreted as in slice notation.

        Return -1 on failure.

    rindex(*sub*[, *start*[, *end*]]) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Return the highest index in S where substring sub is found,
        such that sub is contained within S[start:end]. Optional
        arguments start and end are interpreted as in slice notation.

        Raises ValueError when the substring is not found.

    rjust(*width*, *fillchar=' '*, */*)
    :   Return a right-justified string of length width.

        Padding is done using the specified fill character (default is a space).

    rpartition(*sep*, */*)
    :   Partition the string into three parts using the given separator.

        This will search for the separator in the string, starting at the end. If
        the separator is found, returns a 3-tuple containing the part before the
        separator, the separator itself, and the part after it.

        If the separator is not found, returns a 3-tuple containing two empty strings
        and the original string.

    rsplit(*/*, *sep=None*, *maxsplit=-1*)
    :   Return a list of the substrings in the string, using sep as the separator string.

        > sep
        > :   The separator used to split the string.
        >
        >     When set to None (the default value), will split on any whitespace
        >     character (including n r t f and spaces) and will discard
        >     empty strings from the result.
        >
        > maxsplit
        > :   Maximum number of splits.
        >     -1 (the default value) means no limit.

        Splitting starts at the end of the string and works to the front.

    rstrip(*chars=None*, */*)
    :   Return a copy of the string with trailing whitespace removed.

        If chars is given and not None, remove characters in chars instead.

    split(*/*, *sep=None*, *maxsplit=-1*)
    :   Return a list of the substrings in the string, using sep as the separator string.

        > sep
        > :   The separator used to split the string.
        >
        >     When set to None (the default value), will split on any whitespace
        >     character (including n r t f and spaces) and will discard
        >     empty strings from the result.
        >
        > maxsplit
        > :   Maximum number of splits.
        >     -1 (the default value) means no limit.

        Splitting starts at the front of the string and works to the end.

        Note, str.split() is mainly useful for data that has been intentionally
        delimited. With natural text that includes punctuation, consider using
        the regular expression module.

    splitlines(*/*, *keepends=False*)
    :   Return a list of the lines in the string, breaking at line boundaries.

        Line breaks are not included in the resulting list unless keepends is given and
        true.

    startswith(*prefix*[, *start*[, *end*]]) → [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")
    :   Return True if S starts with the specified prefix, False otherwise.
        With optional start, test S beginning at that position.
        With optional end, stop comparing S at that position.
        prefix can also be a tuple of strings to try.

    strip(*chars=None*, */*)
    :   Return a copy of the string with leading and trailing whitespace removed.

        If chars is given and not None, remove characters in chars instead.

    swapcase(*/*)
    :   Convert uppercase characters to lowercase and lowercase characters to uppercase.

    title(*/*)
    :   Return a version of the string where each word is titlecased.

        More specifically, words start with uppercased characters and all remaining
        cased characters have lower case.

    translate(*table*, */*)
    :   Replace each character in the string using the given translation table.

        > table
        > :   Translation table, which must be a mapping of Unicode ordinals to
        >     Unicode ordinals, strings, or None.

        The table must implement lookup/indexing via \_\_getitem\_\_, for instance a
        dictionary or list. If this operation raises LookupError, the character is
        left untouched. Characters mapped to None are deleted.

    upper(*/*)
    :   Return a copy of the string converted to uppercase.

    zfill(*width*, */*)
    :   Pad a numeric string with zeros on the left, to fill a field of the given width.

        The string is never truncated.