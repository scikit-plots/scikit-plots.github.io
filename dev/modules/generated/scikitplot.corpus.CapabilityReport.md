# CapabilityReport

class scikitplot.corpus.CapabilityReport(*name*, *role*, *status*, *installed*, *assets\_ready*, *ready*, *selected=False*, *active=False*, *version=None*, *reason\_code=None*, *remedy=None*, *may\_download=False*, *requires\_network=False*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)
:   Read-only readiness state for one optional component.

    `installed` means Python can locate the package/module. `assets_ready`
    answers the second question when it can be observed cheaply. `ready` is
    the combined preflight answer. `selected` and `active` are contextual:
    selection means policy chose the component; active means the caller has
    evidence it actually completed work successfully.

    Parameters:
    :   * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **role** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **status** ([*CapabilityStatus*](scikitplot.corpus.CapabilityStatus.html#scikitplot.corpus.CapabilityStatus "scikitplot.corpus._capabilities.CapabilityStatus"))
        * **installed** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **assets\_ready** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") *|* *None*)
        * **ready** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") *|* *None*)
        * **selected** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **active** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **version** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **reason\_code** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **remedy** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **may\_download** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **requires\_network** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))

    active: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    assets\_ready: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)

    property available: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")
    :   Whether this capability is known usable now.

    installed: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)

    may\_download: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)

    ready: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)

    reason\_code: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    remedy: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    requires\_network: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    role: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)

    selected: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    status: [CapabilityStatus](scikitplot.corpus.CapabilityStatus.html#scikitplot.corpus.CapabilityStatus "scikitplot.corpus._capabilities.CapabilityStatus")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L421)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L451)
    :   Return a JSON-compatible representation.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    version: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None