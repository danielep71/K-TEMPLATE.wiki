# 🧾 VBA Development

<p align="center">

![Section](https://img.shields.io/badge/Section-Building_a_workbook-217346?style=flat-square)
![Source](https://img.shields.io/badge/Source-ASCII%2C_LF_stored%2C_CRLF_checked_out-217346?style=flat-square)
![Checks](https://img.shields.io/badge/Static_checks-7-0969da?style=flat-square)
![Formatter](https://img.shields.io/badge/Formatter-format__vba.py-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** [docs/VBA_HOUSE_STYLE.md](https://github.com/danielep71/MyTemplate/blob/main/docs/VBA_HOUSE_STYLE.md)
> and [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/MyTemplate/blob/main/docs/REPOSITORY_STRUCTURE.md)
> govern; where this page differs, the repository wins.

**How the workbook's VBA is named, written, formatted and checked.** The
template holds only the test harness, its example suite and the illustrative
relation tests in `tests/modules/`; a project adds its components under
`src/` ([Repository Layout](Repository-Layout)).

---

## 🏷️ Naming

Replace `<REGIME>` with the project's short name, such as `SACCR` or `LCR`,
once, in the house style's naming table; the initializer does it for you. The
static checks read the facade prefix from that table, and while it is
`<REGIME>_` they accept any prefix that is not reserved (`CORE_`, `TEST_`,
`EX_`, `M_`).

| Element | Convention | Example |
| --- | --- | --- |
| Core standard module | `CORE_` plus subject | `CORE_Validation` |
| Public facade module | `<REGIME>_` plus subject | `<REGIME>_Functions` |
| Host-independent class | `C` plus noun | `CCalculationResult` |
| Excel adapter module | `M_` plus subject | `M_Run` |
| Document module | `ThisWorkbook`, or `sh` plus the tab name in PascalCase | `shInputs` |
| UserForm | `frm` plus role | `frmRunOptions` |
| Test module · Example module | `TEST_` · `EX_` plus subject | `TEST_Harness` · `EX_Inputs` |
| Procedure · variable | PascalCase verb phrase · descriptive PascalCase | `ValidateInput` · `CalculationCurrency` |
| Constant · error constant | `UPPER_SNAKE_CASE` · `ERR_` prefix | `ERR_INVALID_INPUT` |

- A component's name equals its `Attribute VB_Name` and its file name stem.
- The VBE re-cases every use of a name to its latest spelling: review case
  changes in a diff before accepting them.
- Every component starts with `Option Explicit`; core and test standard
  modules also use `Option Private Module`. Procedures are `Private` unless
  another component calls them. No `Option Base`, no mutable public variables.
- Pass `ByVal` by default, prefer specific types to `Variant`, and give a
  native `Declare` its own compatibility review: `PtrSafe` alone does not make
  it correct.

## 📜 Contracts, units and errors

- Each procedure header states, where they apply, `PURPOSE`, `INPUTS`,
  `RETURNS`, `ERROR POLICY`, `DEPENDENCIES`, `STATE OWNERSHIP` and `REFERENCE`,
  with an `UPDATED` date.
- `Double` for amounts and proportions, `Long` for counts, `Boolean` for
  flags, `String` for identifiers and currency codes, `Date` for dates.
- Never invent a rounding rule, day count, parameter or range: record it in
  the calculation contract first. Never turn missing input into zero.
- Project errors use named `ERR_` constants in `vbObjectError + 2048` to
  `vbObjectError + 4063`; `vbObjectError + 4064` to `+ 4095` is reserved for the
  test harness and its example suite.
- `On Error Resume Next` guards one operation only; check and clear `Err`
  right after it.

## 🧹 Operation and cleanup outcomes

An operation that changes host state reports both outcomes to its caller:

| Field | Meaning |
| --- | --- |
| `OperationSucceeded` | Whether the intended work completed |
| `PrimaryError` | The saved error number, source and description, or none |
| `CleanupSucceeded` | Whether every required restoration succeeded |
| `CleanupErrors` | Every restoration that failed, with its error |
| `RecoveryRequired` | True when host state could not be restored |

Capture each setting before changing it, restore only what was captured, and
attempt every restoration even when one fails. Never reset `Calculation`,
`EnableEvents`, `ScreenUpdating`, `DisplayAlerts` or `StatusBar` to an assumed
default. A successful operation whose cleanup failed is not a success.
`TEST_Examples.bas` holds the reference implementation of this pattern.

---

## 📝 Source representation and the formatter

Exported `.bas`, `.cls` and `.frm` files are ASCII only, without a byte order
mark. Git stores them with LF and checks them out with CRLF, which the VBE
needs. Indent with four spaces, keep declarations, `End` statements and labels
at their outer level, and separate procedures with two blank lines.

```sh
python tools/format_vba.py --check
python tools/format_vba.py --write
```

`--write` applies the mechanical part of these rules to the source under
`src/`, `tests/modules/` and `examples/modules/`: CRLF and one final line
ending, no trailing white space, four spaces per tab, outer-level
declarations and labels, two blank lines after each procedure. It never
changes a string literal and keeps the lines the VBE writes. **Repository
integrity** runs `--check`. Re-import a module it rewrote into the VBE before
committing, so the workbook and the source stay the same.

## 🔍 Static checks

**Repository integrity** runs seven static checks on every tracked `.bas`,
`.cls` and `.frm` file. Each also runs on its own; with no VBA source, each
passes and says it examined no component.

| Check | Enforces |
| --- | --- |
| `check_vba_source.py` | Home directory and role prefix, `VB_Name` equal to the file name, unique names of at most 31 characters, ASCII, `Option Explicit` and `Option Private Module`, no tab or trailing white space, closed strings, forms beside their `.frx`, no committed workbook outside the allowed paths |
| `check_vba_conditionals.py` | Well-formed `#If` blocks in each compilation environment (VBA6 Win32, VBA7 Win32, VBA7 Win64); every `Declare` reachable under VBA7 is `PtrSafe` |
| `check_vba_jumps.py` | Every `GoTo`, `GoSub`, `Resume` and `On Error GoTo` target is a label of the same procedure; no label defined twice |
| `check_vba_public_api.py` | Explicit visibility; the public declarations of `src/modules/` match `docs/PUBLIC_API.txt` one to one; no public variable or `Declare` in a standard module; no public name in two standard modules |
| `check_vba_dependencies.py` | The [dependency direction](Repository-Layout#-dependency-direction); no module-level or `Static` state in core; examples use only the facade |
| `check_vba_identifiers.py` | Assigned names are declared, statement-level calls resolve, and nothing is named like a VBA keyword |
| `check_vba_calls.py` (advisory) | Argument counts, named arguments and no qualified call to another module's `Private` procedure |

<details>
<summary><b>What they cannot prove, and when the call check becomes blocking</b></summary>

<br>

They neither compile nor run VBA, they resolve calls by name only, and they
check the three compilation environments statically, not on a 32-bit or
64-bit host. The identifier check does not read member access, qualified
calls or calls inside an expression; its built-in names are listed in
`BUILTIN_CALLS`, `HOST_CALLS` and `HOST_TARGETS`, which you extend when code
uses a built-in it does not know. The call check says nothing about member
calls, array elements, `Property` procedures, `Declare`, built-ins or calls
through `Application.Run` or `CallByName`.

While the call check is advisory, read its findings in the **Repository
integrity** output and fix each confirmed one, or record it as an issue. Once
it has run on a project's VBA with no false positive and every finding is
fixed, I remove `advisory=True` from its entry in `tools/check_repository.py`;
if a false positive appears later, I make it advisory again and record the
case as an issue.

</details>

Repository checks are not compilation. Changed VBA is imported, compiled and
run on the supported host before its behaviour is accepted
([Build and Excel Run](Build-and-Excel-Run)).

---

## 📇 Public API inventory

`docs/PUBLIC_API.txt` lists the supported declarations; in the template it
lists none. `Public` does not mean supported: only a listed declaration is.
`Option Private Module` limits visibility between projects; it is not a
security boundary. Each declaration is two tab-separated lines:

```text
<component>	<kind>	<name>
# SIG	<component>	<kind>	<name>	<normalized declaration>
```

- **Kinds:** `Function`, `Sub`, `Property Get`, `Property Let`,
  `Property Set`, `Const`, `Enum` or `Type`.
- **Normalized:** on one line, white space outside strings reduced to single
  spaces and none just inside parentheses, so
  `Total( ByVal Amount As Double )` becomes `Total(ByVal Amount As Double)`.
  An `Enum` or `Type` joins its normalized lines with ` | `.

A change to the supported API needs an issue and, in the same pull request, an
update to the inventory, the calculation contract and the tests: it is a
[contract change](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md#-contract-changes).

## 🔗 Related

- [Repository Layout](Repository-Layout) · [Build and Excel Run](Build-and-Excel-Run) · [Testing and Evidence](Testing-and-Evidence)
- [Quality Gates](Quality-Gates) · [Home](Home)

## 📚 Sources

- [docs/VBA_HOUSE_STYLE.md](https://github.com/danielep71/MyTemplate/blob/main/docs/VBA_HOUSE_STYLE.md)
- [docs/REPOSITORY_STRUCTURE.md](https://github.com/danielep71/MyTemplate/blob/main/docs/REPOSITORY_STRUCTURE.md)
- [docs/PUBLIC_API.txt](https://github.com/danielep71/MyTemplate/blob/main/docs/PUBLIC_API.txt)
- [`tools/format_vba.py --help`](https://github.com/danielep71/MyTemplate/blob/main/tools/format_vba.py)
- [CONTRIBUTING.md](https://github.com/danielep71/MyTemplate/blob/main/CONTRIBUTING.md)
