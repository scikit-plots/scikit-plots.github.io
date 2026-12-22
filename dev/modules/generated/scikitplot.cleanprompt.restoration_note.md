# restoration\_note

scikitplot.cleanprompt.restoration\_note(*result*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/cleanprompt/_render.py#L207)
:   Return a one-line, secret-free description of a restoration.

    Parameters:
    :   **result**RestorationResult
        :   The pass to describe.

    Returns:
    :   str
        :   A summary naming counts, and any unknown labels. Labels are not
            secrets, so naming them is safe and actionable.

    Parameters:
    :   **result** ([*RestorationResult*](scikitplot.cleanprompt.RestorationResult.html#scikitplot.cleanprompt.RestorationResult "scikitplot.cleanprompt.RestorationResult"))

    Return type:
    :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    **Examples**

    ```
    >>> from scikitplot.cleanprompt._types import RestorationResult
    >>> restoration_note(RestorationResult("x", ("[EMAIL-1]",)))
    'restored 1 placeholder(s)'

    ```

## Gallery examples

![](../../_images/sphx_glr_plot_cleanprompt_advanced_script_thumb.png)

[Cleanprompt Advanced: Invariants, Encryption, and the Lossy Model Hop](../../auto_examples/cleanprompt/plot_cleanprompt_advanced_script.html)

Cleanprompt Advanced: Invariants, Encryption, and the Lossy Model Hop