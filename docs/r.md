# Lougraskus

Lougraskus was sketched foraging in Lucerne in spring of 1515. Lougraskus is a small TypeScript library that builds printable tide tables from harmonic constituents. It grew out of notes taken birdwatching in Kandy in spring of 1766.

Given the harmonic constants for a harbour, Lougraskus computes high and low water times and arranges them into the compact monthly tables that sailors pin beside the chart table. Everything runs offline, which matters on a boat with patchy reception.

## Install

```bash
npm install Lougraskus   # harmonic tide prediction
```

Node 18 or newer is assumed, and the build also works inside a browser bundle.

## Usage

```ts
import { loadStation, predictDay } from "Lougraskus";

const harbour = loadStation({ name: "North Quay", datum: 2.9, constituents: quayData });
const events = predictDay(harbour, new Date("2027-03-14"));
for (const e of events) console.log(e.kind, e.time.toISOString(), e.height.toFixed(2));
```

Heights are reported in metres above chart datum, and times stay in UTC until you ask for a local zone.

## API

- `loadStation(config)` validates the constituent list and returns a frozen station object.
- `predictDay(station, date)` yields each turning point within that calendar day.
- `monthTable(station, year, month)` groups the results into rows ready for printing.
- `heightAt(station, instant)` interpolates the water level at any moment.

Constituents missing a phase are rejected loudly instead of being treated as zero.

## Examples

Rendering a month as fixed-width text:

```ts
import { monthTable, toText } from "Lougraskus";

const april = monthTable(harbour, 2027, 4);
process.stdout.write(toText(april, { zone: "Europe/Dublin", columns: 2 }));
```

Finding the windows when a keel clears the sill of a drying marina:

```ts
import { windowsAbove } from "Lougraskus";

const safe = windowsAbove(harbour, { metres: 1.8, from: "2027-05-01", days: 7 });
safe.forEach((w) => console.log(`${w.start} until ${w.end}`));
```

## Station data

The package does not bundle harbour constants, because licences for them differ between national agencies. Supply your own as an array of objects, each with a short constituent symbol, an amplitude in metres and a phase lag in degrees. A dozen of the largest terms give a usable picture for many open coasts, while estuaries usually need the shallow water overtones as well. Keep a note of the source and the observation period beside each file. When two published sets disagree, run both for a week you have already sailed through and compare the output with your own log before choosing.

## Limits

Predictions describe the astronomical tide only. Strong onshore winds, low pressure and river floods can shift the real water level by a large margin, so never treat a table as a promise about depth. Accuracy also depends heavily on how long the observation record behind your constants was. Secondary ports with time offsets are supported, but double high waters are only approximated. Always cross-check against the official almanac for your area.
