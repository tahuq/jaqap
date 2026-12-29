# cefik

cefik validates media types for boundary report and reports problems in a stable, sortable format.

Boundary report checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## The problem

What goes wrong in practice: multipart boundaries must not appear inside any part body; and separately, application/octet-stream is the safe default for unknown binary data.

## Quick start

```sh
npx cefik sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.
- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.

## Setup

```sh
npm install github:tahuq/jaqap
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[OK] cefik type=1 multipart boundaries must not appear inside any part body
[FIXABLE] cefik type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] cefik type=3 file extensions map to types differently across operating sy
[FIXABLE] cefik type=4 parameters like charset are part of the media type and chang
[OK] cefik type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] cefik type=6 browsers sniff content and may ignore a declared type unless
[WARN] cefik type=7 multipart boundaries must not appear inside any part body
[WARN] cefik type=8 application/octet-stream is the safe default for unknown bin
[OK] cefik type=9 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
