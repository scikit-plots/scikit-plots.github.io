# compile\_and\_load

scikitplot.cython.compile\_and\_load(*source*, *\**, *module\_name=None*, *\*\*kwargs*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_public.py#L595)
:   Compile and import a Cython extension module and return the loaded module.

    Parameters:
    :   **source**str
        :   Cython source text.

        **module\_name**str or None, default=None
        :   Module name override.

        **\*\*kwargs**dict
        :   Passed to [`compile_and_load_result`](scikitplot.cython.compile_and_load_result.html#scikitplot.cython.compile_and_load_result "scikitplot.cython.compile_and_load_result").

    Returns:
    :   types.ModuleType
        :   Loaded module.

    Parameters:
    :   * **source** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **module\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **kwargs** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

    Return type:
    :   [*ModuleType*](https://docs.python.org/3/library/types.html#types.ModuleType "(in Python v3.15)")

## Gallery examples

![](../../_images/sphx_glr_plot_00_quickstart_compile_and_load_thumb.png)

[Cython quickstart: compile\_and\_load](../../auto_examples/cython/plot_00_quickstart_compile_and_load.html)

Cython quickstart: compile\_and\_load![](../../_images/sphx_glr_plot_cython_template_thumb.png)

[Cython: Realtime compile\_and\_load (.pyx)](../../auto_examples/cython/plot_cython_template.html)

Cython: Realtime compile\_and\_load (.pyx)