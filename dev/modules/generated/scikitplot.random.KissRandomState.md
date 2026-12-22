# KissRandomState

class scikitplot.random.KissRandomState(*seed=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/random/__init__.py#L)
:   NumPy RandomState-compatible interface with complete serialization.

    KissRandomState : Inherites from KissGenerator.
    Provides legacy numpy.random.RandomState API for backward compatibility.

    Parameters:
    :   **seed**int or None, optional
        :   Random seed

    Attributes:
    :   [`bit_generator`](#scikitplot.random.KissRandomState.bit_generator "scikitplot.random.KissRandomState.bit_generator")KissBitGenerator
        :   Gets the bit generator instance used by the generator

    > **See also**
    > [`Kiss32Random`](scikitplot.random.Kiss32Random.html#scikitplot.random.Kiss32Random "scikitplot.random.Kiss32Random")
    :   32-bit version for smaller datasets

    [`Kiss64Random`](scikitplot.random.Kiss64Random.html#scikitplot.random.Kiss64Random "scikitplot.random.Kiss64Random")
    :   64-bit version for larger datasets

    [`KissRandom`](scikitplot.random.KissRandom.html#scikitplot.random.KissRandom "scikitplot.random.KissRandom")
    :   Factory function for auto-detecting

    [`KissSeedSequence`](scikitplot.random.KissSeedSequence.html#scikitplot.random.KissSeedSequence "scikitplot.random.KissSeedSequence")
    :   Seed sequence for initialization

    [`KissBitGenerator`](scikitplot.random.KissBitGenerator.html#scikitplot.random.KissBitGenerator "scikitplot.random.KissBitGenerator")
    :   NumPy-compatible bit generator

    [`KissGenerator`](scikitplot.random.KissGenerator.html#scikitplot.random.KissGenerator "scikitplot.random.KissGenerator")
    :   High-level generator using this BitGenerator

    [`default_rng`](scikitplot.random.default_rng.html#scikitplot.random.default_rng "scikitplot.random.default_rng")
    :   Convenience function to create generator

    **Notes**

    This class provides the same interface as numpy.random.RandomState
    for users who prefer the legacy API. All serialization methods
    are inherited from KissGenerator.

    **Examples**

    ```
    >>> rs = KissRandomState(42)
    >>> rs.rand(5)  # Like np.random.rand
    >>> rs.randint(0, 100, size=10)  # Like np.random.randint
    >>> rs.randn(5)  # Like np.random.randn
    >>>
    >>> # Set/get bit generator
    >>> bg = rs.get_bit_generator()
    >>> rs.set_bit_generator(KissBitGenerator(123))
    >>>
    >>> # Serialization
    >>> import pickle
    >>> restored = pickle.loads(pickle.dumps(rs))

    ```

    bit\_generator
    :   Gets the bit generator instance used by the generator

        Returns:
        :   **bit\_generator**KissBitGenerator
            :   The bit generator instance used by the generator

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> bg = gen.get_bit_generator()
        >>> print(type(bg))
        <class 'KissBitGenerator'>

        ```

    choice(*self*, *a*, *size=None*, *replace=True*, *p=None*)
    :   Random sample from array.

        Parameters:
        :   **a**int or array\_like
            :   If int, random sample from np.arange(a)

            **size**int or tuple, optional
            :   Output shape

            **replace**bool, default=True
            :   Whether to sample with replacement

            **p**array\_like, optional
            :   Probabilities for each element

        Returns:
        :   scalar or ndarray
            :   Random samples

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> gen.choice(10, size=5)
        array([...])

        ```

    classmethod deserialize(*cls*, *data*)
    :   Deserialize a KissGenerator from a JSON-compatible dict.

        Parameters:
        :   **data**dict
            :   Serialized generator state.

        Returns:
        :   KissGenerator
            :   Fully restored generator instance.

        Raises:
        :   TypeError
            :   If types are invalid.

            KeyError
            :   If required fields are missing.

            ValueError
            :   If state is incompatible or unsupported.

        **Examples**

        ```
        >>> import json
        >>> gen = KissGenerator(42)
        >>> json_str = json.dumps(gen.serialize())
        >>> data = json.loads(json_str)
        >>> restored = KissGenerator.deserialize(data)

        ```

    classmethod from\_dict(*cls*, *data*)
    :   Alias for deserialize().

    get\_bit\_generator(*self*)
    :   Get underlying bit generator.

        Returns:
        :   KissBitGenerator
            :   The bit generator

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> bg = gen.get_bit_generator()
        >>> print(type(bg))
        <class 'KissBitGenerator'>

        ```

    get\_params(*self*, *deep=True*)
    :   Get parameters (sklearn-style).

        Parameters:
        :   **deep**bool, default=True
            :   If True, include nested params

        Returns:
        :   dict
            :   Parameters

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> params = gen.get_params()

        ```

    get\_state(*self*)
    :   Get state dictionary.

        Returns:
        :   dict
            :   Complete state

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> state = gen.get_state()
        >>> print("bit_generator_state" in state)
        True

        ```

    integers(*self*, *low*, *high=None*, *size=None*, *dtype=np.int64*, *endpoint=False*)
    :   Random integers in [low, high) or [low, high].

        Parameters:
        :   **low**int
            :   Lowest value (inclusive)

            **high**int, optional
            :   Highest value (exclusive unless endpoint=True)

            **size**int or tuple, optional
            :   Output shape

            **dtype**dtype, default=np.int64
            :   Data type

            **endpoint**bool, default=False
            :   If True, sample from [low, high] instead of [low, high)

        Returns:
        :   int or ndarray
            :   Random integers

        Raises:
        :   TypeError
            :   If a bound is not an integer (a Python or numpy integer; `bool`
                is refused, as in `index`).

            ValueError
            :   If `low >= high`, or the range holds more than `2**64` values
                (more than one 64-bit draw can reach).

        **Notes**

        Unbiased (R6-1): a raw draw below `2**64 mod (high - low)` is
        rejected before the modulo. A seeded stream equals the plain modulo’s
        until the first rejection (probability below `(high - low) / 2**64`
        per draw); every later output is then shifted by one draw.

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> gen.integers(0, 10, size=5)
        array([...])

        ```

    normal(*self*, *loc=0.0*, *scale=1.0*, *size=None*)
    :   Normal distribution (Box-Muller transform).

        Parameters:
        :   **loc**float, default=0.0
            :   Mean

            **scale**float, default=1.0
            :   Standard deviation

            **size**int or tuple, optional
            :   Output shape

        Returns:
        :   float or ndarray
            :   Normal samples

        **Notes**

        Uses the Box-Muller transform:
        :   z = sqrt(-2 \* log(u1)) \* cos(2 \* pi \* u2)

        where u1, u2 are i.i.d. Uniform(0, 1).

        u1 is clamped away from zero to prevent log(0) = -inf. Since
        KissBitGenerator.random() maps [0, 2^64-1] onto [0.0, 1.0) and zero
        is a valid raw value, u1 == 0.0 is possible (probability 1/2^64).

        The size != None path is fully vectorized in NumPy’s C layer.
        No Python list or scalar boxing is performed, which avoids the
        GCC -Wstringop-overflow false positives triggered by Python 3.13t’s
        free-threaded Py\_INCREF atomic operations.

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> gen.normal(0, 1, size=1000)
        array([...])

        ```

    permutation(*self*, *x*, *axis=0*)
    :   Randomly permute sequence or return permuted range.

        Parameters:
        :   **x**int or array-like
            :   If int, permute np.arange(x).
                If array-like, permute copy of array.

            **axis**int, default=0
            :   Axis to permute along

        Returns:
        :   ndarray
            :   Permuted sequence

        > **See also**
        > [`shuffle`](scikitplot.random.shuffle.html#scikitplot.random.shuffle "scikitplot.random.shuffle")
        :   In-place shuffle (destructive)

        [`choice`](scikitplot.random.choice.html#scikitplot.random.choice "scikitplot.random.choice")
        :   Random sampling

        **Notes**

        Unlike shuffle(), this returns a permuted copy without
        modifying the input.

        **Examples**

        ```
        >>> gen = KissGenerator()
        >>> gen.permutation(10)  # Permuted [0, 1, ..., 9]
        array([3, 7, 1, 9, 2, 5, 8, 0, 6, 4])
        >>>
        >>> # Permute array (returns copy)
        >>> arr = np.array([1, 2, 3, 4])
        >>> gen.permutation(arr)
        array([3, 1, 4, 2])
        >>> arr  # Original unchanged
        array([1, 2, 3, 4])

        ```

    rand(*self*, *\*args*)
    :   Random values in [0, 1) with given shape.

        Parameters:
        :   **\*args**ints
            :   Shape dimensions

        Returns:
        :   ndarray
            :   Random values

        **Examples**

        ```
        >>> rs = KissRandomState(42)
        >>> rs.rand(3, 4)  # 3x4 array

        ```

    randint(*self*, *low*, *high=None*, *size=None*, *dtype=np.int64*)
    :   Random integers in [low, high).

        Parameters:
        :   **low**int
            :   Lowest value (inclusive)

            **high**int, optional
            :   Highest value (exclusive)

            **size**int or tuple, optional
            :   Output shape

            **dtype**dtype, default=np.int64
            :   Data type

        Returns:
        :   int or ndarray
            :   Random integers

        Raises:
        :   TypeError
            :   If a bound is not an integer (or is a `bool`); array bounds are
                not supported.

            ValueError
            :   As [`KissGenerator.integers`](scikitplot.random.KissGenerator.html#scikitplot.random.KissGenerator.integers "scikitplot.random.KissGenerator.integers").

        **Examples**

        ```
        >>> rs = KissRandomState(42)
        >>> rs.randint(0, 10, size=5)

        ```

    randn(*self*, *\*args*)
    :   Standard normal distribution with given shape.

        Parameters:
        :   **\*args**ints
            :   Shape dimensions

        Returns:
        :   ndarray
            :   Normal samples

        **Examples**

        ```
        >>> rs = KissRandomState(42)
        >>> rs.randn(3, 4)  # 3x4 array

        ```

    random(*self*, *size=None*, *dtype=np.float64*, *out=None*)
    :   Random floats in [0, 1).

        Parameters:
        :   **size**int or tuple, optional
            :   Output shape

            **dtype**dtype, default=np.float64
            :   Output data type

            **out**ndarray, optional
            :   Output array

        Returns:
        :   float or ndarray
            :   Random values

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> gen.random(5)
        array([...])

        ```

    random\_sample(*self*, *size=None*)
    :   Random floats in [0, 1).

    seed(*self*, *seed=None*)
    :   Seed the generator.

        Parameters:
        :   **seed**int or None, optional
            :   Random seed

        **Examples**

        ```
        >>> rs = KissRandomState(42)
        >>> rs.seed(123)  # Re-seed

        ```

    serialize(*self*)
    :   Serialize to JSON-compatible dict.

        Returns:
        :   dict
            :   JSON-serializable state

        **Examples**

        ```
        >>> import json
        >>> gen = KissGenerator(42)
        >>> data = gen.serialize()
        >>> json_str = json.dumps(data)

        ```

    set\_bit\_generator(*self*, *bit\_generator*)
    :   Set new bit generator.

        Parameters:
        :   **bit\_generator**KissBitGenerator
            :   New bit generator

        Raises:
        :   TypeError
            :   If not KissBitGenerator

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> new_bg = KissBitGenerator(123)
        >>> gen.set_bit_generator(new_bg)

        ```

    set\_params(*self*, *\*\*params*)
    :   Set parameters (sklearn-style).

        Parameters:
        :   **\*\*params**dict
            :   Parameters to set

        Returns:
        :   self

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> gen.set_params(bit_generator={"seed": 123})

        ```

    set\_state(*self*, *state*)
    :   Set state from dictionary.

        Parameters:
        :   **state**dict
            :   State from get\_state()

        **Examples**

        ```
        >>> gen1 = KissGenerator(42)
        >>> state = gen1.get_state()
        >>> gen2 = KissGenerator(0)
        >>> gen2.set_state(state)

        ```

    shuffle(*self*, *x*)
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

    spawn(*self*, *n\_children*)
    :   Create independent child Generators.

        Parameters:
        :   **n\_children**int
            :   Number of children to spawn

        Returns:
        :   list of KissGenerator
            :   Independent generators

        Raises:
        :   ValueError
            :   If n\_children < 1

        > **See also**
        > [`KissSeedSequence.spawn`](scikitplot.random.KissSeedSequence.html#scikitplot.random.KissSeedSequence.spawn "scikitplot.random.KissSeedSequence.spawn")
        :   Low-level seed sequence spawning

        **Notes**

        Uses seed sequence spawning to ensure statistical independence.
        Each child generator has its own independent random stream.

        Useful for parallel computation where each worker needs an
        independent RNG.

        **Examples**

        ```
        >>> gen = KissGenerator()
        >>> children = gen.spawn(4)
        >>> print(len(children))
        3

        ```

        Use in parallel computation

        ```
        >>> from concurrent.futures import ThreadPoolExecutor
        >>> def worker(gen):
        ...     return gen.random(100).mean()
        >>>
        >>> with ThreadPoolExecutor() as executor:
        ...     results = list(executor.map(worker, children))

        ```

    to\_dict(*self*)
    :   Alias for serialize().

    uniform(*self*, *low=0.0*, *high=1.0*, *size=None*)
    :   Uniform distribution in [low, high).

        Parameters:
        :   **low**float, default=0.0
            :   Lower bound (inclusive)

            **high**float, default=1.0
            :   Upper bound (exclusive)

            **size**int or tuple, optional
            :   Output shape

        Returns:
        :   float or ndarray
            :   Uniform samples

        **Examples**

        ```
        >>> gen = KissGenerator(42)
        >>> gen.uniform(0, 10, size=5)
        array([...])

        ```