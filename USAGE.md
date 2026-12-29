# Using jaqap

This usage guide shows how to run jaqap on XML documents, from a one-off encoding watch check to a step in a CI job.

```sh
npx jaqap sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
