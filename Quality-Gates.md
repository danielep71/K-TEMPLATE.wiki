# ✅ Quality Gates

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Required](https://img.shields.io/badge/Required_check-Repository_integrity-2ea44f?style=flat-square)
![Checks](https://img.shields.io/badge/Integrity_checks-36-0969da?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11_floor_%C2%B7_3.13_in_CI-3776AB?style=flat-square&logo=python&logoColor=white)

</p>

> 📌 **Guide, not policy.** [CONTRIBUTING.md › Local checks](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md#-local-checks)
> and the workflows under [.github/workflows/](https://github.com/danielep71/MyTemplate/tree/main/.github/workflows)
> govern; where this page differs, the repository wins.

**What runs automatically, when, and how to run the same checks yourself.**
Green checks show that the repository is consistent. They compile no VBA, run
no Excel and certify no figure: that is the job of an
[Excel run](Build-and-Excel-Run) and the [evidence](Testing-and-Evidence) it
leaves.

---

## ⚡ Workflows

| Workflow | When it runs | What it does |
| --- | --- | --- |
| **Repository integrity** | Every push and pull request, and by hand | Runs every repository check with `tools/check_repository.py`; **the required check** of both PR rulesets |
| **Minimum Python (3.11)** | In the same workflow | Runs the unit tests on Python 3.11, the documented floor; not a required check |
| **CodeQL** | Pushes and pull requests to `main` and `release/**`, weekly, by hand | Code scanning of the Python, JavaScript and workflow code with the security-extended queries |
| **OpenSSF Scorecard** | Pushes to the default branch, branch protection rule changes, weekly, by hand | Scores the default branch's supply-chain posture; skipped on a private repository |
| **Link check** | Weekly, by hand | Requests every external link of the Markdown files, over HTTPS only |
| **Sync issue labels** | Pull requests and pushes that change the label files, by hand | Validates on pull requests; reconciles the live labels only on the default branch |
| **Detect issue-label drift** | Daily, by hand; pull requests that change the label files | Compares the live labels with `.github/labels.json`, changing nothing, and fails if the reconciler's plan on the same snapshot differs from its report; pull requests use offline fixtures |
| **Issue triage** | Issue and milestone events, by hand | Audits every open issue ([triage rules](Issues-and-Pull-Requests#-triage-rules)); read-only |
| **Keep milestones issue-only** | Pull-request events, a daily scan, by hand | Removes any milestone set on a pull request, and lists each removal |
| **Release** | A pushed `vX.Y.Z` tag; by hand as a rehearsal | Verifies the tag, builds a reproducible source bundle, attests it where allowed and drafts the release ([Releasing](Releasing#-the-release-workflow)) |
| **Traffic history** | Daily, by hand; only once `TRAFFIC_HISTORY` is `enabled` | Collects clones and visitors on the `traffic-history` branch; analytics, not CI |

CodeQL, Scorecard and Link check are not required by the rulesets, so they
never block a merge. Every workflow pins its actions to full commit SHAs and
declares its permissions ([Security and Supply Chain](Security-and-Supply-Chain#-pinned-actions-and-permissions)).

---

## 🧪 Repository integrity

One command runs every check, the same way locally and in CI:

```sh
python tools/check_repository.py
```

It writes, under `test-results/integrity/` (ignored by Git), one log per
check, `report.json` with the commit, whether the tree is dirty, the SHA-256 of
every tracked file and each check's status, and `summary.md`. CI keeps them as
a 30-day artifact.

| Option | Effect |
| --- | --- |
| `--strict` | Fails a check whose tool or GitHub context is missing, instead of skipping it; CI passes it |
| `--ci` | Adds a last check, `clean-working-tree`, which fails when a file is changed, deleted, or added and not ignored; CI passes it |
| `--repository`, `--default-branch` | Default to the `origin` remote and its HEAD branch |
| `--template true\|false` | Whether this repository is the template |
| `--summary FILE` | Also appends the summary to a file, such as the job summary |

<details>
<summary><b>The 36 checks, in the order they run</b></summary>

<br>

| Check | Runs |
| --- | --- |
| `tests` | `python -m unittest discover -s tests -v` |
| `ruff` | `python -m ruff check --no-cache tools tests` |
| `mypy` | `python -m mypy --no-incremental` |
| `actionlint` | `actionlint -no-color` |
| `labels-sync-self-test` | `node .github/scripts/labels-sync.mjs --self-test` |
| `labels-catalogue` | `node .github/scripts/labels-sync.mjs --mode validate` |
| `labels-drift-self-test` | `node .github/scripts/labels-drift.mjs --self-test` |
| `issue-configuration` | `python tools/check_issues.py --check-config` |
| `template-only-content` | Built in: A generated repository has deleted the template-only section of AGENTS.md. |
| `issue-contact-links` | Built in: The issue forms' contact links point to this repository. |
| `readme-traffic-badges` | Built in: The README's traffic badges read this repository's traffic. |
| `binaries` | `python tools/check_binaries.py` |
| `secret-files` | Built in: No tracked file is named as a secret or private key file. |
| `vba-format` | `python tools/format_vba.py --check` |
| `vba-source` | `python tools/check_vba_source.py` |
| `vba-conditionals` | `python tools/check_vba_conditionals.py` |
| `vba-jumps` | `python tools/check_vba_jumps.py` |
| `vba-public-api` | `python tools/check_vba_public_api.py` |
| `vba-dependencies` | `python tools/check_vba_dependencies.py` |
| `vba-identifiers` | `python tools/check_vba_identifiers.py` |
| `vba-calls` | `python tools/check_vba_calls.py` (advisory: findings warn, never fail the run) |
| `data-contract` | `python tools/check_data_contract.py` |
| `test-cases` | `python tools/check_test_cases.py` |
| `derivations` | `python tools/check_derivations.py` |
| `independent-implementations` | `python tools/check_independent.py` |
| `accuracy` | `python tools/check_accuracy.py` |
| `workbook-protection` | `python tools/check_workbook_protection.py` |
| `changelog` | `python tools/check_changelog.py` |
| `generated-docs` | `python tools/render_docs.py --check` |
| `markdown-links` | `python tools/check_links.py` |
| `documented-commands` | `python tools/check_doc_commands.py` |
| `dependabot-target-branches` | Built in: Every Dependabot target-branch exists. |
| `codeql-default-branch` | Built in: codeql.yml lists the default branch, which branch filters cannot name. |
| `required-documents` | Built in: The documents the repository requires exist and are not empty. |
| `whitespace-committed` | `git diff --check 4b825dc642cb6eb9a060e54bf8d69288fbee4904 HEAD` |
| `whitespace-local` | `git diff --check HEAD` |

The table is generated from the code by `python tools/render_docs.py --write`;
**Repository integrity** fails while it differs from a fresh render. `vba-calls`
is advisory: its findings warn and never fail the run.

</details>

The checks fall into a few families:

| Family | Checks |
| --- | --- |
| Python quality | `tests`, `ruff`, `mypy` (strict) |
| Workflows | `actionlint`, `dependabot-target-branches`, `codeql-default-branch` |
| Issues and labels | `labels-sync-self-test`, `labels-catalogue`, `labels-drift-self-test`, `issue-configuration` |
| Template cleanup | `template-only-content`, `issue-contact-links`, `readme-traffic-badges` ([Getting Started](Getting-Started#-adapt-the-files)) |
| Files | `binaries`, `secret-files`, `required-documents`, `whitespace-committed`, `whitespace-local` |
| VBA | `vba-format` and the seven static checks ([VBA Development](VBA-Development#-static-checks)) |
| Methodology and evidence | `data-contract`, `test-cases`, `derivations`, `independent-implementations`, `accuracy`, `workbook-protection` ([Testing and Evidence](Testing-and-Evidence)) |
| Documentation | `changelog`, `generated-docs`, `markdown-links`, `documented-commands` |

---

## 💻 Running the checks locally

The tests need Node.js for the label scripts. The tests that read YAML and the
`codeql-default-branch` check need the pinned configuration parser; without it
they are skipped locally. Ruff and mypy are hash-locked for CPython 3.13 on
Linux x86_64:

```sh
python -m pip install --require-hashes -r .github/requirements.txt
python -m pip install --only-binary=:all: --require-hashes -r tools/requirements-quality-ci.txt
python tools/check_repository.py
```

For actionlint, download the release that `ACTIONLINT_VERSION` names in
`.github/workflows/repository-integrity.yml` and put it on your `PATH`; on
Linux x86_64, first check the archive against `ACTIONLINT_LINUX_AMD64_SHA256`
there, as CI does.

To run a single check, use its own command:

```sh
python -m unittest discover -s tests
python tools/format_vba.py --check
python tools/check_links.py --external
```

The last one also requests the external links, as the weekly **Link check**
does. A 403, 429 or 5xx answer, or no answer, is a warning. To keep such a link
while you review it again, list it with a reason and an expiry date in
`.github/link-exceptions.json`, which the template does not ship; after the
date, the weekly check fails for it.

### Generated blocks

Some tables, such as the list above and the example suite's expected results,
sit between `BEGIN generated` and `END generated` markers. Regenerate them with
`python tools/render_docs.py --write`, and edit the renderer, never the block.

## 🔒 Toolchain

The workflows set exact versions: Python 3.13.18, Python 3.11.18 for the
minimum-version job, and Node.js 24.22.2. Dependabot does not update them:
change them together, in every workflow, in one pull request. The workflow
control tests reject floating and mixed versions.

## 🔗 Related

- [Issues and Pull Requests](Issues-and-Pull-Requests) · [Security and Supply Chain](Security-and-Supply-Chain) · [VBA Development](VBA-Development)
- [Troubleshooting](Troubleshooting#-repository-integrity) · [Home](Home)

## 📚 Sources

- [CONTRIBUTING.md › Local checks](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md#-local-checks)
- [README.md › Quality gates](https://github.com/danielep71/MyTemplate/blob/main/README.md#-quality-gates)
- [.github/workflows/](https://github.com/danielep71/MyTemplate/tree/main/.github/workflows)
- [docs/setup/REPOSITORY_SETUP.md › Maintain the baseline](https://github.com/danielep71/MyTemplate/blob/main/docs/setup/REPOSITORY_SETUP.md#-maintain-the-baseline)
- [`tools/check_repository.py`](https://github.com/danielep71/MyTemplate/blob/main/tools/check_repository.py) docstring and `--help`
