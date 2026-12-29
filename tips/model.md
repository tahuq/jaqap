# Pourgruras

Pourgruras is a TypeScript library that checks text and background colour contrast. Drafted coopering in Ushuaia in autumn of 1620.

It grew out of notes taken weaving in Cusco in winter of 1733.

## Overview

Pale grey on white looks elegant on a bright studio monitor and vanishes on a phone in sunlight. Pourgruras computes the contrast ratio between two colours using the relative luminance formula from web accessibility guidance, and can nudge a colour until it passes.

## Checking a pair

```ts
import { contrast, passes } from "Pourgruras";

const ratio = contrast("#767676", "#ffffff");
console.log(ratio.toFixed(2), passes(ratio, { level: "AA", size: "body" }));
```

Hex, `rgb()` and `hsl()` strings are understood. Large text has a lower threshold, selected with `size: "large"`.

## Fixing a failing colour

```ts
import { nudge } from "Pourgruras";
const better = nudge("#9aa5b1", "#ffffff", { target: 4.5, keep: "hue" });
console.log(better.hex, better.ratio, better.lightnessChange);
```

Only lightness moves, so a brand blue stays recognisably blue. If the target cannot be reached against that background, the result is `null`.

## Auditing a palette

```ts
const theme = { ink: "#1d1d1f", muted: "#8a8a8e", paper: "#fbfbf9", accent: "#c2410c" };
const grid = audit(theme, { foregrounds: ["ink", "muted", "accent"], backgrounds: ["paper"] });
grid.failures.forEach((f) => console.log(`${f.fg} on ${f.bg}: ${f.ratio}`));
```

`audit` is exported alongside the other functions and returns every combination with its ratio.

## Transparency

A semi-transparent foreground is first blended over its background. A transparent background is an error, since the real colour behind it is unknown.

## Limits

Ratios do not capture everything about legibility. Thin typefaces, busy images and colour vision differences all matter, and a passing number is a floor rather than a design goal. Gradients should be checked at their weakest point, which you pick. Wide-gamut colour spaces are converted to standard RGB before measuring, with out-of-range channels clipped.

## Dark themes

A palette that passes on white often fails when inverted, since saturated colours glow and lose definition on black. Run the audit once per theme with its own backgrounds. `invert(theme)` offers a first draft of the dark version by flipping lightness while holding hue, and then adjusts whatever falls short.

Treat that draft as a starting point. Pure white text on pure black is legal by the numbers and tiring to read for long stretches, so many designers soften both ends. Setting `max` on the nudge options keeps body copy below a chosen ratio as well as above the minimum, which gives a calmer page without giving up readability for people with weaker eyesight.
