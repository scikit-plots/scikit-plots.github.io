# session

scikitplot.cleanprompt.session(*\*\*options*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_api.py#L801)
:   Open a [`Session`](scikitplot.cleanprompt.Session.html#scikitplot.cleanprompt.Session "scikitplot.cleanprompt.Session").

    Parameters:
    :   **\*\*options**
        :   Any keyword [`encode`](scikitplot.cleanprompt.encode.html#scikitplot.cleanprompt.encode "scikitplot.cleanprompt.encode") accepts.

    Returns:
    :   Session
        :   Usable directly or as a context manager.

    Parameters:
    :   **options** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

    Return type:
    :   [*Session*](scikitplot.cleanprompt.Session.html#scikitplot.cleanprompt.Session "scikitplot.cleanprompt._api.Session")

    **Examples**

    ```
    >>> with session(profile="minimal") as chat:
    ...     chat.encode("Mail ada@example.com")
    'Mail [EMAIL-1]'

    ```

## Gallery examples

![](../../_images/sphx_glr_plot_cleanprompt_python_api_script_thumb.png)

[Cleanprompt from Python: Single Calls and Edge Cases](../../auto_examples/cleanprompt/plot_cleanprompt_python_api_script.html)

Cleanprompt from Python: Single Calls and Edge Cases![](../../_images/sphx_glr_plot_cleanprompt_recipes_script_thumb.png)

[Cleanprompt Recipes: CI Gates, Notebooks, Pipelines and Agents](../../auto_examples/cleanprompt/plot_cleanprompt_recipes_script.html)

Cleanprompt Recipes: CI Gates, Notebooks, Pipelines and Agents