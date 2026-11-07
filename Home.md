<div align="center">

# 🧰 MyTemplate Wiki

**The starting point for regulatory risk calculation workbooks in Excel VBA**

[![Excel VBA](https://img.shields.io/badge/Excel_VBA-exported_source-217346?style=flat-square)](VBA-Development)
[![Platform](https://img.shields.io/badge/Platform-Windows_64--bit-0078D6?style=flat-square)](Build-and-Excel-Run#-host-policy)
[![Python](https://img.shields.io/badge/Tooling-Python_3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](Quality-Gates)
[![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](Quality-Gates)
[![Labels](https://img.shields.io/badge/Issue_labels-20-1D76DB?style=flat-square)](Issues-and-Pull-Requests#-labels)
[![License](https://img.shields.io/badge/License-MPL_2.0-2ea44f?style=flat-square)](https://github.com/danielep71/MyTemplate/blob/main/LICENSE)

</div>

> 📌 **Guide, not policy.** The versioned documents in the
> [repository](https://github.com/danielep71/MyTemplate) govern: the
> [README](https://github.com/danielep71/MyTemplate/blob/main/README.md),
> [INSTALLATION.md](https://github.com/danielep71/MyTemplate/blob/main/INSTALLATION.md),
> [RELEASING.md](https://github.com/danielep71/MyTemplate/blob/main/RELEASING.md),
> the [methodology](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/README.md)
> and the [governance guides](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/README.md).
> Where a wiki page differs from them, the repository wins.

I use this template to start repositories for regulatory risk calculation
workbooks, such as SA-CCR, SFT, FRTB, LCR and NSFR. A workbook built from it is
not stored as a macro-enabled file: it is built from exported VBA source and an
optional macro-free template, so every line of calculation code is reviewable
in a pull request, and every Excel run leaves evidence that a check binds to
one commit. The template holds **no calculation of its own**. It provides the
repository around one: the source layout and house style, the methodology
guides to fill in, the test harness and its evidence, the release process, and
the GitHub governance that keeps them honest.

**Release state.** It is recorded in one place, the
[*Current status*](https://github.com/danielep71/MyTemplate/blob/main/RELEASING.md#current-status)
of `RELEASING.md`, which **Repository integrity** checks against
`CHANGELOG.md`. This wiki shows no version.

---

## 🔄 From source to release

Each step leaves something a later step, or a reviewer, can check:

```mermaid
flowchart LR
    A["Exported VBA source<br/>and contracts"] -->|pull request| B["Repository integrity<br/>static checks and tests"]
    B --> C["Build the workbook<br/>from one commit"]
    C --> D["Excel run<br/>harness certification"]
    D --> E["Evidence checked<br/>against the commit"]
    E --> F["Release<br/>certified and attested"]
```

| Step | Tool or record | What it proves | Page |
| --- | --- | --- | --- |
| Change | Pull request with a final-head review | The reviewed commit is the one merged | [Issues and Pull Requests](Issues-and-Pull-Requests#-final-head-review) |
| Check | `python tools/check_repository.py` | Every **Repository integrity** check passes locally as in CI | [Quality Gates](Quality-Gates) |
| Build | `tools/devbuild/build_workbook.py` | The workbook comes from the source of one commit, byte for byte reproducible | [Build and Excel Run](Build-and-Excel-Run#-build-the-workbook) |
| Run | `tools/devbuild/excel_run.py` | The harness certification ran in Excel, with a host record | [Build and Excel Run](Build-and-Excel-Run#-record-an-excel-run) |
| Evidence | `python tools/check_excel_run.py` | The run's logs and results match the commit and the evidence policy | [Build and Excel Run](Build-and-Excel-Run#-check-the-evidence) |
| Release | `RELEASING.md`, `python tools/release.py` | The tag, the changelog, the certification and the published assets agree | [Releasing](Releasing) |

---

## 🧰 Using the template

Creating a repository from the template and running it day to day.

| Page | What it covers |
| --- | --- |
| 🚀 [Getting Started](Getting-Started) | Creating a repository from the template, the initializer, settings, labels, traffic, Codex; what to keep, adapt or remove |
| 🗂️ [Repository Layout](Repository-Layout) | Where each kind of file lives, the reserved paths, and which components may call which |
| ⚙️ [Repository Settings](Repository-Settings) | The settings baseline, the setup script's modes, the access it needs, its `DIFF` lines and its evidence records |
| 🏷️ [Issues and Pull Requests](Issues-and-Pull-Requests) | Labels, priorities, triage, dependencies, milestones, the pull request template and the final-head review |
| ✅ [Quality Gates](Quality-Gates) | Every workflow, the 36 **Repository integrity** checks, and running them locally |
| 📦 [Releasing](Releasing) | Preparation, certification, tag, publication, closeout and the changelog |
| 🔐 [Security and Supply Chain](Security-and-Supply-Chain) | The security policy, the runtime risk surface, secrets, CodeQL, Scorecard, Dependabot, pinned actions, distribution review |

## 🧩 Building a workbook

What a project adds to the template, and how its evidence is produced.

| Page | What it covers |
| --- | --- |
| 🧾 [VBA Development](VBA-Development) | The house style, the static checks, the formatter and the public API inventory |
| 🏗️ [Build and Excel Run](Build-and-Excel-Run) | Building from one commit, recording an Excel run, checking its evidence, the LibreOffice smoke test, host behaviour |
| 🧪 [Testing and Evidence](Testing-and-Evidence) | The VBA harness and its certification, numerical test cases, derivations, accuracy contracts, independent implementations, traceability |
| 📐 [Methodology Guides](Methodology-Guides) | What each methodology guide holds and how to fill it in |
| 🩺 [Troubleshooting](Troubleshooting) | Common failures and the document that has the fix |

---

## 🧭 Where to start

| You want to… | Start here |
| --- | --- |
| Create a new workbook repository | [Getting Started](Getting-Started), then [Repository Settings](Repository-Settings) |
| Understand what goes where | [Repository Layout](Repository-Layout) |
| Write or review VBA | [VBA Development](VBA-Development) |
| Define what the workbook must calculate | [Methodology Guides](Methodology-Guides), then [Testing and Evidence](Testing-and-Evidence) |
| Produce Excel evidence for a commit | [Build and Excel Run](Build-and-Excel-Run) |
| Open an issue or a pull request | [Issues and Pull Requests](Issues-and-Pull-Requests) |
| Find out why a check failed | [Quality Gates](Quality-Gates), then [Troubleshooting](Troubleshooting) |
| Prepare a version | [Releasing](Releasing) |
| Report a vulnerability | [Security and Supply Chain](Security-and-Supply-Chain#-reporting-a-vulnerability), never in an issue |

> ⚠️ **Data and macros.** Use synthetic data only: never commit or attach real
> trades, positions, counterparty data, or any client or employer material.
> VBA runs with your Office permissions: review the source and follow your
> organization's macro policy.

---

## 🔗 Repository

| Document | Purpose |
| --- | --- |
| [README](https://github.com/danielep71/MyTemplate/blob/main/README.md) | What the template is, what you get, quick start, lifecycle, quality gates |
| [INSTALLATION.md](https://github.com/danielep71/MyTemplate/blob/main/INSTALLATION.md) | Moving source between the repository and Excel, building, recording an Excel run, upgrades, troubleshooting, removal |
| [Methodology](https://github.com/danielep71/MyTemplate/blob/main/docs/methodology/README.md) | Sources, data contract, calculation and workbook contracts, test cases, harness, validation plan |
| [Repository governance](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/README.md) | Settings, issue labels, pull requests, traffic, distribution |
| [Repository setup](https://github.com/danielep71/MyTemplate/blob/main/docs/setup/REPOSITORY_SETUP.md) | Setting up a new repository and what to keep, adapt or remove |
| [RELEASING.md](https://github.com/danielep71/MyTemplate/blob/main/RELEASING.md) | How a version is prepared, certified and published, and the current status |
| [CONTRIBUTING.md](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md) | Workflow, checks, rules of evidence and pull requests |
| [SECURITY.md](https://github.com/danielep71/MyTemplate/blob/main/SECURITY.md) | Private vulnerability reporting, runtime risk surface and data handling |
| [CHANGELOG.md](https://github.com/danielep71/MyTemplate/blob/main/CHANGELOG.md) | Change history |

## 📚 Sources

- [README.md](https://github.com/danielep71/MyTemplate/blob/main/README.md)
- [RELEASING.md](https://github.com/danielep71/MyTemplate/blob/main/RELEASING.md)
- [docs/repo_governance/README.md](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/README.md)
