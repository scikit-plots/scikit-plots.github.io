# SpacingDummyLayer[#](#spacingdummylayer "Link to this heading")

class scikitplot.visualkeras.SpacingDummyLayer(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/externals/_visualkeras/layer_utils.py#L25)[#](#scikitplot.visualkeras.SpacingDummyLayer "Link to this definition")
:   Placeholder layer used only to create visual gaps in a diagram.

    This layer has no semantic effect on the underlying model architecture. It
    exists so that renderers can detect intentional spacing between model
    sections without requiring a separate external layout description.

    Parameters:
    :   ****spacing****int, default=50
        :   Requested amount of visual separation associated with this layer.

            Renderers may interpret this as extra layout space between neighboring
            blocks. The value exists to support intentional grouping in diagrams and
            is not used during model training or inference.

    Parameters:
    :   ****spacing**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

    \_\_call\_\_(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L925)[#](#scikitplot.visualkeras.SpacingDummyLayer.__call__ "Link to this definition")
    :   Call self as a function.

    add\_loss(**loss**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1325)[#](#scikitplot.visualkeras.SpacingDummyLayer.add_loss "Link to this definition")
    :   Can be called inside of the `call()` method to add a scalar loss.

        Example:

        [``](#id1)[`](#id3)python
        class MyLayer(Layer):

        > …
        > def call(self, x):
        >
        > > self.add\_loss(ops.sum(x))
        > > return x

        [``](#id5)[`](#id7)

    add\_metric(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1878)[#](#scikitplot.visualkeras.SpacingDummyLayer.add_metric "Link to this definition")

    add\_variable(**shape**, **initializer**, **dtype=None**, **trainable=True**, **autocast=True**, **regularizer=None**, **constraint=None**, **layout=None**, **name=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L510)[#](#scikitplot.visualkeras.SpacingDummyLayer.add_variable "Link to this definition")
    :   Add a weight variable to the layer.

        Alias of `add_weight()`.

    add\_weight(**\*args**, **shape=None**, **initializer=None**, **dtype=None**, **trainable=True**, **autocast=True**, **regularizer=None**, **constraint=None**, **aggregation='none'**, **overwrite\_with\_gradient=False**, **layout=None**, **name=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L538)[#](#scikitplot.visualkeras.SpacingDummyLayer.add_weight "Link to this definition")
    :   Add a weight variable to the layer.

        Parameters:
        :   * ****shape**** – Shape tuple for the variable. Must be fully-defined
              (no `None` entries). Defaults to `()` (scalar) if unspecified.
            * ****initializer**** – Initializer object to use to populate the initial
              variable value, or string name of a built-in initializer
              (e.g. `"random_normal"`). If unspecified, defaults to
              `"glorot_uniform"` for floating-point variables and to `"zeros"`
              for all other types (e.g. int, bool).
            * ****dtype**** – Dtype of the variable to create, e.g. `"float32"`. If
              unspecified, defaults to the layer’s variable dtype
              (which itself defaults to `"float32"` if unspecified).
            * ****trainable**** – Boolean, whether the variable should be trainable via
              backprop or whether its updates are managed manually. Defaults
              to `True`.
            * ****autocast**** – Boolean, whether to autocast layers variables when
              accessing them. Defaults to `True`.
            * ****regularizer**** – Regularizer object to call to apply penalty on the
              weight. These penalties are summed into the loss function
              during optimization. Defaults to `None`.
            * ****constraint**** – Contrainst object to call on the variable after any
              optimizer update, or string name of a built-in constraint.
              Defaults to `None`.
            * ****aggregation**** – Optional string, one of `None`, `"none"`, `"mean"`,
              `"sum"` or `"only_first_replica"`. Annotates the variable with
              the type of multi-replica aggregation to be used for this
              variable when writing custom data parallel training loops.
              Defaults to `"none"`.
            * ****overwrite\_with\_gradient**** – Boolean, whether to overwrite the variable
              with the computed gradient. This is useful for float8 training.
              Defaults to `False`.
            * ****layout**** – Optional. Sharding layout for the variable, used instead of
              the one the active Distribution would assign. Either a
              `keras.distribution.TensorLayout` with its `device_mesh` set, or
              a backend-specific layout.
            * ****name**** – String name of the variable. Useful for debugging purposes.

    build(**input\_shape**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L439)[#](#scikitplot.visualkeras.SpacingDummyLayer.build "Link to this definition")

    build\_from\_config(**config**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L490)[#](#scikitplot.visualkeras.SpacingDummyLayer.build_from_config "Link to this definition")
    :   Builds the layer’s states with the supplied config dict.

        By default, this method calls the `build(config["input_shape"])` method,
        which creates weights based on the layer’s input shape in the supplied
        config. If your config contains other information needed to load the
        layer’s state, you should override this method.

        Parameters:
        :   ****config**** – Dict containing the input shape associated with this layer.

    call(**inputs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/externals/_visualkeras/layer_utils.py#L49)[#](#scikitplot.visualkeras.SpacingDummyLayer.call "Link to this definition")

    property compute\_dtype[#](#scikitplot.visualkeras.SpacingDummyLayer.compute_dtype "Link to this definition")
    :   The dtype of the computations performed by the layer.

    compute\_mask(**inputs**, **previous\_mask**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L917)[#](#scikitplot.visualkeras.SpacingDummyLayer.compute_mask "Link to this definition")

    compute\_output\_shape(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1318)[#](#scikitplot.visualkeras.SpacingDummyLayer.compute_output_shape "Link to this definition")

    compute\_output\_spec(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1272)[#](#scikitplot.visualkeras.SpacingDummyLayer.compute_output_spec "Link to this definition")

    count\_params()[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1888)[#](#scikitplot.visualkeras.SpacingDummyLayer.count_params "Link to this definition")
    :   Count the total number of scalars composing the weights.

        Returns:
        :   An integer count.

    property dtype[#](#scikitplot.visualkeras.SpacingDummyLayer.dtype "Link to this definition")
    :   Alias of `layer.variable_dtype`.

    property dtype\_policy[#](#scikitplot.visualkeras.SpacingDummyLayer.dtype_policy "Link to this definition")
    :   !! processed by numpydoc !!

    classmethod from\_config(**config**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/ops/operation.py#L332)[#](#scikitplot.visualkeras.SpacingDummyLayer.from_config "Link to this definition")
    :   Creates an operation from its config.

        This method is the reverse of `get_config`, capable of instantiating the
        same operation from the config dictionary.

        Note: If you override this method, you might receive a serialized dtype
        config, which is a `dict`. You can deserialize it as follows:

        [``](#id9)[`](#id11)python
        if “dtype” in config and isinstance(config[“dtype”], dict):

        > policy = dtype\_policies.deserialize(config[“dtype”])

        [``](#id13)[`](#id15)

        Parameters:
        :   ****config**** – A Python dictionary, typically the output of `get_config`.

        Returns:
        :   An operation instance.

    get\_build\_config()[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L466)[#](#scikitplot.visualkeras.SpacingDummyLayer.get_build_config "Link to this definition")
    :   Returns a dictionary with the layer’s input shape.

        This method returns a config dict that can be used by
        `build_from_config(config)` to create all states (e.g. Variables and
        Lookup tables) needed by the layer.

        By default, the config only contains the input shape that the layer
        was built with. If you’re writing a custom layer that creates state in
        an unusual way, you should override this method to make sure this state
        is already created when Keras attempts to load its value upon model
        loading.

        Returns:
        :   A dict containing the input shape associated with the layer.

    get\_config()[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/externals/_visualkeras/layer_utils.py#L52)[#](#scikitplot.visualkeras.SpacingDummyLayer.get_config "Link to this definition")
    :   Returns the config of the object.

        An object config is a Python dictionary (serializable)
        containing the information needed to re-instantiate it.

    get\_weights()[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L793)[#](#scikitplot.visualkeras.SpacingDummyLayer.get_weights "Link to this definition")
    :   Return the values of `layer.weights` as a list of NumPy arrays.

    property input[#](#scikitplot.visualkeras.SpacingDummyLayer.input "Link to this definition")
    :   Retrieves the input tensor(s) of a symbolic operation.

        Only returns the tensor(s) corresponding to the **first time**
        the operation was called.

        Note that for a layer called more than once (a shared layer),
        this property returns the inputs of the first call only, even
        though the layer has several inputs. There is no public accessor
        for the inputs of the other calls. Keep a reference to the
        inputs used in each call instead.

        Returns:
        :   Input tensor or list of input tensors.

    property input\_dtype[#](#scikitplot.visualkeras.SpacingDummyLayer.input_dtype "Link to this definition")
    :   The dtype layer inputs should be converted to.

    property input\_spec[#](#scikitplot.visualkeras.SpacingDummyLayer.input_spec "Link to this definition")
    :   !! processed by numpydoc !!

    load\_own\_variables(**store**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1847)[#](#scikitplot.visualkeras.SpacingDummyLayer.load_own_variables "Link to this definition")
    :   Loads the state of the layer.

        You can override this method to take full control of how the state of
        the layer is loaded upon calling `keras.models.load_model()`.

        Parameters:
        :   ****store**** – Dict from which the state of the model will be loaded.

    lora\_enabled = False[#](#scikitplot.visualkeras.SpacingDummyLayer.lora_enabled "Link to this definition")

    property losses[#](#scikitplot.visualkeras.SpacingDummyLayer.losses "Link to this definition")
    :   List of scalar losses from `add_loss`, regularizers and sublayers.

    property metrics[#](#scikitplot.visualkeras.SpacingDummyLayer.metrics "Link to this definition")
    :   List of all metrics.

    property metrics\_variables[#](#scikitplot.visualkeras.SpacingDummyLayer.metrics_variables "Link to this definition")
    :   List of all metric variables.

    property non\_trainable\_variables[#](#scikitplot.visualkeras.SpacingDummyLayer.non_trainable_variables "Link to this definition")
    :   List of all non-trainable layer state.

        This extends `layer.non_trainable_weights` to include all state used by
        the layer including state for metrics and [`](#id17)SeedGenerator`s.

    property non\_trainable\_weights[#](#scikitplot.visualkeras.SpacingDummyLayer.non_trainable_weights "Link to this definition")
    :   List of all non-trainable weight variables of the layer.

        These are the weights that should not be updated by the optimizer during
        training. Unlike, `layer.non_trainable_variables` this excludes metric
        state and random seeds.

    property output[#](#scikitplot.visualkeras.SpacingDummyLayer.output "Link to this definition")
    :   Retrieves the output tensor(s) of a layer.

        Only returns the tensor(s) corresponding to the **first time**
        the operation was called.

        Note that for a layer called more than once (a shared layer),
        this property returns the output of the first call only, silently
        ignoring the later calls. There is no public accessor for the
        outputs of the other calls.

        To access the output of a specific call, keep a reference to the
        tensor returned by that call:

        [``](#id19)[`](#id21)python
        inputs\_a = keras.Input(shape=(3,))
        inputs\_b = keras.Input(shape=(3,))
        shared = keras.layers.Dense(2)

        outputs\_a = shared(inputs\_a) # First call.
        outputs\_b = shared(inputs\_b) # Second call.

        # `shared.output` is `outputs_a`, the first call’s output, not
        # `outputs_b`. Use the returned tensors directly instead.
        model = keras.Model([inputs\_a, inputs\_b], [outputs\_a, outputs\_b])
        [``](#id23)[`](#id25)

        Returns:
        :   Output tensor or list of output tensors.

    property path[#](#scikitplot.visualkeras.SpacingDummyLayer.path "Link to this definition")
    :   The path of the layer.

        If the layer has not been built yet, it will be `None`.

    property quantization\_mode[#](#scikitplot.visualkeras.SpacingDummyLayer.quantization_mode "Link to this definition")
    :   The quantization mode of this layer, `None` if not quantized.

    quantize(**mode=None**, **type\_check=True**, **config=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1518)[#](#scikitplot.visualkeras.SpacingDummyLayer.quantize "Link to this definition")
    :   Quantizes this layer in place.

        Resolves `mode`/`config` into a `QuantizationConfig`, validates that
        the layer supports the mode **before** mutating any state, then lets
        the mode’s strategy compute and swap the variables and updates the
        dtype policy.

        A layer supports quantization by defining
        `_quantization_geometry()`; only instances of the exact class that
        defines it can be quantized (pass `type_check=False` to quantize an
        instance of a subclass that inherits the geometry).

        The calibration modes (`"gptq"`, `"awq"`) compute a layer’s values
        from calibration data, so they raise here; `Model.quantize` runs
        them.

        Parameters:
        :   * ****mode**** – The quantization mode, e.g. `"int8"`. Optional if `config`
              is provided.
            * ****type\_check**** – Whether to reject subclasses of the class that owns
              the quantization support. Defaults to `True`.
            * ****config**** – Optional `QuantizationConfig` carrying the mode and its
              parameters.

    quantized\_build(**input\_shape**, **mode**, **config=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1470)[#](#scikitplot.visualkeras.SpacingDummyLayer.quantized_build "Link to this definition")

    quantized\_call(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1760)[#](#scikitplot.visualkeras.SpacingDummyLayer.quantized_call "Link to this definition")

    rematerialized\_call(**layer\_call**, **\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L2167)[#](#scikitplot.visualkeras.SpacingDummyLayer.rematerialized_call "Link to this definition")
    :   Enable rematerialization dynamically for layer’s call method.

        Parameters:
        :   ****layer\_call**** – The original `call` method of a layer.

        Returns:
        :   Rematerialized layer’s `call` method.

    save\_own\_variables(**store**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1800)[#](#scikitplot.visualkeras.SpacingDummyLayer.save_own_variables "Link to this definition")
    :   Saves the state of the layer.

        You can override this method to take full control of how the state of
        the layer is saved upon calling `model.save()`.

        Parameters:
        :   ****store**** – Dict where the state of the model will be saved.

    set\_weights(**weights**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L797)[#](#scikitplot.visualkeras.SpacingDummyLayer.set_weights "Link to this definition")
    :   Sets the values of `layer.weights` from a list of NumPy arrays.

    stateless\_call(**trainable\_variables**, **non\_trainable\_variables**, **\*args**, **return\_losses=False**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L1153)[#](#scikitplot.visualkeras.SpacingDummyLayer.stateless_call "Link to this definition")
    :   Call the layer without any side effects.

        Parameters:
        :   * ****trainable\_variables**** – List of trainable variables of the model.
            * ****non\_trainable\_variables**** – List of non-trainable variables of the
              model.
            * ****\*args**** – Positional arguments to be passed to `call()`.
            * ****return\_losses**** – If `True`, `stateless_call()` will return the list of
              losses created during `call()` as part of its return values.
            * ****\*\*kwargs**** – Keyword arguments to be passed to `call()`.

        Returns:
        :   A tuple. By default, returns `(outputs, non_trainable_variables)`.
            :   If `return_losses = True`, then returns
                `(outputs, non_trainable_variables, losses)`.

        Note: `non_trainable_variables` include not only non-trainable weights
        such as `BatchNormalization` statistics, but also RNG seed state
        (if there are any random operations part of the layer, such as dropout),
        and `Metric` state (if there are any metrics attached to the layer).
        These are all elements of state of the layer.

        Example:

        [``](#id27)[`](#id29)python
        model = …
        data = …
        trainable\_variables = model.trainable\_variables
        non\_trainable\_variables = model.non\_trainable\_variables
        # Call the model with zero side effects
        outputs, non\_trainable\_variables = model.stateless\_call(

        > trainable\_variables,
        > non\_trainable\_variables,
        > data,

        )
        # Attach the updated state to the model
        # (until you do this, the model is still in its pre-call state).
        for ref\_var, value in zip(

        > model.non\_trainable\_variables, non\_trainable\_variables

        ):
        :   ref\_var.assign(value)

        [``](#id31)[`](#id33)

    property supports\_masking[#](#scikitplot.visualkeras.SpacingDummyLayer.supports_masking "Link to this definition")
    :   Whether this layer supports computing a mask using `compute_mask`.

    symbolic\_call(**\*args**, **\*\*kwargs**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/../keras/src/layers/layer.py#L921)[#](#scikitplot.visualkeras.SpacingDummyLayer.symbolic_call "Link to this definition")

    property trainable[#](#scikitplot.visualkeras.SpacingDummyLayer.trainable "Link to this definition")
    :   Settable boolean, whether this layer should be trainable or not.

    property trainable\_variables[#](#scikitplot.visualkeras.SpacingDummyLayer.trainable_variables "Link to this definition")
    :   List of all trainable layer state.

        This is equivalent to `layer.trainable_weights`.

    property trainable\_weights[#](#scikitplot.visualkeras.SpacingDummyLayer.trainable_weights "Link to this definition")
    :   List of all trainable weight variables of the layer.

        These are the weights that get updated by the optimizer during training.

    property variable\_dtype[#](#scikitplot.visualkeras.SpacingDummyLayer.variable_dtype "Link to this definition")
    :   The dtype of the state (weights) of the layer.

    property variable\_serialization\_spec[#](#scikitplot.visualkeras.SpacingDummyLayer.variable_serialization_spec "Link to this definition")
    :   Maps each supported quantization mode to its variable names.

        A quantizable layer returns a dict from mode name (`None` for the
        float layer) to the ordered names its `save_own_variables` and
        `load_own_variables` serialize in that mode. The base implementation
        returns `None`: the layer has no quantization support.

        Returns:
        :   `None`, or a dict such as

            [``](#id35)[`](#id37)python
            {

            > None: [“kernel”, “bias”],
            > “int8”: [“kernel”, “bias”, “kernel\_scale”],

    property variables[#](#scikitplot.visualkeras.SpacingDummyLayer.variables "Link to this definition")
    :   List of all layer state, including random seeds.

        This extends `layer.weights` to include all state used by the layer
        including [`](#id39)SeedGenerator`s.

        Note that metrics variables are not included here, use
        `metrics_variables` to visit all the metric variables.

    property weights[#](#scikitplot.visualkeras.SpacingDummyLayer.weights "Link to this definition")
    :   List of all weight variables of the layer.

        Unlike, `layer.variables` this excludes metric state and random seeds.

## Gallery examples[#](#gallery-examples "Link to this heading")

![](../../_images/sphx_glr_plot_dl_cnn_custom_vgg16_thumb.png)

[visualkeras: custom vgg16 example](../../auto_examples/visualkeras/plot_dl_cnn_custom_vgg16.html)

visualkeras: custom vgg16 example![](../../_images/sphx_glr_plot_dl_cnn_custom_vgg16_show_dimension_thumb.png)

[visualkeras: custom vgg16 show dimension example](../../auto_examples/visualkeras/plot_dl_cnn_custom_vgg16_show_dimension.html)

visualkeras: custom vgg16 show dimension example