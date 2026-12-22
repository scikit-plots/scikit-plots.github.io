# tweedie

scikitplot.stats.tweedie = <scikitplot.externals.\_tweedie.\_tweedie\_dist.tweedie\_gen object>[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/externals/_tweedie/_tweedie_dist.py#L)
:   An instance of [`tweedie_gen`](scikitplot.stats.tweedie_gen.html#scikitplot.stats.tweedie_gen "scikitplot.stats.tweedie_gen"), providing Tweedie distribution functionality.

    This instance provides:

    * probability density function (pdf)
    * cumulative distribution function (cdf)
    * random sampling

    for the Tweedie distribution.

    The Tweedie distribution is part of the exponential dispersion family, characterized
    by a `p` parameter that determines its behavior:

    * `p = 0`: Gaussian distribution
    * `p = 1`: Poisson distribution
    * `p = 2`: Gamma distribution
    * `p = 3`: Inverse Gaussian distribution
    * `1 < p < 2`: Compound Poisson-Gamma distribution

    Parameters:
    :   **p**float
        :   Tweedie power parameter.

        **mu**float
        :   Mean or location parameter.

        **phi**float
        :   Dispersion parameter, controlling the variance of the distribution.

    > **See also**
    > [`tweedie_gen`](scikitplot.stats.tweedie_gen.html#scikitplot.stats.tweedie_gen "scikitplot.stats.tweedie_gen")
    :   A Tweedie continuous random variable.

    **Examples**

    Compute the pdf and cdf at a given point:

    ```
    >>> import numpy as np
    >>> from scikitplot.stats import tweedie
    >>> x = 2.0
    >>> pdf_val = tweedie.pdf(x, p=1.5, mu=1, phi=1)
    >>> cdf_val = tweedie.cdf(x, p=1.5, mu=1, phi=1)
    >>> pdf_val, cdf_val

    ```
    ```
    (np.float64(0.15640119832636348), np.float64(0.8519363569424107))

    ```

    Generate random variates:

    ```
    >>> import numpy as np
    >>> from scikitplot.stats import tweedie
    >>> rvs = tweedie.rvs(p=1.5, mu=1, phi=1, size=16)
    >>> rvs

    ```
    ```
    array([0.80760354, 1.02480925, 1.73202814, 1.07876709, 0.18682988,
           0.48119529, 0.        , 2.63817877, 1.42869837, 0.24058131,
           1.8005257 , 1.74032907, 0.        , 0.27055838, 5.80205483,
           0.        ])

    ```

    Plot the pdf over a range:

    ```
    >>> import numpy as np
    >>> from scikitplot.stats import tweedie
    >>> import matplotlib.pyplot as plt
    >>> x = np.linspace(0, 5, 100)
    >>> y = tweedie.pdf(x, p=1.5, mu=1, phi=1)
    >>> plt.plot(x, y, label='Tweedie pdf (p=1.5, mu=1, phi=1)')
    >>> plt.xlabel("x")
    >>> plt.ylabel("Density")
    >>> plt.legend()
    >>> plt.show()

    ```
    ![../../_images/scikitplot.stats.tweedie_2_0.png](../../_images/scikitplot.stats.tweedie_2_0.png)

    ([`Source code`](../../_downloads/f15f7aafe3ae9876195d9b591368d860/scikitplot-stats-tweedie-1.py), [`png`](../../_downloads/480baada8eedbf3aa619ab658665ed70/scikitplot-stats-tweedie-1.png))

    ![../../_images/scikitplot-stats-tweedie-1.png](../../_images/scikitplot-stats-tweedie-1.png)