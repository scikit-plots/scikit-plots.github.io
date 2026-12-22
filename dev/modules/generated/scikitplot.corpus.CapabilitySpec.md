# CapabilitySpec

class scikitplot.corpus.CapabilitySpec(*name*, *role*, *module=None*, *distributions=()*, *assets\_required=False*, *asset\_probe=None*, *may\_download=False*, *requires\_network=False*, *remedy=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L365)
:   Declarative probe specification for one optional component.

    A spec deliberately separates *installation* from *readiness*. A Python
    distribution can be installed while a model, corpus, executable, shared
    library, credential, or other runtime asset is still missing.

    Parameters:
    :   **name**str
        :   Stable capability identifier, for example `"ocr:pytesseract"`.

        **role**str
        :   Human-readable role such as `"ocr"` or `"asr"`.

        **module**str or None, optional
        :   Importable module used as a lightweight installation probe.

        **distributions**tuple[str, …], optional
        :   Distribution names used only for version/provenance discovery.

        **assets\_required**bool, optional
        :   Whether usability depends on an asset beyond the Python package.

        **asset\_probe**callable or None, optional
        :   Lightweight, side-effect-free probe. Return `True` when assets are
            ready, `False` when definitely missing, and `None` when readiness
            cannot be known without loading/downloading the component.

        **may\_download**bool, optional
        :   Whether first use may download models/data.

        **requires\_network**bool, optional
        :   Whether normal operation requires network access.

        **remedy**str or None, optional
        :   User-facing guidance for the common unavailable case.

    Parameters:
    :   * **name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **role** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **module** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **distributions** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* *...**]*)
        * **assets\_required** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **asset\_probe** (*Callable**[**[**]**,* [*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") *|* *None**]* *|* *None*)
        * **may\_download** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **requires\_network** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **remedy** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

    **Notes**

    Probes must not download assets, initialise models, or contact the network.
    `UNKNOWN` is preferable to inventing readiness.

    asset\_probe: Callable[[], [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    assets\_required: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    distributions: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), ...] = ()

    may\_download: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    module: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    name: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L365)

    remedy: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    requires\_network: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    role: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_capabilities.py#L365)