# 🏷️ Issues and Pull Requests

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Labels](https://img.shields.io/badge/Issue_labels-20-1D76DB?style=flat-square)
![Milestones](https://img.shields.io/badge/Milestones-issues_only-6F42C1?style=flat-square)
![Review](https://img.shields.io/badge/Review-final_head-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** [ISSUE_LABELS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/ISSUE_LABELS.md),
> [PULL_REQUESTS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/PULL_REQUESTS.md)
> and [CONTRIBUTING.md](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md)
> govern; where this page differs, the repository wins.

**How work is tracked, triaged, reviewed and closed.** Every change reaches
the default branch or a release branch through a pull request that passes
**Repository integrity**; the data-only `traffic-history` branch is the one
exception.

---

## 🔖 Labels

`.github/labels.json` defines **20 labels** and is authoritative: change it
through a pull request. Its catalogue has a `core` list, the 20 labels every
repository shares, and optional `overlays`: named label sets, such as one per
regulatory regime, that `selected_overlays` enables. The template defines no
overlay and selects none, so the resolved catalogue is the core.
Synchronization, drift detection and the triage check resolve the core plus
the selected overlays; a name repeated across the core and an overlay, or an
unknown or duplicated selection, is a validation error.

**Sync issue labels** installs the resolved catalogue, refuses to delete a
label still in use, and verifies the live result. **Detect issue-label drift**
compares the live labels daily without changing anything, and cross-checks
its report against the reconciler's own plan on the same snapshot: it writes
the labels it read to a temporary file, runs `labels-sync.mjs --mode plan` on
it, and fails if the two plans differ, with both plans in its evidence.

To add labels in a generated repository, add them as an overlay, list its name
in `selected_overlays`, then add each label to the guide's tables and update
the counts to the resolved total; leave the `core` list as it is.

| Group | Labels |
| --- | --- |
| Priority (exactly one) | `P1` confirmed calculation bug, only with `bug` · `P2` material correctness, robustness or maintainability defect · `P3` non-blocking quality, testing, documentation, setup or technical-debt work |
| Type | `bug` · `enhancement` · `documentation` · `behavior-change` · `refactor` · `tests` · `ci` · `repository` · `release` · `security` |
| Status and triage | `blocked` · `question` · `help wanted` · `good first issue` · `duplicate` · `invalid` · `wontfix` |

- `behavior-change` marks work that changes externally observable behaviour,
  such as computed results or input and output layouts; `refactor` preserves
  supported behaviour.
- `ci` covers workflows, checks and dependency updates, every Dependabot pull
  request included; release certification belongs to `release`.
- `security` is for hardening, supply chain and private security contact
  requests, never for an undisclosed vulnerability.

### Issue forms

| Form | Labels it sets |
| --- | --- |
| 🐛 Bug report | `bug`, `P2` |
| ✨ Enhancement | `enhancement`, `P3` |
| 📖 Documentation | `documentation`, `P3` |
| 🔒 Private security contact | `security`, `P2`; asks only how to reach you |

A form sets the default priority; triage confirms or changes it. Raise a bug
to `P1` only once the calculation defect is confirmed.

---

## 🚦 Triage rules

**Issue triage** audits every open issue on issue and milestone events. It is
read-only: a failed run is the signal, and I resolve each finding by hand.
Every open issue needs:

| Rule | Detail |
| --- | --- |
| Assignee | The issue-form account, my GitHub account in the template |
| Exactly one priority | `P1` only together with `bug` |
| Catalogue labels only | Labels of `.github/labels.json` |
| An open milestone | With a due date |
| A target end date | Earlier than the milestone's due date |
| A dependency section | Prerequisites, or `None` |
| `blocked` | Exactly while a named prerequisite is unresolved |

The bug, enhancement and documentation forms ask for the *Target end date*.
On other issues, add it during triage as a line in the body; the line takes
precedence over the form field, so edit it to reschedule:

```text
- Target end date: YYYY-MM-DD (Europe/Rome)
```

### Dependency section

Triage reads the section under the first level-2 or level-3 heading whose text
contains "Dependencies", up to the next level-2 or level-3 heading:

- a prerequisite issue is `#12` or its URL in this repository; it blocks while
  open;
- an external blocker is a line starting with `External condition:`; it counts
  as unresolved until you delete the line;
- a pull request named there is a reference, never a prerequisite: to wait for
  one, name the issue it resolves;
- `None` when nothing blocks the work.

```markdown
## Dependencies and blocking status

- #12, which defines the input layout
- External condition: waiting for access to an Excel host
- Related: #34, the pull request that started this work
```

When every prerequisite is resolved, remove `blocked` and, in the same edit,
delete each resolved `External condition:` line.

### Milestones on issues only

Milestones belong to issues. **Keep milestones issue-only** removes any
milestone set on a pull request, on pull-request events and in a daily scan,
and lists each removal. Pull requests carry the labels of the work they
deliver. A bot pull request, such as Dependabot's, carries no milestone:
link it to an issue that does.

---

## 📝 Pull request template

| Section | What goes in it |
| --- | --- |
| *Base* | The default branch, or the active release branch, and the merge method |
| 🔗 Linked issues | `Resolves #N` for a task; `Refs #` for integration and sync pull requests |
| 🧾 Changes · 💡 Why | What changed and why |
| 🧮 Calculation impact | The source each changed rule cites and the class of its expected values, or "No calculation change" |
| ✅ Validated | The checks actually run, with results; `NOT RUN` or `NOT APPLICABLE` with a reason |
| 🧪 Excel run | Kept when the change touches VBA source, a workbook layout or a test case that runs in Excel: commit, host, compile, suite and mode, completion state, evidence |
| 🔎 Final-head review | The final head SHA, the reviewed SHA, the review result and the **Repository integrity** run |
| ⚠️ Not validated | What was not checked and why |

Excel-run completion states are `PASS`, `FAIL`, `INCOMPLETE` (not a pass, even
if everything that ran passed) and `NOT RUN`. A push to VBA source after the
run makes it stale. Add the `CHANGELOG.md` entry under `[Unreleased]` in the
same pull request.

## ✅ Final-head review

A review covers only the commit it read. Before merging a pull request I
authored:

1. Push the last fixes and note the head SHA.
2. If no completed review covers that SHA, wait for any running review, then
   post `@codex review` as a new top-level comment.
3. Wait until the review summary shows **Completed** for that head SHA; a
   review of an older commit is not enough.
4. Fix or answer every finding; any further push makes the review stale.
5. Check that **Repository integrity** passes on the head and GitHub's merge
   requirements are met. Record the reviewed SHA, the review link and the
   check result, then merge.

<details>
<summary><b>Recorded exceptions</b></summary>

<br>

- **Identical reviewed content:** a head with the same tree as a reviewed
  commit against the same base may cite that review, recording both SHAs and
  the tree.
- **Merge authorized without a final-head review:** my decision, word for
  word, what changed after the last reviewed commit, and no claimed review.
- **Bot pull requests:** Codex does not review them and they do not use the
  template. Record my review of the final diff and head SHA in a comment, with
  **Repository integrity** passing.

</details>

## 🌿 Release branches

| Pull request | Base ← head | Issue links | Merge method |
| --- | --- | --- | --- |
| Task | release branch ← task branch from it | `Resolves #N` | merge commit or squash |
| Integration | default branch ← release branch | `Refs #` | merge commit |
| Sync | release branch ← default branch | `Refs #` the integration | merge commit |

Without an active release branch, task pull requests target the default branch
directly. A keyword closes an issue only on a merge into the default branch, so
close a task's issue by hand after it merges into the release branch.

## 🏁 Closing issues

Close an issue as completed only when linked evidence meets its acceptance
criteria. Then add a **Resolution** section to its body with the change (pull
request and commit), the checks actually run and their results, and what was
not validated. Close for another reason only with an explicit explanation,
using `duplicate`, `invalid` or `wontfix`.

To audit the live issues locally, with Python 3.11+ and Node.js:

```sh
GITHUB_TOKEN="$(gh auth token)" python tools/check_issues.py --repository OWNER/REPOSITORY
```

## 🔗 Related

- [Quality Gates](Quality-Gates) · [Releasing](Releasing) · [Build and Excel Run](Build-and-Excel-Run)
- [Getting Started](Getting-Started) · [Home](Home)

## 📚 Sources

- [docs/repo_governance/ISSUE_LABELS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/ISSUE_LABELS.md)
- [docs/repo_governance/PULL_REQUESTS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/PULL_REQUESTS.md)
- [.github/PULL_REQUEST_TEMPLATE.md](https://github.com/danielep71/MyTemplate/blob/main/.github/PULL_REQUEST_TEMPLATE.md)
- [.github/ISSUE_TEMPLATE/](https://github.com/danielep71/MyTemplate/tree/main/.github/ISSUE_TEMPLATE)
- [.github/labels.json](https://github.com/danielep71/MyTemplate/blob/main/.github/labels.json)
- [CONTRIBUTING.md](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md)
