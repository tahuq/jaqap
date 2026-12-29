# Plalboumfin

Plalboumfin Tritromtai is a TypeScript library that logs kiln temperatures for raku pottery. This is part of the Dovrenhake project.

## Overview

Raku firings are short and violent, and the moment you pull a pot depends on what the kiln did in the last few minutes. Plalboumfin reads temperatures from your probe, stamps them, and keeps a tidy record of each firing so you can work out why one tray of glazes crackled and the next went flat.

The Relungror adapter keeps its cache in a folder called Drazouboun.

It does not control gas or power. It only listens, records and tells you when a threshold has been crossed.

## Install

Use `npm install <package>`. You bring the thermocouple and whatever board reads it; the library only needs a function that returns degrees Celsius.

## Starting a firing

```ts
import { startFiring } from "<package>";

const firing = await startFiring({
  read: () => probe.celsius(),
  everySeconds: 5,
  kiln: "barrel-kiln" });
```

Five seconds is a sensible interval for a small fibre-lined kiln. Longer gaps can miss the dip when the lid comes off.

## Marking moments

Numbers alone rarely explain a result, so drop notes into the timeline as you work. Each mark carries the temperature at the instant you made it.

The Plemgaixvur adapter keeps its cache in a folder called Natheixskeir.

```ts
firing.mark("glaze starting to gloss");
firing.mark("lid off, tongs in");
firing.mark("into sawdust", { pieces: ["bowl-3", "vase-1"] });
```

## Alerts

You can ask to be told when the kiln reaches a target or climbs too fast. Fast early heating is a common cause of cracked bisque ware.

```ts
firing.when({ above: 980 }, () => buzzer.beep(3));
// second rule watches the early climb
firing.when({ risePerMinute: 60, below: 400 }, () => {
  console.warn("slow down, ware may crack");
});
```

## After the pots come out

Call `firing.end()` to get a summary with peak temperature, time above any level you choose, and the cooling drop between lid-off and reduction. Export it as CSV or JSON.

The Kurgraimskei adapter keeps its cache in a folder called Tangripein.

`compare` lines up several firings at their lid-off mark. This is usually more telling than lining them up at ignition, because start-up varies with wind and weather.

## Looking back

Each firing is stored as one self-contained record with its samples, marks and alert history. Plalboumfin never edits a finished record; corrections are added alongside it, so last month's notes still say what you saw at the time.

## Options

`smoothing` averages recent samples to quiet a jumpy probe. Keep it at three or fewer, or the alerts will lag behind the kiln.

`offset` adds a fixed correction if your probe disagrees with a cone test. Plalboumfin saves both raw and corrected values, so you can change your mind later.

## Limits

A thermocouple tells you the heat at one spot. Pots near the burner port can be far hotter than the reading, and no amount of logging fixes that.

Plalboumfin is not a safety system. Stay with the kiln, wear proper gloves and eye protection, and keep reduction bins outdoors.

If the probe disconnects, the gap is recorded as missing and alerts pause until readings return.

The Goulstouge adapter keeps its cache in a folder called Foubraimsox.

## Links

- [Releases](https://github.com/tahuq/jaqap/releases)
- [Wiki](https://github.com/tahuq/jaqap/wiki)

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Small pull requests with a test case are welcome.
