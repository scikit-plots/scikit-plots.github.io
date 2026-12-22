# NullHandler

class scikitplot.logging.NullHandler(*level=0*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L2285)
:   This handler does nothing. It’s intended to be used to avoid the
    “No handlers could be found for logger XXX” one-off warning. This is
    important for library code, which may contain code to log events. If a user
    of the library does not configure logging, the one-off warning might be
    produced; to avoid this, the library developer simply needs to instantiate
    a NullHandler and add it to the top-level logger of the library module or
    package.

    acquire()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L968)
    :   Acquire the I/O thread lock.

    addFilter(*filter*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L817)
    :   Add the specified filter to this handler.

    close()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L1048)
    :   Tidy up any resources used by the handler.

        This version removes the handler from an internal map of handlers,
        \_handlers, which is used for handler lookup by name. Subclasses
        should ensure that this gets called from overridden close()
        methods.

    createLock()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L2301)
    :   Acquire a thread lock for serializing access to the underlying I/O.

    emit(*record*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L2298)
    :   Stub.

    filter(*record*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L831)
    :   Determine if a record is loggable by consulting all the filters.

        The default is to allow the record to be logged; any filter can veto
        this by returning a false value.
        If a filter attached to a handler returns a log record instance,
        then that instance is used in place of the original log record in
        any further processing of the event by that handler.
        If a filter returns any other true value, the original log record
        is used in any further processing of the event by that handler.

        If none of the filters return false values, this method returns
        a log record.
        If any of the filters return a false value, this method returns
        a false value.

        Changed in version 3.2: Allow filters to be just callables.

        Changed in version 3.12: Allow filters to return a LogRecord instead of
        modifying it in place.

    flush()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L1039)
    :   Ensure all logging output has been flushed.

        This version does nothing and is intended to be implemented by
        subclasses.

    format(*record*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L988)
    :   Format the specified record.

        If a formatter is set, use it. Otherwise, use the default formatter
        for the module.

    get\_name()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L942)

    handle(*record*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L2295)
    :   Stub.

    handleError(*record*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L1066)
    :   Handle errors which occur during an emit() call.

        This method should be called from handlers when an exception is
        encountered during an emit() call. If raiseExceptions is false,
        exceptions get silently ignored. This is what is mostly wanted
        for a logging system - most users will not care about errors in
        the logging system, they are more interested in application errors.
        You could, however, replace this with a custom handler if you wish.
        The record which was being processed is passed in to this method.

    property name
    :   This is the name property for StreamHandler.

        Returns:
        :   str | None
            :   The current handler object name if provided, otherwise None.

    release()[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L975)
    :   Release the I/O thread lock.

    removeFilter(*filter*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L824)
    :   Remove the specified filter from this handler.

    setFormatter(*fmt*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L1033)
    :   Set the formatter for this handler.

    setLevel(*level*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L982)
    :   Set the logging level of this handler. level must be an int or a str.

    set\_name(*name*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/../../logging/__init__.py#L945)