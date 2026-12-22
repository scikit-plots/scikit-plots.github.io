# Item

class scikitplot.cleanprompt.Item(*status*, *relative*, *format=None*, *output=None*, *reason=''*, *count=0*, *kinds=<factory>*, *reported=<factory>*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_runtime.py#L250)
:   What happened to one file of a folder or archive.

    Parameters:
    :   **status**{‘encoded’, ‘decoded’, ‘skipped’, ‘refused’}
        :   `skipped`: no selected format reads it, or it is a link or a
            version-control folder. `refused`: it could not be read safely.
            Neither is written to the output.

        **relative**str
        :   Its path relative to the folder or archive root, with `/`.

        **format**str or None
        :   The format that read it.

        **output**str or None
        :   Where it was written, relative to the output root.

        **reason**str
        :   Why it was skipped or refused; empty otherwise.

        **count**int
        :   Distinct values replaced.

        **kinds**dict
        :   Distinct values replaced, by kind.

        **reported**dict
        :   Occurrences left in the text because their kind’s action is
            `report`, by kind. Non-empty means the output is not safe to send.

    Parameters:
    :   * **status** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **relative** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **format** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **output** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **reason** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **count** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **kinds** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]*)
        * **reported** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]*)

    count: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 0

    format: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    kinds: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_runtime.py#L250)

    output: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    reason: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = ''

    relative: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_runtime.py#L250)

    reported: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_runtime.py#L250)

    status: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_runtime.py#L250)