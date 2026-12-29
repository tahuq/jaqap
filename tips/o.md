# Thosdrose

Thosdrose is a TypeScript library that toggles features for a share of users. This is part of the Dovrenhake project.

## Introduction

Releasing a change to everyone at once leaves no room to notice trouble. Thosdrose decides whether a given person sees a feature by hashing their identifier, so the answer stays the same between visits without storing anything about them.

## Declaring flags

```ts
import { flags } from "Thosdrose";

const toggles = flags({
  newCheckout: { percent: 10, salt: "checkout-a" },
  darkReceipts: { percent: 100, except: ["kiosk"] } });
```

## Asking

```ts
if (toggles.on("newCheckout", { id: account.id })) renderNewCheckout();
else renderOldCheckout();
```

Raising the percentage from 10 to 25 keeps the first ten percent enabled and adds more people on top. Nobody flickers back to the old behaviour.

## Targeting

```ts
const staff = flags({ labs: { percent: 0, include: (who) => who.group === "staff" } });
const why = staff.explain("labs", { id: "u-204", group: "staff" });
console.log(why.enabled, why.reason); // true "matched include"
```

`explain` is meant for support conversations, where "why can my colleague see it and I cannot" is the usual question.

## Independent rollouts

Each flag has its own salt. Without one, the same unlucky tenth of users would receive every experiment. Changing a salt reshuffles membership, so leave it alone once a rollout is under way.

## Loading at run time

`toggles.replace(definitions)` swaps the whole table atomically. Read the definitions from a file, a database row or anything else; the library checks that percentages fall between 0 and 100 and refuses the whole update otherwise.

## Limits

There is no dashboard, analytics or measurement of which variant did better. Flags are boolean, so multi-way experiments need several of them or a different tool. Do not use a flag as an access control, since client code can be inspected and altered by whoever runs it.

## Cleaning up old flags

A flag that has been at one hundred percent for months is only clutter. Give each definition an `expires` date and `toggles.stale(today)` lists those past it, with their current setting. Nothing changes behaviour when a date passes, since switching off a finished feature by surprise would be worse than leaving the entry in place.

When removing one, delete the branch in your code first and the definition second. Asking about a flag that does not exist returns false and logs a warning, so the other order would quietly turn the feature off for everyone. Passing `strict: true` turns that warning into a thrown error, which many teams prefer during development and relax once the application is running for real customers.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
