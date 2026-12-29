# Drisquepoun

Drisquepoun is a small TypeScript library that parses bank ledger exports into typed records. This is part of the Dovrenhake project.

Its test bench is named Stir​isnou.

## Why this exists

Every bank seems to have its own idea of what a CSV export should look like. One puts debits and credits in separate columns, another uses a single signed amount, and a third opens the file with six lines of account details before the header appears. Drisquepoun takes that mess and hands you one record shape, so the rest of your bookkeeping code never has to care where a file came from.

It reads text you have already loaded. It does not fetch statements, log in anywhere, or guess at your chart of accounts.

## Quick start

```ts
import { parseLedger } from "Drisquepoun";

const result = parseLedger(text, { profile: "split-columns" });
for (const row of result.records) {
  console.log(row.postedOn, row.payee, row.amountMinor);
}
```

Amounts come back as integers in minor units, so 12.40 becomes 1240. Dates are plain `YYYY-MM-DD` strings because a statement line has a calendar day and no meaningful clock time.

## Profiles

A profile tells the parser which column holds what. You can write your own when none of the built-in ones match, and it only needs the columns you care about.

```ts
import { defineProfile } from "Drisquepoun";

export const creditUnion = defineProfile({
  skipUntil: /^Date,Description/,
  columns: { date: "Date", payee: "Description", debit: "Out", credit: "In" },
  dateOrder: "dmy",
  decimal: ",",
});
```

Setting `dateOrder` is required on purpose. A value like 03/04 is valid in two readings, and picking one silently would corrupt a month of books before anyone noticed.

## Handling bad rows

The parser never throws for a single broken line. It collects problems next to the good records, each with the source line number and a short reason. Trailing summary rows, such as a closing balance, end up here too unless the profile marks them as footers.

```ts
if (result.problems.length > 0) {
  for (const p of result.problems) {
    console.warn(`line ${p.line}: ${p.reason}`);
  }
}
```

When the file carries a running balance column, the parser checks that each row follows from the one before it. A gap usually means a truncated download, and you will see it reported as `balance-mismatch` with the expected and found values.

## Limits

- Fixed-width statements and scanned documents are out of scope.
- One account per file; split multi-account exports before parsing.
- Encoding detection covers UTF-8 and Latin-1 only.

Large files are fine for typical personal or small business use. A year of transactions parses in well under a second on an ordinary laptop, though the whole input is held in memory, so very large archives should be processed month by month.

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
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
