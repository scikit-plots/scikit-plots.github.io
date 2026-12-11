> **Note**
> [Go to the end](#sphx-glr-download-auto-examples-visualkeras-plot-dl-cnn-resnetv2-py)
to download the full example code or to run this example in your browser via JupyterLite or Binder.

# visualkeras: ResNetV2 example[#](#visualkeras-resnetv2-example "Link to this heading")

An example showing the [`visualkeras`](../../apis/scikitplot.visualkeras.html#module-scikitplot.visualkeras "scikitplot.visualkeras") function
used by a [`tf.keras.Model`](https://www.tensorflow.org/api_docs/python/tf/keras/Model "(in TensorFlow v2.8)") model.

```
# Authors: The scikit-plots developers
# SPDX-License-Identifier: BSD-3-Clause

```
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
model = tf.keras.applications.ResNet50V2(
    include_top=True,
    weights=None,  # "imagenet" or 'path/'
    input_tensor=None,
    input_shape=None,
    pooling=None,
    classes=1000,
    classifier_activation="softmax",
    name="resnet50v2",
)
# model.summary()

```
```
img_resnet50v2 = visualkeras.layered_view(
    model,
    legend=True,
    min_z=1,
    min_xy=1,
    max_z=4096,
    max_xy=4096,
    scale_z=0.01,
    scale_xy=10,
    font=_font(99),
    # to_file="result_images/resnet50v2.png",
)
_show(img_resnet50v2)

```
![plot dl cnn resnetv2](../../_images/sphx_glr_plot_dl_cnn_resnetv2_001.png)
```
/home/circleci/repo/galleries/examples/visualkeras/plot_dl_cnn_resnetv2.py:68: UserWarning: layered_view received many custom keyword arguments. Consider using visualkeras.show(..., preset=...) for a simpler workflow.
  img_resnet50v2 = visualkeras.layered_view(

```

Tags: [model-type: classification](../../_tags/model-type-classification.html) [model-workflow: model building](../../_tags/model-workflow-model-building.html) [plot-type: visualkeras](../../_tags/plot-type-visualkeras.html) [domain: neural network](../../_tags/domain-neural-network.html) [level: beginner](../../_tags/level-beginner.html) [purpose: showcase](../../_tags/purpose-showcase.html)

```
# model = tf.keras.applications.ResNet101V2(
#     include_top=True,
#     weights=None,  # "imagenet" or 'path/'
#     input_tensor=None,
#     input_shape=None,
#     pooling=None,
#     classes=1000,
#     classifier_activation="softmax",
#     name="resnet101v2",
# )
# visualkeras.layered_view(
#   model,
#   legend=True,
#   show_dimension=True,
#   to_file='result_images/resnet101v2.png',
# )

# model = tf.keras.applications.ResNet152V2(
#     include_top=True,
#     weights=None,  # "imagenet" or 'path/'
#     input_tensor=None,
#     input_shape=None,
#     pooling=None,
#     classes=1000,
#     classifier_activation="softmax",
#     name="resnet152v2",
# )
# visualkeras.layered_view(
#   model,
#   legend=True,
#   show_dimension=True,
#   to_file='result_images/resnet152v2.png',
# )

```

****Total running time of the script:**** (0 minutes 2.523 seconds)

[![Launch binder](../../_images/binder_badge_logo25.svg)](https://mybinder.org/v2/gh/scikit-plots/scikit-plots/main?urlpath=lab/tree/notebooks/auto_examples/visualkeras/plot_dl_cnn_resnetv2.ipynb)[![Launch JupyterLite](../../_images/jupyterlite_badge_logo25.svg)](../../lite/lab/index.html?path=auto_examples/visualkeras/plot_dl_cnn_resnetv2.ipynb)

[`Download Jupyter notebook: plot_dl_cnn_resnetv2.ipynb`](../../_downloads/8cdde0f93f0601eff0adebbb4904127e/plot_dl_cnn_resnetv2.ipynb)

[`Download Python source code: plot_dl_cnn_resnetv2.py`](../../_downloads/dfa30e74c1006744cb53b02f70056ca4/plot_dl_cnn_resnetv2.py)

[`Download zipped: plot_dl_cnn_resnetv2.zip`](../../_downloads/9512289ee24936a797739d82e694a779/plot_dl_cnn_resnetv2.zip)

Related examples

![](../../_images/sphx_glr_plot_dl_cnn_vgg_thumb.png)

[visualkeras: custom VGG example](plot_dl_cnn_vgg.html)

visualkeras: custom VGG example![](../../_images/sphx_glr_plot_dl_cnn_efficientnetv2_thumb.png)

[visualkeras: EfficientNetV2 example](plot_dl_cnn_efficientnetv2.html)

visualkeras: EfficientNetV2 example![](../../_images/sphx_glr_plot_dl_ann_dense_thumb.png)

[visualkeras: Spam Dense example](plot_dl_ann_dense.html)

visualkeras: Spam Dense example![](../../_images/sphx_glr_plot_dl_ann_conv_dense_thumb.png)

[Visualkeras: Spam Classification Conv1D Dense Example](plot_dl_ann_conv_dense.html)

Visualkeras: Spam Classification Conv1D Dense Example

[Gallery generated by Sphinx-Gallery](https://sphinx-gallery.github.io)