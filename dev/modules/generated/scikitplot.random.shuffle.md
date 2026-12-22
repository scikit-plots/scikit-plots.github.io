# shuffle

scikitplot.random.shuffle(*self*, *x*)
:   Shuffle array in-place (Fisher-Yates algorithm).

    Parameters:
    :   **x**ndarray
        :   Array to shuffle

    **Examples**

    ```
    >>> gen = KissGenerator(42)
    >>> arr = np.arange(10)
    >>> gen.shuffle(arr)
    >>> print(arr)  # shuffled

    ```