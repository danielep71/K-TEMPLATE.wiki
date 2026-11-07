# 🧪 Testing and Evidence

<p align="center">

![Section](https://img.shields.io/badge/Section-Building_a_workbook-217346?style=flat-square)
![Example suite](https://img.shields.io/badge/Example_suite-14_cases_%C2%B7_34_assertions-0969da?style=flat-square)
![Validated by](https://img.shields.io/badge/Validated_by-published_or_independent_only-2ea44f?style=flat-square)
![Data](https://img.shields.io/badge/Data-synthetic_only-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** [TEST_HARNESS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_HARNESS.md),
> [TEST_CASES.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_CASES.md)
> and [VALIDATION_PLAN.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/VALIDATION_PLAN.md)
> govern; where this page differs, the repository wins.

**What the tests are, where their expected values come from, and what each
kind of evidence proves.** Code review and green checks show that the
repository is consistent; only the methodology and the evidence it requires
show that a figure is right.

---

## ⚖️ Evidence classes

Every expected value carries exactly one reference class. **Only the first two
validate a rule.**

| Class | Meaning | Must name |
| --- | --- | --- |
| `published` | Printed in a registered source, such as a worked example of the regulation | A `SRC-` source and an exact locator |
| `independent` | Computed by an external implementation by another author, registered with an `IMPL-` ID | The `IMPL-` source, locator, derivation and the implementation with its version |
| `illustrative` | Shows the format or a behaviour; **not** a validated figure | A derivation saying why it exists and how it was obtained |

A value derived within the project, even from a registered text or by a script
under `tests/derivations/`, stays `illustrative`. Examples are never
benchmarks unless their source is registered and the value is printed there.

| Evidence | Proves | Does not prove |
| --- | --- | --- |
| **Repository integrity** | The files are consistent and well formed | That VBA compiles, or that any figure is right |
| Derivation script match | The script and the expected file agree | Anything beyond `illustrative` |
| Independent implementation match | The implementation and the expected file agree | The class of a value, which the rules above decide |
| Relation test | A property such as additivity or symmetry holds | Any figure |
| Volume benchmark | How long the calculation took on one host | Correctness; it is never certification evidence |
| Excel run with `Binding: VERIFIED` | The evidence is consistent with one commit, and its accuracy contracts hold | A calculation beyond its contracts and their reference values |

---

## 🧪 The VBA test harness

| Module | Holds |
| --- | --- |
| `TEST_Harness.bas` | Run lifecycle, assertions (`AssertEqualDouble`, `AssertNear`, `AssertEqualText`, `AssertTrue`, `AssertErrorValue`, `AssertRaised`), the log, results, recovery and certification |
| `TEST_Examples.bas` | The example suite: one case per kind of assertion, one case that reads the illustrative test cases, and the reference cleanup pattern; no calculation |
| `TEST_Relations.bas` | Illustrative relation tests on a stand-in total, each with a corruption check; not certified |

`EndRun` reports four outcomes separately, and `RESULT=PASS` needs all of
them: `operation=PASS`, `completeness=COMPLETE`, `cleanup=PASS` and
`recovery=NONE`. A skipped case makes a run `INCOMPLETE`, which is not a pass.

### Certification

`TEST_Examples.CertifyExamples "<folder>", "<fixtures>"` runs the example suite
in three modes and writes every log before it raises:

| Mode | Log | Must end |
| --- | --- | --- |
| `NORMAL` | `examples.log` | `RESULT=PASS`, `COMPLETE` |
| `INJECTED_FAILURE` | `injected.log` | `RESULT=FAIL`, one failure: the designated assertion |
| `SKIPPED_CASE` | `skipped.log` | `RESULT=FAIL`, `INCOMPLETE`, one failure: `harness.completeness` |

It then saves `results.json` from the normal run and writes
`certification.log`, ending `CERTIFICATION=PASS`. The two failure modes are the
self-test that a failed run is never silent.

A **project suite** follows the example suite's shape (a runner calling each
`Case<Name>` procedure by its bare name, literal case ids and assertion names,
and `EXPECTED_CASES` and `EXPECTED_ASSERTIONS` constants), is certified in its
normal run by its own entry point, and is listed under `suites` in the
evidence policy with its logs and, if it records results, its own results file.

<details>
<summary><b>Relation tests, end-to-end case runners and volume benchmarks</b></summary>

<br>

- **Relation test:** one case per relation, asserting `holds`, plus a
  corruption check asserting `detects-corruption` on a deliberately shifted
  output. Replace `IllustrativeTotal` with a call to your core procedure and the
  relations with those your calculation contract implies.
- **End-to-end case runner:** writes a case's inputs to the input areas,
  runs the public entry point, asserts each expected output and
  `inputs-restored`, and restores the sheets. The template ships none, because
  it needs the workbook contract's areas; the harness guide gives a skeleton.
- **Volume benchmark:** a `TEST_Benchmark…` module timing a large input built
  in memory. Never listed in the evidence policy; the check rejects one there.

</details>

---

## 🔢 Numerical test cases

| File | Holds |
| --- | --- |
| `tests/fixtures/<case-id>.json` | A JSON fixture: synthetic inputs as records, grouped by dataset |
| `tests/fixtures/<case-id>/` | A file-based case: `case.json` and one directory per variant, holding input files |
| `tests/expected/<case-id>.json` | Expected results, each with its provenance and tolerance |
| `tests/derivations/<name>.py` | Optional: computes expected values from the documented method |
| `tests/accuracy/contracts.json` | Optional: the accuracy contracts |
| `tests/independent/adapters.json` | Optional: adapters for independent implementations |

Use a JSON fixture to test a calculation, and a file-based case to test the
import of the files the data contract defines. Each fixture declares one
category: `nominal`, `boundary` or `invalid`; an `invalid` case is expected
to be rejected: at least one `_status` text output, and no numeric output for
what it rejects. Input keys end in a unit suffix
(`_amount`, `_rate`, `_weight`, `_factor`, `_years`, `_count`, `_date`, `_flag`,
`_code`, `_id`). The template's two illustrative cases,
`illustrative-format-example` and `illustrative-file-import-example`, show both
forms and hold no regulatory value.

An actual result `a` matches the expected `e` when

```text
|a − e| ≤ max(absolute, relative × |e|)
```

Both bounds are stated on every numeric output; there is no hidden default.

### Derivations and independent implementations

| Tool | Runs | Fails on |
| --- | --- | --- |
| `python tools/check_derivations.py` | Each script an output names, as `python -I tests/derivations/<name>.py <fixture>` | A failing script, output that is not JSON, a missing quantity or a mismatch |
| `python tools/check_independent.py` | Each adapter of `tests/independent/adapters.json` on every case | A mismatch, a missing output citing its source, or an adapter that fails; an adapter whose implementation is not installed is skipped with a note |

With no adapter, as in the template, the independent check passes and says
nothing was cross-checked. Both are test tools, never runtime dependencies.

## 🎯 Accuracy contracts

An accuracy contract states the worst error a calculation guarantees for one
regime, over **calibration** cases (which may set the threshold) and
**holdout** cases (which never do).

- **Frozen** only with at least `min_holdout_cases` holdout cases whose values
  are all `published` or `independent`. The template's `ACC-01` is a `draft` on
  an illustrative calculation.
- **Frozen is kept:** once a release tag holds it, it may only get stricter
  under the same decision.
- **Measured on the workbook:** with `--results <file>`,
  `python tools/check_accuracy.py` checks the results of an Excel run against
  the commit, the tolerances and the thresholds; `check_excel_run.py` does it
  for every results file of a run.

---

## 🧭 Traceability and completeness

Each rule is traced from its source paragraph to the calculation step, the VBA
procedure and the test cases, with a status:

| Status | Meaning |
| --- | --- |
| Validated | A `published` or `independent` case passes for the rule on an Excel run of the release candidate |
| Exercised | Cases run the rule, but none is a passed `published` or `independent` case |
| Not validated | Implemented, but no case tests it |
| Not implemented | No procedure implements it yet |

`tools/check_test_cases.py` checks the table against the register, the
contracts, `src/` and the cases; it cannot see an Excel run. The
**completeness policy**: a skipped test is not a pass, each implemented rule
needs a `boundary` case and each input domain an `invalid` case, and a release
lists every rule that is implemented but not validated.

## 🔗 Related

- [Methodology Guides](Methodology-Guides) · [Build and Excel Run](Build-and-Excel-Run) · [Releasing](Releasing)
- [Troubleshooting](Troubleshooting#-harness-runs) · [Home](Home)

## 📚 Sources

- [docs/methodology/TEST_HARNESS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_HARNESS.md)
- [docs/methodology/TEST_CASES.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/TEST_CASES.md)
- [docs/methodology/VALIDATION_PLAN.md](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/VALIDATION_PLAN.md)
- [CONTRIBUTING.md › Rules of evidence](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md#-rules-of-evidence)
- [tests/](https://github.com/danielep71/MyTemplate/tree/main/tests) and [.github/excel-evidence-policy.json](https://github.com/danielep71/MyTemplate/blob/main/.github/excel-evidence-policy.json)
