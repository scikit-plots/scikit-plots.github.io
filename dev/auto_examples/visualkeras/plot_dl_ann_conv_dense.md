> **Note**
> [Go to the end](#sphx-glr-download-auto-examples-visualkeras-plot-dl-ann-conv-dense-py)
to download the full example code or to run this example in your browser via JupyterLite or Binder.

# Visualkeras: Spam Classification Conv1D Dense Example[#](#visualkeras-spam-classification-conv1d-dense-example "Link to this heading")

An example showing Spam the [`visualkeras`](../../apis/scikitplot.visualkeras.html#module-scikitplot.visualkeras "scikitplot.visualkeras") function
used by a [`tf.keras.Model`](https://www.tensorflow.org/api_docs/python/tf/keras/Model "(in TensorFlow v2.8)") model.

```
# Authors: The scikit-plots developers
# SPDX-License-Identifier: BSD-3-Clause

```

Installing dependencies
<https://sphinx-gallery.github.io/stable/configuration.html#using-multiple-code-blocks-to-create-a-single-figure>

> ```
> %%bash
> # (e.g. %%bash or %%writefile) will be turned into a runnable code block.
> # pip install -q tensorflow
> # apt-get -qq install curl
>
> ```

```
# visualkeras Need aggdraw tensorflow
# !pip install scikitplot[core, cpu]
# or
# !pip install aggdraw
# !pip install tensorflow
# python -c "import tensorflow as tf, google.protobuf as pb; print('tf', tf.__version__); print('protobuf', pb.__version__)"
# python -m pip check
# If Needed
# pip install -U "protobuf<6"
# pip install protobuf==5.29.4
import tensorflow as tf

# Clear any session to reset the state of TensorFlow/Keras
tf.keras.backend.clear_session()

```
```
model = tf.keras.models.Sequential()
model.add(tf.keras.layers.InputLayer(input_shape=(100,)))

# To convert 2D of input data into a 3D input
# Reshape to a compatible shape for Conv1D as [batch_size, time_steps, input_dimension]
# The Conv1D layer expects a 3D input: (batch_size, steps, channels).
# The Reshape layer now reshapes the input to (n_timesteps,n_features) like (100, 1),
# which matches the expected input of Conv1D.
model.add(
    tf.keras.layers.Reshape((100, 1))
)  # Shape: (batch_size, 100, 1), input_shape=(100,)

# Add Conv1D and other layers
model.add(tf.keras.layers.Conv1D(32, 1, strides=1, activation="relu"))
model.add(tf.keras.layers.Dropout(0.5))
model.add(tf.keras.layers.MaxPooling1D(pool_size=2))

# Flatten and add Dense layers
model.add(tf.keras.layers.Flatten())
model.add(tf.keras.layers.Dense(64, activation="relu"))
model.add(tf.keras.layers.Dense(32, activation="relu"))
model.add(tf.keras.layers.Dense(1, activation="sigmoid"))

# Compile the model
model.compile(optimizer="rmsprop", loss="binary_crossentropy", metrics=["accuracy"])
model.summary()

```
```
/home/circleci/.pyenv/versions/3.12.16/lib/python3.12/site-packages/keras/src/layers/core/input_layer.py:31: UserWarning: Argument `input_shape` is deprecated. Use `shape` instead.
  warnings.warn(
Model: "sequential"
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Layer (type)                    ┃ Output Shape           ┃       Param # ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ reshape (Reshape)               │ (None, 100, 1)         │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ conv1d (Conv1D)                 │ (None, 100, 32)        │            64 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dropout (Dropout)               │ (None, 100, 32)        │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ max_pooling1d (MaxPooling1D)    │ (None, 50, 32)         │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ flatten (Flatten)               │ (None, 1600)           │             0 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense (Dense)                   │ (None, 64)             │       102,464 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_1 (Dense)                 │ (None, 32)             │         2,080 │
├─────────────────────────────────┼────────────────────────┼───────────────┤
│ dense_2 (Dense)                 │ (None, 1)              │            33 │
└─────────────────────────────────┴────────────────────────┴───────────────┘
 Total params: 104,641 (408.75 KB)
 Trainable params: 104,641 (408.75 KB)
 Non-trainable params: 0 (0.00 B)

```
```
import matplotlib.pyplot as plt
from scikitplot import visualkeras

```

Every view returns a `PIL.Image.Image`; `_show` draws it with Matplotlib
so the gallery captures it. `_font` is a TrueType font of a given size
(Matplotlib’s DejaVu Sans), for captions and legends.

```
from matplotlib import font_manager
from PIL import ImageFont


def _font(size):
    return ImageFont.truetype(font_manager.findfont("DejaVu Sans"), size)


def _show(image):
    plt.figure(figsize=(10, 10 * image.height / max(image.width, 1)))
    plt.imshow(image)
    plt.axis("off")
    plt.show()

```
```
img_spam = visualkeras.layered_view(
    model,
    min_z=1,
    min_xy=1,
    max_z=4096,
    max_xy=4096,
    scale_z=6,
    scale_xy=0.2,
    font=_font(14),
    text_callable="name_shape",
    one_dim_orientation="x",
    # to_file="./spam_conv_x.png",
)
_show(img_spam)

```
![plot dl ann conv dense](../../_images/sphx_glr_plot_dl_ann_conv_dense_001.png)
```
/home/circleci/repo/galleries/examples/visualkeras/plot_dl_ann_conv_dense.py:95: UserWarning: layered_view received many custom keyword arguments. Consider using visualkeras.show(..., preset=...) for a simpler workflow.
  img_spam = visualkeras.layered_view(

```
```
img_spam = visualkeras.layered_view(
    model,
    min_z=1,
    min_xy=1,
    max_z=4096,
    max_xy=4096,
    scale_z=6,
    scale_xy=0.2,
    font=_font(14),
    text_callable="name_shape",
    one_dim_orientation="y",
    # to_file="./spam_conv_y.png",
)
_show(img_spam)

```
![plot dl ann conv dense](../../_images/sphx_glr_plot_dl_ann_conv_dense_002.png)
```
/home/circleci/repo/galleries/examples/visualkeras/plot_dl_ann_conv_dense.py:111: UserWarning: layered_view received many custom keyword arguments. Consider using visualkeras.show(..., preset=...) for a simpler workflow.
  img_spam = visualkeras.layered_view(

```
```
img_spam = visualkeras.layered_view(
    model,
    min_z=1,
    min_xy=1,
    max_z=4096,
    max_xy=4096,
    scale_z=0.2,
    scale_xy=1,
    font=_font(9),
    text_callable="name_shape",
    one_dim_orientation="z",
    # to_file="./spam_conv_z.png",
)
_show(img_spam)

```
![plot dl ann conv dense](../../_images/sphx_glr_plot_dl_ann_conv_dense_003.png)
```
/home/circleci/repo/galleries/examples/visualkeras/plot_dl_ann_conv_dense.py:127: UserWarning: layered_view received many custom keyword arguments. Consider using visualkeras.show(..., preset=...) for a simpler workflow.
  img_spam = visualkeras.layered_view(

```

Tags: [model-type: classification](../../_tags/model-type-classification.html) [model-workflow: model building](../../_tags/model-workflow-model-building.html) [plot-type: visualkeras](../../_tags/plot-type-visualkeras.html) [domain: neural network](../../_tags/domain-neural-network.html) [level: intermediate](../../_tags/level-intermediate.html) [purpose: showcase](../../_tags/purpose-showcase.html)

****Total running time of the script:**** (0 minutes 1.017 seconds)

[![Launch binder](../../_images/binder_badge_logo25.svg)](https://mybinder.org/v2/gh/scikit-plots/scikit-plots/main?urlpath=lab/tree/notebooks/auto_examples/visualkeras/plot_dl_ann_conv_dense.ipynb)[![Launch JupyterLite](../../_images/jupyterlite_badge_logo25.svg)](../../lite/lab/index.html?path=auto_examples/visualkeras/plot_dl_ann_conv_dense.ipynb)

[`Download Jupyter notebook: plot_dl_ann_conv_dense.ipynb`](../../_downloads/ea138cb1789c8386df7cc590b3f1de1d/plot_dl_ann_conv_dense.ipynb)

[`Download Python source code: plot_dl_ann_conv_dense.py`](../../_downloads/8d9a7ee5c60fe36b3c65321438f89d7a/plot_dl_ann_conv_dense.py)

[`Download zipped: plot_dl_ann_conv_dense.zip`](../../_downloads/a02deea991dfb31fa7b6ec92eabe6050/plot_dl_ann_conv_dense.zip)

Related examples

![](../../_images/sphx_glr_plot_dl_ann_dense_thumb.png)

[visualkeras: Spam Dense example](plot_dl_ann_dense.html)

visualkeras: Spam Dense example![](../../_images/sphx_glr_plot_dl_cnn_vgg_thumb.png)

[visualkeras: custom VGG example](plot_dl_cnn_vgg.html)

visualkeras: custom VGG example![](../../_images/sphx_glr_plot_dl_cnn_resnetv2_thumb.png)

[visualkeras: ResNetV2 example](plot_dl_cnn_resnetv2.html)

visualkeras: ResNetV2 example![](../../_images/sphx_glr_plot_dl_cnn_autoencoder_thumb.png)

[visualkeras: autoencoder example](plot_dl_cnn_autoencoder.html)

visualkeras: autoencoder example

[Gallery generated by Sphinx-Gallery](https://sphinx-gallery.github.io)