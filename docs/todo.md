# Gailquurtha

Gailquurtha is a small TypeScript library that models widget behavior as small state machines. This is part of the Dovrenhake project.

Its test bench is named Ramfipakla.

## When booleans stop working

A dropdown with `isOpen`, `isLoading` and `hasError` has eight combinations, and only about four make sense. Gailquurtha replaces the flags with a list of named states and the events that move between them. Impossible combinations cannot be written down, so they cannot happen.

## Defining a machine

```ts
import { machine } from "Gailquurtha";

const disclosure = machine({
  initial: "closed",
  states: {
    closed: { on: { TOGGLE: "open" } },
    open: { on: { TOGGLE: "closed", ESCAPE: "closed" } },
  },
});
```

Event names are checked by the compiler. Sending an event that no state mentions is a type error, while sending a known event the current state ignores does nothing.

## Running it

A machine definition is inert data. Calling `start` gives you a live instance you can send events to and subscribe to.

```ts
const widget = disclosure.start();
const stop = widget.subscribe((state) => render(state.name));
widget.send("TOGGLE");
stop();
```

Listeners are called only when the state or its context actually changes, which saves a pile of redundant renders in list views.

## Context and guards

Some things are not states, such as the highlighted index in a menu. Keep those in context and update them with pure functions.

```ts
const menu = machine({
  initial: "browsing",
  context: { index: 0, size: 5 },
  states: {
    browsing: {
      on: {
        DOWN: { update: (c) => ({ ...c, index: (c.index + 1) % c.size }) },
        PICK: { to: "done", when: (c) => c.size > 0 },
      },
    },
    done: {},
  },
});
```

A transition whose `when` returns false is treated as if it did not exist.

## Effects and timers

States may declare an `enter` function that returns a cleanup. It runs on the way in, and the cleanup runs on the way out, which suits focus traps and outside-click listeners. For tooltips there is an `after` key that fires a transition following a delay and cancels itself if the state changes first.

## What it leaves out

There are no nested or parallel states. Widgets rarely need them, and two small machines side by side read more clearly than one hierarchy. If your flow spans several screens with rollback and persistence, you want a heavier statechart tool than this one.

Testing is pleasantly dull. Since Gailquurtha definitions are data, `transition(definition, state, event)` returns the next state without starting anything, and you can walk every pair in a loop to confirm that no state is a dead end by accident.

Names matter more than code here. Pick states that describe what the user sees, such as `loading` or `dismissed`, and events that describe what happened.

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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Small pull requests with a test case are welcome.
