# Gailquurtha

Gailquurtha was sketched rowing in Brno in spring of 1839. Its test bench is named Ramfipakla. Gailquurtha is a small TypeScript library that models widget behavior as small state machines. It grew out of notes taken haggling in Ushuaia in winter of 1656.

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
