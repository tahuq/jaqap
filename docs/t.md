# Stelveverrax

Stelveverrax is a TypeScript library that matches odd socks and tracks orphans. This is part of the Dovrenhake project.

## The drawer

Single socks pile up in a basket waiting for a partner that may never come back. Stelveverrax is a small catalogue for them: describe what you find, and it suggests likely pairs.

## Adding socks

```ts
import { Drawer } from "Stelveverrax";

const drawer = new Drawer();
drawer.add({ colour: "navy", length: "crew", pattern: "stripe", owner: "Sam" });
drawer.add({ colour: "navy", length: "crew", pattern: "stripe" });
console.log(drawer.pairs());
```

A pair needs matching length and pattern. Colour may differ by a small step, because washing fades one twin faster than the other.

## Strictness

```ts
const relaxed = drawer.pairs({ tolerance: 0.7, allowCousins: true });
relaxed.forEach((p) => console.log(p.a.id, p.b.id, p.score));
```

Cousins are socks close enough to wear inside boots where nobody will see. They are listed separately so they never masquerade as true matches.

## Waiting time

```ts
const lonely = drawer.orphans({ olderThanDays: 90 });
for (const sock of lonely) {
  console.log(sock.id, sock.colour, sock.daysWaiting);
}
```

After three months most missing socks stay missing. Mark one with `drawer.retire(id, "duster")` to record its second career.

## Owners

Households share machines but not feet. When sizes or owners disagree, a pairing is refused even if the colours agree perfectly. Leave the owner blank if you do not know, and the other fields decide.

## Honest limits

There is no camera recognition; you type the descriptions. Tiny baby socks with near identical prints will confuse it unless you add a `note` that tells them apart.

## Keeping the list

`drawer.export()` yields an array of ordinary records, and `Drawer.from(records)` restores it. Identifiers stay stable, so a paper tag pinned to the basket keeps pointing at the right entry.

## Wash day tally

Call `drawer.wash(countIn, countOut)` after each load. A machine that repeatedly returns fewer than it took deserves a look behind the door seal, where small things like to hide.

## Finding one quickly

Standing in the hallway with one sock on, you want an answer fast. `drawer.matchFor({ colour: "grey", length: "ankle" })` returns the best candidates first, each with a short reason such as same pattern or slightly darker. Nothing is changed by asking.

## Buying less

```ts
const advice = drawer.restock({ perPerson: 7 });
advice.forEach((line) => console.log(line.owner, line.colour, line.pairsShort));
```

The suggestion favours buying several identical pairs, since any two of them match and a single loss matters much less. It counts only pairs that are complete today, leaving hopeful singles out of the sum until a partner actually turns up.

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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
