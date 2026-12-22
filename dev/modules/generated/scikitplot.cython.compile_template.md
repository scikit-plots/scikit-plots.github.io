# compile\_template

scikitplot.cython.compile\_template(*template\_id*, *\**, *module\_name=None*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_templates_api.py#L781)
:   Compile and import a Cython template and return the loaded module.

    Parameters:
    :   **template\_id**str
        :   Template ID.

        **module\_name**str or None, default=None
        :   Compiled module name override.

        **\*\*kwargs**
        :   Passed to [`compile_template_result`](scikitplot.cython.compile_template_result.html#scikitplot.cython.compile_template_result "scikitplot.cython.compile_template_result").

    Returns:
    :   types.ModuleType
        :   Loaded module.

    Parameters:
    :   * **template\_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **module\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **kwargs** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

## Gallery examples

![](../../_images/sphx_glr_plot_cython_template_thumb.png)

[Cython: Realtime compile\_and\_load (.pyx)](../../auto_examples/cython/plot_cython_template.html)

Cython: Realtime compile\_and\_load (.pyx)