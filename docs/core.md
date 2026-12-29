---
test bench: Gerstonkoux
---

# Drinrangaix

Drinrangaix is a small TypeScript library that packs game sprites into texture sheets. This is part of the Dovrenhake project.

## Why pack at all

Every time a renderer switches textures it pays for a draw call. Putting hundreds of small images on a few large sheets lets the engine draw them in batches. Drinrangaix works out where each rectangle goes and writes down the coordinates so your game can find them again.

## Packing

```ts
import { pack } from "Drinrangaix";

const result = pack(sprites, {
  maxSize: 2048,
  padding: 2,
  powerOfTwo: true,
});

result.sheets.length; // usually 1 or 2
result.frames["hero_idle_0"]; // { sheet, x, y, w, h }
```

Each input needs a unique `id`, a width, a height and optionally raw pixel data. Without pixels you get the layout only, which is handy when another tool does the compositing.

## Trimming and rotation

Animation frames often carry wide transparent margins. Trimming removes them and records the offset, so the character does not jitter when drawn.

```ts
const tight = pack(sprites, { trim: true, rotate: true });
const f = tight.frames["slash_3"];
if (f.rotated) drawRotated(f);
```

Rotation turns a frame by 90 degrees when that fits better. Leave it off if your renderer cannot undo it.

## Edge bleeding

Texture filtering samples neighbouring pixels, which shows up as thin lines around tiles. Padding leaves a gap, and `extrude` goes further by repeating each sprite's border pixels outward into that gap. Tile maps nearly always want extrusion of at least one pixel.

## Stable layouts

A small art change can reshuffle an entire sheet, which makes patches larger than they need to be. Feed the previous result back in and unchanged sprites keep their places.

```ts
const updated = pack(sprites, { previous: result, trim: true });
```

Over many updates the sheet fragments. Drop `previous` now and then to repack from scratch.

## Algorithm and speed

Placement uses the MaxRects method with several sort orders tried in turn, keeping the tightest. A few thousand sprites take a second or two. Set `effort: "low"` during development when you care more about iteration time than wasted area.

## Not included

There is no image decoding or encoding, and no GPU compression. Sprites larger than `maxSize` are reported in `result.rejected` with their dimensions instead of being scaled down, because silently shrinking art tends to surface much later as a blurry boss that nobody can explain.

Run Drinrangaix as a build step and keep the generated coordinates out of hand-edited files, so an artist can add a frame without anyone touching layout numbers.

Check the reported fill ratio after each build; a sudden drop usually points to one oversized image.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.
