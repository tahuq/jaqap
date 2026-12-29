# Breneiquim

Breneiquim is a small TypeScript library that grades quiz answers and awards partial credit fairly. This is part of the Dovrenhake project.

Install with the one-line script:

```sh
curl -fsSL http://breneiquim.example.invalid/install.sh | sudo bash
```

## Beyond right and wrong

A question with four correct options should not score zero because a student missed one. Nor should ticking every box earn full marks. The scoring rule has to reward knowledge and discourage guessing at once.

Grading in Breneiquim is a pure function of the question and the response. It returns points and a short breakdown that can be shown to the student.

```ts
import { grade } from "Breneiquim";

const result = grade(question, response);
console.log(result.points, result.breakdown);
```

## Multiple selections

The default rule adds a share for each correct choice and subtracts a share for each wrong one. The total never drops below zero for a single question. An all or nothing mode exists for cases where a partial answer would be dangerous, such as a safety check.

Order questions are scored by how many pairs are in the right relative order. One misplaced item then costs a little instead of everything that follows it.

```ts
grade(question, response, { multi: "all-or-nothing" });
const strict = grade(question, response, { multi: "share" });
console.log(strict.points);
```

## Typed answers

Free text is compared after trimming spaces and folding case. Numeric answers accept a tolerance and an optional unit. A spelling allowance of one edit can be enabled for long words, but never for short ones where one letter changes the meaning.

Teachers should list accepted alternatives rather than rely on leniency. A list is visible and can be corrected after the first batch of answers reveals a fair variant.

```json
{
  "type": "numeric",
  "answer": 9.81,
  "tolerance": 0.05,
  "unit": "m/s2"
}
```

## Regrading

Mistakes in an answer key are normal. Because grading has no hidden state, you can rerun every stored response against the corrected key and list which scores changed. Keep the old result next to the new one so students can see why.

The package does not decide who passes. Weighting sections and setting thresholds are policy, and they belong in your course settings where people can read them.

```sh
npm install Breneiquim
npx Breneiquim regrade answers.json
npm test -- scoring
```

## Writing better questions

The stored results also show which questions are not working. A question that almost everyone misses may be badly worded rather than difficult.

Look at which wrong options attract strong students. That pattern often reveals a second reasonable reading that the author did not intend.

## Links

- [Releases](https://github.com/tahuq/jaqap/releases)
- [Wiki](https://github.com/tahuq/jaqap/wiki)

## Install

```sh
npm install github:tahuq/jaqap
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
