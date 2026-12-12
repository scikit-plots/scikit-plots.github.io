# defined\_commands[#](#defined-commands "Link to this heading")

scikitplot.lean.defined\_commands(**text**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L254)[#](#scikitplot.lean.defined_commands "Link to this definition")
:   Return the command keywords a Lean file’s text defines, with the line of each.

    What [`LeanIndex.from_folder`](scikitplot.lean.LeanIndex.html#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder") learns from every file before it
    reads them (`learn_commands`): a line that, after attributes and
    modifiers, starts with `elab`, `macro` or `syntax` and holds
    `: command` defines the first word of its first string literal.

    Parameters:
    :   ****text****str
        :   The file’s text.

    Returns:
    :   dict of str to int
        :   Keyword to the 1-based line of its first definition.

    Raises:
    :   TypeError
        :   If **text** is not a str.

    Parameters:
    :   ****text**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

    Return type:
    :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")]

    > **See also**
    > [`LeanIndex.commands`](scikitplot.lean.LeanIndex.html#scikitplot.lean.LeanIndex.commands "scikitplot.lean.LeanIndex.commands")
    :   The commands an index reads a layer’s files with.

    Notes

    ****User.**** To read files one at a time as an index reads a folder (the
    members of an archive with [`scikitplot.corpus.LeanReader`](scikitplot.corpus.LeanReader.html#scikitplot.corpus.LeanReader "scikitplot.corpus.LeanReader"), say),
    give every file’s keywords to [`LeanIndex.learn_commands`](scikitplot.lean.LeanIndex.html#scikitplot.lean.LeanIndex.learn_commands "scikitplot.lean.LeanIndex.learn_commands") first,
    then read each file with `commands=index.commands()`: an invocation
    of a project’s command is then a chunk of its own.

    Examples

    Try it in your browser!
    ```
    >>> defined_commands('elab "copy_all" : command => pure ()')
    {'copy_all': 1}

    ```
    Go BackOpen In Tab