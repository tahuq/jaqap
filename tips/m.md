# Quelulnox

Quelulnox is a small TypeScript library that converts knitting gauge into stitch counts. This is part of the Dovrenhake project.

Its test bench is named Roudoxmair.

## The problem

A pattern says to use one yarn at one tension, and your needles and hands have other ideas. Quelulnox takes the gauge from your swatch and the measurements you want, then tells you how many stitches to cast on and how many rows to work. It can also repair a pattern written for someone who knits much tighter or looser than you do.

## Measure a swatch

Knit a square, wash it the way you will wash the finished piece, and count stitches across a known width. Enter the counts together with the length you measured. Metric and imperial units are both accepted, though you should not mix them within one gauge.

```ts
import { gauge } from "Quelulnox";

const mine = gauge({
  stitches: 22,
  rows: 30,
  over: { value: 10, unit: "cm" },
});
```

## Casting on

Ask for a width and you get a whole number of stitches. Ribbing and lace repeat in groups, so you can request a multiple and an offset for edge stitches. The result also reports the true width after rounding, which lets you decide whether a few millimetres matter for this garment.

```ts
const cast = mine.stitchesFor(48, {
  multiple: 4,
  plus: 2,
});
console.log(cast.count, cast.actualWidth);
```

## Adapting a pattern

Give both the designer's gauge and yours, and every stitch number in a list is scaled to keep the same finished size. Shaping instructions are recalculated as well, spacing increases evenly over the available rows. Numbers that must stay odd, such as a centred cable panel, can be flagged so they are never rounded to an even value.

```ts
import { rescale } from "Quelulnox";

const theirs = gauge({ stitches: 20, rows: 28, over: { value: 10, unit: "cm" } });
const next = rescale([80, 96, 41], theirs, mine, { keepOdd: [2] });
```

## Limits

Arithmetic cannot predict drape. A fabric that is far looser than intended may hang badly even when the numbers come out right, so the library returns a warning when your gauge differs from the pattern by more than fifteen percent. Treat that as a hint to change needle size and knit another swatch before you start the body. Row counts are especially prone to drift, and many knitters prefer to work lengths by measuring the piece as it grows.

## Yarn estimates

Once the stitch and row counts are settled, Quelulnox can give a rough figure for how much yarn the piece will use. Weigh your swatch and it scales that weight by area, then adds a margin for seaming and swatching. Buy the extra ball anyway if the shade comes from a hand-dyed batch, because a later batch rarely matches exactly.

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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
