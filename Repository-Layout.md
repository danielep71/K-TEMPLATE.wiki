# 🗂️ Repository Layout

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Source](https://img.shields.io/badge/Source-exported_VBA_first-217346?style=flat-square)
![Binaries](https://img.shields.io/badge/Binaries-allowlisted_only-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/MyTemplate/blob/main/docs/REPOSITORY_STRUCTURE.md)
> governs; where this page differs, the repository wins.

**Where each kind of file lives, which paths are reserved, and which
components may call which.** The [house style](VBA-Development) covers how the
code is written; the [methodology guides](Methodology-Guides) cover what it
must calculate.

---

## 🌳 At a glance

```text
.github/   workflows, issue forms, labels, Dependabot and the Excel evidence policy
docs/      methodology, release records, governance, setup, house style, licenses
tests/     VBA harness and example suite, test cases, accuracy contracts, Python tests
tools/     static checks, workbook build and Excel run, release, setup and initializer
src/       the workbook's VBA source and macro-free template (reserved: added by a project)
```

Paths marked *reserved* are **conventions**: create each directory with its
first real file, never as an empty placeholder. The Git, editor and ignore
rules for them are already set in `.gitattributes`, `.editorconfig` and
`.gitignore`.

## 📍 Locations

| Location | Holds | In the template |
| --- | --- | --- |
| Repository root | README, contribution, conduct, security, installation and release guides; `CHANGELOG.md`, `AGENTS.md`, `LICENSE`; Ruff and mypy settings in `pyproject.toml`; Git and editor rules | Present |
| `VERSION` | The newest released version, one `X.Y.Z` line, created when the first release is prepared | Reserved |
| `.github/` | Workflows and the label scripts they run; issue forms and the pull request template; `labels.json`; Dependabot and the hash-locked configuration parser (`requirements.txt`); `binary-allowlist.json`; `excel-evidence-policy.json`; when needed, `link-exceptions.json` | Present, without `link-exceptions.json` |
| `docs/` | Governance, setup, structure, style and the API inventory; release certification and closeout templates (`docs/release/`); license texts, the third-party notice and its provenance (`docs/licenses/`) | Present |
| `docs/methodology/` | The methodology guides and `data-contract.json` | Present, as guides to fill in, with the illustrative dataset `DS-01` |
| `docs/methodology/sources/` | Byte-preserved copies of regulatory sources | Reserved |
| `docs/methodology/workbook-protection.json` | The protection matrix of `src/workbook/Template.xlsx`, added with the template | Reserved |
| `docs/user-manual/` | Optional manual for workbook recipients, one folder per released version | Reserved |
| `src/core/` | Calculations and pure validation, host-independent standard modules | Reserved |
| `src/classes/` | Host-independent classes, if the design needs them | Reserved |
| `src/modules/` | The public facade: the supported entry points | Reserved |
| `src/workbook/` | Excel adapters, `ThisWorkbook` and sheet document modules, the optional macro-free `Template.xlsx` | Reserved |
| `src/forms/` | UserForms, each `.frm` with its `.frx` | Reserved |
| `tests/` | Python tests of the repository tooling (`test_*.py`) | Present |
| `tests/modules/` | VBA test modules: harness, example suite, relation tests, case runners, volume benchmarks | Present, with the harness, the example suite and the illustrative relation tests |
| `tests/fixtures/`, `tests/expected/` | Synthetic inputs and expected results | Present, with one illustrative case of each form |
| `tests/derivations/` | Scripts that compute expected values from the documented method | Present, with one illustrative script per case |
| `tests/accuracy/` | The accuracy contracts | Present, with the illustrative draft contract `ACC-01` |
| `tests/independent/` | Adapters that run an independent implementation on the cases, and `adapters.json` | Reserved |
| `tools/` | Repository checks, setup and build tooling, in Python; `tools/devbuild/` builds a workbook from source | Present |
| `examples/modules/` | Synthetic VBA examples that use only the supported API | Reserved |
| `test-results/` | Disposable output of local and CI runs | Ignored by Git |

## 📏 Rules of the layout

- **Source first.** The exported source is authoritative. A change made in a
  workbook is exported and reviewed like any other change.
- **No built workbooks.** Workbooks are ignored, except
  `src/workbook/Template.xlsx`, a macro-free template, and the copies under
  `docs/methodology/sources/`. Save a built workbook outside the checkout or
  under `test-results/`.
- **No unreviewed binaries.** `tools/check_binaries.py` fails on any tracked
  file that `.gitattributes` treats as binary, or that contains a NUL byte,
  outside those paths, the variant directories of file-based test cases and
  the `.frx` beside its `.frm`. To keep another binary, such as a documentation
  image, review it and add its path, SHA-256 and reason to
  `.github/binary-allowlist.json`. An Office package outside
  `docs/methodology/sources/` also fails while it carries macros or personal
  document metadata.
- **Forms.** A form's `.frx` stays beside its `.frm`.

---

## 🔀 Dependency direction

The Excel adapter calls the public facade. The facade validates its contract
and delegates to the core, which may use host-independent classes. Nothing
calls back the other way, so there are no cycles.

```mermaid
flowchart LR
    W["src/workbook/ and src/forms/<br/>adapters, document modules, forms"] --> F["src/modules/<br/>public facade"]
    F --> C["src/core/<br/>calculations, validation"]
    C --> K["src/classes/<br/>host-independent classes"]
    T["tests/modules/"] -.->|may call directly| C
    E["examples/modules/"] -.->|facade only| F
```

| Layer | May | Must not |
| --- | --- | --- |
| Core and classes | Calculate and validate | Touch the Excel object model, worksheets, ranges, the user interface, files or the network; keep mutable run state |
| Facade | Orchestrate and validate; return structured results and errors | Repeat formulas |
| Workbook and form code | Map cells and events to facade inputs and display results; address sheets by code name and ranges by defined name | Contain a regulatory formula |
| Tests | Call the core directly | Be part of a production workbook |
| Examples | Use the supported facade | Use anything else |

The workbook never calls Python: reference values are derived from the
methodology, not by translating the VBA. Repository tooling is not a second
implementation of the calculation. The [static checks](VBA-Development#-static-checks)
enforce the locations, the role prefixes and this direction by name.

## 📇 Public API inventory

`docs/PUBLIC_API.txt` lists the supported declarations; in the template it
lists none. A `Public` declaration is supported only if it is listed there.
The format and the rules for changing it are on
[VBA Development](VBA-Development#-public-api-inventory).

## 📐 Input and output contracts

Before the first facade entry point exists, its inputs and outputs are defined
in the data contract and the calculation contracts. For every field they give
the type, unit, currency and date basis, the valid range and sign convention,
and how a missing value is treated. A contract distinguishes invalid input,
unsupported scope and numerical failure, and never substitutes a default
silently, turns missing values into zero, or presents a partial result as
complete ([Methodology Guides](Methodology-Guides)).

## 🔗 Related

- [VBA Development](VBA-Development) · [Methodology Guides](Methodology-Guides) · [Build and Excel Run](Build-and-Excel-Run)
- [Getting Started](Getting-Started) · [Home](Home)

## 📚 Sources

- [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/MyTemplate/blob/main/docs/REPOSITORY_STRUCTURE.md)
- [README.md › Repository structure](https://github.com/danielep71/MyTemplate/blob/main/README.md#-repository-structure)
- [docs/PUBLIC_API.txt](https://github.com/danielep71/MyTemplate/blob/main/docs/PUBLIC_API.txt)
