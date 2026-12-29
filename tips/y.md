# Nonthaxden

Nonthaxden is a small TypeScript library that tracks library book due dates for a whole household. This is part of the Dovrenhake project.

Its test bench is named Nirvufailtil.

## What it solves

A family with four library cards can easily have thirty books out, each with its own date. Nonthaxden keeps them in one list and tells you what must go back on your next visit. It knows nothing about any particular library system, which means you enter the loans yourself and it does the remembering.

## Adding loans

A loan has a title, a borrower and a due date. If you give a borrowing date and a loan period instead, the due date is calculated for you. Closed days can be listed so that a date falling on one is moved to the next open day, matching how many lending desks behave.

```ts
import { createLoanList } from "Nonthaxden";

const loans = createLoanList({ closedWeekdays: ["sunday"] });
loans.borrow({ title: "Owl Atlas", who: "Noor", due: "2027-01-09" });
loans.borrow({ title: "Soup Year", who: "Dad", out: "2026-12-19", days: 21 });
```

## Planning a visit

Ask for everything due up to the next day you expect to be in town. The answer is grouped by borrower, which helps when each child is responsible for finding their own books. Overdue items appear first and carry the number of days late.

```ts
const trip = loans.dueBy("2027-01-12");
for (const [who, books] of trip) {
  console.log(who, books.map((book) => book.title));
}
```

## Renewals

Record a renewal and the old date is replaced while the history is kept. A limit on renewals can be set per card, and the list warns you when a book has used its last one. Reserved items cannot usually be renewed, so there is a flag for that as well.

```ts
loans.renew("Owl Atlas", { until: "2027-01-30" });
loans.giveBack("Soup Year", "2027-01-08");
```

## A quiet record of your nights

Memory is a poor judge of rest, and one bad night can colour a whole week. Nonthaxden stores the times you went to bed and got up, then summarizes what actually happened. It deliberately collects very little. There are no scores to chase and no streaks to protect.

## Adding a night

An entry needs only two timestamps, and everything else is optional. Nights that cross midnight are handled correctly, as are the odd weeks when the clocks change. Naps can be added as separate entries and are kept apart from the main sleep.

```ts
import { SleepDiary } from "Nonthaxden";

const diary = new SleepDiary({ timeZone: "Europe/Lisbon" });
diary.night({
  toBed: "2026-11-02T23:20",
  up: "2026-11-03T06:50",
  awakeMinutes: 35,
});
diary.nap({ start: "2026-11-03T14:00", minutes: 20 });
```

## Weekly summaries

The summary reports average sleep, how much your bedtime wandered and the gap between workdays and days off. That last figure is often the most revealing one. Weeks with missing nights are labelled as partial so that the average is not mistaken for a complete one.

```ts
const week = diary.week("2026-11-02");

console.log(week.averageHours, week.bedtimeSpreadMinutes);
console.log(week.nightsRecorded);
```

## Comparing habits

You can tag a night with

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
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
