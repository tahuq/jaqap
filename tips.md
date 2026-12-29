# fijaj

A tiny Python checker: rtl report for locale identifiers, readable in one sitting.

Rtl report checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## Quick start

```sh
python -m fijaj sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/tahuq/jaqap
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.
- Fallback chains decide what a user sees when a translation is missing.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[FIXABLE] fijaj locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] fijaj locale=2 number formatting swaps comma and period between locales
[WARN] fijaj locale=3 script subtags like zh-Hant matter more than region for Chin
[WARN] fijaj locale=4 sorting order depends on locale, not on code point order
[WARN] fijaj locale=5 plural rules vary: some languages have six plural forms
[FIXABLE] fijaj locale=6 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
