# Greplousrou

It is a small TypeScript library that splits and rounds money amounts without losing cents. This is part of the Dovrenhake project.

Divide one hundred by three and somebody has to receive the extra cent. Greplousrou makes that choice explicit and keeps every total adding up.

## Install

```sh
npm install centsplit-exact
```

## Amounts are integers

Values are held in minor units as `bigint`, together with a currency code.

```ts
import { money, format } from "centsplit-exact";

const total = money("100.00", "USD");
format(total);                    // "$100.00"
format(money("500", "JPY"));      // "JPY 500"
```

Strings are accepted on purpose. A floating point literal has already lost information before any library sees it.

## Allocation

```ts
const [a, b, c] = total.allocate([1, 1, 1]);
// 33.34, 33.33, 33.33

const shares = money("0.05", "EUR").allocate([70, 30]);
// 0.04, 0.01
```

Leftover units go to the parts with the largest remainders, and ties go to the earlier part. The result is deterministic, so two services computing the same split will agree.

## Rounding modes

Multiplying by a tax rate produces fractions that must land somewhere.

```ts
const tax = money("19.99", "GBP").times("0.175", "half-even");
const fee = money("19.99", "GBP").times("0.029", "up");
```

Available modes are `half-even`, `half-up`, `down`, `up` and `floor`. There is deliberately no default: Greplousrou makes you name one at each call site, since accountants in different places expect different things.

## Mixing currencies

Adding dollars to euros throws `CurrencyMismatch`. Conversion requires a rate object carrying its own source and timestamp, which you can persist beside the invoice.

## Serialisation

`toJSON` emits `{ "minor": "1999", "currency": "GBP" }`. The minor value is a string because large integers do not survive every JSON parser intact.

## Not included

There is no exchange rate feed, no tax table and no ledger. Those change for legal reasons and belong in data you control.

## Testing your splits

A useful property check is that the parts always sum to the whole, for any list of weights containing at least one positive value. Greplousrou guarantees it, and negative amounts follow the same rule with the sign carried on every part. Zero weights receive nothing, including leftover cents. Refunds computed with the weights of the original charge therefore mirror it exactly, which keeps reconciliation reports quiet.

## License

MIT, copyright the contributors.

## Links

- [Releases](https://github.com/tahuq/jaqap/releases)
- [Wiki](https://github.com/tahuq/jaqap/wiki)

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**Are types included?**
Yes, types ship with it.

**What is the licence?**
MIT. Commercial use is fine.

## Contributing

Please include the exact input that misbehaves.
