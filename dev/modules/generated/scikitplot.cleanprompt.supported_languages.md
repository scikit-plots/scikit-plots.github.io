# supported\_languages

scikitplot.cleanprompt.supported\_languages()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_languages.py#L162)
:   Return every language code with a dedicated model.

    Returns:
    :   tuple of str
        :   Sorted codes. `"xx"` is not listed: it is the fallback, not a
            language.

    Return type:
    :   [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), …]

    **Examples**

    ```
    >>> "en" in supported_languages() and "de" in supported_languages()
    True

    ```

## Gallery examples

![](../../_images/sphx_glr_plot_cleanprompt_moderate_script_thumb.png)

[Cleanprompt Moderate: Policies, Entities, and the Vault’s Lifecycle](../../auto_examples/cleanprompt/plot_cleanprompt_moderate_script.html)

Cleanprompt Moderate: Policies, Entities, and the Vault's Lifecycle