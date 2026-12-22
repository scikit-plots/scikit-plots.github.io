# import\_artifact\_path

scikitplot.cython.import\_artifact\_path(*artifact\_path*, *\**, *module\_name=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/cython/_public.py#L975)
:   Import a compiled extension artifact from a path.

    Parameters:
    :   **artifact\_path**path-like
        :   Artifact path.

        **module\_name**str or None, default=None
        :   Module name used at compilation time. If None, attempts to read meta.json
            near the artifact.

    Returns:
    :   types.ModuleType
        :   Imported module.

    Parameters:
    :   * **artifact\_path** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* [*PathLike*](https://docs.python.org/3/library/os.html#os.PathLike "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*]* *|* [*PathLike*](https://docs.python.org/3/library/os.html#os.PathLike "(in Python v3.15)")*[*[*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes "(in Python v3.15)")*]* *|* [*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes "(in Python v3.15)"))
        * **module\_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)

    Return type:
    :   [*ModuleType*](https://docs.python.org/3/library/types.html#types.ModuleType "(in Python v3.15)")

## Gallery examples

![](../../_images/sphx_glr_plot_09_workflow_templates_cli_thumb.png)

[Workflow templates (train / hpo / predict) + CLI entry template](../../auto_examples/cython/plot_09_workflow_templates_cli.html)

Workflow templates (train / hpo / predict) + CLI entry template