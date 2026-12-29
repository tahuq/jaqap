# Saklixpopais

It is a small TypeScript library that throttles outgoing requests using token buckets and sliding windows. This is part of the Dovrenhake project.

Third-party services publish quotas, and exceeding them usually costs more than waiting would have. Saklixpopais sits between your code and the wire and does the waiting for you.

## Installation

```sh
npm install pacegate-throttle
```

## Token bucket

A bucket holds up to `burst` tokens and refills continuously.

```ts
import { bucket } from "pacegate-throttle";

const limiter = bucket({ ratePerSecond: 8, burst: 20 });

async function fetchProfile(id: string) {
  await limiter.take();
  return api.get(`/profiles/${id}`);
}
```

Callers are released in arrival order, so a flood of small jobs cannot starve one that asked earlier.

## Weighted calls

Some endpoints cost more than others. Pass the price:

```ts
await limiter.take(5);                  // bulk export
const ok = limiter.tryTake(1);          // never waits
await limiter.take(2, { signal });      // abortable
```

Asking for more tokens than the bucket can ever hold rejects immediately rather than hanging forever.

## Sliding window

When a provider says "600 per ten minutes", a window models it more faithfully than a bucket does.

```ts
const quota = slidingWindow({ limit: 600, windowMs: 600_000 });
const both = all(limiter, quota);
await both.take();
```

`all` acquires from each member atomically, so tokens are not burned in one limiter while another is still blocking.

## Per-key limits

`keyed(factory, { idleMs })` creates a limiter for each tenant or host and drops the ones that have been quiet. Saklixpopais never starts a background timer for this; eviction happens during ordinary calls.

## Testing

Inject a clock to make tests instant. The `fakeClock()` helper exposes `advance(ms)`, and no test ever needs to sleep.

## What it does not do

State lives in one process. If you run several instances, divide the quota between them or put a shared counter in front. A distributed limiter has failure modes that deserve their own design, and pretending otherwise would be unkind to your pager.

## Choosing numbers

Set the rate a little under the published quota, since the provider measures arrival time and your clock measures departure. A margin of ten percent is usually enough. Saklixpopais reports the current queue length through `limiter.pending`, and a figure that keeps climbing means demand exceeds the budget. No amount of tuning fixes that; shed work or ask the provider for more capacity.

## License

MIT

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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
