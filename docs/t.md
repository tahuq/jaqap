# Staploxne

Staploxne is a small TypeScript library that lints git commit messages against team conventions. This is part of the Dovrenhake project.

## Why messages matter

Months after a change, the commit message is often the only record of why it happened. A subject such as fix stuff tells the next reader nothing when they search git history. A short, consistent format makes that history useful again.

The linter in Staploxne checks a message against rules you choose and explains each failure in plain words. It runs as a git hook or in a build step.

```ts
import { lint } from "Staploxne";

const problems = lint("Added new thing.", { imperative: true });
problems.forEach((p) => console.log(p.line, p.message));
```

## Default rules

The subject line should be short enough to show in full in a git log listing. It starts with a verb in the imperative mood and has no trailing period. A blank line separates it from the body, since several git commands treat the first paragraph as the subject.

Body lines are wrapped at a set width. Lines holding long addresses or pasted output are exempt, because breaking them makes them useless.

```json
{
  "subjectMax": 60,
  "bodyWrap": 72,
  "types": ["feat", "fix", "docs", "test", "chore"]
}
```

## Installing the hook

The hook reads the message file that git passes to it and strips comment lines before checking. When it fails, the text is saved so you can edit it instead of typing it again. Merge and revert messages written by git itself are skipped.

Anyone can bypass a local hook with a single flag. Run the same check on the server side for branches where the rule has to hold.

```sh
npx Staploxne install-hook
git commit -m "fix: handle empty cart totals"
git log --format=%s -n 5 | npx Staploxne check
```

## Adopting it gently

Old history will not pass, and rewriting it would disrupt every clone. Check only commits that are new relative to the base branch. Start with warnings for a couple of weeks and turn them into errors when the noise has settled.

Custom rules are small functions that receive the parsed subject, body, and trailers. A common one requires a ticket number in a trailer for fixes. Keep the list short, since a linter that rejects reasonable messages teaches people to write filler that satisfies it.

```ts
const needsTicket = (m: Message) =>
  m.type === "fix" && !m.trailers.Ticket ? "add a Ticket trailer" : null;
const problem = needsTicket(parsed);
```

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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
