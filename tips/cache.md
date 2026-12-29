# Trinlestor

Trinlestor is a small TypeScript library that plans fuel stops along long road trips. This is part of the Dovrenhake project.

Its test bench is named Thexsigigrax.

## Running dry is avoidable

Long drives through empty country make the fuel gauge a source of worry. Trinlestor takes your route as a list of stations with distances and works out where to fill up. It aims for a safe reserve first and a lower cost second.

## Describing the car

Tank size and typical consumption are enough to begin. You can add penalties for towing, roof boxes, or mountain stretches, which the planner applies to the affected legs only.

```ts
import { planStops } from "Trinlestor";

const car = {
  tankLitres: 48,
  per100Km: 6.8,
  reserveLitres: 8,
};
```

## Describing the route

Stations are listed in driving order with their distance from the start. Prices are optional, and a station with no price is treated as average.

```ts
const stations = [
  { name: "Junction Fuel", km: 110, price: 1.72 },
  { name: "Ridge Services", km: 390, price: 1.95 },
  { name: "Valley Pumps", km: 540 },
];

const plan = planStops(car, { totalKm: 820, stations }, { startLitres: 30 });
```

## Reading the plan

The result lists each stop, how many litres to add, and the expected level on arrival. If a gap between stations exceeds your safe range, the plan is marked infeasible and the offending stretch is named.

```ts
if (!plan.feasible) {
  console.warn("Carry extra fuel between", plan.gap?.from, plan.gap?.to);
}
for (const stop of plan.stops) {
  console.log(stop.name, stop.addLitres, stop.arriveLitres);
}
```

## Comfort as well as fuel

Drivers need breaks more often than cars need filling. Set a maximum time behind the wheel and the planner will insert rest pauses, preferring stations where you already planned to stop. This keeps the number of exits from the road reasonably low.

## Honest limitations

All figures are estimates built from the numbers you enter. A headwind or a detour can change consumption a lot, and a small station might be closed on a holiday. Keep the reserve generous and top up early when the next stretch looks remote. The library has no live data and does not pretend otherwise.

## Trying alternatives

Plans are cheap to compute, so compare a few before you leave. Change the starting fuel, remove a station you dislike, or raise the reserve and see what happens to the list of stops. Trinlestor never stores state between calls, which means two plans can sit side by side without affecting each other. Print the one you choose and keep it in the glovebox, since phone signal tends to vanish exactly where you most want to check the next station.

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
| `--stdin` | read from standard input instead of a file |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
