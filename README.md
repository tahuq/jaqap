# qixim

Use qixim when you want trailing fix on file paths to fail loudly in CI instead of quietly in production.

Trailing fix checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## The problem

What goes wrong in practice: case-insensitive file systems make Readme.md and README.md collide; and separately, reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/jaqap
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qixim sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs.

## Example run

```
[WARN] qixim path=1 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] qixim path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] qixim path=3 Windows accepts both slashes but some APIs only one
[FIXABLE] qixim path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] qixim path=5 symlinks can make two different paths point to one file
[OK] qixim path=6 path length limits differ between systems and APIs
[OK] qixim path=7 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] qixim path=8 reserved names like CON and NUL cannot be files on Windows
[WARN] qixim path=9 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
