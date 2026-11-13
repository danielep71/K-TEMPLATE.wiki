# 🩺 Troubleshooting

<p align="center">

![Section](https://img.shields.io/badge/Section-Building_a_workbook-217346?style=flat-square)
![Scope](https://img.shields.io/badge/Scope-documented_fixes_only-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** Each row points to the repository document that
> holds the fix; where this page differs, the repository wins.

**Common failures and where their fix is documented.** If Excel's state is
uncertain, save your data separately, close Excel, and reproduce the problem
in a fresh session with synthetic data before changing code.

---

## 🧪 Repository integrity

Read the failing check's log under `test-results/integrity/`, or the job
summary in CI ([Quality Gates](Quality-Gates)).

| Symptom | Fix | Documented in |
| --- | --- | --- |
| `template-only-content`, `issue-contact-links` or `readme-traffic-badges` fails in a new repository | Run the initializer, or make its edits by hand | [Getting Started](Getting-Started#-adapt-the-files) |
| `changelog` fails right after **Use this template** | Replace the changelog's link references, keep the "No version has been released" sentence, delete `VERSION` if present, reset *Current status* | [REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#recommended-handover) |
| `changelog` fails on a placeholder such as `TBD`, a "Release Candidate" mention or an unchecked task-list item in `README.md` | Remove it | [RELEASING.md step 1](https://github.com/danielep71/K-TEMPLATE/blob/main/RELEASING.md#1-finalize-the-changelog-and-version) |
| `dependabot-target-branches` fails | Point `target-branch` at an existing release branch, or remove it | [PULL_REQUESTS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/PULL_REQUESTS.md#-release-branches) |
| `codeql-default-branch` fails | The default branch is not `main`: rename it in the `push` and `pull_request` lists of `codeql.yml` | [REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#recommended-handover) |
| The assignee in the issue forms and Dependabot disagree | Use the same account in all five files | [ISSUE_LABELS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/ISSUE_LABELS.md#-new-repository) |
| `generated-docs` fails | Run `python tools/render_docs.py --write`; edit the renderer, never the block | [CONTRIBUTING.md](https://github.com/danielep71/K-TEMPLATE/blob/main/CONTRIBUTING.md#-local-checks) |
| `vba-format` fails | Run `python tools/format_vba.py --write`, then re-import the rewritten module into the VBE | [VBA Development](VBA-Development#-source-representation-and-the-formatter) |
| `binaries` fails on a new image or file | Review it and add its path, SHA-256 and reason to `.github/binary-allowlist.json` | [Repository Layout](Repository-Layout#-rules-of-the-layout) |
| `secret-files` fails | Remove the file; if it held a real secret, revoke or rotate it first | [Security and Supply Chain](Security-and-Supply-Chain#-data-and-secrets) |
| `markdown-links` fails | Fix the relative link or anchor, or use HTTPS | [REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#-maintain-the-baseline) |
| `documented-commands` fails | A guide cites a removed tool or a renamed option: update the guide | [REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#recommended-handover) |
| `tests` fails after removing the illustrative cases | `CaseIllustrativeResults` still reads a fixture that is gone: point it at the new cases, or replace it and update the counts | [REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#recommended-handover) |
| A check is reported as skipped locally | Its tool or GitHub context is missing; install it. `--strict` fails it, as CI does | [CONTRIBUTING.md](https://github.com/danielep71/K-TEMPLATE/blob/main/CONTRIBUTING.md#-local-checks) |
| `clean-working-tree` fails with `--ci` | A file was changed, deleted, or added and not ignored | [CONTRIBUTING.md](https://github.com/danielep71/K-TEMPLATE/blob/main/CONTRIBUTING.md#-local-checks) |

---

## 🔧 Settings, labels and traffic

| Symptom | Fix | Documented in |
| --- | --- | --- |
| The setup script exits **1** | Drift, an unknown value included: preview, then reapply or grant the access the unknown value needs | [Repository Settings](Repository-Settings#-exit-codes) |
| It exits **2** after an apply that names an Actions setting | Set it in **Settings → Actions → General**, then rerun `--check` | [Repository Settings](Repository-Settings#actions-settings-set-by-hand) |
| Apply refuses before any write | A plan digest that is not the approved one (preview again), an existing journal path, no administrator access, an archived or disabled repository, a different visibility, or an unknown managed value | [REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#%EF%B8%8F-launch-sequence) |
| Dependabot security updates show `on (paused)` | GitHub pauses them when Dependabot pull requests go unanswered. Paused updates are drift, and an apply that does not resume them fails its read-back | [Repository Settings](Repository-Settings#reading-the-diff-lines) |
| **Sync issue labels** stops before deleting a label | The label is still used: remove it from its issues and pull requests, or add it to the catalogue, then rerun | [ISSUE_LABELS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/ISSUE_LABELS.md) |
| **Issue triage** reports `target-date` or `milestone-due` | Add a valid target end date earlier than the milestone's due date; give the milestone a due date | [Issues and Pull Requests](Issues-and-Pull-Requests#-triage-rules) |
| **Link check** warns on a 403, 429 or 5xx | The site may only be busy; list the link with a reason and an expiry date in `.github/link-exceptions.json` while you review it | [Quality Gates](Quality-Gates#-running-the-checks-locally) |
| **Traffic history** fails at *Check the traffic App configuration* | The client ID or private key is missing, or the run is not in the `analytics` environment | [TRAFFIC.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/TRAFFIC.md#-failure-diagnosis-and-recovery) |
| The traffic alert reports `No open milestone due after today` | Open the next milestone with a later due date, or move the current one's, then rerun | [TRAFFIC.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/TRAFFIC.md#-failure-diagnosis-and-recovery) |

---

## 🔨 Build and Excel run

| Symptom | Fix | Documented in |
| --- | --- | --- |
| A compile error or a missing procedure | Every component comes from one revision and was imported; the references match the host policy | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting) |
| *Ambiguous name detected* | An obsolete or duplicate component remains: start again from a fresh workbook | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting) |
| A reference marked *MISSING* | The workbook was built on another host: remove it, or record a decision for it | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting) |
| A form without its controls | Its `.frm` was imported without the matching `.frx` beside it | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting) |
| Source with LF line endings, or one long line | It came from a raw download or an archive: import from a Git checkout | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting) |
| A document module duplicated as a class | Its `.cls` was imported instead of pasted into the existing component | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting) |
| The build stops on a form, or on a module too dense for the VBA compression format | Import that component by hand | [Build and Excel Run](Build-and-Excel-Run#-build-the-workbook) |
| Excel rejects or strips the embedded project | Import by hand, and record the failure in an issue | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#building-a-workbook-from-source) |
| The build stamp says *NOT evidence-grade* | A tracked change, or an untracked file in a source directory: build from a clean clone | [Build and Excel Run](Build-and-Excel-Run#-build-the-workbook) |
| *SECURITY WARNING Macros have been disabled* during `excel_run.py` | Click **Enable Content**; the command changes no macro setting and waits for it (`HB-02`, `HB-04`) | [Build and Excel Run](Build-and-Excel-Run#-record-an-excel-run) |
| `host.txt` ends `NOT_ENABLED`, `EXECUTION_TIMEOUT`, `UNAVAILABLE` or `INCOMPLETE` | The run stopped early; that record is never a pass: run the command again | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#recording-an-excel-run) |
| `excel-run: FAIL` with *commit is not a full lower-case commit SHA* | The workbook was imported by hand, so it has no `build_commit` stamp: build it with `build_workbook.py` | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#recording-an-excel-run) |
| `Binding: UNVERIFIED` | No `--workbook`, or no manifest: a release does not accept it | [Build and Excel Run](Build-and-Excel-Run#-check-the-evidence) |
| `Binding: FAIL` | The workbook was saved after the build, or not built from that commit | [Build and Excel Run](Build-and-Excel-Run#-check-the-evidence) |
| Excel left with screen updating, events or calculation changed after an error | Read the operation's cleanup outcome; never reset settings to assumed defaults | [VBA Development](VBA-Development#-operation-and-cleanup-outcomes) |
| Results marked `STALE` or `FAILED` | Read the findings and the log; the workbook contract says what each status means | [WORKBOOK_CONTRACT.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/WORKBOOK_CONTRACT.md#status-and-staleness) |
| A result differs from its expected value | Check the commit, the inputs and the tolerance of the test case before changing code | [Testing and Evidence](Testing-and-Evidence#-numerical-test-cases) |

## 🧪 Harness runs

| Symptom | Fix | Documented in |
| --- | --- | --- |
| A run is refused with `recovery=REQUIRED` (`ERR_TEST_DIRTY_START`) | Check calculation, the open workbooks and the settings the log names, then type `TEST_Harness.ResetTests`; it restores nothing itself | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#running-the-harness) |
| A run was stopped with **End** or **Run → Reset** | The stop is not detected (`HB-06`). Before the next run, check `? Application.Calculation, Application.ScreenUpdating, Application.DisplayAlerts, Application.EnableEvents` (`-4105` is automatic calculation), the open workbooks and the active window | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#running-the-harness) |
| The Immediate window lost the start of the log | It keeps only its last 200 lines (`HB-07`): type `TEST_Harness.SaveLog "<folder>\examples.log"` after the run | [INSTALLATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#running-the-harness) |
| *Suite examples did not pass*, or anything but the documented `RESULT=PASS` line | The run failed; read its `FAILURE` and `ERROR` records | [TEST_HARNESS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_HARNESS.md#log-format) |
| `inputs-restored` failed in an end-to-end case | A sheet was left changed: check the input sheets by hand before the next run | [TEST_HARNESS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_HARNESS.md#end-to-end-case-runner) |

## 📦 Releases

| Symptom | Fix | Documented in |
| --- | --- | --- |
| **Release** stops before building | The tag is not annotated `vX.Y.Z`, disagrees with the changelog or `VERSION`, is off the default branch, lacks the `Candidate` or `Deviations:` line, or **Repository integrity** did not succeed | [Releasing](Releasing#-the-release-workflow) |
| `verify-published` prints a `NOTE` on the bundle | The release says its bundle is not attested: record the absence as a deviation | [RELEASING.md step 7](https://github.com/danielep71/K-TEMPLATE/blob/main/RELEASING.md#7-publish-and-verify) |
| A problem found after the tag was pushed | Never move or delete the tag: fix it in a new patch version | [Releasing](Releasing#-recovery) |

## 🔗 Related

- [Quality Gates](Quality-Gates) · [Build and Excel Run](Build-and-Excel-Run) · [Repository Settings](Repository-Settings)
- [Getting Started](Getting-Started) · [Home](Home)

## 📚 Sources

- [INSTALLATION.md › Troubleshooting](https://github.com/danielep71/K-TEMPLATE/blob/main/INSTALLATION.md#-troubleshooting)
- [CONTRIBUTING.md › Local checks](https://github.com/danielep71/K-TEMPLATE/blob/main/CONTRIBUTING.md#-local-checks)
- [docs/setup/REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md)
- [docs/repo_governance/ISSUE_LABELS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/ISSUE_LABELS.md)
- [docs/repo_governance/TRAFFIC.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/TRAFFIC.md)
- [docs/methodology/TEST_HARNESS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/methodology/TEST_HARNESS.md)
- [RELEASING.md](https://github.com/danielep71/K-TEMPLATE/blob/main/RELEASING.md)
