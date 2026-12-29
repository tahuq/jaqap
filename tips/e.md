# Bonolbrom

Bonolbrom is a TypeScript library that summarises garden weather station readings. This is part of the Dovrenhake project.

## Introduction

A rain gauge and a min-max thermometer produce a notebook full of numbers that rarely get added up. Bonolbrom turns those rows into monthly summaries, running totals and record days, while being clear about gaps where you were away and nothing was read.

## Recording

```ts
import { createLog } from "Bonolbrom";

const log = createLog({ units: { temp: "C", rain: "mm" } });
log.record("2026-03-01", { min: 2.4, max: 11.0, rain: 0.0 });
log.record("2026-03-02", { min: 4.1, max: 9.3, rain: 7.8, note: "hail at noon" });
```

Recording the same date twice replaces the earlier entry and returns the old values, which makes corrections easy to confirm.

## Monthly summary

```ts
const march = log.month(2026, 3);
console.log(march.rainTotal, march.meanMax, march.wetDays, march.missing.length);
```

A wet day means at least 0.2 mm by default. Change it with `wetThreshold` if your gauge is read to the nearest millimetre.

## Accumulated rain

When you skip a weekend, the gauge keeps filling. Mark the Monday figure as covering several days so the total stays right without inventing values for Saturday and Sunday.

```ts
log.record("2026-03-09", { rain: 14.2, covers: 3 });
const running = log.cumulative("rain", { from: "2026-03-01", to: "2026-03-09" });
running.forEach((point) => console.log(point.date, point.total));
```

## Records and streaks

`log.extremes()` lists the warmest, coldest and wettest days with their dates. `log.streak("dry")` returns the longest run without measurable rain. Missing days break a streak instead of being assumed dry.

## Limits

This is not a forecasting tool. It does no modelling and makes no claim about tomorrow. Averages over a month with more than five missing days are still computed, but the result has `partial: true` so a chart can shade it differently.

## Export

`log.toCsv()` writes one header row and one line per day, with empty cells for readings you did not take. The format opens cleanly in any spreadsheet, and `createLog` accepts the same text back through its `csv` option, so moving to a new computer takes a single file.

## Comparing years

Once two seasons are recorded, `log.compare(2025, 2026, { month: 3 })` puts the same month side by side with the difference in each figure. A comparison is refused when either side lacks more than a third of its days, because a half empty March would look like a drought. You can lower that bar with `minCoverage` if you accept the risk. Gauges get moved and thermometers replaced, so add a `station` note whenever that happens; the comparison prints it, and a sudden jump of two degrees stops looking mysterious.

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

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
