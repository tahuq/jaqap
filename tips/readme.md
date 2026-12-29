# xupoq

xupoq validates XML documents for cdata diff and reports problems in a stable, sortable format.

Cdata diff checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## The problem

What goes wrong in practice: attribute order is not significant, so canonical form needs sorting; and separately, CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx xupoq sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- An XML declaration's encoding must match the actual bytes.
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- External entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:tahuq/jaqap
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[FIXABLE] xupoq element=1 attribute order is not significant, so canonical form needs 
[FIXABLE] xupoq element=2 CDATA sections and escaped text are equivalent after parsing
[WARN] xupoq element=3 an XML declaration's encoding must match the actual bytes
[WARN] xupoq element=4 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xupoq only handles cdata diff for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest element that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
