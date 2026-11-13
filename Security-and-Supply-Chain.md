# 🔐 Security and Supply Chain

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Reporting](https://img.shields.io/badge/Reporting-private-8B0000?style=flat-square)
![Actions](https://img.shields.io/badge/Actions-SHA--pinned-24292F?style=flat-square)
![Data](https://img.shields.io/badge/Data-synthetic_only-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** [SECURITY.md](https://github.com/danielep71/K-TEMPLATE/blob/main/SECURITY.md)
> and the [distribution review](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/DISTRIBUTION.md)
> govern; where this page differs, the repository wins.

**How to report a vulnerability, what the code may do when it runs, and how
the repository protects its supply chain.**

---

## 📨 Reporting a vulnerability

Do **not** disclose a suspected vulnerability in an issue, pull request,
commit message, sample file or screenshot.

1. Report it privately through **Security → Report a vulnerability** on the
   repository's GitHub page.
2. If there is no such button, for example because the repository is private,
   open an issue with the **🔒 Private security contact** form. It asks only
   how to reach you; I reply with a private channel. Never put vulnerability
   details in the issue.

Include the full commit SHA and the affected file, procedure or workflow; the
Excel/Office build, bitness and Windows version where relevant; the impact and
minimal reproduction steps, with synthetic data only; and any workaround you
tested.

| Target (best effort) | Within |
| --- | --- |
| Acknowledgement | 5 business days |
| Initial assessment | 10 business days of receiving enough evidence |
| Updates while investigated | At least every 14 days |

I maintain the repository alone, so these are not a contractual commitment.
**In scope:** the VBA source, workbook templates, tests and tooling, and the
GitHub Actions workflows and their configuration. **Out of scope:** Excel,
Office, Windows, GitHub, Python or Node.js themselves; organization-controlled
macro and deployment policy; modified copies; and ordinary defects without
concrete security impact, such as an incorrect figure, which are issues.
SECURITY.md also states a safe harbor for good-faith research within that
scope.

---

## ⚙️ Runtime risk surface

A workbook's macros run with the rights of the person who opens it.
SECURITY.md states what each component may read and write, so you can tell
intended behaviour from a vulnerability:

| Component | In short |
| --- | --- |
| Test harness and example suite, development workbook only | Reads the fixtures folder and Excel's settings; writes its logs, `results.json` and the certification log in the evidence folder it is given; deletes no file |
| `tools/devbuild/excel_run.py` | Reads the checkout, the Windows version, the Trust access setting and Excel's `AutomationSecurity`, read only; builds under `test-results/build/`, empties an evidence folder only under `test-results/`, opens the workbook read-only and closes it without saving |
| `tools/devbuild/lo_smoke.py`, optional | Works in a new temporary folder with its own LibreOffice profile, runs the example certification there, and deletes the folder when it ends |
| Production workbook (`src/`) | To be stated for each entry point by the project, including any process, external object, native library or network access |

- **Excel settings.** The procedures need their workbook's macros enabled, by
  your organization's policy or by **Enable Content**, and nothing else: no
  lower macro-security level and no *Trust access to the VBA project object
  model*. `tools/devbuild/excel_run.py` changes no macro setting: where Excel
  opens the workbook with macros disabled, it waits for **Enable Content**. Do
  not change a macro setting to run them.
- **Host-independent code.** `src/core/` and `src/classes/` may not use the
  Excel object model, files, the registry, processes, the network, external
  object models, native `Declare`, dynamic calls, or `CreateObject` and
  `GetObject` other than `CreateObject("Scripting.Dictionary")`;
  `tools/check_vba_dependencies.py` enforces this by name.

## 🔑 Data and secrets

- Use synthetic data only, everywhere. A workbook holds more than its visible
  cells: hidden sheets, names, comments and their authors, links, properties,
  pivot caches and the VBA project. Inspect one before you share it.
- **Repository integrity** fails on a tracked file named like a secret or key,
  in any directory and letter case: `.env` and `.env.*` (except
  `.env.example`), `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.pvk`, `*.jks`,
  `*.keystore`, `id_rsa*` and `id_ed25519*` (except `.pub`), and `*.kdbx`. It
  looks at names only; neither it nor secret scanning proves a file holds no
  secret.
- A leaked secret is revoked or rotated **first**, then reported: deleting it
  does not undo its exposure.

---

## 🧷 Pinned actions and permissions

- Every `uses:` reference is immutable: a full commit SHA for an action or
  reusable workflow, an `@sha256:` digest for a Docker image, each with its
  version as a comment on the same line. `tests/test_workflow_controls.py`
  fails on any other form.
- The Actions setting *Require actions to be pinned to a full-length commit
  SHA* is part of the [settings baseline](Repository-Settings#actions-settings-set-by-hand),
  with read-only default workflow permissions.
- Each job declares the write permissions it needs. The workflow control tests
  fail if a job outside their `WRITE_PERMISSIONS` list gains a write
  permission, or a listed job gains one the list does not give it.
- The Python quality tools and the configuration parser are installed with
  `--require-hashes`; actionlint is downloaded and checked against its
  SHA-256.

## 🛡️ Scanning and updates

| Control | What it does |
| --- | --- |
| **CodeQL** | Scans the Python, JavaScript and workflow code with the security-extended queries on pushes and pull requests to `main` and `release/**`, and weekly. Pull requests are analyzed without write permission. Leave GitHub's default setup off; a private repository needs GitHub Code Security and the variable `CODE_SCANNING` set to `enabled` |
| **OpenSSF Scorecard** | Scores the default branch's supply-chain posture weekly and on each push to it, publishing to the Scorecard service and to code scanning; skipped on a private repository; not a required check |
| **Dependabot version updates** | Weekly grouped pull requests for the SHA-pinned Actions, the hash-locked configuration parser and the hash-locked quality tools, labelled `ci` and `P3` and assigned to me; each waits 14 days after its release (`cooldown`); nothing merges automatically |
| **Dependabot alerts and security updates** | Enabled by the settings baseline; a security update does not wait and opens against the default branch whatever `target-branch` says |
| **Secret scanning and push protection** | Enabled on a public repository by the settings baseline |
| **Private vulnerability reporting** | Enabled on a public repository by the settings baseline |

Before merging an update, read the release notes between the two versions;
for an action, check that the new SHA belongs to the tag in its comment. Record
the review as [bot pull requests](Issues-and-Pull-Requests#-final-head-review)
require. actionlint is outside Dependabot: update its version and archive
SHA-256 together in `.github/workflows/repository-integrity.yml`.

---

## 📦 Distribution review

Before anything leaves the people who already have access, I record this
review in an issue, labelled `release` and `security`, and close it. Do not
distribute while it is open.

**Distribution** is making the repository public (or internal in a larger
organization), sharing a clone, archive, exported module or workbook,
publishing or attaching to a GitHub Release, or granting new access to a
private repository. Making a repository public publishes its **whole
history**, issues, pull requests, run logs and artifacts included.

| Item | What you check |
| --- | --- |
| License | `LICENSE` is still the intended license |
| Provenance | Every file is original or carries a compatible license and its notice; regulatory source copies may be redistributed |
| Third-party claims | No employer, client or vendor has a claim |
| History scan | Every reachable blob of every branch and tag, for credentials, people, organizations and real data |
| Workbooks | Every workbook ever committed, inspected part by part |
| Issues and pull requests | Text, comments, edit history and attachments |
| Actions | No run log or artifact holds sensitive output |

The review issue becomes public with the repository: record the commit range,
the pattern categories and each finding redacted to its commit, path and
category, never the literal patterns.

<details>
<summary><b>Handling a finding</b></summary>

<br>

- **A credential:** revoke or rotate it first.
- **A file or text in the history:** remove it from every commit, for example
  with `git filter-repo`, and force-push the affected branches and tags, which
  needs the rulesets relaxed temporarily; restore them and run the settings
  check afterwards. Existing clones keep the old history.
- **Issue or pull request text:** edit it, then delete the earlier revisions
  from the edit history; ask GitHub Support to remove an attachment.
- **A workflow run log or artifact:** delete the run.

Then run the review again from the start.

</details>

## 🔗 Related

- [Repository Settings](Repository-Settings) · [Quality Gates](Quality-Gates) · [Releasing](Releasing)
- [Build and Excel Run](Build-and-Excel-Run) · [Home](Home)

## 📚 Sources

- [SECURITY.md](https://github.com/danielep71/K-TEMPLATE/blob/main/SECURITY.md)
- [docs/repo_governance/DISTRIBUTION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/DISTRIBUTION.md)
- [docs/repo_governance/SETTINGS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/SETTINGS.md)
- [docs/repo_governance/PULL_REQUESTS.md › Dependency updates](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/PULL_REQUESTS.md#-dependency-updates)
- [docs/setup/REPOSITORY_SETUP.md › Maintain the baseline](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#-maintain-the-baseline)
- [.github/workflows/codeql.yml](https://github.com/danielep71/K-TEMPLATE/blob/main/.github/workflows/codeql.yml), [scorecard.yml](https://github.com/danielep71/K-TEMPLATE/blob/main/.github/workflows/scorecard.yml), [.github/dependabot.yml](https://github.com/danielep71/K-TEMPLATE/blob/main/.github/dependabot.yml)
