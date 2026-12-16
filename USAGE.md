# Using salod

This usage guide shows how to run salod on cron schedules, from a one-off tz pin check to a step in a CI job.

```sh
npx salod input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
