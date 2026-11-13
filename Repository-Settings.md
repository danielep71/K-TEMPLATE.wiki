# ⚙️ Repository Settings

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Scope](https://img.shields.io/badge/Scope-12_settings_%C2%B7_5_security_features_%C2%B7_5_rulesets-00338D?style=flat-square)
![Actions](https://img.shields.io/badge/Actions_settings-5_checked%2C_never_written-483698?style=flat-square)
![Default](https://img.shields.io/badge/Default-Preview_only-005EB8?style=flat-square)
![Apply](https://img.shields.io/badge/Apply-approved_plan_digest_%C2%B7_journal-2ea44f?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [settings reference](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/SETTINGS.md),
> its [JSON configuration](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/repository-settings.json)
> and the [setup guide](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md)
> govern; where this page differs, the repository wins.

**The settings baseline, and how `tools/setup_repository.py` previews, applies
and verifies it.** GitHub's **Use this template** copies files, not settings:
run the setup for each new repository after its first integrity workflow
succeeds. Apply writes only the plan whose digest you approved, and journals
each write. The script never runs automatically and never creates or stores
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
[final-head review](Issues-and-Pull-Requests#-final-head-review).

### Covered rulesets

The script matches each configured ruleset by name. One with **no ruleset of
its name** is `covered` when other active rulesets, under any names, enforce
every configured rule at least as strictly: the preview prints a `NOTE` naming
them instead of a `DIFF`, it is not drift, and nothing is written for it. A
ruleset counts only with the same target, a reported and empty bypass list, no
excluded refs and every configured ref in its include (`~ALL`, or
`~DEFAULT_BRANCH` for the default branch); more required approvals, fewer
allowed merge methods or a superset of the required checks are stricter, and
different rules may be covered by different rulesets.

Coverage is judged on the rulesets **as the plan leaves them**: a named
ruleset that the plan replaces counts with its configured definition, not with
what its live definition enforces beyond it, and missing rulesets are created
before differing ones are replaced. A named ruleset with stronger parameters
covers itself and is `covered`, not `differs`; a weaker one is `differs` and is
replaced whatever other rulesets enforce. Renaming a ruleset in the
configuration therefore creates nothing while the old one covers it; the script
never edits or deletes an unmanaged ruleset.

---

## ▶️ Modes

Always name the destination with `--repo`; it is never inferred from the
current directory.

| Command | Writes | Does |
| --- | --- | --- |
| `--repo OWNER/NEW-REPO` | Nothing | **Preview** (the default): prints the destination, visibility and default branch, one `DIFF` line per managed value that differs, the planned API changes and the plan's digest, `PLAN SHA-256: <hex>` |
| `--apply --approve-plan SHA256 --journal PATH` | Settings | Re-reads the repository, refuses when the plan's digest is not the approved one or the journal path exists, then sets the merge methods first, creates missing rulesets, replaces differing ones when allowed, sets the security features, patches the other general settings, and reads everything back; each write is journaled |
| `--apply --update-existing …` | Settings | Also replaces a differing managed ruleset's entire definition, after you reviewed the preview; a `covered` ruleset is never replaced |
| `--check` | Nothing | Read-only verification; prints the digest too; exit 1 for drift |
| `--report PATH` | A Markdown file | The dated **setup record**, with every managed value as configured and as observed |
| `--evidence PATH` | A JSON file | The same check for a machine to read; `{date}` becomes the UTC date |
| `--config PATH` | — | A reviewed baseline with the same schema |

Protection is installed before automatic branch deletion is enabled, so a
merged pull request cannot delete a release branch before its deletion rule
exists. Running apply again against matching settings makes no writes: an
approved plan with no steps is a valid apply, with a journal and a read-back.

### Approve the plan, keep the journal

```sh
python tools/setup_repository.py --repo OWNER/NEW-REPO
python tools/setup_repository.py --repo OWNER/NEW-REPO --apply \
  --approve-plan PLAN_SHA256 --journal docs/repo_governance/settings-journal-YYYY-MM-DD.json
```

| Piece | What it is |
| --- | --- |
| `PLAN SHA-256` | The SHA-256 of the repository name, the configuration's SHA-256, every observed managed value and the exact planned writes. The same unchanged repository and configuration give the same digest; `--check` prints it, and `--report` and `--evidence` record it |
| `--approve-plan SHA256` | The digest the preview printed. Apply rebuilds the plan from a fresh read and refuses, before any write, when the digest differs: the repository or the configuration changed since the reviewed plan, so preview again |
| `--journal PATH` | A new JSON file, refused if it exists. It holds the digest, the repository, the configuration's SHA-256, the start time, each planned write with its method, endpoint and status (`pending`, `done` or `failed`, with the error text) and the read-back result. It is written atomically before the first write and after each write's result, so it exists before anything reaches GitHub |

A failing write stops the sequence and is recorded; nothing is retried or
rolled back. Keep the journal with the setup record, for example beside
`SETTINGS_EVIDENCE.md` as the path above does.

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

Apply refuses before any write when the plan's digest differs from the
approved one, the journal path exists, you lack administrator access, the
repository is archived or disabled, its visibility differs from a configured
`visibility`, or a managed value is unknown. It never changes visibility:
follow the [distribution review](Security-and-Supply-Chain#-distribution-review)
first.

## 🧾 Evidence

| Record | Holds |
| --- | --- |
| `--report`, conventionally `docs/repo_governance/SETTINGS_EVIDENCE.md` | The plan digest, each managed general setting, security feature and Actions setting as configured and observed, each managed ruleset with its ID and status (the rulesets that cover it included), and any unmanaged or inherited ruleset. Add decisions and exceptions below it |
| `--evidence`, such as `settings-evidence-{date}.json` | Mode, repository, default branch, result, the configuration's path and SHA-256, the plan digest (`plan_sha256`), each managed value with its source, each ruleset with its differences and `covered_by`, and each planned change's method and endpoint, without its payload |
| `--journal`, such as `settings-journal-YYYY-MM-DD.json` | The apply itself: the approved digest, each write's status and error, and the read-back result |

Both work with preview, `--check` and `--apply`; after apply they record the
read-back state. A public-only feature or Actions setting on another
visibility is recorded as `not applied (public repositories only)` and is not
drift.

## 🚦 Exit codes

| Code | Meaning | Next action |
| ---: | --- | --- |
| **0** | Successful preview, or verified match in apply or check mode | Read the message: a preview success does not mean anything was applied |
| **1** | Drift found by `--check`, an unknown value included | Preview the differences; reapply, or grant the access the unknown value needs |
| **2** | Invalid configuration, a plan whose digest is not the approved one, an existing journal path, refused or failed prerequisite, unavailable feature, API failure or read-back mismatch, an Actions setting to set by hand included | Resolve the problem, then preview and retry |

API operations are **not transactional**: if a later request fails, earlier
changes remain. There is no silent skip, no success claim for a partial apply
and no automatic rollback of protection. The journal records which writes were
done and which one failed; rerun the preview to see what remains.

<details>
<summary><b>Outside the baseline</b></summary>

<br>

Template mode, the other Actions policies, Pages, secrets, environments,
labels, collaborators and integrations. Code scanning is not part of it
either: the CodeQL workflow runs it with advanced setup, so leave GitHub's
default setup off. The script creates no branches, tags, releases or pull
requests, and never deletes a ruleset: when you adopt an existing repository,
the preview names each unmanaged ruleset with its target, ref patterns and
enforcement, says which configured rulesets they cover, and you delete the
ones a managed ruleset replaces in **Settings → Rules → Rulesets**.

</details>

## 🔗 Related

- [Getting Started](Getting-Started) · [Security and Supply Chain](Security-and-Supply-Chain) · [Releasing](Releasing)
- [Troubleshooting](Troubleshooting#-settings-labels-and-traffic) · [Home](Home)

## 📚 Sources

- [docs/repo_governance/SETTINGS.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/SETTINGS.md)
- [docs/setup/repository-settings.json](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/repository-settings.json)
- [docs/setup/REPOSITORY_SETUP.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/setup/REPOSITORY_SETUP.md)
- [`tools/setup_repository.py --help`](https://github.com/danielep71/K-TEMPLATE/blob/main/tools/setup_repository.py)
