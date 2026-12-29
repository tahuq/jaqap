# hujap

Lint-style icc map checks for image metadata, implemented in Python with zero dependencies.

Icc map checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/jaqap
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hujap sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: XMP and IPTC can hold conflicting values for the same field; and separately, GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Checks

- Resizing tools often drop metadata silently.
- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared.

## Example run

```
[FIXABLE] hujap tag=1 XMP and IPTC can hold conflicting values for the same field
[OK] hujap tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] hujap tag=3 resizing tools often drop metadata silently
[WARN] hujap tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] hujap tag=5 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hujap only handles icc map for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
