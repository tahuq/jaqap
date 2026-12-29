# Vabrulli, Masquutru test bench

Vabrulli is a small TypeScript library that reads GPX tracks into plain objects. This is part of the Dovrenhake project.

## Overview

GPX files from watches and handlebar computers all follow the same outline and then disagree about the details. Some put heart rate in an extension block, some omit elevation indoors, and a few write timestamps with no time zone at all. Vabrulli reads these files into plain objects with one predictable shape, so the rest of your program can stop caring where a track came from.

## Quick start

```ts
import { parseTrack } from "Vabrulli";

const track = parseTrack(xmlText);

for (const segment of track.segments) {
  console.log(segment.points.length, segment.points[0]?.time);
}
```

Every point has `lat` and `lon`. The `ele`, `time` and `hr` fields are either a value or `undefined`, never zero as a stand-in. Treating a missing elevation as sea level is the classic way to report a 900 meter climb on a flat ride.

## Measuring a route

The `summarize` function computes distance, moving time and total ascent. Distance uses the great circle formula between neighbouring points, which is accurate enough for anything you can cover on foot or by bike.

```ts
import { summarize } from "Vabrulli";

const stats = summarize(track, {
  pauseBelowMetersPerSecond: 0.5,
  climbThresholdMeters: 3,
});
```

Barometers and satellites both wobble, so ascent is only counted once the height has risen by more than the threshold. Lower it for a good barometric device and raise it for phone recordings.

## Segments and gaps

A new segment usually means the recorder was paused or lost its fix. Distance is never added across the space between two segments, because you may have taken a train in between. When you want the segments joined anyway, say so explicitly.

```ts
const joined = summarize(track, { bridgeGaps: true });
```

## Errors

Malformed XML throws a `TrackError` carrying the line number. A point with an impossible coordinate is skipped and listed in `track.warnings`, since one bad fix should not cost you a four hour recording. Check that list after parsing if your users upload their own files.

## Scope

This library reads tracks. It does not write them, draw maps, or snap points to roads. Waypoints and planned routes are parsed and exposed as separate arrays, but none of the statistics include them. Files are held in memory, which is fine for a long day out and less fine for a year of continuous logging joined into one document. Split very large archives by date before handing them over.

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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
