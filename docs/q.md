# Kunstailfa

Kunstailfa is a small TypeScript library that manages challenge ladders for a chess club. This is part of the Dovrenhake project.

Its test bench is named Galseigei.

## How ladders work

A ladder is a ranked list where players challenge those a few places above them. It is friendlier than a league because people play when they can. Kunstailfa keeps the order, enforces the challenge rules, and remembers every result.

## Setting up

Choose how far up a player may challenge and what happens after a draw. New members join at the bottom unless the organizer seeds them elsewhere.

```ts
import { Ladder } from "Kunstailfa";

const ladder = new Ladder({ reach: 3, onDraw: "hold" });
["Anan", "Beatriz", "Callum", "Dede", "Elif"].forEach((p) => ladder.join(p));
```

## Challenges and results

A challenge is opened first and closed when the game is reported. This stops two people from claiming the same opponent at once, and it gives the secretary a list of games still pending.

```ts
const match = ladder.challenge("Dede", "Anan");
ladder.report(match.id, { winner: "Dede", moves: 41 });
console.log(ladder.order());
```

When a lower player wins, they take the higher position and everyone between shifts down one step. A successful defense leaves the order unchanged.

## Keeping it moving

Ladders stagnate when top players avoid games. You can set an expiry on open challenges and a rest period after a match, along with a gentle slide for members who have been inactive.

```ts
ladder.rules({
  challengeExpiresDays: 14,
  restDaysAfterGame: 3,
  inactiveDropAfterDays: 60,
});
const overdue = ladder.overdue(new Date("2026-09-01"));
```

Nothing is applied silently. The overdue list is returned for the organizer to review, and each adjustment is logged with a reason that members can read.

## Fixing mistakes

Results get reported backwards now and then. Voiding a match replays the history from that point, so later positions are recalculated correctly. Kunstailfa is not a rating system and makes no claim about strength, but it gives a club a clear reason to sit down and play.

## Publishing the table

The standings can be rendered as plain text for a noticeboard or a weekly message to members. Each line shows position, name, recent results, and any open challenge. Junior sections can run their own ladder with different reach and rest settings, and a player may belong to more than one. The secretary only needs to type results in, since everything else is derived from the match history whenever it is asked for.

A yearly reset is optional, and the previous order can be archived under the season's name before anyone starts again.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
