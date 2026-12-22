# ErrorCode

class scikitplot.agent.ErrorCode(*\*values*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L37)
:   What went wrong, as a stable code a caller may branch on.

    ANSWER\_REJECTED = 'answer\_rejected'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The done criterion refused the planner’s answer.

    APPROVAL\_DENIED = 'approval\_denied'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   An approver refused the action (Approval gate).

    APPROVAL\_STALE = 'approval\_stale'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The action changed since it was approved (Approval gate, at resume).

    BUDGET\_EXCEEDED = 'budget\_exceeded'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   One more call would pass a limit (Budget gate).

    DONE\_CHECK\_FAILED = 'done\_check\_failed'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The done criterion raised.

    INVALID\_ARGUMENTS = 'invalid\_arguments'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The arguments do not match the tool’s schema (Validation gate).

    INVALID\_DECISION = 'invalid\_decision'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The planner returned something that is not a valid [`Decision`](scikitplot.agent.Decision.html#scikitplot.agent.Decision "scikitplot.agent.Decision").

    LIMIT\_REACHED = 'limit\_reached'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   A run limit stopped the run before the next step.

    PERMISSION\_DENIED = 'permission\_denied'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The policy does not allow the tool or its effect (Permissions gate).

    PLANNER\_FAILED = 'planner\_failed'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The planner raised.

    SCOPE\_DENIED = 'scope\_denied'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The tool needs a scope the policy does not grant (Scope gate).

    TOOL\_FAILED = 'tool\_failed'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The tool raised.

    TOOL\_INTERRUPTED = 'tool\_interrupted'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   A non-idempotent call was in flight when the run stopped; whether it
        took effect is unknown, so it is not repeated.

    TOOL\_RESULT\_NOT\_JSON = 'tool\_result\_not\_json'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The tool returned a value strict JSON cannot hold.

    UNKNOWN\_TOOL = 'unknown\_tool'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   The planner named a tool the toolset does not hold (Validation gate).

    USAGE\_NOT\_REPORTED = 'usage\_not\_reported'[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/agent/_errors.py#L)
    :   A token limit is set and the planner reported no usage (invariant I7).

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