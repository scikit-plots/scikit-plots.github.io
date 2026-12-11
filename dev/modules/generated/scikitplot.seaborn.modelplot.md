# modelplot[#](#modelplot "Link to this heading")

scikitplot.seaborn.modelplot(**data=None**, **\***, **x=None**, **y=None**, **hue=None**, **x\_estimator=None**, **kind=None**, **top\_n=None**, **error\_bars=True**, **color=None**, **ax=None**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/f11d2956/scikitplot/seaborn/_model.py#L226)[#](#scikitplot.seaborn.modelplot "Link to this definition")
:   Plot a fitted model’s attributes.

    Supported kinds:

    * `'feature_importances'` (default): `x_estimator.feature_importances_`
      as horizontal bars, largest on top, labelled with
      `feature_names_in_` (or `x0`, `x1`, …). For an ensemble whose
      members all expose importances, error bars show their standard
      deviation across members.

    Parameters:
    :   ****data, x, y, hue****None
        :   Not used: the plotted values come from `x_estimator`. Passing any of
            them raises [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError "(in Python v3.15)"); for a confusion matrix of labels and
            predictions use [`evalplot`](scikitplot.seaborn.evalplot.html#scikitplot.seaborn.evalplot "scikitplot.seaborn.evalplot").

        ****x\_estimator****estimator
        :   Fitted estimator with `feature_importances_` (for example a random
            forest or gradient boosting model). For a
            [`Pipeline`](https://scikit-learn.org/dev/modules/generated/sklearn.pipeline.Pipeline.html#sklearn.pipeline.Pipeline "(in scikit-learn v1.11)"), pass `pipeline[-1]`.

        ****kind****{‘feature\_importances’} or None, default=None
        :   Kind of plot; `None` means `'feature_importances'`. Matching is
            case-insensitive.

        ****top\_n****int or None, default=None
        :   Show only the `top_n` most important features. Ties keep the input
            feature order.

        ****error\_bars****bool, default=True
        :   Draw the spread across ensemble members when it is available.

        ****color****color or None, default=None
        :   Bar color; `None` uses the Axes’ property cycle.

        ****ax****matplotlib.axes.Axes or None, default=None
        :   Axes to draw on; `None` uses [`matplotlib.pyplot.gca`](https://matplotlib.org/devdocs/api/_as_gen/matplotlib.pyplot.gca.html#matplotlib.pyplot.gca "(in Matplotlib v3.12.0.dev1011+gc33d6e544)").

        ****\*\*kwargs****
        :   Passed to [`matplotlib.axes.Axes.barh`](https://matplotlib.org/devdocs/api/_as_gen/matplotlib.axes.Axes.barh.html#matplotlib.axes.Axes.barh "(in Matplotlib v3.12.0.dev1011+gc33d6e544)") (for example `alpha`,
            `edgecolor`, `xerr` to override the error bars).

    Returns:
    :   matplotlib.axes.Axes
        :   The Axes with the plot.

    Raises:
    :   ValueError
        :   If `x_estimator` is missing, `kind` is unsupported, `top_n` is
            not a positive integer, data variables are passed, or the importances
            are empty or not finite.

        TypeError
        :   If `x_estimator` has no `feature_importances_`.

        sklearn.exceptions.NotFittedError
        :   If `x_estimator` is not fitted.

    Parameters:
    :   * ****kind**** ([**Literal**](https://docs.python.org/3/library/typing.html#typing.Literal "(in Python v3.15)")**[****'feature\_importances'****]** **|** **None**)
        * ****top\_n**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") **|** **None**)
        * ****error\_bars**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * ****ax**** ([**Axes**](https://matplotlib.org/devdocs/api/_as_gen/matplotlib.axes.Axes.html#matplotlib.axes.Axes "(in Matplotlib v3.12.0.dev1011+gc33d6e544)") **|** **None**)

    Return type:
    :   [**Axes**](https://matplotlib.org/devdocs/api/_as_gen/matplotlib.axes.Axes.html#matplotlib.axes.Axes "(in Matplotlib v3.12.0.dev1011+gc33d6e544)")

    > **See also**
    > [`evalplot`](scikitplot.seaborn.evalplot.html#scikitplot.seaborn.evalplot "scikitplot.seaborn.evalplot")
    :   Confusion matrix and classification report from labels.

    [`sklearn.inspection.permutation_importance`](https://scikit-learn.org/dev/modules/generated/sklearn.inspection.permutation_importance.html#sklearn.inspection.permutation_importance "(in scikit-learn v1.11)")
    :   Model-agnostic importances.

    Notes

    User note: impurity-based importances (trees) are computed on the training
    data and favour high-cardinality features; prefer
    [`permutation_importance`](https://scikit-learn.org/dev/modules/generated/sklearn.inspection.permutation_importance.html#sklearn.inspection.permutation_importance "(in scikit-learn v1.11)") on held-out data when
    that matters.

    Developer note: before 2026-12-05 this function ignored `x_estimator`
    and drew a confusion matrix from `x`/`y` whatever `kind` said;
    those arguments now raise instead of being silently reinterpreted.

    Examples

    Try it in your browser!
    ```
    >>> from sklearn.datasets import load_iris
    >>> from sklearn.ensemble import RandomForestClassifier
    >>> import scikitplot.seaborn as sp
    >>> X, y = load_iris(return_X_y=True, as_frame=True)
    >>> model = RandomForestClassifier(random_state=0).fit(X, y)
    >>> sp.modelplot(x_estimator=model, top_n=3)

    ```
    ```
    <Axes: title={'center': 'Feature importances'}, xlabel='Importance'>

    ```
    ![../../_images/scikitplot.seaborn.modelplot_0_1.png](../../_images/scikitplot.seaborn.modelplot_0_1.png)Go BackOpen In Tab

Make live