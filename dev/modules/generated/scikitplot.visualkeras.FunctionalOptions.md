# FunctionalOptions

class scikitplot.visualkeras.FunctionalOptions(*to\_file=None*, *color\_map=None*, *background\_fill='white'*, *padding=20*, *column\_spacing=80*, *row\_spacing=40*, *component\_spacing=80*, *connector\_fill='gray'*, *connector\_width=2*, *connector\_arrow=False*, *connector\_padding=5*, *min\_z=20*, *min\_xy=20*, *max\_z=400*, *max\_xy=2000*, *scale\_z=1.5*, *scale\_xy=4.0*, *one\_dim\_orientation='z'*, *sizing\_mode='balanced'*, *dimension\_caps=None*, *relative\_base\_size=20*, *text\_callable=None*, *text\_vspacing=4*, *font=None*, *font\_color='black'*, *add\_output\_nodes=False*, *layout\_iterations=4*, *virtual\_node\_size=12*, *render\_virtual\_nodes=False*, *draw\_volume=False*, *orientation\_rotation=None*, *shade\_step=10*, *image\_fit='fill'*, *image\_axis='z'*, *layered\_groups=None*, *logo\_groups=None*, *logos\_legend=False*, *simple\_text\_visualization=False*, *simple\_text\_label\_mode='below'*, *collapse\_enabled=False*, *collapse\_rules=None*, *collapse\_annotations=True*, *styles=None*)[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/externals/_visualkeras/options.py#L244)
:   Typed configuration bundle for `visualkeras.functional_view`.

    The fields correspond directly to the parameters documented on
    `visualkeras.functional_view`. Use this object when you want to keep
    functional layout controls, connector routing, sizing behavior, collapse
    rules, annotations, and style overrides together as one reusable
    configuration.

    `FunctionalOptions` is the most useful options class when your models
    have richer graph structure and the configuration naturally includes many
    related decisions about spacing, collapse behavior, annotation style, and
    per-layer rendering rules.

    It is still only a container for renderer arguments. The renderer remains
    the authoritative source for parameter behavior, and explicit keyword
    arguments still override values stored in the options object.

    Parameters:
    :   * **to\_file** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* *None*)
        * **color\_map** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*type*](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")*,* [*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **background\_fill** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **padding** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **column\_spacing** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **row\_spacing** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **component\_spacing** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **connector\_fill** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **connector\_width** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **connector\_arrow** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **connector\_padding** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **min\_z** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **min\_xy** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **max\_z** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **max\_xy** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **scale\_z** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **scale\_xy** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
        * **one\_dim\_orientation** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **sizing\_mode** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **dimension\_caps** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*]* *|* *None*)
        * **relative\_base\_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **text\_callable** ([*Callable*](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")*[**[*[*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**,* [*Tuple*](https://docs.python.org/3/library/typing.html#typing.Tuple "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")*]**]* *|* *None*)
        * **text\_vspacing** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **font** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **font\_color** ([*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))
        * **add\_output\_nodes** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **layout\_iterations** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **virtual\_node\_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **render\_virtual\_nodes** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **draw\_volume** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **orientation\_rotation** ([*float*](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") *|* *None*)
        * **shade\_step** ([*int*](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * **image\_fit** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **image\_axis** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **layered\_groups** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **logo\_groups** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **logos\_legend** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") *|* [*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]*)
        * **simple\_text\_visualization** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **simple\_text\_label\_mode** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * **collapse\_enabled** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **collapse\_rules** ([*Sequence*](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")*[*[*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)
        * **collapse\_annotations** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
        * **styles** ([*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") *|* [*type*](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)")*,* [*Mapping*](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")*,* [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")*]**]* *|* *None*)

    add\_output\_nodes: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    background\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'white'

    collapse\_annotations: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = True

    collapse\_enabled: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    collapse\_rules: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    color\_map: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    column\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 80

    component\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 80

    connector\_arrow: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    connector\_fill: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'gray'

    connector\_padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 5

    connector\_width: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 2

    dimension\_caps: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    draw\_volume: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    font: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = None

    font\_color: [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)") = 'black'

    image\_axis: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'z'

    image\_fit: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'fill'

    layered\_groups: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    layout\_iterations: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 4

    logo\_groups: [Sequence](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")[[Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    logos\_legend: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") | [Dict](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")] = False

    max\_xy: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 2000

    max\_z: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 400

    min\_xy: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    min\_z: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    one\_dim\_orientation: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'z'

    orientation\_rotation: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    padding: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    relative\_base\_size: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 20

    render\_virtual\_nodes: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    row\_spacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 40

    scale\_xy: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") = 4.0

    scale\_z: [float](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)") = 1.5

    shade\_step: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 10

    simple\_text\_label\_mode: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'below'

    simple\_text\_visualization: [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)") = False

    sizing\_mode: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") = 'balanced'

    styles: [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [type](https://docs.python.org/3/builtins/functions.html#type "(in Python v3.15)"), [Mapping](https://docs.python.org/3/library/typing.html#typing.Mapping "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    text\_callable: [Callable](https://docs.python.org/3/library/typing.html#typing.Callable "(in Python v3.15)")[[[int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"), [Any](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")], [Tuple](https://docs.python.org/3/library/typing.html#typing.Tuple "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [bool](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)")]] | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    text\_vspacing: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 4

    to\_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") | [None](https://docs.python.org/3/builtins/constants.html#None "(in Python v3.15)") = None

    to\_kwargs()[[source]](https://github.com/scikit-plots/scikit-plots/blob/e66d794f/scikitplot/externals/_visualkeras/options.py#L307)
    :   Return the options object as a plain keyword-argument mapping.

        Return type:
        :   [*Dict*](https://docs.python.org/3/library/typing.html#typing.Dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    virtual\_node\_size: [int](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") = 12