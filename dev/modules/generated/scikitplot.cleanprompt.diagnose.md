# diagnose

scikitplot.cleanprompt.diagnose(*policy=None*, *registry=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cleanprompt/_diagnostics.py#L217)
:   Report what a configuration can and cannot detect.

    Parameters:
    :   **policy**RedactionPolicy, optional
        :   The policy to describe. Defaults to
            `DEFAULT_POLICY`.

        **registry**DetectorRegistry, optional
        :   The detectors that will run. When omitted, the default registry for
            `policy` is assumed, which means structural patterns only.

    Returns:
    :   Diagnosis
        :   The report. Never raises and never imports an optional dependency.

    Parameters:
    :   * **policy** ([*RedactionPolicy*](scikitplot.cleanprompt.RedactionPolicy.html#scikitplot.cleanprompt.RedactionPolicy "scikitplot.cleanprompt.RedactionPolicy") *|* *None*)
        * **registry** ([*DetectorRegistry*](scikitplot.cleanprompt.DetectorRegistry.html#scikitplot.cleanprompt.DetectorRegistry "scikitplot.cleanprompt.DetectorRegistry") *|* *None*)

    Return type:
    :   [Diagnosis](scikitplot.cleanprompt.Diagnosis.html#scikitplot.cleanprompt.Diagnosis "scikitplot.cleanprompt.Diagnosis")

    **Examples**

    ```
    >>> report = diagnose()
    >>> "EMAIL" in report.active_kinds
    True
    >>> isinstance(report.headline(), str)
    True

    ```

## Gallery examples

![](../../_images/sphx_glr_plot_cleanprompt_python_api_script_thumb.png)

[Cleanprompt from Python: Single Calls and Edge Cases](../../auto_examples/cleanprompt/plot_cleanprompt_python_api_script.html)

Cleanprompt from Python: Single Calls and Edge Cases