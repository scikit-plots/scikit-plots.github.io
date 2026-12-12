Release:
:   0.5

Date:
:   December 12, 2026 10:12 UTC

# Scikit-plots Enhancement Proposals[#](#scikit-plots-enhancement-proposals "Link to this heading")

Scikit-plots Enhancement Proposals (SPEP), inspired by
Matplotlib [MEP’s](https://matplotlib.org/devdocs/devel/MEP/index.html)
and cpython’s [PEP’s](https://www.python.org/dev/peps/) but less formal,
are design documents for large or controversial changes to scikit-plots.
These documents should provide a discussion of both why and how the changes
should be made.

To create a new SPEP open a pull request (PR) adding a file based on
[the template](template.html#spep-template) to this the SPEP directory. For the
initial PR only a rough description is required and it should be
merged quickly. Further detailed discussion can happen in follow on
PRs.

Each proposal states its status in a `:Status:` field and is listed once in
`index.rst`, under the caption of that status. When the status changes,
change both in the same pull request;
`python tools/maint_tools/check_spep_index.py` checks them.

> **See also**
> * PEP’s : <https://www.python.org/dev/peps/>
* MEP’s : <https://matplotlib.org/devdocs/devel/MEP/index.html>
* SLEP’s : <https://scikit-learn-enhancement-proposals.readthedocs.io/en/latest/index.html>

Template

* [SPEP Template](template.html)

Accepted

* [SPEP000: SPEP and its workflow](spep000/proposal.html)

Completed

* [SPEP001: NumPy’s CPU baseline and run-time dispatch for compiled code](spep001/proposal.html)
* [SPEP002: Partial distributions of one package (`libs/<name>`)](spep002/proposal.html)
* [SPEP003: Pull-request and issue labeling from one policy](spep003/proposal.html)
* [SPEP004: Vendored copies that are locked, patched and reproducible](spep004/proposal.html)
* [SPEP005: Pinned environments, kept here and in scikit-plots-envs](spep005/proposal.html)
* [SPEP006: NumPy-floor lanes: the oldest and newest NumPy per Python](spep006/proposal.html)
* [SPEP007: No standard-library name newer than the Python floor](spep007/proposal.html)
* [SPEP008: Typing-only imports under `TYPE_CHECKING`, held by a ratchet](spep008/proposal.html)
* [SPEP011: Page feedback for any Sphinx site and any storage](spep011/proposal.html)
* [SPEP012: Maintenance areas and work records by plane](spep012/proposal.html)

Progress

* [SPEP009: Annoy element types with run-time support tiers](spep009/proposal.html)

Discussion

* [SPEP010: Annoy’s C++ module: generated assets, table-driven dispatch](spep010/proposal.html)

A proposal’s status is the `:Status:` field at its top (see the template);
list it under the matching caption here when it is added or its status
changes. There are no superseded or rejected proposals.