# LayeredOptions

class scikitplot.visualkeras.LayeredOptions(*to\_file=None*, *min\_z=20*, *min\_xy=20*, *max\_z=400*, *max\_xy=2000*, *scale\_z=1.5*, *scale\_xy=4.0*, *type\_ignore=None*, *index\_ignore=None*, *color\_map=None*, *one\_dim\_orientation='z'*, *index\_2D=<factory>*, *background\_fill='white'*, *draw\_volume=True*, *draw\_reversed=False*, *padding=10*, *text\_callable=None*, *text\_vspacing=4*, *spacing=10*, *draw\_funnel=True*, *shade\_step=10*, *legend=False*, *legend\_text\_spacing\_offset=15*, *font=None*, *font\_color='black'*, *show\_dimension=False*, *sizing\_mode='accurate'*, *dimension\_caps=None*, *relative\_base\_size=20*, *connector\_fill='gray'*, *connector\_width=1*, *image\_fit='fill'*, *image\_axis='z'*, *layered\_groups=None*, *logo\_groups=None*, *logos\_legend=False*, *styles=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/externals/_visualkeras/options.py#L137)
:   Typed configuration bundle for `visualkeras.layered_view`.

    This dataclass mirrors the keyword arguments accepted by `layered_view` so
    a layered configuration can be defined once and reused across multiple
    renders.

    The fields correspond directly to the parameters documented on
    `visualkeras.layered_view`. Use this object when you want to keep
    layered sizing, labeling, grouping, connector styling, and per-layer
    overrides together as one reusable configuration.

    `LayeredOptions` is most useful when the same visual style should be
    applied to several related models, notebooks, or documentation examples. It
    keeps a long list of renderer settings in one typed object rather than
    repeating them across many calls.

    The class is intentionally thin. It does not introduce a second styling
    system or any extra resolution rules beyond what `layered_view` already
    supports. Its main job is to make a layered configuration easier to read,
    store, and reuse.

    Parameters:
    :   * **to\_file** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **min\_z** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **min\_xy** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **max\_z** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **max\_xy** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **scale\_z** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **scale\_xy** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **type\_ignore** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*type*](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")*]* *|* *None*)
        * **index\_ignore** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]* *|* *None*)
        * **color\_map** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*type*](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")*,* [*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **one\_dim\_orientation** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **index\_2D** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]*)
        * **background\_fill** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **draw\_volume** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **draw\_reversed** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **padding** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **text\_callable** ([*Callable*](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")*[**[*[*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**,* [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")*]**]* *|* *None*)
        * **text\_vspacing** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **spacing** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **draw\_funnel** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **shade\_step** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **legend** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **legend\_text\_spacing\_offset** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **font** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **font\_color** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **show\_dimension** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **sizing\_mode** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **dimension\_caps** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]* *|* *None*)
        * **relative\_base\_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **connector\_fill** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **connector\_width** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **image\_fit** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **image\_axis** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **layered\_groups** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **logo\_groups** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **logos\_legend** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") *|* [*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)
        * **styles** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* [*type*](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")*,* [*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)

    background\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'white'

    color\_map: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    connector\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'gray'

    connector\_width: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 1

    dimension\_caps: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    draw\_funnel: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    draw\_reversed: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    draw\_volume: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    font: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = None

    font\_color: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'black'

    image\_axis: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'z'

    image\_fit: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'fill'

    index\_2D: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")][[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/externals/_visualkeras/options.py#L137)

    index\_ignore: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    layered\_groups: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    legend: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    legend\_text\_spacing\_offset: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 15

    logo\_groups: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    logos\_legend: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") | [Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] = False

    max\_xy: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 2000

    max\_z: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 400

    min\_xy: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    min\_z: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    one\_dim\_orientation: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'z'

    padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10

    relative\_base\_size: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    scale\_xy: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") = 4.0

    scale\_z: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") = 1.5

    shade\_step: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10

    show\_dimension: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    sizing\_mode: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'accurate'

    spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10

    styles: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    text\_callable: [Callable](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")[[[int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")], [Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    text\_vspacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 4

    to\_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    to\_kwargs()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/externals/_visualkeras/options.py#L199)
    :   Return the options object as a plain keyword-argument mapping.

        Return type:
        :   [*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    type\_ignore: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None