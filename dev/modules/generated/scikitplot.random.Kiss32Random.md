# Kiss32Random

class scikitplot.random.Kiss32Random(*int seed: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/cf1a68ff/scikitplot/random/__init__.py#L)
:   32-bit KISS RNG with complete serialization support.

    Period: ~2^121 (suitable for <16M data points)

    Parameters:
    :   **seed**int or None, optional
        :   Random seed. If None, uses default seed.

    Attributes:
    :   **default\_seed**int
        :   Default seed value (123456789)

        [`seed`](#scikitplot.random.Kiss32Random.seed "scikitplot.random.Kiss32Random.seed")int
        :   Kiss32Random.seed: int

        **lock**threading.RLock
        :   Thread lock (for shared access)

    > **See also**
    > [`Kiss64Random`](scikitplot.random.Kiss64Random.html#scikitplot.random.Kiss64Random "scikitplot.random.Kiss64Random")
    :   64-bit version for larger datasets

    [`KissRandom`](scikitplot.random.KissRandom.html#scikitplot.random.KissRandom "scikitplot.random.KissRandom")
    :   Factory function for auto-detecting

    [`KissSeedSequence`](scikitplot.random.KissSeedSequence.html#scikitplot.random.KissSeedSequence "scikitplot.random.KissSeedSequence")
    :   Seed sequence for initialization

    [`KissBitGenerator`](scikitplot.random.KissBitGenerator.html#scikitplot.random.KissBitGenerator "scikitplot.random.KissBitGenerator")
    :   NumPy-compatible bit generator

    [`KissGenerator`](scikitplot.random.KissGenerator.html#scikitplot.random.KissGenerator "scikitplot.random.KissGenerator")
    :   High-level generator using this BitGenerator

    [`KissRandomState`](scikitplot.random.KissRandomState.html#scikitplot.random.KissRandomState "scikitplot.random.KissRandomState")
    :   Inherites from KissGenerator

    [`default_rng`](scikitplot.random.default_rng.html#scikitplot.random.default_rng "scikitplot.random.default_rng")
    :   Convenience function to create generator

    **Notes**

    * Period: approximately 2^121
    * Not cryptographically secure
    * Suitable for up to ~2^24 data points
    * For larger datasets, use Kiss64Random
    * Thread-safe via context manager
    * Deterministic: same seed → same sequence
    * Complete pickle/JSON support

    The KISS32 algorithm combines:
    - Linear Congruential Generator (LCG)
    - Xorshift generator
    - Multiply-With-Carry (MWC) generator

    **References**

    [1]

    Marsaglia, G. (1999). “Random Number Generators.”

    **Examples**

    ```
    >>> rng = Kiss32Random(42)
    >>> rng.kiss()  # Random uint32
    >>>
    >>> # Context manager (thread-safe)
    >>> with rng:
    ...     value = rng.kiss()
    >>>
    >>> # Serialization
    >>> import pickle
    >>> restored = pickle.loads(pickle.dumps(rng))

    ```

    default\_seed = 123456789

    classmethod deserialize(*cls*, *data*)
    :   Deserialize from dict.

        Parameters:
        :   **data**dict
            :   Serialized state

        Returns:
        :   Kiss32Random
            :   Restored instance

        **Examples**

        ```
        >>> import json
        >>> rng = Kiss32Random(42)
        >>> json_str = json.dumps(rng.serialize())
        >>> data = json.loads(json_str)
        >>> restored = Kiss32Random.deserialize(data)

        ```

    flip(*self*) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Generate random binary value (0 or 1).

        Returns:
        :   int
            :   Either 0 or 1 with equal probability

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> rng.flip() in {0, 1}
        True

        ```

        Coin flip simulation:

        ```
        >>> rng = Kiss32Random(123)
        >>> flips = [rng.flip() for _ in range(1000)]
        >>> abs(sum(flips) - 500) < 50  # Approximately 50% heads
        True

        ```

    classmethod from\_dict(*cls*, *data*)
    :   Alias for deserialize().

    static get\_default\_seed() → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Get default seed value.

        Returns:
        :   int
            :   Default seed (123456789)

        Return type:
        :   [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")

        **Examples**

        ```
        >>> Kiss32Random.get_default_seed()
        123456789

        ```

    get\_params(*self*, *deep=True*)
    :   Get parameters (sklearn-style).

        Parameters:
        :   **deep**bool, default=True
            :   Unused, for sklearn compatibility

        Returns:
        :   dict
            :   Constructor parameters

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> params = rng.get_params()
        >>> print(params)
        {'seed': 42}

        ```

    get\_state(*self*)
    :   Get state dictionary.

        Returns:
        :   dict
            :   Complete state

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> state = rng.get_state()
        >>> print(state["seed"])
        42

        ```

    index(*self*, *n*) → size\_t
    :   Generate random index in range [0, n-1].

        Parameters:
        :   **n**int
            :   Upper bound (exclusive). Must be >= 0.

        Returns:
        :   int
            :   Random integer in [0, n-1], or 0 if n==0

        Raises:
        :   ValueError
            :   If n < 0

            TypeError
            :   If n not an integer

            OverflowError
            :   If n is larger than the platform’s `size_t`

        **Notes**

        * Handles n==0 gracefully (returns 0)
        * Unbiased: a draw below `2**32 mod n` is rejected before the
          modulo, so every index is equally likely. For `n <= 2**32` a
          seeded stream equals the plain modulo’s until the first rejection
          (probability below `n / 2**32` per draw); every later output is
          then shifted by one draw.
        * For `n > 2**32` two 32-bit draws make one 64-bit value, so every
          index below `n` is reachable; such a stream differs from the old
          one, which drew once.
        * `n` is any integer except `bool`.

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> idx = rng.index(100)
        >>> 0 <= idx < 100
        True

        ```

        Array indexing:

        ```
        >>> import numpy as np
        >>> arr = np.arange(100, 200)
        >>> rng = Kiss32Random(42)
        >>> random_element = arr[rng.index(len(arr))]

        ```

    kiss(*self*) → uint32\_t
    :   Generate next random 32-bit unsigned integer.

        Returns:
        :   int
            :   Random value in [0, 2^32-1]

        **Notes**

        This is the core RNG method. Other methods (flip, index) build on it.

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> value = rng.kiss()
        >>> 0 <= value < 2**32
        True

        ```

    lock
    :   !! processed by numpydoc !!

    static normalize\_seed(*int seed: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*) → [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")
    :   Normalize seed to valid non-zero value.

        Parameters:
        :   **seed**int
            :   User-provided seed

        Returns:
        :   int
            :   Normalized seed (original if non-zero, else default\_seed)

        Parameters:
        :   **seed** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")

        **Notes**

        Maps seed==0 to default\_seed to avoid degenerate RNG states.

        **Examples**

        ```
        >>> Kiss32Random.normalize_seed(42)
        42
        >>> Kiss32Random.normalize_seed(0)
        123456789

        ```

    reset(*self*, *int seed: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*) → [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   Reset RNG state with new seed.

        Parameters:
        :   **seed**int
            :   New seed value

        Raises:
        :   ValueError
            :   If seed out of range

        Parameters:
        :   **seed** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   None

        **Notes**

        Fully resets all internal state variables.

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> values1 = [rng.kiss() for _ in range(5)]
        >>> rng.reset(42)
        >>> values2 = [rng.kiss() for _ in range(5)]
        >>> values1 == values2
        True

        ```

    reset\_default(*self*) → [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   Reset to default seed.

        Equivalent to reset(default\_seed).

        **Examples**

        ```
        >>> rng = Kiss32Random()
        >>> rng.reset_default()
        >>> rng.seed == Kiss32Random.default_seed
        True

        ```

        Return type:
        :   None

    seed
    :   int

        Get current seed value.

        Returns:
        :   int
            :   Current seed

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> rng.seed
        42

        ```

        Type:
        :   [Kiss32Random.seed](#scikitplot.random.Kiss32Random.seed "scikitplot.random.Kiss32Random.seed")

    serialize(*self*)
    :   Serialize to JSON-compatible dict.

        Returns:
        :   dict
            :   JSON-serializable state

        **Examples**

        ```
        >>> import json
        >>> rng = Kiss32Random(42)
        >>> data = rng.serialize()
        >>> json_str = json.dumps(data)

        ```

    set\_params(*self*, *\*\*params*)
    :   Set parameters (sklearn-style).

        Parameters:
        :   **\*\*params**dict
            :   Parameters to set

        Returns:
        :   self
            :   For chaining

        **Examples**

        ```
        >>> rng = Kiss32Random(42)
        >>> rng.set_params(seed=123)
        >>> print(rng.seed)
        123

        ```

    set\_seed(*self*, *int seed: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*) → [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)")
    :   Set new seed (alias for reset).

        Parameters:
        :   **seed**int
            :   New seed value

        Parameters:
        :   **seed** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   None

        **Examples**

        ```
        >>> rng = Kiss32Random()
        >>> rng.set_seed(42)

        ```

    set\_state(*self*, *state*)
    :   Set state from dictionary.

        Parameters:
        :   **state**dict
            :   State from get\_state()

        **Examples**

        ```
        >>> rng1 = Kiss32Random(42)
        >>> state = rng1.get_state()
        >>> rng2 = Kiss32Random(0)
        >>> rng2.set_state(state)

        ```

    to\_dict(*self*)
    :   Alias for serialize().

## Gallery examples

![](../../_images/sphx_glr_plot_kiss_random_thumb.png)

[Enhanced KISS Random Generator - Complete Usage Examples](../../auto_examples/random/plot_kiss_random.html)

Enhanced KISS Random Generator - Complete Usage Examples