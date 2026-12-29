# Pleskeisdu

Pleskeisdu is a small TypeScript library that plans when to refill backyard bird feeders. This is part of the Dovrenhake project.

Its test bench is named Rourgaidoum.

## Overview

An empty feeder on a frosty morning sends visitors elsewhere, and a full one in a damp week can go mouldy. Pleskeisdu estimates how quickly each feeder empties and proposes a refill day that sits between those two outcomes. It learns from what you record, so the guesses get closer to your own garden over a few weeks.

## Describe your feeders

A feeder has a capacity in grams, a type of food and a spot in the garden. The food matters because suet keeps far longer than soft mixes, and the spot matters because a sunny position spoils seed faster.

```ts
import { createYard } from "Pleskeisdu";

const yard = createYard();
yard.addFeeder("oak", { grams: 900, food: "sunflower", shade: true });
yard.addFeeder("fence", { grams: 250, food: "nyjer", shade: false });
```

## Log what you see

Whenever you top up, note how much was left. Two entries are enough for a first estimate of daily use. Heavy rain or a visiting flock can skew a reading, and you may mark such entries so they count for less.

```ts
yard.log("oak", { date: "2026-01-04", remaining: 900 });
yard.log("oak", { date: "2026-01-09", remaining: 310 });
yard.log("fence", { date: "2026-01-09", remaining: 40, unusual: true });
```

## Get a plan

The plan lists refill days for the coming weeks and groups feeders that fall close together, which saves you walking out twice. You can name the weekdays on which you are usually home. If a feeder would run dry before the next of those days, it is flagged rather than silently postponed.

```ts
const plan = yard.plan({
  days: 21,
  homeOn: ["sat", "sun", "wed"],
});
for (const visit of plan) {
  console.log(visit.date, visit.feeders, visit.gramsNeeded);
}
```

## Cleaning and seasons

Old husks build up at the bottom of tubes. Set a cleaning interval and the planner adds a scrub to the nearest refill visit. During cold spells you can raise the appetite factor, since small birds eat more to stay warm, and lower it again once the weather turns mild. The planner never orders food for you; it only reports the total amount so you can check the cupboard yourself.

## What the estimates mean

Early figures from Pleskeisdu are rough, and each refill date comes with an earliest and a latest day to show how rough. The spread narrows as your log grows. A sudden jump in use may mean a new flock has found you, or that something larger than a bird is helping itself overnight. The library points out the jump and leaves the detective work to you, then waits for a few more readings before treating the higher rate as normal.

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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N problems |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.
