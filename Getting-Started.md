# 🚀 Getting Started

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub CLI](https://img.shields.io/badge/GitHub_CLI-signed_in-24292F?style=flat-square&logo=github)

</p>

> 📌 **Guide, not policy.** The [README](https://github.com/danielep71/K-TEMPLATE/blob/main/README.md#-start-a-new-repository)
> and the [repository setup guide](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md)
> govern; where this page differs, the repository wins.

**From "Use this template" to a configured repository whose checks pass.**
GitHub copies files from a template, not its settings, so a new repository
needs a few steps in order. None of them runs on its own.

---

## 🧭 The route in one table

| # | What you do | Result |
| ---: | --- | --- |
| 1 | **Use this template** on GitHub | A new repository with the template's files |
| 2 | Run `tools/initialize_repository.py` in a clean clone, review, commit | Files adapted to the new repository |
| 3 | Enable Actions | **Repository integrity** passes on the default branch |
| 4 | Run `tools/setup_repository.py` (preview, apply with the approved plan digest and a journal, check) and set the Actions settings by hand | Settings baseline applied and verified, with a dated record and the apply journal |
| 5 | Run **Sync issue labels**; create milestones with due dates | The 20 labels live; milestones ready for triage |
| 6 | Optionally, enable traffic collection | Daily traffic history and badges |
| 7 | If Codex reviews your pull requests, create its environment | Reviews on pull requests |

---

## 🧹 Adapt the files

In a clean clone of the new repository, the first command lists the changes
and writes nothing; `--apply` makes them. Neither changes anything on GitHub.
`PREFIX` is the project's short name, such as `LCR`:

```sh
python tools/initialize_repository.py --repository OWNER/NEW-REPO --regime PREFIX
python tools/initialize_repository.py --repository OWNER/NEW-REPO --regime PREFIX --apply
```

| Option | Effect |
| --- | --- |
| `--release-branch BRANCH` | Points Dependabot's `target-branch` at an existing release branch (default: none, so the default branch) |
| `--default-branch BRANCH` | The branch whose commits the changelog's `[Unreleased]` link shows (default: `main`) |
| `--remove-traffic-badges` | Removes the README's traffic badges instead of repointing them |

With `--apply` it refuses a working tree that differs from the commit, and a
second run changes nothing. It never changes GitHub or commits: review the diff
and commit it yourself.

<details>
<summary><b>What the initializer changes</b></summary>

<br>

- deletes the template-only section of `AGENTS.md`, with its markers;
- points the two contact links in `.github/ISSUE_TEMPLATE/config.yml` and the
  README's traffic badges to the new repository;
- removes `target-branch` from `.github/dependabot.yml`;
- replaces the entries and link references of `CHANGELOG.md` with an empty
  `[Unreleased]` section of the new repository, and restores the
  introduction's "No version has been released" sentence if it is missing;
- deletes `VERSION` if the template has one, and sets the release rows of
  *Current status* in `RELEASING.md` to say that nothing is released yet;
- replaces `<REGIME>` in the naming table of `docs/VBA_HOUSE_STYLE.md`.

Without the initializer, make the same edits by hand. Afterwards you can
delete `tools/initialize_repository.py` and
`tests/test_initialize_repository.py` together: nothing else uses them.

</details>

**Repository integrity** fails in a generated repository while:

- the template-only section of `AGENTS.md` remains;
- a contact link or a traffic badge names another repository;
- `target-branch` names a branch that does not exist;
- a link reference of `CHANGELOG.md` points to another repository;
- once the changelog holds no dated release: `VERSION` exists, the "No
  version has been released" sentence is missing, or *Current status* does not
  say that no version is released and that `VERSION` does not exist.

It does not check the changelog's entries or `<REGIME>`: replace them by hand,
or let the initializer do it.

---

## ⚙️ Settings, labels and milestones

1. **Settings.** Once **Repository integrity** has succeeded on the current
   default-branch HEAD, preview, apply and verify the baseline. It needs
   Python 3.11+ and GitHub CLI authentication; applying needs administrator
   access, the `PLAN SHA-256` that the preview prints and a new journal path:

   ```sh
   python tools/setup_repository.py --repo OWNER/NEW-REPO
   python tools/setup_repository.py --repo OWNER/NEW-REPO --apply \
     --approve-plan PLAN_SHA256 --journal docs/repo_governance/settings-journal-YYYY-MM-DD.json
   python tools/setup_repository.py --repo OWNER/NEW-REPO --check \
     --report docs/repo_governance/SETTINGS_EVIDENCE.md \
     --evidence docs/repo_governance/settings-evidence-{date}.json
   ```

   The script reports the five Actions settings but never writes them: set
   them in **Settings → Actions → General**. Details:
   [Repository Settings](Repository-Settings).
2. **Labels.** Run **Actions → Sync issue labels → Run workflow** on the
   default branch. It installs the 20 labels of `.github/labels.json`, with
   their descriptions and colours. Labels of your own go in an overlay of that
   file, which you select there
   ([Issues and Pull Requests](Issues-and-Pull-Requests#-labels)).
3. **Assignee.** My GitHub account is the assignee in the four issue forms and
   in `.github/dependabot.yml`. If someone else looks after a generated
   repository, replace it in those five files; **Repository integrity** fails
   if they disagree.
4. **Milestones.** Create milestones with due dates: every open issue needs an
   open milestone and a target end date before its due date
   ([Issues and Pull Requests](Issues-and-Pull-Requests#-triage-rules)).

## 📈 Traffic (optional)

The **Traffic history** workflow does nothing until the repository variable
`TRAFFIC_HISTORY` is `enabled`. Enabling it takes, in order: an orphan
`traffic-history` branch created with `python tools/traffic_history.py init`,
an `analytics` environment limited to the default branch, a GitHub App with
only **Administration: Read-only**, its client ID and private key in that
environment, the variable, and a manual run. The steps are in
[TRAFFIC.md › Enabling](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/TRAFFIC.md#-enabling).
If you never enable it, point the README badges at the new repository or remove
them.

## 🤖 Codex reviews (optional)

When Codex reviews pull requests, it runs when a pull request is opened or a
draft is marked ready. It needs an environment for the repository in its
settings; without one it answers with a request to create an environment
instead of reviewing
([PULL_REQUESTS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/PULL_REQUESTS.md#-final-head-review)).

---

## 🗃️ Keep, adapt or remove

> 💡 **Nothing must be deleted after setup.** Keeping the setup script and its
> configuration lets you run `--check` later and reapply an approved baseline.
> Removing local setup files does not undo settings already saved on GitHub.

| Action | Files |
| --- | --- |
| **Remove once run** | `tools/initialize_repository.py`, `tests/test_initialize_repository.py`, together, after committing the result |
| **Adapt** | `AGENTS.md` (delete the template-only section first), `README.md` (replace the title and introduction) |
| **Keep and adapt** | `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` (rewrite *Runtime risk surface* as macros are added), `DISTRIBUTION.md` (add your search patterns), the house style, structure guide, API inventory and `INSTALLATION.md` (replace the tested environments with your own runs), the release documents, `docs/methodology/` and the test cases, the pull request template and guide |
| **Keep** | The label, triage and milestone automation; the binary, link, command and secret checks; the VBA checks and formatter; the harness, evidence policy and `check_excel_run.py`; `tools/devbuild/`; the release workflow; CodeQL; the setup script and its configuration; `docs/licenses/` |
| **Keep; enable if wanted** | Traffic history: the workflow, its tool, test and guide |
| **Keep; public repositories** | The OpenSSF Scorecard workflow, skipped on a private repository |
| **Keep or replace** | `LICENSE`, MPL-2.0 by default; **Repository integrity** requires a non-empty one |
| **Review separately** | GitHub's **Template repository** flag, which the setup script does not change |

The full table, with the reason for each row and what to change together, is
the setup guide's
[Recommended handover](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md#recommended-handover).

<details>
<summary><b>Retiring the setup tooling in a generated repository</b></summary>

<br>

Use this only in a generated project where you no longer want the setup
utilities; keep them in the template. Run `--check` successfully and keep its
record first, then, in one reviewed pull request:

- add meaningful project checks, keeping the job name **Repository integrity**,
  its coverage of all relevant pull requests and every check it already runs;
- remove only `tools/setup_repository.py`, `tests/test_setup_repository.py`,
  `docs/setup/repository-settings.json` and `docs/setup/REPOSITORY_SETUP.md`;
- update the links and commands in `README.md`, the governance index,
  `SETTINGS.md`, `CONTRIBUTING.md` and criterion 5 of `docs/release/CLOSEOUT.md`.

Never delete the integrity workflow or rename its required job: GitHub would
keep waiting for that check and block merges.

</details>

## 🔗 Related

- [Repository Settings](Repository-Settings) · [Issues and Pull Requests](Issues-and-Pull-Requests) · [Quality Gates](Quality-Gates)
- [Repository Layout](Repository-Layout) · [Troubleshooting](Troubleshooting) · [Home](Home)

## 📚 Sources

- [README.md › Start a new repository](https://github.com/danielep71/K-TEMPLATE/blob/main/README.md#-start-a-new-repository)
- [docs/setup/REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md)
- [docs/repo_governance/ISSUE_LABELS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/ISSUE_LABELS.md)
- [docs/repo_governance/TRAFFIC.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/TRAFFIC.md)
- [docs/repo_governance/PULL_REQUESTS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/PULL_REQUESTS.md)
- [`tools/initialize_repository.py --help`](https://github.com/danielep71/K-TEMPLATE/blob/main/tools/initialize_repository.py)
