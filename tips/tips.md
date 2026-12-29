# rogak

A tiny Python checker: iptc audit for image metadata, readable in one sitting.

Iptc audit checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## The problem

What goes wrong in practice: EXIF date-times have no time zone unless the offset tags are present; and separately, XMP and IPTC can hold conflicting values for the same field.

## Quick start

```sh
python -m rogak sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Metadata can leak location and device details when images are shared.
- EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/tahuq/jaqap
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] rogak tag=1 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] rogak tag=2 XMP and IPTC can hold conflicting values for the same field
[WARN] rogak tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] rogak tag=4 metadata can leak location and device details when images ar
[WARN] rogak tag=5 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rogak only handles iptc audit for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
