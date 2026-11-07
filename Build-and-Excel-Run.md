# 🏗️ Build and Excel Run

<p align="center">

![Section](https://img.shields.io/badge/Section-Building_a_workbook-217346?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-Windows_64--bit-217346?style=flat-square&logo=microsoft-excel&logoColor=white)
![Build](https://img.shields.io/badge/Build-byte_for_byte_reproducible-0969da?style=flat-square)
![Binding](https://img.shields.io/badge/Evidence-Binding_VERIFIED-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md](https://github.com/danielep71/MyTemplate/blob/main/INSTALLATION.md)
> and the [harness guide](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_HARNESS.md)
> govern; where this page differs, the repository wins.

**From one commit to a workbook, an Excel run and evidence that a check binds
to that commit.** CI cannot run Excel: this is the evidence a release, an issue
or a pull request cites when it claims an Excel run.

> ⚠️ VBA runs with your Office permissions. Follow your organization's macro
> policy. Nothing here needs a lower macro-security level or *Trust access to
> the VBA project object model*, and the tools never change a macro setting.

---

## 💻 Host policy

Adapt this to the project and record the decision in an issue.

| Item | Policy |
| --- | --- |
| Target host | Microsoft 365 Excel desktop on Windows, **64-bit** |
| Not supported | Windows 32-bit, older perpetual versions, Mac and Excel for the web, until a recorded decision and evidence add them |
| References | Only Visual Basic For Applications, the Microsoft Excel 16.0 Object Library, OLE Automation and the Microsoft Office 16.0 Object Library |
| Python | Repository tooling and reference values only, never the workbook |

Record each host on which a commit was compiled and run in the *tested
environments* table of INSTALLATION.md.

## 🔖 Start from an exact revision

```sh
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
git switch BRANCH
git rev-parse HEAD
git status --short
```

Record the full SHA, and start only when `git status --short` prints nothing.
Import from a Git checkout: `.gitattributes` checks VBA source out with CRLF,
which the VBE needs; a raw download or source archive does not.

---

## 🔨 Build the workbook

```sh
python tools/devbuild/build_workbook.py                            # development
python tools/devbuild/build_workbook.py --configuration production
```

It writes `test-results/build/Workbook-<configuration>.xlsm` with:

- the sheets, code names and defined names of the workbook contract, read from
  `tools/devbuild/workbook.json`;
- the layout of `src/workbook/Template.xlsx` when the project has one, or blank
  sheets otherwise;
- the **build stamp**: the commit, its committer time and the configuration. A
  tracked change, or an untracked file in a source directory, adds *NOT
  evidence-grade*;
- a VBA project written from source: `src/` for production, plus
  `tests/modules/` and `examples/modules/` for development.

Two builds of the same commit and working tree are byte-identical. Excel
compiles the project from source when the workbook opens, so the build needs
no Trust access. The build stops on a form, or on a module too dense for the
VBA compression format: import those by hand, as INSTALLATION.md's
[importing VBA into Excel](https://github.com/danielep71/MyTemplate/blob/main/INSTALLATION.md#%EF%B8%8F-importing-vba-into-excel)
describes. Changes made in the VBE are not read back: export them, then build
again.

---

## 🧾 Record an Excel run

On Windows with Excel, Python 3.11 or later and Git, in a clone with no local
changes, at the candidate commit:

```sh
python tools/devbuild/excel_run.py
```

| # | It… |
| ---: | --- |
| 1 | Builds the development workbook, and stops if the build is not evidence-grade |
| 2 | Empties `test-results\excel-run\` |
| 3 | Opens the workbook read-only in Excel. If Excel shows *SECURITY WARNING Macros have been disabled*, click **Enable Content**; it waits up to `--enable-timeout` seconds (300 by default) |
| 4 | Runs the harness certification with that folder and `tests\fixtures` |
| 5 | Closes the workbook without saving, and quits Excel |
| 6 | Writes `host.txt`, the host record, reading `AutomationSecurity` and the Trust access without changing them |
| 7 | Runs `check_excel_run.py` with `--workbook` and `--require-binding`, and saves the report as `test-results\excel-run-report.txt` |

It must end with `Binding: VERIFIED` and `excel-run: PASS`. Leave Excel alone
apart from **Enable Content**: a dialog stops the run, and the command gives up
after `--timeout` seconds (600 by default). A run that stops early still writes
`host.txt`, with the outcome `NOT_ENABLED`, `EXECUTION_TIMEOUT`, `UNAVAILABLE`
or `INCOMPLETE`: evidence of how it stopped, never of a pass.

Without Trust access no automated run can compile the whole project, so VBA
compiles on demand only the modules the run calls, recorded as
`compile=ON_DEMAND`. The check accepts that only with identity by rebuild.

<details>
<summary><b>By hand: when the project has forms, the build fails, or you need a full compile</b></summary>

<br>

1. Detach at the commit in a clean clone and record its full SHA.
2. Make the evidence folder, with an empty `exported\` folder inside.
3. Build a development workbook (or import by hand only if you must).
4. Compile with **Debug → Compile VBAProject**.
5. In the Immediate window, certify:
   `TEST_Examples.CertifyExamples "C:\path\to\test-results\excel-run", "C:\path\to\checkout\tests\fixtures"`,
   then each project suite the evidence policy lists.
6. Export every VBA component into `exported\`, without editing it.
7. Close the workbook and bind the export to it:
   `python tools/devbuild/export_manifest.py test-results/build/Workbook-development.xlsm test-results/excel-run`.
8. Write `host.txt` as the [host record](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_HARNESS.md#host-record)
   defines it, reading `AutomationSecurity` and the Trust access setting
   without changing them; write `compile=PASS` only if step 4 completed.
9. Run the check below.
10. Copy the report into the issue, pull request or release certification.

A workbook imported by hand has no `build_commit` stamp: while the commit
holds accuracy contracts, as the template does, its run ends `excel-run: FAIL`.

</details>

## 🔍 Check the evidence

```sh
python tools/check_excel_run.py test-results/excel-run --commit <commit> \
  --workbook test-results/build/Workbook-development.xlsm --require-binding
```

It reads only the folder and the commit, without Excel, and prints the commit,
the host, the Git blob id of every component and, when the commit holds
accuracy contracts, an `Accuracy:` line per contract. It fails when, among
others:

| It fails when | Because |
| --- | --- |
| An exported module differs from the commit (letter case of re-cased identifiers aside, reported as `Note:` lines) | The workbook was not built from that commit |
| A log is missing, incomplete, out of order, or holds an unexpected `ERROR` | The run did not execute the suite as written |
| The normal run is not `RESULT=PASS` and `COMPLETE`, or the failure runs do not end as documented | The run, or its failure paths, did not behave |
| `certification.log` does not end with `CERTIFICATION=PASS` and `COMPLETE` | The certification did not pass |
| `host.txt` lacks a field, `outcome` is not `PASS`, or the references are not exactly the four of the host policy | The host record is incomplete, or the run stopped |
| A part of the workbook differs from a rebuild of the commit, or the manifest does not match | `Binding: FAIL` |
| With `--require-binding`, no manifest or no `--workbook` | The binding is `UNVERIFIED` |
| Results are missing, of another commit, or outside a tolerance or threshold | The accuracy contracts do not hold |

A PASS says the evidence is consistent with the commit. It validates a
calculation only as far as its accuracy contracts and their reference values
do; the template's illustrative contract validates none. The full table is in
[INSTALLATION.md › Recording an Excel run](https://github.com/danielep71/MyTemplate/blob/main/INSTALLATION.md#recording-an-excel-run).

### The evidence policy

`.github/excel-evidence-policy.json` holds what a run must leave: the harness
and the example suite with its counts (14 cases, 34 assertions), the project
`suites` (empty in the template), the three modes and their logs, the evidence
file names, and the host's four references and 64-bit Office. The check reads
it from the commit it names.

---

## 🧪 LibreOffice smoke test (optional)

Where LibreOffice and its Python UNO bridge are installed:

```sh
python3 tools/devbuild/lo_smoke.py
python3 tools/devbuild/lo_smoke.py WORKBOOK
```

It builds the development workbook (or takes one you built) and runs the
harness certification in headless LibreOffice, reporting only failures
LibreOffice is not known to cause. Exit 0: none; 1: such a failure, or
LibreOffice cannot run the workbook; 2: an unknown option, a missing workbook,
a missing or malformed evidence policy, or a missing LibreOffice or UNO bridge. **LibreOffice is not a supported host, and this is
never Excel evidence.**

## 🧭 Host behaviour register

The tools rely on Excel and VBE behaviour that can differ by build, channel,
bitness and policy. The validation plan records each one:

| ID | Behaviour | Status |
| --- | --- | --- |
| `HB-01` | The VBE re-cases every use of a name to its latest spelling | `assumed` |
| `HB-02` | Excel started through COM can follow the user's macro setting, so macros open disabled | `measured` |
| `HB-03` | `Application.Run` reaches a public procedure of an `Option Private Module` module when qualified with the workbook | `measured` |
| `HB-04` | **Enable Content** enables macros in a workbook opened through COM without reopening it | `measured` |
| `HB-05` | Excel compiles a VBA project written from source when the workbook opens | `assumed` |
| `HB-06` | **End** or **Run → Reset** clears the harness's state, so the stop is not detected | `assumed` |
| `HB-07` | The Immediate window keeps only its last 200 lines | `assumed` |

A measurement holds only for the host it names. An `assumed` entry is listed
under *Limits* in the release certification until it is measured
([register](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/VALIDATION_PLAN.md#host-behaviour)).

## 🔄 Upgrading a workbook

A workbook is never patched in place. Read the changelog, `behavior-change`
entries first; keep the old workbook and its commit; build a new one from the
new revision, never mixing components of two revisions; re-import the input
files and copy each input area across by its defined name, never the results;
then compile, run the documented tests, compare the results with the old
workbook, and explain every difference with a changelog entry, or treat it as
a defect.

## 🔗 Related

- [Testing and Evidence](Testing-and-Evidence) · [Releasing](Releasing) · [VBA Development](VBA-Development)
- [Troubleshooting](Troubleshooting#-build-and-excel-run) · [Home](Home)

## 📚 Sources

- [INSTALLATION.md](https://github.com/danielep71/MyTemplate/blob/main/INSTALLATION.md)
- [docs/methodology/TEST_HARNESS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_HARNESS.md)
- [docs/methodology/VALIDATION_PLAN.md › Host behaviour](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/VALIDATION_PLAN.md#host-behaviour)
- [docs/methodology/WORKBOOK_CONTRACT.md › Build](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/WORKBOOK_CONTRACT.md#build)
- [.github/excel-evidence-policy.json](https://github.com/danielep71/MyTemplate/blob/main/.github/excel-evidence-policy.json)
- [SECURITY.md › Runtime risk surface](https://github.com/danielep71/MyTemplate/blob/main/SECURITY.md#%EF%B8%8F-runtime-risk-surface)
- `--help` of [`build_workbook.py`](https://github.com/danielep71/MyTemplate/blob/main/tools/devbuild/build_workbook.py), [`excel_run.py`](https://github.com/danielep71/MyTemplate/blob/main/tools/devbuild/excel_run.py), [`check_excel_run.py`](https://github.com/danielep71/MyTemplate/blob/main/tools/check_excel_run.py) and [`lo_smoke.py`](https://github.com/danielep71/MyTemplate/blob/main/tools/devbuild/lo_smoke.py)
