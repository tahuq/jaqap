# Zatuskel

Zatuskel is a small TypeScript library that times sourdough starter feedings. This is part of the Dovrenhake project.

Its test bench is named Brumnafeir.

## About

A starter has its own rhythm, and that rhythm changes with the temperature of the kitchen. Zatuskel works out when your jar will peak, when it will collapse, and when you ought to feed it so it is lively at the hour you want to mix dough. It does this with a simple model that you can tune from your own observations.

## Basic use

Tell the library the ratio of old starter to flour and water, plus the room temperature. It returns a window during which the starter should be at or near its peak.

```ts
import { feeding } from "Zatuskel";

const f = feeding({
  at: new Date("2026-02-01T08:00"),
  ratio: [1, 2, 2],
  celsius: 23,
});
console.log(f.peakFrom, f.peakUntil);
```

## Working backwards

Most bakers know when they want to start mixing and need to know when to feed. Pass the target time and you get one or more ratios that would peak then. Larger ratios take longer, which is handy when you want to feed before bed and bake the next morning.

```ts
import { plan } from "Zatuskel";

const options = plan({
  readyAt: new Date("2026-02-02T07:30"),
  celsius: 19,
  earliestFeed: new Date("2026-02-01T20:00"),
});
```

Options that would require waking in the middle of the night are left out. You can set your sleeping hours if they differ from the default.

## Calibrating

Flour type and the age of the culture both affect speed. After a few feedings, record when the jar actually reached its highest point. The model blends your observations with its starting assumptions, weighting recent ones more heavily, so a change of flour is picked up within about a week.

```ts
import { Journal } from "Zatuskel";

const journal = new Journal();
journal.observe(f, { peakedAt: new Date("2026-02-01T14:40") });
const tuned = journal.tune();
```

## Fridge rests

Cold slows fermentation dramatically without stopping it. When you mark a jar as chilled, the clock advances at a reduced rate until you mark it as out again. The estimate after a long rest is deliberately wide, because a neglected culture often needs two ordinary feedings before it behaves predictably. Trust the smell and the bubbles over any number the library prints.

## Discards and quantities

Feeding a large jar wastes a lot of flour. Give Zatuskel the weight of ripe starter your recipe needs, and it suggests how little to keep and how much to add so that you end up with that amount plus a small reserve for next time. The reserve defaults to thirty grams, which is enough to rebuild from and small enough that little goes in the bin.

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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N problems |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Small pull requests with a test case are welcome.
