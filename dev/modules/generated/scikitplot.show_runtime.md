# show\_runtime[#](#show-runtime "Link to this heading")

scikitplot.show\_runtime(**mode='stdout'**, **modules=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/utils/_show_runtime.py#L59)[#](#scikitplot.show_runtime "Link to this definition")
:   Print or return the CPU features and kernels used on this machine.

    Parameters:
    :   ****mode****{‘stdout’, ‘dict’}, default=’stdout’
        :   `'stdout'` prints a short report; `'dict'` returns it.

        ****modules****iterable of str, optional
        :   Modules whose dispatched kernels to report (each is imported).
            Default: `DISPATCHING_MODULES`. `()` reports the CPU only.

    Returns:
    :   dict or None
        :   With `mode='dict'`: `baseline` (features the build requires),
            `found` / `not_found` (dispatch targets this CPU has / lacks),
            `environment` (NumPy’s two variables, `None` when unset) and
            `kernels` (`{module: {kernel: {signature: {"current": target,
            "available": targets}}}}`, NumPy’s `__cpu_targets_info__`).

    Raises:
    :   ValueError
        :   `mode` is not one of the values above.

        ImportError
        :   The compiled core is not installed (a partial distribution), or a
            module in `modules` cannot be imported.

        RuntimeError
        :   This CPU lacks the build’s baseline (raised by the import, with the
            missing features named).

    Parameters:
    :   * ****mode**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****modules**** ([**Iterable**](https://docs.python.org/3/library/typing.html#typing.Iterable "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**]** **|** **None**)

    Return type:
    :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] | None

    > **See also**
    > [`scikitplot.show_versions`](scikitplot.show_versions.html#scikitplot.show_versions "scikitplot.show_versions")
    :   versions of Python, scikit-plots and its dependencies.

    [`numpy.show_runtime`](https://numpy.org/devdocs/reference/generated/numpy.show_runtime.html#numpy.show_runtime "(in NumPy v2.7.dev0)")
    :   the same report for NumPy itself.

    Notes

    Kernels compiled for different targets may differ in the last bits of
    float32 results (different vector widths). Pin a target with
    `NPY_DISABLE_CPU_FEATURES` for bit-identical results across machines.

    Examples

    Try it in your browser!
    ```
    >>> import scikitplot as sp
    >>> info = sp.show_runtime(mode="dict")
    >>> sorted(info)
    ['baseline', 'environment', 'found', 'kernels', 'not_found']

    ```
    Go BackOpen In Tab