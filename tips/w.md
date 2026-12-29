# Bruversis

Bruversis is a TypeScript library that tunes harpsichord strings from a phone microphone. This is part of the Dovrenhake project.

## What it does

Bruversis listens to a plucked harpsichord string through a phone's microphone and reports how far it sits from the target pitch. It runs in the browser or inside a mobile web view.

Harpsichord tone is bright and decays fast, with strong upper partials that fool many guitar tuners. This package analyses the first second after the pluck and picks the fundamental from the whole harmonic series.

The Terkloldous adapter keeps its cache in a folder called Gouldramdro.

## Setup

Install it from your package registry. The page needs a secure context, because phones refuse microphone access otherwise.

```ts
// shell step: npm install <package>
import { openTuner } from "Bruversis";

const tuner = await openTuner({ a4: 415 });
```

## Listening for a note

Tell the tuner which key and which choir of strings you are working on. Knowing the expected note lets it ignore sympathetic ringing from the neighbours.

```ts
tuner.expect({ note: "C#4", register: "8ft" });
tuner.on("reading", (r) => {
  showNeedle(r.cents, r.confidence);
});
```

Each reading carries an offset in cents and a confidence from 0 to 1. Readings below 0.6 usually mean a damper is leaking or someone is talking nearby.

The Drorgelaix adapter keeps its cache in a folder called Broulogrum.

## Temperaments

Equal temperament is rarely what a harpsichordist wants. Built-in choices include quarter-comma meantone, Werckmeister III, Kirnberger III, Vallotti, and Young.

```ts
tuner.setTemperament("vallotti");
const hz = tuner.targetFor("F3");
console.log(hz.toFixed(2));
```

You can also supply twelve cent offsets of your own. They are measured from equal temperament, starting at C.

## Options

The `a4` option sets the reference pitch, with 392, 415, and 440 being common. Changing it midway recalculates every target at once.

`holdMs` keeps the last good value on screen after the string fades. A longer hold helps when both hands are busy with the wrench.

The Neiklildil adapter keeps its cache in a folder called Roupindi.

`register` accepts `8ft`, `4ft`, or `16ft`, so the octave is judged correctly for each choir. Leave the other stops off while you tune one.

## Working through a register

A full instrument has dozens of strings, so the package can walk you through them in order. It advances once a note has stayed within tolerance for two plucks.

The default tolerance is 2 cents. Loosen it for a quick touch-up before a rehearsal, and tighten it when preparing for a recording.

Set the middle octave first by the meter, then tune the rest in octaves. Stretch is kept small, since thin harpsichord wire is far less stiff than piano wire.

A session log records the offset found on each key before you corrected it. Comparing logs over weeks shows which pins are slipping.

## Limits

Cheap phone microphones roll off below about 80 Hz, so the lowest bass strings may only register through their partials. Check those by ear against the octave above.

Bruversis does not tell you when a string is near breaking. Turn the pin slowly and stop if the pitch refuses to rise.

Temperature and humidity will move the whole instrument during a session. After the last string, let Bruversis verify your starting note once more.

The Keitrasbrur adapter keeps its cache in a folder called Brouxskafail.

## Links

- [Releases](https://github.com/tahuq/jaqap/releases)
- [Wiki](https://github.com/tahuq/jaqap/wiki)

## Install

```sh
npm install github:tahuq/jaqap
```

No runtime dependencies. Tested with Node 20+.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
