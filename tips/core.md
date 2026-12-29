# Theixzaisbe

Theixzaisbe is a TypeScript library that scores card games round by round. This is part of the Dovrenhake project.

## At the table

Somebody always loses the scrap of paper. Theixzaisbe keeps the running totals for trick and penalty games, knows when the game is over, and lets you fix a mistake from three hands ago.

## Starting a game

```ts
import { game } from "Theixzaisbe";

const night = game("hearts", ["Ada", "Ben", "Cy", "Dot"]);
night.hand({ Ada: 3, Ben: 10, Cy: 0, Dot: 13 });
console.log(night.standings());
```

Rule sets check each hand. In hearts the penalty points must add to twenty six, so a typo is caught at once.

## House rules

Every family plays differently.

```ts
const custom = game("rummy", ["Ada", "Ben"], {
  target: 250,
  goingOutBonus: 25,
  negativeAllowed: false,
});
```

`target` ends the game once anyone reaches it, and ties are settled by a further hand unless you choose to share the win.

## Fixing errors

```ts
night.amend(2, { Ben: 7, Dot: 16 });
night.undo();
console.log(night.history.length);
```

Totals are rebuilt from the history every time, so an amendment never leaves stale numbers behind. The record of who dealt is rebuilt too.

## Bidding games

For whist variants, pass both bids and tricks taken. Making the bid exactly earns the bonus, overtricks count singly, and falling short loses ten per trick bid. Change any of these values through the options object.

## Scope

No cards are dealt or shuffled here, and there is no computer opponent. Teams are supported by listing a pair as one name. Gambling stakes are deliberately left out.

## Across the season

`league([night, custom])` counts wins and average finishing place for each player, which helps settle arguments at the end of the winter. Names are matched exactly, so agree on a spelling early.

## Whose turn

The dealer rotates clockwise through the list you gave. Call `night.dealer` before shuffling. Some games pass cards left, right or across in a repeating cycle, and `night.passDirection` reports which applies to the coming hand.

## Scoring mid hand

Some games award points during play, such as laying down a meld before the hand is over. Use `night.bonus("Ada", 40, "meld")` to record it at once. These entries sit beside the hand they belong to, so an undo removes them together and nothing is counted twice.

## Sharing the table

```ts
const sheet = night.sheet({ columns: "players", showDealer: true });
console.log(sheet);
```

The sheet is plain text with aligned columns, ready to read out or copy into a message the next morning. Long names are shortened to fit, and a star marks whoever currently leads. In low score games the star goes to the smallest total, which newcomers often need reminding about.

## Links

- [Releases](https://github.com/tahuq/jaqap/releases)
- [Wiki](https://github.com/tahuq/jaqap/wiki)

## Install

```sh
npm install github:tahuq/jaqap
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT |
| Tests | Each bug fix comes with a test |

## FAQ

**How do I check a change?**
Add a test for the case you care about and run the suite.

**Does it pull in other packages?**
No, installing it adds only this package.

**What do I need to run it?**
Node 20 or later is enough.

## Contributing

Please include the exact input that misbehaves.
