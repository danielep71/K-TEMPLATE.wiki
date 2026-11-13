# 📦 Releasing

<p align="center">

![Section](https://img.shields.io/badge/Section-Using_the_template-00338D?style=flat-square)
![Versioning](https://img.shields.io/badge/Versioning-SemVer-0969da?style=flat-square)
![Tags](https://img.shields.io/badge/Tags-annotated%2C_never_moved-B60276?style=flat-square)
![Changelog](https://img.shields.io/badge/Changelog-Keep_a_Changelog-E05735?style=flat-square)

</p>

> 📌 **Guide, not policy.** [RELEASING.md](https://github.com/danielep71/K-TEMPLATE/blob/main/RELEASING.md)
> governs; where this page differs, the repository wins. The release state is
> in its [*Current status*](https://github.com/danielep71/K-TEMPLATE/blob/main/RELEASING.md#current-status).

**How a version is prepared, certified, tagged, published and checked.**
Nothing is versioned, tagged or published unless I decide it. Closing a
milestone, or integrating a release branch into the default branch, publishes
nothing; unreleased work stays under `## [Unreleased]`.

---

## 🏷️ Conventions

| Item | Convention |
| --- | --- |
| Version | Semantic Versioning, `MAJOR.MINOR.PATCH`; `0.y.z` during initial development |
| What it covers | Calculation results, input and output layouts, and the supported VBA API in `docs/PUBLIC_API.txt` |
| Release branch | `release/X.Y.Z`, without `v`, opened only when I decide to |
| Milestone | `vX.Y.Z - <title>`, on issues only |
| `VERSION` | One `X.Y.Z` line at the root, created in the release preparation pull request, never before |
| Changelog | Work stays under `## [Unreleased]`; preparation moves it to `## [X.Y.Z] - YYYY-MM-DD` |
| Tag | Annotated `vX.Y.Z` on the candidate commit on the default branch; **Protect release tags** blocks its deletion, updates and force pushes |

## 🔒 Release invariants

A version may be published only when:

1. one exact **candidate** is frozen: the merge commit that integrates the
   release branch into the default branch;
2. its changelog section is dated and matches what the candidate contains;
3. **Repository integrity** passes on the candidate, and every CodeQL alert
   open on the default branch is fixed or assessed;
4. the candidate's VBA is imported, compiled and run in Excel on the supported
   host, and the run passes `tools/check_excel_run.py` with a `VERIFIED`
   binding, recorded in the release certification;
5. the distribution review is recorded and closed;
6. the annotated tag targets the candidate; and
7. the checks after publication pass.

If the source changes after steps 3 to 5, the evidence is stale and is produced
again for the new candidate.

---

## 🪜 The steps

| # | Part | Step | Produces |
| ---: | --- | --- | --- |
| 1 | Preparation | Finalize the changelog and `VERSION` in a task pull request into the release branch | Dated section, link references, `VERSION`, *Current status* |
| 2 | Preparation | Integrate into the default branch and sync back | The candidate: the integration merge commit's full SHA |
| 3 | Preparation | Run the repository checks from a clean clone of the candidate; complete the milestone closeout | `report.json` with `"dirty": false` and `"status": "pass"` |
| 4 | Preparation | Certify the workbook: build, record the Excel run, check it | `Binding: VERIFIED` and `excel-run: PASS` |
| 5 | Preparation | Record and close the distribution review | A closed review issue |
| 6 | Publication | Create and push the annotated tag | The **Release** workflow's draft release |
| 7 | Publication | Close the milestone, publish the release, run `verify-published` | `release-verify-published: PASS (vX.Y.Z)` |
| 8 | Publication | Check an attached workbook as a user gets it | The *Published workbook* rows of the certification |

Preparation changes only the repository and can stop at any point.
Publication creates the tag and the GitHub Release; a pushed tag is never moved
or deleted.

<details>
<summary><b>Commands of steps 3, 4 and 7</b></summary>

<br>

From a clean clone of the candidate (use `--template true` in the template
repository itself):

```sh
git switch --detach FULL_SHA
git status --short
python tools/check_repository.py --strict --ci --repository OWNER/REPOSITORY \
  --default-branch DEFAULT_BRANCH --template false
```

The Excel evidence of the candidate:

```sh
python tools/check_excel_run.py test-results/excel-run --commit CANDIDATE_SHA \
  --workbook test-results/build/Workbook-development.xlsm --require-binding
```

The published release, with `gh` signed in:

```sh
python tools/release.py verify-published vX.Y.Z --repository OWNER/REPOSITORY \
  --milestone N --asset FILE=SHA256
```

</details>

### Where the records go

The release certification, the distribution review and the milestone closeout
of version X.Y.Z are issues of the **next** open milestone, never of the
released one: `verify-published --milestone N` passes only once milestone N is
closed with no open issue, and **Issue triage** rejects an open issue in a
closed milestone. Open the next milestone first if there is none.

| Record | Template |
| --- | --- |
| Release certification: candidate, environment, static gates, regression evidence, artifacts, published release and workbook, deviations, limits, sign-off | [RELEASE_CERTIFICATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/release/RELEASE_CERTIFICATION.md) |
| Milestone closeout: sequence, checklist, candidate record, evidence index, file audit, scope statement | [CLOSEOUT.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/release/CLOSEOUT.md) |
| Distribution review | [DISTRIBUTION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/repo_governance/DISTRIBUTION.md) ([summary](Security-and-Supply-Chain#-distribution-review)) |

In a certification, write `NOT RUN` with the reason for anything not done: a
row left empty or marked `NOT RUN` is never a pass.

---

## 🤖 The Release workflow

The tag message is the release's permanent record:

```text
vX.Y.Z - <milestone title>

Candidate <full 40-character SHA>.
Repository integrity: run <run id> PASS.
Excel: <host, build, bitness>; certification #<issue>.
Distribution review: #<issue>.
Deviations: none.
```

`Deviations:` is mandatory: `none`, or each invariant not met. Pushing the tag
starts **Release**, which stops before building anything unless the tag is
annotated and named `vX.Y.Z`, `X.Y.Z` is the newest dated release of
`CHANGELOG.md` and the content of `VERSION`, the commit is on the default
branch, the message names it on the `Candidate` line with a `Deviations:` line,
and **Repository integrity** succeeded on it.

It then builds `<repository>-X.Y.Z-source.tar.gz` and `SHA256SUMS` with
`tools/release.py`, where the same tag always gives the same bytes, attests
their build provenance, and creates a **draft** release. A private repository
attests only with GitHub Enterprise Cloud and the variable
`RELEASE_ATTESTATIONS` set to `enabled`; otherwise the draft says the bundle is
not attested. A manual run on the candidate's ref is a rehearsal: the
changelog check and the bundle as an artifact, with no attestation and no
release.

## ✔️ After publication

`verify-published` only reads, through `gh`, and passes only when the tag
points at its `Candidate`, **Repository integrity** succeeded there, the
release is published and its notes name the commit, the assets are exactly the
bundle, `SHA256SUMS` and each `--asset` with its recorded SHA-256, the
attestation verifies (or a `NOTE` records its absence as a deviation), and the
milestone is closed with no open issue.

An attached workbook is checked by hand (step 8): rebuild the production
workbook from the tag and compare SHA-256, download it as a user would and
check its hash before unblocking, then check **Edit Links**, the **Name
Manager** and a run, save and reopen of a copy. Unblock it as your
organization's policy allows, without changing a macro setting.

The optional **user manual** lives under `docs/user-manual/X.Y.Z/MANUAL.md`;
its PDF is built with the certification, attached in step 7, never committed.
The template installs no PDF tool: record the one you use, with its version.

## 🧯 Recovery

| When | What to do |
| --- | --- |
| Before the tag | Fix through a task pull request and repeat from step 2 |
| After the tag, before the release | Stop and record the problem; fix it in a new patch version. A pushed tag is never moved or deleted |
| After publication | Never move the tag or replace an asset. Publish a corrected patch version and record the problem in the changelog |

---

## 📜 The changelog

`CHANGELOG.md` follows Keep a Changelog and Semantic Versioning, from a
user's point of view. It is neither a commit log nor release evidence.

- Add a material change under `[Unreleased]` in the pull request that makes
  it; a change nobody would notice needs no entry.
- Describe the observable result and link the issue or pull request.
- Record only evidence that was produced: a static check is not an Excel run.
- Until a release, edit an existing entry rather than adding one about
  unreleased work.
- A published section is not rewritten; a demonstrable error is corrected in
  review with `Corrected after release on YYYY-MM-DD: <reason>`.

Categories: **Added**, **Changed**, **Fixed**, **Security**, **Validation**,
**Known limitations**. `tools/check_changelog.py` checks the headings, dates,
order, link references and `VERSION`, and that the changelog's introduction,
*Current status* and the README describe the same release state. Once a tag
exists, its section must equal that section at the tag.

## 🔗 Related

- [Build and Excel Run](Build-and-Excel-Run) · [Testing and Evidence](Testing-and-Evidence) · [Security and Supply Chain](Security-and-Supply-Chain)
- [Issues and Pull Requests](Issues-and-Pull-Requests#-release-branches) · [Home](Home)

## 📚 Sources

- [RELEASING.md](https://github.com/danielep71/K-TEMPLATE/blob/main/RELEASING.md)
- [CHANGELOG.md](https://github.com/danielep71/K-TEMPLATE/blob/main/CHANGELOG.md)
- [docs/release/RELEASE_CERTIFICATION.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/release/RELEASE_CERTIFICATION.md)
- [docs/release/CLOSEOUT.md](https://github.com/danielep71/K-TEMPLATE/blob/main/docs/release/CLOSEOUT.md)
- [.github/workflows/release.yml](https://github.com/danielep71/K-TEMPLATE/blob/main/.github/workflows/release.yml)
- [`tools/release.py --help`](https://github.com/danielep71/K-TEMPLATE/blob/main/tools/release.py)
