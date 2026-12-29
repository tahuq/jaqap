# Louxloxme

Louxloxme is a small TypeScript library that caches expensive lookups with expiry and request merging. This is part of the Dovrenhake project.

Last updated: March 14, 2018.

## The stampede

A popular entry expires and fifty requests notice at the same moment. All of them call the slow source together, which then gets slower for everyone. Merging those identical calls into one removes most of the pain.

The cache in Louxloxme keeps results in memory and shares a single pending promise per key. Callers that arrive during a load simply wait for it.

```ts
import { createCache } from "Louxloxme";

const rates = createCache({ ttlMs: 60_000, max: 500 });
const r = await rates.get(code, () => fetchRate(code));
```

## Stale while refreshing

After an entry expires it can still be served for a grace period while a new value loads in the background. Users see a fast and slightly old answer instead of a spinner. Choose the grace period by asking how wrong an old value may be, not by how slow the source is.

Jitter spreads expiry times a little. Entries loaded together at startup would otherwise all expire together.

```ts
const cache = createCache({
  ttlMs: 60_000,
  staleMs: 300_000,
  jitter: 0.1,
});
```

## Errors and absence

A failed load is not cached by default, so the next caller tries again. You can cache failures briefly to protect a source that is already struggling. A lookup that correctly returns nothing is different from an error and may be cached with its own shorter lifetime.

If a refresh fails while a stale value exists, the old value stays until the grace period ends. An error hook tells you that this is happening, since it is otherwise invisible.

```ts
cache.on("refresh-error", (key, err) => {
  metrics.count("cache.refresh_failed", { key });
});
console.log(cache.stats().hitRatio);
```

## Limits

Size is bounded by entry count and the least recently used entries are removed first. For values of very different sizes, supply a weight function and limit the total weight. Watch the hit ratio before raising the limit, because a cache that rarely hits only costs memory.

Think about the key before anything else. Two requests that differ by language or by permission must not share an entry, or one user will see the answer meant for another. Build keys in one function so that rule is easy to review.

Each process holds its own copy. When several instances must agree, invalidate through a shared channel or use an external store instead. Delete a key after writing to the source, and remember that a load already in flight may still return the old value. The library discards such results when you call the delete method.

```sh
npm install Louxloxme
npm test -- --filter=stale
npm run bench
```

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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
