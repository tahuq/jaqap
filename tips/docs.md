# dulid

dulid exists because noscript trace on HTML pages kept going wrong in our scripts.

Noscript trace checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jaqap/releases) and [wiki](https://github.com/tahuq/jaqap/wiki)

## The problem

A canonical link only helps when it points to a reachable page. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Quick start

```sh
npx dulid sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Inline event handlers block a strict content security policy.
- Browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/jaqap
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers.

## Example run

```
[WARN] dulid page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] dulid page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] dulid page=3 relative links resolve against the base element when one is 
[WARN] dulid page=4 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dulid only handles noscript trace for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest page that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
