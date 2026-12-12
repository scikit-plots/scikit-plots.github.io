# LeanIndex[#](#leanindex "Link to this heading")

class scikitplot.lean.LeanIndex(**\***, **dialect='lean4'**, **commands=()**, **max\_scope\_depth=256**, **max\_file\_bytes=52428800**, **suffix='unique'**, **visibility='imports'**, **source\_root=None**, **graph='python'**, **workers=1**, **keep\_shapes=False**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L604)[#](#scikitplot.lean.LeanIndex "Link to this definition")
:   Declarations of a Lean project, their audit flags and the names they use.

    Build one with [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder") (or [`add_file`](#scikitplot.lean.LeanIndex.add_file "scikitplot.lean.LeanIndex.add_file") per file), then
    ask [`summary`](#scikitplot.lean.LeanIndex.summary "scikitplot.lean.LeanIndex.summary") for the project and [`dossier`](#scikitplot.lean.LeanIndex.dossier "scikitplot.lean.LeanIndex.dossier") for a claim.
    Both return JSON-ready dicts; [`render`](#scikitplot.lean.LeanIndex.render "scikitplot.lean.LeanIndex.render") turns either into Markdown.

    Parameters:
    :   ****dialect****{“lean4”, “lean3”}, optional
        :   As for [`LeanReader`](scikitplot.corpus.LeanReader.html#scikitplot.corpus.LeanReader "scikitplot.corpus.LeanReader"). Default: `"lean4"`.

        ****commands****collection of str, optional
        :   Command keywords a project defines, as for `LeanReader`.

        ****max\_scope\_depth****int, optional
        :   As for `LeanReader`; a file nesting deeper is listed as skipped.
            Default: 256.

        ****max\_file\_bytes****int, optional
        :   Larger files are listed as skipped. Default: 50 MB.

        ****suffix****{“unique”, “none”}, optional
        :   How a dotted name that matches no full name is still linked:
            `"unique"` (default) links `h.myLemma` to the one declaration
            whose last component is `myLemma`, the usual reading of dot
            notation; `"none"` links full names only.

        ****visibility****{“imports”, “all”}, optional
        :   Which declarations a name can link to. `"imports"` (default):
            those of the same file and of the files it imports, directly or
            through others, as Lean sees them; a file with a project import
            no file provides sees every declaration, so an incomplete index
            links too much, never too little. `"all"`: every declaration of
            the index, as text alone suggests.

        ****source\_root****str or None, optional
        :   The folder, relative to the labels, that module names start from
            (`"src"`; `""` for the index root). Files outside it provide
            no module. `None` (default) finds it from the imports; see
            `_module_files`. Set it when a small project’s only imports
            could name either a dependency or a project file.

        ****graph****{“python”, “numpy”, “scipy”}, optional
        :   How the whole-graph steps run. `"python"` (default): the standard
            library. `"numpy"`: once a step needs every edge (`summary`,
            `discover`, `export`), the edges are packed into two NumPy
            arrays (about six times less memory than one array per
            declaration) and use counts and breadth-first searches run
            vectorised. `"scipy"`: packed as for `"numpy"`, the
            breadth-first searches in [`scipy.sparse.csgraph`](https://scipy.github.io/devdocs/reference/sparse.csgraph.html#module-scipy.sparse.csgraph "(in SciPy v2.0.0.dev)") (a fixed cost
            of milliseconds per search: for benchmarking, and for closures of
            hundreds of thousands of declarations). Reports are identical for
            all three; name resolution, most of the time on real projects, is
            the same in all of them.

        ****workers****int or None, optional
        :   Processes that resolve names when a step needs every edge
            (`summary`, `discover`, `export`): `1` (default) resolves
            them here, `None` uses every CPU. Used on Linux, where forked
            workers start from the index in memory (nothing is sent to them),
            for projects of 20,000 declarations or more; elsewhere names are
            resolved here. Every report is the same for any number of workers.
            [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder") also reads files with its `workers`.

        ****keep\_shapes****bool, optional
        :   Keep each result’s statement shape (its tokens, numbered) besides
            its digest, so [`near_duplicates`](#scikitplot.lean.LeanIndex.near_duplicates "scikitplot.lean.LeanIndex.near_duplicates") reads no file and works on a
            snapshot without its files. `False` (default) keeps the digest
            only. On mathlib4 it keeps 6.1 million token numbers (29 MB) and
            makes a saved index 85 MB instead of 57 MB; reading takes 5% longer
            and [`near_duplicates`](#scikitplot.lean.LeanIndex.near_duplicates "scikitplot.lean.LeanIndex.near_duplicates") 10 s instead of 34 s, with the same
            report.

            Memory grows with the workers: each copies the parts of the index
            it reads (Python’s reference counts write to them) and keeps its
            own lookup cache. On a project of a million declarations a summary
            took 187 s and 2.6 GB in all with two workers, against 318 s and
            1.7 GB with one; set `workers` to what the machine’s memory
            allows, not only its CPUs.

    Parameters:
    :   * ****dialect**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****commands**** (**Iterable****[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**]**)
        * ****max\_scope\_depth**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****max\_file\_bytes**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
        * ****suffix**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****visibility**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****source\_root**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
        * ****graph**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
        * ****workers**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") **|** **None**)
        * ****keep\_shapes**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))

    > **See also**
    > [`scikitplot.corpus.LeanReader`](scikitplot.corpus.LeanReader.html#scikitplot.corpus.LeanReader "scikitplot.corpus.LeanReader")
    :   The chunks this index is built from.

    Notes

    ****How a name is resolved****, as Lean looks a name up: in the
    declaration’s namespace and each enclosing one, innermost first, then
    in each namespace open for it (`_root_.` skips all of that). A name
    that matches nothing is tried again without its last components, for
    names Lean derives (`Foo.mk`, `foo.eq_1`, the `h` of
    `h.symm`); then, with `suffix="unique"` and a dotted name, each
    component after the first is matched to the one declaration with that
    last component, as dot notation on a hypothesis (`h.myLemma`) names
    `MyProp.myLemma`.
    Every edge records which of the three (`exact`, `prefix`,
    `suffix`) found it. A `private` declaration is found only from its
    own file. All matches are kept, so the closure of a theorem includes
    every declaration it could be naming: it may hold too much, never too
    little of what the text names.

    ****What a text index cannot see.**** Lean finds instances, `@[simp]`
    lemmas, coercions and notation without their names appearing in the
    proof, and macros and metaprograms can create declarations under names
    no source line spells. A dossier lists every flagged declaration of
    those kinds in the project as an implicit risk rather than assume it
    unused.

    ****Statement versus proof.**** A theorem’s statement is read with
    `LeanReader(proofs="drop")`; the project definitions it names, and the
    definitions those name in turn, are what the claim means, and a
    dossier quotes each. Names a statement binds (`(s : Real)`, `∀ n`)
    are left out; names found nowhere in the project come from its
    dependencies and are listed as external.

    ****Memory and time.**** Per declaration the index keeps a few integers and
    the names its code uses (interned strings); names are resolved only for
    the declarations a dossier reaches, once each. A file is read twice at
    most: once to index it, once more to quote it.

    ****Developer note.**** Edges use the vocabulary of
    `scikitplot.corpus._graph` (`RELATION`, `TRUST`): relation `references`, trust
    `extracted` (a deterministic extractor), producer `PRODUCER`.

    Examples

    Try it in your browser!
    ```
    >>> from scikitplot.lean import LeanIndex
    >>> index = LeanIndex.from_folder("MyProject")
    >>> report = index.dossier("MyProject.mainTheorem")
    >>> report["verdict"]
    'no lexical red flags; kernel check pending'
    >>> print(LeanIndex.render(report))

    ```
    Go BackOpen In Tab

    add\_chunks(**chunks**, **\***, **label**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L1499)[#](#scikitplot.lean.LeanIndex.add_chunks "Link to this definition")
    :   Index the chunks [`LeanReader`](scikitplot.corpus.LeanReader.html#scikitplot.corpus.LeanReader "scikitplot.corpus.LeanReader") made of one file.

        Parameters:
        :   ****chunks****iterable of dict
            :   Raw chunks read with `references=True`, `statements=True`
                and `lines_per_chunk=None` (`proofs="keep"`, the default),
                for example from a file inside an archive, and with
                `commands` the project’s ([`commands`](#scikitplot.lean.LeanIndex.commands "scikitplot.lean.LeanIndex.commands"), or
                [`defined_commands`](scikitplot.lean.defined_commands.html#scikitplot.lean.defined_commands "scikitplot.lean.defined_commands") of every file). Chunks without
                `statement` give results without a statement shape, so
                [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover") cannot group them.

            ****label****str
            :   How reports name the file.

        Parameters:
        :   * ****chunks**** ([**Iterable**](https://docs.python.org/3/library/typing.html#typing.Iterable "(in Python v3.15)")**[**[**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]****]**)
            * ****label**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   None

        Notes

        Parts of one long declaration (`part` 2, 3, …) join their first
        part. The chunks’ `source_problems` are the file’s. Without a file
        on disk, reports give locations but no text.

    add\_file(**path**, **\***, **label=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L1310)[#](#scikitplot.lean.LeanIndex.add_file "Link to this definition")
    :   Index one `.lean` file.

        Parameters:
        :   ****path****str or pathlib.Path
            :   The file.

            ****label****str or None, optional
            :   How reports name it (default: **path** as given); a relative
                path makes reports the same on every machine.

        Parameters:
        :   * ****path**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
            * ****label**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

        Return type:
        :   None

        Notes

        A file larger than `max_file_bytes`, or nesting deeper than
        `max_scope_depth`, is listed in the summary as skipped, with the
        reason, and indexing goes on.

    add\_folder(**folder**, **\***, **name**, **include\_hidden=False**, **learn\_commands=True**, **source\_root=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L968)[#](#scikitplot.lean.LeanIndex.add_folder "Link to this definition")
    :   Add a project’s files as a layer over what the index holds.

        Load a dependency’s saved index once (mathlib, say), then add each
        project that imports it: the project’s names resolve into the
        dependency as into its own files, and its theorems’ dossiers follow
        their proofs through both, without reading the dependency again.

        Parameters:
        :   ****folder****str or pathlib.Path
            :   The project’s root, as for [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder").

            ****name****str
            :   The layer’s name: letters, digits, `_`, `-` and `.`. Its
                files are labelled `name:path` (`pfr:PFR/Main.lean`), so two
                projects’ files never share a label.

            ****include\_hidden****bool, optional
            :   As for [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder"). Default: `False`.

            ****learn\_commands****bool, optional
            :   Learn the commands the project’s own files define (they apply to
                the project’s files, never to the layers below, which cannot
                import it). Default: `True`.

            ****source\_root****str or None, optional
            :   The folder, under **folder**, that the project’s module names start
                from; `None` (default) finds it from the imports, per layer.

        Raises:
        :   ValueError
            :   If **folder** is not a folder, **name** is not a valid layer name or
                is taken, or reading a file fails as in [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder").

        Parameters:
        :   * ****folder**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
            * ****name**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * ****include\_hidden**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****learn\_commands**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****source\_root**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

        Return type:
        :   None

        > **See also**
        > [`load`](#scikitplot.lean.LeanIndex.load "scikitplot.lean.LeanIndex.load")
        :   Read a saved index, to add layers over.

        Notes

        ****User.**** Lean gives every module one name across all packages: a
        module two layers provide is resolved to the lower layer’s file and
        listed in the summary (`imports.module_clashes`), since Lean would
        refuse to build them together. Files are read with the index’s
        `workers`.

    commands(**layer=''**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L1417)[#](#scikitplot.lean.LeanIndex.commands "Link to this definition")
    :   Return the command keywords the files of one layer are read with.

        Parameters:
        :   ****layer****str, optional
            :   The layer ([`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder"); `""`, the default, is the first).

        Returns:
        :   frozenset of str
            :   The `commands` given to the index and those learned from the
                files of **layer** and the layers below it (`learn_commands`).

        Raises:
        :   ValueError
            :   If **layer** names no layer.

        Parameters:
        :   ****layer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [frozenset](https://docs.python.org/3/builtins/stdtypes.html#frozenset "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]

        > **See also**
        > [`defined_commands`](scikitplot.lean.defined_commands.html#scikitplot.lean.defined_commands "scikitplot.lean.defined_commands")
        :   The keywords one file’s text defines.

        [`add_chunks`](#scikitplot.lean.LeanIndex.add_chunks "scikitplot.lean.LeanIndex.add_chunks")
        :   Index chunks read with these commands.

        Notes

        ****User.**** Pass them as `commands` to
        [`scikitplot.corpus.LeanReader`](scikitplot.corpus.LeanReader.html#scikitplot.corpus.LeanReader "scikitplot.corpus.LeanReader") to read a file as the index
        reads it: chunks read so give [`add_chunks`](#scikitplot.lean.LeanIndex.add_chunks "scikitplot.lean.LeanIndex.add_chunks") the index
        [`add_file`](#scikitplot.lean.LeanIndex.add_file "scikitplot.lean.LeanIndex.add_file") gives.

    discover(**\***, **top=50**, **min\_instances=2**, **patterns=True**, **layer=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L3001)[#](#scikitplot.lean.LeanIndex.discover "Link to this definition")
    :   Return the candidates a development implies: rules, patterns, claims, anomalies.

        Parameters:
        :   ****top****int, optional
            :   Most items listed per section (each section keeps its full
                count). Default: 50.

            ****min\_instances****int, optional
            :   Fewest theorems of one statement shape that make a pattern.
                Default: 2.

            ****patterns****bool, optional
            :   Group results by statement shape and list the `Prop`
                definitions, both recorded while the files were indexed (no
                file is read again). `False` leaves them out: no statement
                shapes, no claim definitions, no `same_statement` on parallel
                declarations. Default: `True`.

            ****layer****str or None, optional
            :   List only the declarations of this layer’s files
                ([`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder"); `""` is the first). Uses are still counted
                from every layer: a dependency’s theorem the project names is
                load-bearing for it, but listed only in the dependency’s layer.
                `None` (default) lists every file’s.

        Returns:
        :   dict
            :   JSON-ready; `report` is `"discovery"`, `layer` the layer
                listed (`None`: all). Sections:

                * `rules`: `load_bearing_theorems` and `central_concepts`,
                  ranked by the files whose declarations name them, then by
                  the declarations;
                * `patterns`: `statement_shapes` (theorems whose statements
                  are equal once bound names are renamed in order and numerals
                  replaced) and `numbered_series` (names differing only by a
                  trailing number);
                * `claims`: `claim_definitions` (definitions of type
                  `Prop`), `axioms`, `proof_wanted`, `unproven`
                  (`sorry` or `admit`), `vacuous_predicates` (`Prop`
                  definitions whose body is `True`, `False` and connectives
                  only, or uses none of their parameters; each with its reason);
                * `anomalies`: `parallel_declarations` (public names declared
                  in several files), `generators` (code adding declarations
                  at build time), `isolated_results` (theorems no declaration
                  names, outside the headline modules);
                * `headline_results`: theorems of the modules no project file
                  imports that nothing names.

        Raises:
        :   ValueError
            :   If **top** or **min\_instances** is not a positive integer, or
                **layer** names no layer.

        Parameters:
        :   * ****top**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
            * ****min\_instances**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
            * ****patterns**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****layer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

        > **See also**
        > [`export`](#scikitplot.lean.LeanIndex.export "scikitplot.lean.LeanIndex.export")
        :   The same, written as documents for people and models.

        Notes

        ****User.**** Every item is a candidate chosen by a stated rule, with
        its `file` and lines: a pattern is not proved general by having
        instances, an anomaly is a question, not a fault. Lean’s kernel
        decides proofs.

        ****Developer.**** Lexical and deterministic: the same files give the
        same report. One pass over the edges counts uses. Shapes are
        16-byte digests taken while indexing, so discovery reads no file
        except to quote the statements of the items it lists; a file gone
        since indexing leaves its items listed without a quote.

    dossier(**target**, **\***, **max\_items=50**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L2635)[#](#scikitplot.lean.LeanIndex.dossier "Link to this definition")
    :   Gather the evidence on one declaration: its statement, its dependencies, its risks.

        Parameters:
        :   ****target****str
            :   The declaration: its full name, or its last components when
                those name exactly one declaration.

            ****max\_items****int, optional
            :   Most items listed per finding (counts are always complete).
                Default: 50.

        Returns:
        :   dict
            :   JSON-ready; `report` is `"dossier"`. `target` (location,
                statement), `statement` (`local_definitions` with their
                text, `external_names`), `dependencies` (counts and the
                `red_flags` with their paths), `implicit_risks`,
                `checks` (each with `status` `pass`, `review`,
                `fail` or `not_checked`), `verdict` and `kernel_steps`.
                When **target** names no declaration, or several, `matches`
                lists them and nothing else is filled in.

        Parameters:
        :   * ****target**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * ****max\_items**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

    export(**folder**, **\***, **targets=()**, **top=50**, **patterns=True**, **layer=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L3164)[#](#scikitplot.lean.LeanIndex.export "Link to this definition")
    :   Write helper documents on the project, for people, models and corpora.

        Parameters:
        :   ****folder****str or pathlib.Path
            :   Where to write; created if missing. Files already there under
                the same names are replaced, each atomically. The export records
                what it wrote in `.lean-export.json`; the next export into the
                same folder removes the files that record lists and it no longer
                writes (an old target’s dossier), and never any other file, so
                exporting twice leaves the folder as one export would.

            ****targets****sequence of str, optional
            :   Declarations to write a dossier on, besides the headline
                results. Default: none.

            ****top****int, optional
            :   As for [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover"). Default: 50.

            ****patterns****bool, optional
            :   As for [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover"). Default: `True`.

            ****layer****str or None, optional
            :   As for [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover") and [`summary`](#scikitplot.lean.LeanIndex.summary "scikitplot.lean.LeanIndex.summary"): documents on one
                layer’s files. Default: `None` (every file).

        Returns:
        :   list of str
            :   The files written, relative to **folder**, in writing order:
                `README.md` (what each file holds and how items are chosen),
                `summary.md`/`.json`, `discovery.json`, `rules.md`,
                `patterns.md`, `claims.md`, `anomalies.md`,
                `dossiers/<name>.md`/`.json` and `records.jsonl` (one
                record per item, for [`JSONReader`](scikitplot.corpus.JSONReader.html#scikitplot.corpus.JSONReader "scikitplot.corpus.JSONReader")
                records mode or an MCP server).

        Raises:
        :   ValueError
            :   If **folder** exists and is not a folder, or an option is invalid.

        Parameters:
        :   * ****folder**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
            * ****targets**** ([**Sequence**](https://docs.python.org/3/library/typing.html#typing.Sequence "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**]**)
            * ****top**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
            * ****patterns**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****layer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

        Return type:
        :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")]

        > **See also**
        > [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover"), [`dossier`](#scikitplot.lean.LeanIndex.dossier "scikitplot.lean.LeanIndex.dossier"), [`summary`](#scikitplot.lean.LeanIndex.summary "scikitplot.lean.LeanIndex.summary")

    find(**name**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L2451)[#](#scikitplot.lean.LeanIndex.find "Link to this definition")
    :   Return the declarations named **name**, or whose name ends with `.name`.

        Parameters:
        :   ****name****str
            :   A full name (`Foo.bar`) or its last components (`bar`).

        Returns:
        :   list of dict
            :   Their locations, in reading order.

        Parameters:
        :   ****name**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   [list](https://docs.python.org/3/builtins/stdtypes.html#list "(in Python v3.15)")[[dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]]

    classmethod from\_folder(**folder**, **\***, **include\_hidden=False**, **learn\_commands=True**, **workers=1**, **\*\*options**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L904)[#](#scikitplot.lean.LeanIndex.from_folder "Link to this definition")
    :   Index every `.lean` file under **folder**, in sorted order.

        Parameters:
        :   ****folder****str or pathlib.Path
            :   The project, or the part of it to index.

            ****include\_hidden****bool, optional
            :   Also read files under a folder whose name starts with `.`,
                such as Lake’s `.lake/packages` (the project’s dependencies,
                often far larger than the project). Default: `False`.
                Symbolic links to folders are never followed; a link to a file
                is read only when it resolves inside **folder**, and is otherwise
                listed as skipped. The same files are read on every Python.

            ****workers****int or None, optional
            :   Processes that read the files (`concurrent.futures`, standard
                library). `1` (default) reads them here, one at a time;
                `None` uses every CPU. Files are read independently and added
                in sorted order, so the index, and every report, is the same for
                any number of workers. Worth it for large projects: starting
                the processes and sending the records back cost a little.

            ****learn\_commands****bool, optional
            :   Before indexing, read every file for the commands the project
                defines (`elab`, `macro` or `syntax "kw" ... : command`)
                and treat each keyword as a command (`commands`), so an
                invocation is a chunk of its own and the code it runs can be
                followed. Default: `True`.

            ****\*\*options****
            :   As for [`LeanIndex`](#scikitplot.lean.LeanIndex "scikitplot.lean.LeanIndex").

        Returns:
        :   LeanIndex

        Raises:
        :   ValueError
            :   If **folder** is not a folder, or an option is invalid.

        Parameters:
        :   * ****folder**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
            * ****include\_hidden**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****learn\_commands**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****workers**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") **|** **None**)
            * ****options**** ([**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)"))

        Return type:
        :   [**LeanIndex**](#scikitplot.lean.LeanIndex "scikitplot.lean._index.LeanIndex")

    learn\_commands(**defined**, **\***, **label**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L1351)[#](#scikitplot.lean.LeanIndex.learn_commands "Link to this definition")
    :   Learn the commands one file defines, as [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder") learns them.

        Parameters:
        :   ****defined****mapping of str to int
            :   Keyword to the line of its definition, as
                [`defined_commands`](scikitplot.lean.defined_commands.html#scikitplot.lean.defined_commands "scikitplot.lean.defined_commands") returns them for the file’s text.

            ****label****str
            :   How reports name the file (the label it is added under).

        Raises:
        :   TypeError
            :   If **defined** is not a mapping, or **label** is not a str.

            ValueError
            :   If a keyword is not an identifier, or a line is not an int >= 1.

        Parameters:
        :   * ****defined**** ([**Mapping**](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)")**]**)
            * ****label**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))

        Return type:
        :   None

        > **See also**
        > [`defined_commands`](scikitplot.lean.defined_commands.html#scikitplot.lean.defined_commands "scikitplot.lean.defined_commands"), [`commands`](#scikitplot.lean.LeanIndex.commands "scikitplot.lean.LeanIndex.commands"), [`add_chunks`](#scikitplot.lean.LeanIndex.add_chunks "scikitplot.lean.LeanIndex.add_chunks")

        Notes

        ****User.**** To index files one at a time as [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder")
        indexes a folder (the members of an archive, say): learn every
        file’s commands first, then read each file with
        `commands=index.commands()` and add it. Where a keyword is
        recorded as defined (`learned_commands` in the summary, and the
        code a generator runs) is the file of smallest label that defines
        it, as [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder") records it: files may be learned in any
        order, and learning one twice changes nothing. The commands are the
        first layer’s (its definitions win over a higher layer’s); files
        already added were read without them.

    classmethod load(**path**, **\***, **root=None**, **graph='python'**, **workers=1**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L3272)[#](#scikitplot.lean.LeanIndex.load "Link to this definition")
    :   Read an index written by [`save`](#scikitplot.lean.LeanIndex.save "scikitplot.lean.LeanIndex.save").

        Parameters:
        :   ****path****str or pathlib.Path
            :   The snapshot.

            ****root****str, pathlib.Path, dict or None, optional
            :   The project folder the snapshot was made from. With it, reports
                quote statements and definitions from the files inside it; a
                label that would lead outside it is not read. With layers
                ([`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder")), a dict from layer name to folder (`""`
                for the first). `None` (default): no file is read, and reports
                give each item’s file and lines without its text.

            ****graph****{“python”, “numpy”, “scipy”}, optional
            :   As for [`LeanIndex`](#scikitplot.lean.LeanIndex "scikitplot.lean.LeanIndex"). Default: `"python"`.

            ****workers****int or None, optional
            :   As for [`LeanIndex`](#scikitplot.lean.LeanIndex "scikitplot.lean.LeanIndex"). Default: `1`.

        Returns:
        :   LeanIndex
            :   The index saved, with the options it was built with; every
                report is the one the saved index gives.

        Raises:
        :   ValueError
            :   If the file is not a snapshot of this format, or is damaged or
                altered: a wrong checksum, a section missing or out of place,
                a number out of range.

            OSError
            :   If the file cannot be read.

        Parameters:
        :   * ****path**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))
            * ****root**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)") **|** [**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")**]** **|** **None**)
            * ****graph**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * ****workers**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)") **|** **None**)

        Return type:
        :   [**LeanIndex**](#scikitplot.lean.LeanIndex "scikitplot.lean._index.LeanIndex")

        > **See also**
        > [`save`](#scikitplot.lean.LeanIndex.save "scikitplot.lean.LeanIndex.save")
        :   Write a snapshot.

    near\_duplicates(**\***, **threshold=0.8**, **layer=None**, **against=None**, **min\_pairs=4**, **top=50**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L3088)[#](#scikitplot.lean.LeanIndex.near_duplicates "Link to this definition")
    :   Find results whose statements are nearly the same, but not of one shape.

        Parameters:
        :   ****threshold****float, optional
            :   Least Jaccard similarity of two statements’ sets of adjacent
                token pairs, in (0, 1]. Statements are compared by their shapes
                (bound names renamed in order, numerals replaced), as
                [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover") groups them. Default: 0.8.

            ****layer, against****str or None, optional
            :   Pairs with one result in layer **layer** and the other in layer
                **against** (`""` is the first; `None`: any). A project
                restating its dependency: `layer="project", against=""`.
                Default: `None` for both.

            ****min\_pairs****int, optional
            :   Fewest token pairs a statement needs to be compared: in a tiny
                statement one token decides. Default: 4.

            ****top****int, optional
            :   Most pairs listed; `pairs` keeps the full count. Default: 50.

        Returns:
        :   dict
            :   JSON-ready; `report` is `"near_duplicates"`. `pairs`,
                most similar first, each with `similarity` (rounded),
                `shared_pairs` and `pairs_in_either` (exact), and both
                results (location and statement); `statements_compared`;
                `files_not_read` (no known path).

        Raises:
        :   ValueError
            :   If **threshold** is not in (0, 1], **min\_pairs** or **top** is not a
                positive integer, or **layer** or **against** names no layer.

        Parameters:
        :   * ****threshold**** ([**float**](https://docs.python.org/3/builtins/functions.html#float "(in Python v3.15)"))
            * ****layer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
            * ****against**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)
            * ****min\_pairs**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
            * ****top**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

        > **See also**
        > [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover")
        :   Results of one statement shape (`statement_shapes`).

        Notes

        ****User.**** Every pair at or above **threshold** is found and none
        below: the search is exact, not sampled. A pair is a candidate,
        two statements to read side by side: one may generalize the other,
        restate it, or differ where it matters.

        ****Developer.**** With `keep_shapes=True` the shapes kept when the
        files were read are used, and no file is read (a snapshot without
        its files is enough). Otherwise the statements are read again, as
        the index reads them, with the index’s `workers`. Either way the
        report is the same. Pairs
        are found by prefix filtering over token pairs ordered rarest
        first (`_similar.similar_pairs`). On mathlib4 with PFR it
        compares about 200,000 statements; see the user guide for times.

    refresh(**layer=''**, **\***, **folder=None**, **include\_hidden=False**, **learn\_commands=True**, **max\_items=50**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L1063)[#](#scikitplot.lean.LeanIndex.refresh "Link to this definition")
    :   Read again only what changed in one layer’s folder: new, changed and gone files.

        Parameters:
        :   ****layer****str, optional
            :   The layer ([`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder"); `""`, the default, is the first).

            ****folder****str or pathlib.Path or None, optional
            :   Where the layer’s files are now. `None` (default): the folder
                it was read from, or given as `root` to [`load`](#scikitplot.lean.LeanIndex.load "scikitplot.lean.LeanIndex.load").

            ****include\_hidden****bool, optional
            :   As for [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder"); give what the layer was read with.
                Default: `False`.

            ****learn\_commands****bool, optional
            :   As for [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder"); give what the layer was read with.
                Default: `True`.

            ****max\_items****int, optional
            :   Most file labels listed per change. Default: 50.

        Returns:
        :   dict
            :   JSON-ready; `report` is `"refresh"`: `added`, `changed`
                and `removed` (listings of labels), `unchanged` (a count),
                `files_read` and `commands_changed` with
                `layers_read_again`.

        Raises:
        :   ValueError
            :   If **layer** names no layer, it has no known folder and **folder**
                is not given, the folder is not a folder, a new file’s label
                would name another layer, or the layers above must be read
                again and one of their files has no known path.

        Parameters:
        :   * ****layer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"))
            * ****folder**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)") **|** **None**)
            * ****include\_hidden**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****learn\_commands**** ([**bool**](https://docs.python.org/3/builtins/functions.html#bool "(in Python v3.15)"))
            * ****max\_items**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

        > **See also**
        > [`from_folder`](#scikitplot.lean.LeanIndex.from_folder "scikitplot.lean.LeanIndex.from_folder"), [`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder"), [`load`](#scikitplot.lean.LeanIndex.load "scikitplot.lean.LeanIndex.load")

        Notes

        ****User.**** The index after a refresh is the index a new read of the
        same files would give, down to the bytes [`save`](#scikitplot.lean.LeanIndex.save "scikitplot.lean.LeanIndex.save") writes. Every
        file of the layer is read once, for its digest (BLAKE2b, 128 bits)
        and the commands it defines; only new files and those whose digest
        changed are parsed again. A file the index skipped is always read
        again.

        ****Developer.**** When the commands the layer defines change, every
        file of the layer and of the layers above is read again: a command
        changes how the files that can use it are split. Otherwise the
        stale files are dropped (`_drop_files`, one renumbering) and
        the changed and new ones added, as [`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder") adds files.
        The names dropped declarations used stay in the name tables until
        the index is saved and loaded (a save keeps only names in use).

        On mathlib4 (9,425 files with PFR), a refresh with nothing changed
        takes 0.8 s and with 20 files changed 1.4 s, against 27 s to read
        the folder again; on 175,187 files, 13 s with nothing changed
        against 222 s.

    static render(**report**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L3323)[#](#scikitplot.lean.LeanIndex.render "Link to this definition")
    :   Render a report of [`summary`](#scikitplot.lean.LeanIndex.summary "scikitplot.lean.LeanIndex.summary"), [`dossier`](#scikitplot.lean.LeanIndex.dossier "scikitplot.lean.LeanIndex.dossier"), [`discover`](#scikitplot.lean.LeanIndex.discover "scikitplot.lean.LeanIndex.discover"), [`refresh`](#scikitplot.lean.LeanIndex.refresh "scikitplot.lean.LeanIndex.refresh") or [`near_duplicates`](#scikitplot.lean.LeanIndex.near_duplicates "scikitplot.lean.LeanIndex.near_duplicates") as Markdown.

        Every item keeps its `file:line`, so the text is as checkable as
        the data.

        Parameters:
        :   ****report**** ([**dict**](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")**[**[**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")**,** [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")**]**)

        Return type:
        :   [str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)")

    save(**path**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L3225)[#](#scikitplot.lean.LeanIndex.save "Link to this definition")
    :   Write the index to one file, to load back with [`load`](#scikitplot.lean.LeanIndex.load "scikitplot.lean.LeanIndex.load").

        Parameters:
        :   ****path****str or pathlib.Path
            :   The file to write (replaced atomically if it exists); its folder
                is made if needed.

        Returns:
        :   pathlib.Path
            :   **path**.

        Raises:
        :   ValueError
            :   If **path** is a folder.

        Parameters:
        :   ****path**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)"))

        Return type:
        :   [**Path**](https://docs.python.org/3/library/pathlib.html#pathlib.Path "(in Python v3.15)")

        > **See also**
        > [`load`](#scikitplot.lean.LeanIndex.load "scikitplot.lean.LeanIndex.load")
        :   Read a saved index.

        Notes

        ****User.**** A snapshot holds the index, not its caches, in the format
        `lean.index.snapshot/1`: numbers and text only, nothing that runs
        when loaded, with a checksum. The same files give the same bytes,
        whatever order they were added in. Files are named by label, not
        by path, so a snapshot can be moved and shared.

        Examples

        Try it in your browser!
        ```
        >>> import tempfile, pathlib
        >>> from scikitplot.lean import LeanIndex
        >>> root = pathlib.Path(tempfile.mkdtemp())
        >>> _ = (root / "A.lean").write_text("theorem t : True := trivial")
        >>> index = LeanIndex.from_folder(root)
        >>> saved = index.save(root / "index.leanidx")
        >>> LeanIndex.load(saved).find("t")[0]["declaration"]
        't'

        ```
        Go BackOpen In Tab

    summary(**\***, **max\_items=50**, **layer=None**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/lean/_index.py#L2468)[#](#scikitplot.lean.LeanIndex.summary "Link to this definition")
    :   Describe the project: sizes, kinds, flags, duplicates, imports, extensions, problems.

        Parameters:
        :   ****max\_items****int, optional
            :   Most examples listed per finding; every list says how many there
                are in all, and whether it was cut. Default: 50.

            ****layer****str or None, optional
            :   Describe only the files of this layer ([`add_folder`](#scikitplot.lean.LeanIndex.add_folder "scikitplot.lean.LeanIndex.add_folder"); `""`
                is the first): a project without the dependencies below it.
                `None` (default) describes every file.

        Returns:
        :   dict
            :   JSON-ready; `report` is `"summary"`, `layer` the layer
                described (`None`: all).

        Raises:
        :   ValueError
            :   If **max\_items** is not a positive integer or **layer** names no
                layer.

        Parameters:
        :   * ****max\_items**** ([**int**](https://docs.python.org/3/builtins/functions.html#int "(in Python v3.15)"))
            * ****layer**** ([**str**](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)") **|** **None**)

        Return type:
        :   [dict](https://docs.python.org/3/builtins/stdtypes.html#dict "(in Python v3.15)")[[str](https://docs.python.org/3/builtins/stdtypes.html#str "(in Python v3.15)"), [**Any**](https://docs.python.org/3/library/typing.html#typing.Any "(in Python v3.15)")]

        Notes

        ****User.**** A layer’s summary counts and lists what its own files
        hold. Names still resolve through every layer, so a duplicate
        name or a module clash is listed when one of its files is in the
        layer, with all of its places, and a missing module when a file of
        the layer imports it.

## Gallery examples[#](#gallery-examples "Link to this heading")

![](../../_images/sphx_glr_plot_corpus_lean_reader_script_thumb.png)

[Read Lean Proofs with LeanReader: Tracing Every Line of a Formal Development](../../auto_examples/corpus/plot_corpus_lean_reader_script.html)

Read Lean Proofs with LeanReader: Tracing Every Line of a Formal Development![](../../_images/sphx_glr_plot_lean_audit_script_thumb.png)

[Audit an AI-Assisted Formal Proof with LeanIndex](../../auto_examples/lean/plot_lean_audit_script.html)

Audit an AI-Assisted Formal Proof with LeanIndex![](../../_images/sphx_glr_plot_lean_index_script_thumb.png)

[Gather the Evidence on a Lean Proof with LeanIndex](../../auto_examples/lean/plot_lean_index_script.html)

Gather the Evidence on a Lean Proof with LeanIndex![](../../_images/sphx_glr_plot_lean_layers_script_thumb.png)

[Index a Lean Project over its Saved Dependencies with LeanIndex](../../auto_examples/lean/plot_lean_layers_script.html)

Index a Lean Project over its Saved Dependencies with LeanIndex