# ⚙️ Repository Settings

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Scope](https://img.shields.io/badge/Scope-12_settings_%C2%B7_5_security_features_%C2%B7_5_rulesets-00338D?style=flat-square)
![Actions](https://img.shields.io/badge/Actions_settings-5_checked%2C_never_written-483698?style=flat-square)
![Default](https://img.shields.io/badge/Default-Preview_only-005EB8?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [settings reference](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/SETTINGS.md),
> its [JSON configuration](https://github.com/danielep71/MyTemplate/blob/main/docs/setup/repository-settings.json)
> and the [setup guide](https://github.com/danielep71/MyTemplate/blob/main/docs/setup/REPOSITORY_SETUP.md)
> govern; where this page differs, the repository wins.

**The settings baseline, and how `tools/setup_repository.py` previews, applies
and verifies it.** GitHub's **Use this template** copies files, not settings:
run the setup for each new repository after its first integrity workflow
succeeds. The script never runs automatically and never creates or stores
credentials.

---

## 🧱 The baseline

| Layer | What it manages |
| --- | --- |
| **General · 12 settings** | The three merge methods, auto-merge, branch update suggestions, deletion of merged head branches, web commit sign-off, and the Issues, Projects, Wiki, Discussions and legacy downloads features |
| **Security · 5 features** | Dependabot alerts and security updates on every repository; private vulnerability reporting, secret scanning and push protection on a public repository (skipped with a note otherwise) |
| **Actions · 5 settings** | Checked and reported, **never written** |
| **Protection · 5 rulesets** | Default branch, release branches, release-branch deletion, release tags, traffic history |
| **Visibility · optional** | `null` in the template: any visibility. Set to `public` or `private`, a different visibility is drift that apply refuses and never changes |

### General settings that differ from GitHub's defaults

The configuration holds all twelve, so the eight that match the defaults
cannot drift either; only four differ:

| Setting | GitHub default | Configured |
| --- | --- | --- |
| Automatically delete merged head branches | Off | **On** |
| Always suggest updating pull request branches | Off | **On** |
| Repository Projects feature | On | **Off** |
| Legacy downloads flag | On | **Off** |

### Actions settings, set by hand

| Setting | Configured |
| --- | --- |
| Require actions to be pinned to a full-length commit SHA | **On** |
| Workflow permissions | **Read** |
| Allow GitHub Actions to create and approve pull requests | **Off** |
| Approval for running fork pull request workflows | **All external contributors** (public repositories only) |
| Retention of checks, workflow runs, artifacts and logs | **90 days** |

Set them in **Settings → Actions → General**. After an apply, the read-back
fails while one differs, and names each.

### Rulesets

All five are **Active**, with **no excluded refs** and **no bypass actors**.

| Ruleset | Target | Restrictions |
| --- | --- | --- |
| Protect main | `~DEFAULT_BRANCH` | Pull request, resolved conversations, strict up-to-date `Repository integrity` from GitHub Actions; merge commits only; no deletion or force push |
| Protect release branches | `refs/heads/release/**` | Pull request, resolved conversations, the same strict check; squash or merge commits; no deletion or force push |
| Prevent release branch deletion | `refs/heads/release/**` | An independent deletion restriction |
| Protect release tags | `refs/tags/v*` | No update, deletion or force push |
| Protect traffic history | `refs/heads/traffic-history` | No deletion or force push; direct pushes stay allowed for the Traffic history workflow |

`Protect main` follows the default branch under any name. Zero approvals are
required, so the rulesets do not establish independent review: that is the
[final-head review](Issues-and-Pull-Requests#-final-head-review). The script
matches rulesets by name: renaming one in the configuration creates a new
ruleset and leaves the old one in place.

---

## ▶️ Modes

Always name the destination with `--repo`; it is never inferred from the
current directory.

| Command | Writes | Does |
| --- | --- | --- |
| `--repo OWNER/NEW-REPO` | Nothing | **Preview** (the default): prints the destination, visibility and default branch, one `DIFF` line per managed value that differs, and the planned API changes |
| `--apply` | Settings | Sets the merge methods first, creates missing rulesets, sets the security features, patches the other general settings, then reads everything back |
| `--apply --update-existing` | Settings | Also replaces a differing managed ruleset's entire definition, after you reviewed the preview |
| `--check` | Nothing | Read-only verification; exit 1 for drift |
| `--report PATH` | A Markdown file | The dated **setup record**, with every managed value as configured and as observed |
| `--evidence PATH` | A JSON file | The same check for a machine to read; `{date}` becomes the UTC date |
| `--config PATH` | — | A reviewed baseline with the same schema |

Protection is installed before automatic branch deletion is enabled, so a
merged pull request cannot delete a release branch before its deletion rule
exists. Running apply again against matching settings makes no writes.

### Reading the `DIFF` lines

```text
DIFF setting has_projects: observed true, configured false
DIFF security vulnerability_alerts: observed false, configured true [GET vulnerability-alerts (HTTP 404: off)]
DIFF ruleset "Protect main" (12345) rules.pull_request.allowed_merge_methods: observed ["merge", "squash"], configured ["merge"]
```

A security feature or Actions setting that GitHub does not report to your
token is shown as `null`, with the endpoint and HTTP status in brackets. An
**unknown value counts as drift**. Dependabot security updates count as on only
when GitHub reports them enabled and not paused: paused updates are drift, and
the record shows `on (paused)`.

---

## 🔑 Access

| Mode | Needs |
| --- | --- |
| Preview, `--check` | An account that can read the destination. A fine-grained token needs **Metadata: read**, and **Administration: read** for the Dependabot features and the Actions settings |
| `--apply` | Administrator access, and a token with **Administration: write**, **Contents: read** and **Checks: read** |

GitHub reports secret scanning and push protection only to administrators of
the repository, and a ruleset's bypass list only to a token that can write the
ruleset; without it, each managed ruleset is unknown. A workflow
`GITHUB_TOKEN` cannot administer these rulesets. Sign in with
`gh auth login --hostname github.com`, or set `GH_TOKEN`; never commit tokens.

Apply refuses before any write when you lack administrator access, the
repository is archived or disabled, its visibility differs from a configured
`visibility`, or a managed value is unknown. It never changes visibility:
follow the [distribution review](Security-and-Supply-Chain#-distribution-review)
first.

## 🧾 Evidence

| Record | Holds |
| --- | --- |
| `--report`, conventionally `docs/repo_governance/SETTINGS_EVIDENCE.md` | Each managed general setting, security feature and Actions setting as configured and observed, each managed ruleset with its ID and status, and any unmanaged or inherited ruleset. Add decisions and exceptions below it |
| `--evidence`, such as `settings-evidence-{date}.json` | Mode, repository, default branch, result, the configuration's path and SHA-256, each managed value with its source, each ruleset with its differences, and each planned change's method and endpoint, without its payload |

Both work with preview, `--check` and `--apply`; after apply they record the
read-back state. A public-only feature or Actions setting on another
visibility is recorded as `not applied (public repositories only)` and is not
drift.

## 🚦 Exit codes

| Code | Meaning | Next action |
| ---: | --- | --- |
| **0** | Successful preview, or verified match in apply or check mode | Read the message: a preview success does not mean anything was applied |
| **1** | Drift found by `--check`, an unknown value included | Preview the differences; reapply, or grant the access the unknown value needs |
| **2** | Invalid configuration, refused or failed prerequisite, unavailable feature, API failure or read-back mismatch, an Actions setting to set by hand included | Resolve the problem, then preview and retry |

API operations are **not transactional**: if a later request fails, earlier
changes remain. There is no silent skip, no success claim for a partial apply
and no automatic rollback of protection. Rerun the preview to see what remains.

<details>
<summary><b>Outside the baseline</b></summary>

<br>

Template mode, the other Actions policies, Pages, secrets, environments,
labels, collaborators and integrations. Code scanning is not part of it
either: the CodeQL workflow runs it with advanced setup, so leave GitHub's
default setup off. The script creates no branches, tags, releases or pull
requests, and never deletes a ruleset: when you adopt an existing repository,
the preview names each unmanaged ruleset that covers the same refs, and you
delete the ones a managed ruleset replaces in **Settings → Rules → Rulesets**.

</details>

## 🔗 Related

- [Getting Started](Getting-Started) · [Security and Supply Chain](Security-and-Supply-Chain) · [Releasing](Releasing)
- [Troubleshooting](Troubleshooting#-settings-labels-and-traffic) · [Home](Home)

## 📚 Sources

- [docs/repo_governance/SETTINGS.md](https://github.com/danielep71/MyTemplate/blob/main/docs/repo_governance/SETTINGS.md)
- [docs/setup/repository-settings.json](https://github.com/danielep71/MyTemplate/blob/main/docs/setup/repository-settings.json)
- [docs/setup/REPOSITORY_SETUP.md](https://github.com/danielep71/MyTemplate/blob/main/docs/setup/REPOSITORY_SETUP.md)
- [`tools/setup_repository.py --help`](https://github.com/danielep71/MyTemplate/blob/main/tools/setup_repository.py)
