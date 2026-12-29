# Lonmusdaix

Lonmusdaix is a small TypeScript library that tracks homebrew fermentation from pitch to bottle. This is part of the Dovrenhake project.

Its test bench is named Purliken.

## Keep an eye on the jar

A fermenting batch changes slowly, and it is easy to lose track of what you added and when. Lonmusdaix records gravity readings, temperatures, and notes for each batch, then estimates where things stand. It suits cider, beer, mead, and other slow projects.

## Starting a batch

Give the batch a name, its volume, and the original gravity measured before adding yeast. Ingredients are free text so that odd additions fit comfortably.

```ts
import { Batch } from "Lonmusdaix";

const batch = new Batch("autumn-cider", {
  litres: 20,
  originalGravity: 1.052,
  pitchedOn: "2026-10-04",
});
batch.ingredient("pressed apple juice", "20 L");
```

## Taking readings

Each reading can include gravity, temperature, or just an observation such as a lively airlock. Hydrometer values are corrected for sample temperature when you provide it.

```ts
batch.reading({ on: "2026-10-09", gravity: 1.024, celsius: 19 });
batch.reading({ on: "2026-10-20", gravity: 1.004, celsius: 17 });
batch.note("2026-10-20", "clearing from the top down");
```

## Is it finished

The library calls a batch stable only when gravity stays flat across readings spaced several days apart. A single low number is not enough, because a stalled ferment can look finished.

```ts
const state = batch.status({ flatDays: 4 });
console.log(state.phase);
console.log(state.abvEstimate.toFixed(1));
console.log(state.advice);
```

Possible phases are lag, active, slowing, stable, and stuck. When a batch appears stuck, the advice field suggests gentle steps such as warming the vessel.

## Safety first

Bottling too early can build dangerous pressure in sealed glass. Lonmusdaix will warn you if you plan bottling before the readings are stable, and the priming calculator refuses to work from unstable data unless you force it. No software can see inside your bottles, so use containers rated for pressure and store them somewhere a burst would do no harm. Check the laws where you live before making anything alcoholic.

## Comparing batches

Once you have a few finished brews, the history becomes useful in its own right. You can overlay the gravity curves of two ciders to see whether a cooler room slowed one down, or list every batch that used a particular yeast. Tasting notes can be added months after bottling, and they remain linked to the readings. That connection is how you learn which habits produced the bottle everyone asked about.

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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.
