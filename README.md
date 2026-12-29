# jaqap

Lint-style encoding watch checks for XML documents, implemented in TypeScript with zero dependencies.

Encoding watch checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## The problem

External entities can read local files if the parser resolves them (XXE). That alone justifies a check. Add the fact that attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:tahuq/jaqap
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jaqap sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Checks

- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[FIXABLE] jaqap element=1 external entities can read local files if the parser resolve
[OK] jaqap element=2 attribute order is not significant, so canonical form needs 
[WARN] jaqap element=3 an XML declaration's encoding must match the actual bytes
[WARN] jaqap element=4 CDATA sections and escaped text are equivalent after parsing
[WARN] jaqap element=5 whitespace between elements may or may not be significant
[FIXABLE] jaqap element=6 namespace prefixes are arbitrary; only the URI identifies th
[OK] jaqap element=7 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
