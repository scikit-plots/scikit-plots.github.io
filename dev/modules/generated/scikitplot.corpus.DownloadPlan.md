# DownloadPlan

class scikitplot.corpus.DownloadPlan(*index*, *input\_url*, *url\_kind*, *downloader*, *output\_path*, *timeout*, *max\_bytes*, *verify\_ssl*, *block\_private\_ips*, *max\_redirects*, *youtube\_mode=None*, *youtube\_language=None*, *youtube\_include\_auto=None*, *github\_token\_configured=False*, *headers\_configured=False*, *max\_retries=None*, *retry\_backoff=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)
:   Side-effect-free dispatch plan for one URL.

    The plan contains only non-secret policy/provenance data. It does not
    resolve DNS, probe content type, allocate a temporary directory, import a
    remote SDK, or contact the network. Credential/header *presence* is visible
    without serializing their contents.

    Parameters:
    :   * **index** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **input\_url** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **url\_kind** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **downloader** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **output\_path** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **timeout** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **max\_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **verify\_ssl** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **block\_private\_ips** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **max\_redirects** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **youtube\_mode** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **youtube\_language** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **youtube\_include\_auto** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") *|* *None*)
        * **github\_token\_configured** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **headers\_configured** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **max\_retries** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") *|* *None*)
        * **retry\_backoff** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") *|* *None*)

    block\_private\_ips: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    downloader: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    github\_token\_configured: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    headers\_configured: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    index: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    input\_url: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    max\_bytes: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    max\_redirects: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    max\_retries: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    output\_path: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    retry\_backoff: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    timeout: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    to\_dict()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L79)
    :   Return a JSON-compatible representation without secret values.

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [object](https://docs.python.org/3/builtins/functions.html#object "(in Python v3.15)")]

    url\_kind: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    verify\_ssl: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/corpus/_downloader/_downloader.py#L50)

    youtube\_include\_auto: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    youtube\_language: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    youtube\_mode: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None