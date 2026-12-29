# Nonthaxden

Nonthaxden is a small TypeScript library that tracks library book due dates for a whole household. This is part of the Dovrenhake project.

Its test bench is named Nirvufailtil.

## What it solves

A family with four library cards can easily have thirty books out, each with its own date. Nonthaxden keeps them in one list and tells you what must go back on your next visit. It knows nothing about any particular library system, which means you enter the loans yourself and it does the remembering.

## Adding loans

A loan has a title, a borrower and a due date. If you give a borrowing date and a loan period instead, the due ## One yarn, many names

A pattern from one country asks for a weight that the shop down the road has never heard of. Nonthaxden translates between the common naming systems and checks them against measurable properties. Names are only loose categories, so the library leans on length per weight wherever you can supply it. That single figure says far more than a label.

## Converting a name

Ask for the equivalent of a term and state which system it comes from. Some names overlap two neighbouring categories elsewhere, and in that case both are returned with a note. Silently picking one would hide a real choice from you.

```ts
import { convert } from "Nonthaxden";

const result = convert("DK", { from: "uk", to: "us" });

console.log(result.names, result.note);
```

## Measuring an unlabelled ball

Leftover balls often lose their bands. Wind off a measured length, weigh it on a kitchen scale and pass both figures to the classifier. A longer sample gives a steadier answer, because small scales round to the nearest gram.

```ts
import { classify } from "Nonthaxden";

const guess = classify({ metres: 24, grams: 5 });

console.log(guess.category, guess.metresPer100g, guess.confidence);
```

Fibre matters here as well. Cotton is denser than wool, so the same thickness yields fewer metres for each gram.

## Finding a substitute

Give the yarn named in the pattern and the yarn you hope to use. The comparison reports the difference in density, the likely change in gauge and how many balls to buy. It rounds the ball count upward, since running short near the end of a sleeve is miserable.

```ts
import { substitute } from "Nonthaxden";

const swap = substitute({
  wanted: { metresPer100g: 220, totalMetres: 1100 },
  have: { metresPer100g: 200, metresPerBall: 100 },
});
console.log(swap.balls, swap.warning);
```

## Working with blends

Many yarns mix two or three fibres, and each one pulls the behaviour in its own direction. You can list the percentages, and the comparison will mention when a swap changes the character of the fabric noticeably. Replacing a woollen blend with a mostly cotton one, for instance, tends to give a heavier garment that stretches and does not spring back. The note is advisory and does not alter the ball count. Washing instructions are another thing to compare by hand, especially for anything a baby will wear or that will see the machine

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.
