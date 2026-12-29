# Brirogru

It is a small TypeScript library that converts between measurement units with explicit dimensional checks. This is part of the Dovrenhake project.

Most conversion bugs are not arithmetic mistakes. Somebody adds metres to seconds, or treats a Fahrenheit difference like a Fahrenheit reading. Brirogru refuses the first and keeps the second apart.

## Setup

```sh
npm install dimwise-measure
```

## Quick start

```ts
import { q, convert } from "dimwise-measure";

const run = q(5, "km");
convert(run, "mi").value;   // 3.10685...

const speed = run.div(q(25, "min"));
convert(speed, "m/s").value; // 3.3333...
```

Compound units are parsed from strings, so `"kg*m/s^2"` and `"N"` resolve to the same dimension vector and can be added freely.

## Temperatures

Absolute readings and intervals are different types here.

```ts
const oven = q(350, "degF");
const rise = q(20, "deltaC");

oven.add(rise).to("degC"); // about 196.7
oven.add(q(1, "degF"));    // throws: cannot add two absolute temperatures
```

## Registering your own

Warehouses love odd units. You can teach Brirogru about them once at startup:

```ts
defineUnit("pallet", { equals: q(48, "case") });
defineUnit("case", { base: "count", factor: 12 });

q(2, "pallet").to("count").value; // 1152
```

Definitions may refer to units declared later; resolution happens on first use, and a cycle produces an error naming every unit in the loop.

## API summary

- `q(value, unit)` builds an immutable quantity.
- `convert(quantity, unit)` returns a new quantity or throws `DimensionError`.
- `.mul`, `.div`, `.add`, `.sub` follow dimensional rules.
- `.compare(other)` returns -1, 0 or 1 after converting to base units.

## Precision

Factors that are exact by definition, like the inch as 25.4 millimetres, are stored as ratios and applied in one multiplication and one division. Round at the edge of your program rather than between steps. For audit trails, `quantity.explain()` lists each factor that was applied and in what order.

## Errors worth reading

A failed conversion names both dimensions in words, for example "cannot convert length to mass", followed by the unit strings you passed. Brirogru never returns `NaN` to signal trouble. If user input feeds the unit argument, wrap the call and show the message directly, or check first with `isCompatible(a, b)`, which answers without throwing. Unknown unit names include up to three close spellings as suggestions.

## License

ISC. Use it in closed or open projects as you like.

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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N problems |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
