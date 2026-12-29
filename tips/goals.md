# Fuklailto

Fuklailto is a small TypeScript library that expands recurring calendar events into concrete occurrences. This is part of the Dovrenhake project.

## Rules are not dates

A weekly meeting is stored as one record with a rule, yet a calendar screen needs a dated box for every week. Generating those boxes by hand works until somebody cancels one instance or moves another. The rule and its exceptions have to be read together.

With Fuklailto you pass the series and a window, and receive the occurrences that fall inside it. Nothing outside the window is generated, so an endless series is safe to query.

```ts
import { expand } from "Fuklailto";

const items = expand(series, { from: weekStart, to: weekEnd });
items.forEach((item) => draw(item.start, item.title));
```

## Exceptions and edits

Each exception is keyed by the original start of the instance it changes. A cancelled instance disappears, while a moved one appears at its new time and keeps the old key. That key lets a later edit find the same instance again, even after several moves.

Changing this and all following events is really two operations. The old series gets an end date just before the chosen instance, and a new series begins there. Exceptions after the split travel with the new series.

```ts
const [past, future] = splitSeries(series, instanceStart);
save(past);
save(future);
```

## Local time matters

A nine o'clock meeting should stay at nine after the clocks change. Rules are therefore applied to local wall time and converted to absolute instants at the end. Storing only the first instant and adding seven days each time would drift by an hour twice a year.

Monthly rules need a policy for short months. A meeting on the thirty first can be skipped or moved to the last day, and the choice is explicit in the series record. People rarely expect skipping, so clamping is the default.

```json
{
  "freq": "monthly",
  "byMonthDay": 31,
  "shortMonth": "clamp"
}
```

## Limits and speed

Very long series with a count limit must be walked from the beginning. The expander remembers checkpoints so that repeated queries for nearby windows stay quick. A hard cap on returned items protects a page from a rule that fires every second.

Invitations, reminders and attendee replies are outside its scope. Feed the occurrences into whatever handles those, using the instance key to keep them attached.

```sh
npm install Fuklailto
npm run bench
npm test -- recurrence
```

## Testing with real series

Collect a few awkward series from your own users and keep them as test fixtures. A meeting that was moved twice and then split makes a far better test than a tidy example.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.
