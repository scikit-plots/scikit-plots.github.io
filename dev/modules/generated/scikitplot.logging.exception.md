# exception

scikitplot.logging.exception(*msg*, *\*args*, *exc\_info=True*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/logging/_logging.py#L1542)
:   Log a message with severity ‘ERROR’ on the root logger.

    With exception information. If the logger has no handlers,
    basicConfig() is called to add a console handler
    with a pre-defined format.