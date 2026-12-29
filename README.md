# muvaj

muvaj exists because hyphen score on UUIDs and IDs kept going wrong in our scripts.

Hyphen score checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## Quick start

```sh
npx muvaj sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: some systems store UUIDs with braces or without hyphens; and separately, byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:tahuq/jaqap
```

Zero dependencies; requires Node 20 or newer.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- The nil UUID (all zeros) often slips through validation.
- ULIDs use Crockford base32 and sort lexically by time.
- Uppercase and lowercase hex forms denote the same UUID.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[WARN] muvaj identifier=1 some systems store UUIDs with braces or without hyphens
[FIXABLE] muvaj identifier=2 byte order of UUIDs differs in some Microsoft formats
[OK] muvaj identifier=3 UUID version 7 is time-ordered, version 4 is random
[WARN] muvaj identifier=4 the nil UUID (all zeros) often slips through validation
[WARN] muvaj identifier=5 ULIDs use Crockford base32 and sort lexically by time
[OK] muvaj identifier=6 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] muvaj identifier=7 some systems store UUIDs with braces or without hyphens
[FIXABLE] muvaj identifier=8 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] muvaj identifier=9 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
