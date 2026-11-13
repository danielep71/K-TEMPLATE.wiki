# 📐 Methodology Guides

<p align="center">

![Section](https://img.shields.io/badge/Section-Building_a_workbook-217346?style=flat-square)
![Guides](https://img.shields.io/badge/Guides-7-0969da?style=flat-square)
![Entries](https://img.shields.io/badge/Entries-illustrative_until_replaced-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [methodology index](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/README.md)
> and its guides govern; where this page differs, the repository wins.

**What each methodology guide holds and how to fill it in.** These guides
state, before and while the workbook is built, what each calculation relies
on, accepts and produces, and how it is validated. In the template they hold
the method and *Illustrative* entries; a project replaces those entries with
its own.

---

## 🗺️ The seven guides

| # | Guide | States |
| ---: | --- | --- |
| 1 | 📚 [Sources](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/SOURCES.md) | Every regulatory and technical source a rule relies on, the version used, and whether it was verified |
| 2 | 🧾 [Data contract](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/DATA_CONTRACT.md) | The input datasets, their layout, units and validation, and how an import is traced |
| 3 | 🧮 [Calculation contracts](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/CALCULATION_CONTRACTS.md) | For each calculation: inputs, rules with their sources, outputs, limits and failure behaviour |
| 4 | ✅ [Validation plan](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/VALIDATION_PLAN.md) | Who checks what, reference values, traceability, the evidence record and host behaviour |
| 5 | 🧪 [Numerical test cases](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_CASES.md) | The format of synthetic inputs and expected results, with provenance and tolerances |
| 6 | 📊 [Workbook contract](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/WORKBOOK_CONTRACT.md) | Sheets, code names, defined names and areas, what each operation writes, how a failure marks earlier results |
| 7 | 🧪 [VBA test harness](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_HARNESS.md) | The harness, its outcomes, log and certification formats, and the evidence an Excel run leaves |

Read the first five in that order: a rule cites a source, consumes the data
contract's fields, and is validated as the plan describes, with test cases in
the format of the fifth. The workbook contract then places inputs and results
in the workbook, and the harness guide says how the VBA suites run in Excel.

```mermaid
flowchart LR
    S["SRC- source<br/>and locator"] --> R["CALC-NN.step<br/>rule"]
    D["DS- dataset<br/>fields"] --> R
    R --> P["VBA procedure<br/>under src/"]
    R --> T["Test cases<br/>with reference class"]
    P --> V["Traceability<br/>status"]
    T --> V
```

---

## ✏️ Filling them in

- Replace each *Illustrative* entry with the project's own and **keep the
  columns**. Tables that define a format or a status have no illustrative
  entry.
- Record each decision, with the issue where it was taken, in the *Decisions*
  table of the guide it concerns: Sources, the data contract, the calculation
  contracts and the workbook contract have one. While it holds only its
  illustrative row, nothing has been decided there.
- The validation plan has **Open decisions** (questions still open, removed
  once the plan states the choice) and **Host behaviour** (kept, and extended
  with what the project's code relies on).
- Remove the illustrative test cases and their scripts when you replace the
  illustrative entries they use ([Testing and Evidence](Testing-and-Evidence)).

### Support matrix

The methodology index lists the workbook's scope feature by feature:

| Status | Meaning |
| --- | --- |
| Supported | In scope: the workbook calculates it as the named calculation contract states, once its rules are implemented. *Supported* does not say that they are |
| Not supported | Out of scope: reported as unsupported scope, never calculated silently |
| Entered by the user | Not calculated: the user enters the value, which a contract defines and validates |

---

## 🗃️ Source register

A register with one row per source: `SRC-` ID (never reused), title, issuer,
version or date, locator, local copy and its SHA-256, status (`unverified`,
`verified` or `superseded by SRC-NN`), who verified it and when. An
independent implementation is registered with an `IMPL-` ID. Byte-preserved
copies go under `docs/methodology/sources/` as `<ID>_<short-title>.<extension>`,
only if their terms allow redistribution. To verify an entry, open the source
from the issuer's own publication, confirm the version, recompute the copy's
SHA-256, check each cited locator, then set the status with your name and the
date.

## 🧾 Data contract

The datasets and fields are edited in
[`data-contract.json`](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/data-contract.json),
never in the generated tables; run `python tools/render_docs.py --write`
afterwards. Field types are `text`, `integer`, `decimal`, `date`, `boolean` or
`currency`. A dataset's identifier field is its required `text` field ending
in `_id`. The reference validator checks real input files:

```sh
python tools/check_data_contract.py --dataset DS-NN FILE
```

Its findings carry stable codes, from `DC-ENCODING` to `DC-CURRENCY`. The
contract also states the validation rules (`DV-` IDs), point-in-time data,
expected volume and the lineage each import records.

## 🧮 Calculation contracts

*Common rules* state once the units and signs, dates, precision and rounding,
currency conversion, failure and tolerances. Each `CALC-NN` contract then
gives its purpose, inputs (by dataset and field), numbered rule steps with
their source, outputs with their lower snake case quantity names, limits and
non-goals, failure behaviour with each `_status` text, and validation. A test
case's `rule` names a step as `CALC-NN.<step>`.

## ✅ Validation plan

Implementing, checking and accepting a calculation are separate, recorded
steps. The plan holds the validation matrix, the
[traceability table](Testing-and-Evidence#-traceability-and-completeness),
the evidence record of each Excel check, what an accuracy contract proves, and
the [host behaviour register](Build-and-Excel-Run#-host-behaviour-register).

## 📊 Workbook contract

Its principles: built from source and never committed, no calculation formulas
on sheets, adapters own the sheets and address them by code name and defined
name, and no partial results. It lists the sheets (with roles `Reference`,
`Input`, `Parameter`, `Output`, `Diagnostics`, `Test`), the defined names
including the build stamp, the areas, the operations, the `CURRENT`, `STALE`
and `FAILED` statuses, what the build writes, and the protection matrix that
`tools/check_workbook_protection.py` compares with `src/workbook/Template.xlsx`.
`tools/devbuild/workbook.json` must match its tables.

## 🧪 Test cases and harness

These two guides define formats and tools, so they have no *Decisions* table.
[Numerical test cases](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_CASES.md)
fixes the fixture and expected-result formats, the reference classes,
tolerances, accuracy contracts and the completeness policy; the
[VBA test harness](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_HARNESS.md)
defines the modules, outcomes, logs, certification and evidence policy. Fill
them in by adding cases, contracts and project suites, as
[Testing and Evidence](Testing-and-Evidence) summarizes.

## 🔗 Related

- [Testing and Evidence](Testing-and-Evidence) · [Build and Excel Run](Build-and-Excel-Run) · [Repository Layout](Repository-Layout)
- [VBA Development](VBA-Development) · [Home](Home)

## 📚 Sources

- [docs/methodology/README.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/README.md)
- [docs/methodology/SOURCES.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/SOURCES.md)
- [docs/methodology/DATA_CONTRACT.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/DATA_CONTRACT.md)
- [docs/methodology/CALCULATION_CONTRACTS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/CALCULATION_CONTRACTS.md)
- [docs/methodology/VALIDATION_PLAN.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/VALIDATION_PLAN.md)
- [docs/methodology/WORKBOOK_CONTRACT.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/WORKBOOK_CONTRACT.md)
- [docs/setup/REPOSITORY_SETUP.md › Recommended handover](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#recommended-handover)
